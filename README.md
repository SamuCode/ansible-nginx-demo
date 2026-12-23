# Ansible + Nginx : mon premier déploiement automatisé

Mini projet de découverte (environ 1 h) : Ansible installe et configure **Nginx** sur deux « serveurs » (des conteneurs Docker), avec une page web personnalisée différente sur chacun.

Notions couvertes : **inventaire**, **commandes ad hoc**, **playbook**, **rôle**, **variables** (`defaults`, `group_vars`, `host_vars`, `-e`), **templates Jinja2**, **handlers**, **idempotence**, **mode check/diff**.

## Arborescence

```
ansible-nginx-demo/
├── ansible.cfg                  # Réglages Ansible du projet (inventaire par défaut, etc.)
├── requirements.yml             # Collection community.docker (connexion aux conteneurs)
├── docker-compose.yml           # Les deux serveurs de test : web1 (port 8081) et web2 (port 8082)
├── docker/Dockerfile            # Ubuntu 24.04 + python3 + sudo
├── inventory/
│   ├── hosts.yml                # Inventaire : groupe "webservers" = web1 + web2
│   ├── group_vars/webservers.yml   # Variables communes au groupe
│   └── host_vars/web1.yml, web2.yml # Variables propres à chaque serveur
├── playbooks/site.yml           # Le playbook principal
└── roles/nginx/
    ├── defaults/main.yml        # Valeurs par défaut du rôle
    ├── tasks/main.yml           # Installer, configurer, démarrer Nginx
    ├── handlers/main.yml        # "Recharger Nginx", seulement si la config a changé
    └── templates/               # index.html.j2 et site.conf.j2 (Jinja2)
```

---

## Étape 0 — Préparer Windows (≈ 15 min, une seule fois)

Ansible ne tourne pas nativement sous Windows. On l'utilise depuis **WSL2** (un vrai Linux Ubuntu intégré à Windows).

1. **Installer WSL2 + Ubuntu** : ouvrir PowerShell **en administrateur** puis :
   ```powershell
   wsl --install -d Ubuntu
   ```
   Redémarrer si demandé, puis lancer « Ubuntu » depuis le menu Démarrer et créer un utilisateur Linux.

2. **Installer Docker Desktop** (https://www.docker.com/products/docker-desktop/) puis, dans
   *Settings → Resources → WSL integration*, activer l'intégration pour **Ubuntu**.
   Vérifier dans le terminal Ubuntu :
   ```bash
   docker run --rm hello-world
   ```

3. **Installer Ansible dans Ubuntu (WSL)** :
   ```bash
   sudo apt update && sudo apt install -y pipx
   pipx install --include-deps ansible
   pipx ensurepath && source ~/.bashrc
   ansible --version
   ```
   Le paquet `ansible` contient déjà la collection `community.docker`. Si elle manque :
   `ansible-galaxy collection install -r requirements.yml`.

4. **Copier le projet dans le disque Linux**, pas dans `/mnt/c/...` :
   ```bash
   cp -r /mnt/c/Users/<toi>/Downloads/ansible-nginx-demo ~/
   cd ~/ansible-nginx-demo
   ```
   > Pourquoi ? Sous `/mnt/c`, les dossiers sont « accessibles en écriture par tous » et Ansible **ignore alors `ansible.cfg`** par sécurité. Dans `~/` tout fonctionne.

> Sur Linux ou macOS : sauter les points 1 et 4, installer Docker et Ansible directement.

---

## Étape 1 — Démarrer les serveurs de test (5 min)

```bash
docker compose up -d --build
docker ps            # web1 et web2 doivent être "Up"
```

**Ce qu'on apprend** : Ansible gère des machines existantes, il ne les crée pas. Ici, Docker nous fournit deux machines jetables : on peut tout casser et recommencer avec `docker compose down`.

---

## Étape 2 — L'inventaire et les commandes ad hoc (10 min)

Ouvrir `inventory/hosts.yml` : il déclare un groupe `webservers` qui contient `web1` et `web2`.
La ligne `ansible_connection: community.docker.docker` dit à Ansible de passer par Docker au lieu de SSH.

```bash
ansible-inventory --graph              # voir les groupes et machines
ansible webservers -m ping             # "pong" = Ansible sait parler aux machines
ansible web1 -m command -a "cat /etc/os-release"
ansible webservers -m setup -a "filter=ansible_distribution*"   # les "facts"
```

**Ce qu'on apprend** :
- l'**inventaire** = la liste des machines, rangées en groupes ;
- une **commande ad hoc** = une action ponctuelle, sans écrire de fichier ;
- un **module** (`ping`, `command`, `setup`…) = l'unité de travail d'Ansible ;
- les **facts** = les infos qu'Ansible collecte sur chaque machine (OS, IP, RAM…).

---

## Étape 3 — Lancer le playbook (10 min)

Lire d'abord `playbooks/site.yml` puis `roles/nginx/tasks/main.yml`, et lancer :

```bash
ansible-playbook playbooks/site.yml
```

Ouvrir ensuite dans le navigateur Windows :
- http://localhost:8081 → page **bleue** (web1)
- http://localhost:8082 → page **verte** (web2)

**Ce qu'on apprend** :
- un **playbook** décrit l'**état voulu** (« Nginx installé et démarré »), pas une suite de commandes ;
- `become: true` = exécuter avec les droits root (via sudo) ;
- un **rôle** range les tâches, templates, handlers et valeurs par défaut dans une structure standard, réutilisable ;
- les **templates Jinja2** (`{{ variable }}`) génèrent des fichiers différents selon la machine ;
- le récapitulatif final (`ok`, `changed`, `failed`) dit ce qui a été modifié.

---

## Étape 4 — L'idempotence (5 min)

Relancer **exactement la même commande** :

```bash
ansible-playbook playbooks/site.yml
```

Résultat attendu : `changed=0` partout, et le handler **ne s'exécute pas**.

**Ce qu'on apprend** : un playbook **idempotent** peut être lancé 1 ou 100 fois, le résultat est le même. Ansible ne touche que ce qui n'est pas déjà dans l'état voulu. C'est ce qui le rend sûr à rejouer en production.

---

## Étape 5 — Variables et priorités (10 min)

Les variables viennent de plusieurs endroits, du plus faible au plus fort :

| Fichier | Exemple | Portée |
|---|---|---|
| `roles/nginx/defaults/main.yml` | `owner_name: "Inconnu"` | défaut du rôle |
| `inventory/group_vars/webservers.yml` | `owner_name: "Sam"` | tout le groupe |
| `inventory/host_vars/web1.yml` | `page_color: "#2563eb"` | une seule machine |
| ligne de commande `-e` | `-e site_title="..."` | gagne toujours |

Essayer :

```bash
# 1. Changer la couleur de web2 dans inventory/host_vars/web2.yml (ex. "#dc2626"), puis :
ansible-playbook playbooks/site.yml

# 2. Surcharger une variable pour un seul lancement :
ansible-playbook playbooks/site.yml -e 'site_title="Hello recruteur !"'
```

Rafraîchir les pages : seules les machines concernées changent.

**Ce qu'on apprend** : on sépare le **code** (le rôle) des **données** (les variables). Le même rôle sert pour dev, test et prod, seules les variables changent.

---

## Étape 6 — Handlers et mode « dry run » (10 min)

Le handler `Recharger Nginx` n'est déclenché (`notify`) que par la tâche « Configurer le site Nginx ».

```bash
# Simuler un changement de port SANS rien modifier, en affichant le diff :
ansible-playbook playbooks/site.yml -e nginx_port=8080 --check --diff
```

On voit `- listen 80` / `+ listen 8080` et le handler annoncé, mais rien n'est appliqué.

Autres options utiles :
```bash
ansible-playbook playbooks/site.yml --limit web1     # une seule machine
ansible-playbook playbooks/site.yml --list-tasks     # lister les tâches
ansible-playbook playbooks/site.yml -v               # plus de détails (-vvv pour déboguer)
```

**Ce qu'on apprend** :
- un **handler** évite de redémarrer un service pour rien : il ne tourne que si quelque chose a changé, une seule fois, à la fin ;
- `--check --diff` permet de **prévisualiser** un changement avant de l'appliquer (indispensable en production).

---

## Étape 7 — Nettoyer

```bash
docker compose down
```

---

## Pour aller plus loin (bonus)

- Ajouter une machine `web3` (dans `docker-compose.yml`, l'inventaire et `host_vars/`).
- Ajouter une tâche qui installe `ufw` ou crée un utilisateur avec le module `user`.
- Chiffrer une variable avec `ansible-vault encrypt_string`.
- Vérifier la qualité du code : `pipx install ansible-lint && ansible-lint`.
- Mettre le projet sur GitHub avec ce README et une capture des deux pages.

## Pour le CV

> **Automatisation avec Ansible** : déploiement idempotent de serveurs web Nginx sur plusieurs hôtes (conteneurs Docker) à l'aide d'un rôle réutilisable, de templates Jinja2, de variables par groupe/hôte et de handlers ; validation par mode check/diff.

Compétences : Ansible, YAML, Jinja2, Nginx, Docker, Linux (Ubuntu), WSL2.

## Dépannage

| Symptôme | Cause probable / solution |
|---|---|
| `[WARNING]: Ansible is being run in a world writable directory` | Projet dans `/mnt/c/...` : le copier dans `~/` (étape 0.4). |
| `couldn't resolve module/action 'community.docker.docker'` | `ansible-galaxy collection install -r requirements.yml` |
| `Cannot connect to the Docker daemon` | Docker Desktop pas lancé ou intégration WSL désactivée. |
| `sudo: not found` | Image pas reconstruite : `docker compose up -d --build`. |
| Port 8081/8082 déjà utilisé | Changer les ports dans `docker-compose.yml`. |
