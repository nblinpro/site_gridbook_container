# GridBook : déploiement Ansible (prod et recette sur 2 VM)

Ce dépôt ne contient que le déploiement. Le code du site est dans le dépôt
[GridBook](https://github.com/DevGridbook/GridBook) : `main` pour la prod, `staging` pour la recette.
Ansible déploie les conteneurs. [Ansistrano](https://github.com/ansistrano/deploy) gère les
releases du site, ce qui permet de revenir à une version précédente (rollback).

```
Internet ─► Freebox ─► OPNsense / HAProxy ──(PROXY protocol, 80/443)──┬─► VM1 : Traefik ─┬─► prod_1    (nginx + backend)
                                                                       │                  └─► recette_1 (nginx + backend)
                                                                       └─► VM2 : Traefik ─┬─► prod_2    (nginx + backend)
                                                                                          └─► recette_2 (nginx + backend)
prod_1 / prod_2       ─► Supabase prod    (principale + secours)
recette_1 / recette_2 ─► Supabase recette (principale + secours)
Traefik (:8082)       ─► VM Monitoring    (métriques Prometheus, journaux JSON pour Loki)
```

## Commandes

```bash
ansible-galaxy install -r requirements.yml                     # une fois : rôles et collection

ansible-playbook playbooks/traefik.yml                         # Traefik sur les deux VM
ansible-playbook playbooks/deploy.yml   -e app_env=recette     # nouvelle release (branche staging)
ansible-playbook playbooks/deploy.yml   -e app_env=prod        # nouvelle release (branche main)
ansible-playbook playbooks/releases.yml -e app_env=prod        # releases présentes, et celle en service
ansible-playbook playbooks/rollback.yml -e app_env=prod        # retour à la release précédente
ansible-playbook playbooks/rollback.yml -e app_env=prod -e release=20261209141954Z   # retour à une release précise
```

Ajouter `--limit vm1` pour ne toucher qu'une VM, et `--ask-vault-pass` une fois les secrets chiffrés.

## Comment se passe un déploiement

Les playbooks traitent une VM à la fois (`serial: 1`) : VM1, puis VM2. Si VM1 échoue, VM2 n'est
pas touchée et HAProxy continue de servir le site depuis VM2.

Sur chaque VM, dans `/opt/gridbook/<environnement>/` :

```
releases/20261209141428Z/   code de la branche + gridbook.compose.yml de la release
releases/20261209141954Z/
current -> releases/20261209141954Z     release en service
shared/.env                 secrets de l'environnement, liés dans chaque release
repo/                       clone git utilisé par ansistrano
```

1. **Code** : ansistrano récupère la branche et la copie dans une nouvelle release. Le numéro de
   release est une date UTC, identique sur les deux VM.
2. **Contrôle et préparation** : la branche doit avoir `backend/Dockerfile`, `frontend/Dockerfile`
   et `frontend/nginx/nginx.conf`. nginx est réglé pour lire l'adresse du visiteur transmise par
   Traefik, et le fichier compose de la release est écrit.
3. **Images** : `gridbook-backend:<env>-<release>` et `gridbook-frontend:<env>-<release>` sont
   construites avant de toucher au site. Si la construction échoue, la release est supprimée et
   rien ne change.
4. **Bascule** : `current` pointe sur la nouvelle release, puis `docker compose up` attend que le
   backend et nginx soient sains.
5. **Retour automatique** : si la release ne devient pas saine, `current` revient sur la release
   précédente, celle-ci est relancée, la release en échec est supprimée et le playbook s'arrête
   en erreur.
6. **Nettoyage** : seules les 5 dernières releases sont gardées (`gridbook_keep_releases`), avec
   leurs images. Les images des releases supprimées sont effacées.

Un rollback relance l'image d'une release gardée : il ne reconstruit rien et prend quelques secondes.

Le projet et le fichier compose sont toujours nommés explicitement (`gridbook_<env>`,
`gridbook.compose.yml`). Le `docker-compose.yml` du dépôt GridBook, qui sert au développement,
n'est jamais utilisé.

## Fichiers

| Fichier | Rôle |
|---|---|
| `inventory/hosts.yml` | VM1 et VM2 : adresses, utilisateur SSH. `gridbook_sync: true` sur une seule VM |
| `inventory/group_vars/gridbook/main.yml` | Dépôt git, dossier `/opt/gridbook`, releases gardées, HAProxy, Traefik |
| `env/prod.yml`, `env/recette.yml` | Branche, nom de domaine, cookie, compte de test |
| `env/prod.vault.yml`, `env/recette.vault.yml` | Secrets : URL Supabase, secret JWT, mots de passe (modèle : `env/vault.yml.example`) |
| `playbooks/` | `deploy`, `rollback`, `releases`, `traefik` |
| `hooks/` | Étapes ajoutées à ansistrano (voir ci-dessus) |
| `templates/` | Fichier compose du site, `.env` du site, `.env` de Traefik |
| `files/traefik-compose.yml` | Traefik d'une VM (configuration en arguments) |

La synchro des API et le règlement des paris ne tournent que sur la VM marquée
`gridbook_sync: true`. Sur les deux à la fois, les mêmes paris seraient réglés deux fois.

## Secrets

Les fichiers `*.vault.yml` sont ignorés par git tant qu'ils sont en clair. Pour les chiffrer :

```bash
ansible-vault encrypt env/prod.vault.yml env/recette.vault.yml
```

Ensuite, retirer leurs lignes du `.gitignore` pour pouvoir les versionner chiffrés, puis lancer
les playbooks avec `--ask-vault-pass`.

Dans les URL Supabase, encoder les caractères spéciaux du mot de passe : `@` devient `%40`, `?`
devient `%3F`, `$` devient `%24`.

## Prérequis

- **Machine qui lance Ansible** : `ansible-core` 2.16 ou plus récent, accès SSH aux deux VM par clé.
- **Chaque VM** :
  - Docker et le plugin compose ;
  - un utilisateur (`deploy`) membre du groupe `docker`, avec `sudo` (création de `/opt/gridbook`,
    installation de git et rsync) ;
  - accès en lecture au dépôt GitHub par une clé de déploiement : clé de la VM, ou
    `gridbook_git_identity_key` dans `main.yml`.
- **HAProxy (OPNsense)** : un backend TCP vers VM1 et VM2 sur 80 et 443 avec `send-proxy`, et un
  contrôle de santé, pour qu'une VM en cours de déploiement soit écartée. L'adresse d'OPNsense
  vue par les VM va dans `haproxy_ips`.
- **DNS** : `gridbook.visioninfo.fr` et `rec-gridbook.visioninfo.fr` pointent vers l'adresse
  publique. Pour les certificats, jeton Cloudflare dans `inventory/group_vars/gridbook/vault.yml`.

## Vérifier

```bash
# depuis une VM, sans passer par HAProxy
curl -s -H "Host: rec-gridbook.visioninfo.fr" http://127.0.0.1/api/
# journaux d'un environnement, sur la VM
cd /opt/gridbook/recette/current && docker compose -p gridbook_recette -f gridbook.compose.yml logs -f backend
# métriques Traefik (VM Monitoring)
curl -s http://<VM1>:8082/metrics | head
```
