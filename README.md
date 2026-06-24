# 🛒 Déploiement automatisé d'une boutique PrestaShop + MySQL avec Ansible

> Provisionner une boutique e-commerce complète — **nginx + PHP + PrestaShop** côté web,
> **MySQL** côté données — en **une seule commande**, de façon **idempotente** et **sécurisée**.

<p>
  <img alt="Ansible"    src="https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white">
  <img alt="MySQL"      src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white">
  <img alt="nginx"      src="https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white">
  <img alt="PrestaShop" src="https://img.shields.io/badge/PrestaShop-DF0067?logo=prestashop&logoColor=white">
  <img alt="PHP"        src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white">
  <img alt="Ansible Vault" src="https://img.shields.io/badge/secrets-Ansible%20Vault-1A1A1A">
  <img alt="License"    src="https://img.shields.io/badge/licence-MIT-blue">
</p>

Projet réalisé dans le cadre du **Sprint 17 « Automatisation »**. Deux rôles Ansible
distincts (`mysql`, `prestashop`), orchestrés par un unique playbook, déploient et
configurent l'ensemble du stack sur une machine cible — du paquet système au virtual host.

### ✨ Points forts

- **Deux rôles découplés** (`mysql` / `prestashop`) réutilisables et paramétrables.
- **Idempotent** : relançable à volonté, sans effet de bord (vérifié, voir `logs.txt`).
- **Secrets chiffrés** avec **Ansible Vault** — aucun mot de passe en clair dans le dépôt.
- **Tests automatisés** par rôle (service actif, base présente, réponse HTTP 200).
- **Approche « 12-factor »** : modèles `*.template` versionnés, vrais secrets/IP exclus du dépôt.
- **Choix techniques documentés** (mono-serveur assumé, archive embarquée, `community.mysql`…).
- **Profilage intégré** (`profile_tasks`) pour mesurer le temps de chaque tâche.

### 🚀 En deux commandes

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook install_prestashop.yaml --ask-vault-pass
```

---

## Architecture

```
        Poste local (PC)
              │ scp / ssh
              ▼
   VM de contrôle (Ansible)  ──────►  VM cible : serveurproduction1.liora.fr
   - lance ansible-playbook            - nginx + PHP-FPM  (rôle prestashop)
   - possède les rôles                 - MySQL            (rôle mysql)
```

> **Choix assumé : déploiement mono-serveur.**
> Les deux rôles (`mysql` et `prestashop`) sont appliqués sur **la même machine cible**.
> Le serveur web communique donc avec la base via `localhost:3306`, ce qui satisfait
> l'exigence « le serveur web doit pouvoir communiquer avec la base de données ».
> Pour une vraie architecture 2 machines, il faudrait : 2 groupes d'inventaire
> (`serveurweb` / `serveurdatabase`), `bind-address = 0.0.0.0` côté MySQL, l'utilisateur
> applicatif en `host: '%'` (au lieu de `localhost`) et l'ouverture du port 3306.

---

## Arborescence

```
exam_avriln/
├── ansible.cfg                 # config locale (inventaire, SSH, profil des tâches)
├── requirements.yml            # collections Ansible requises (community.mysql)
├── install_prestashop.yaml     # playbook d'orchestration (mysql puis prestashop)
├── inventaire.yaml             # inventaire : groupe "production"
├── group_vars/
│   ├── all.yaml.template       # modèle des secrets (à copier en all.yaml, puis chiffrer Vault)
│   └── production.yaml         # connexion SSH / sudo du groupe production
├── host_vars/
│   └── serveurproduction1.liora.fr.yaml.template   # modèle (copier puis renseigner l'IP)
└── roles/
    ├── mysql/                  # installe MySQL, crée la base et les utilisateurs
    └── prestashop/             # installe nginx + PHP et déploie PrestaShop
```

---

## Prérequis

- Une **VM de contrôle** avec Ansible installé (`ansible [core] >= 2.15`).
- Une **VM cible** sous Ubuntu, accessible en SSH par clé, avec un utilisateur disposant de `sudo`.
- La collection **`community.mysql`** (installée via `requirements.yml`, voir plus bas).

> 🔒 **Secrets** : les valeurs sensibles (IP de la cible, mots de passe) ne sont **pas**
> versionnées. Le dépôt fournit des **modèles `*.template`** ; les vrais fichiers sont
> ignorés par git (voir `.gitignore`). Détails ci-dessous.

---

## Mise en route après clone du dépôt

Les fichiers d'environnement réels ne sont pas dans le dépôt : on part des modèles.

```bash
# 1. Secrets (mots de passe) -> puis chiffrement Vault
cp group_vars/all.yaml.template group_vars/all.yaml
# éditer les valeurs, puis :
ansible-vault encrypt group_vars/all.yaml

# 2. Adresse de la machine cible
cp host_vars/serveurproduction1.liora.fr.yaml.template \
   host_vars/serveurproduction1.liora.fr.yaml
# remplacer <IP_OU_FQDN_DE_LA_CIBLE> par l'IP réelle

# 3. Archive PrestaShop (~118 Mo, exclue du dépôt — limite GitHub 100 Mo)
#    Télécharger le pack et le placer dans :
#    roles/prestashop/files/   (voir roles/prestashop/README.md)
```

| Modèle versionné | Fichier réel à créer (ignoré par git) |
|---|---|
| `group_vars/all.yaml.template` | `group_vars/all.yaml` (chiffré Vault) |
| `host_vars/serveurproduction1.liora.fr.yaml.template` | `host_vars/serveurproduction1.liora.fr.yaml` |
| — (à télécharger) | `roles/prestashop/files/<archive>.zip` |

---

## Variables principales

| Variable | Définie dans | Rôle |
|---|---|---|
| `ansible_user`, `ansible_ssh_private_key_file`, `ansible_become_pass` | `group_vars/production.yaml` | connexion SSH + escalade sudo vers la cible |
| `ansible_host` | `host_vars/…liora.fr.yaml` | IP de la machine cible |
| `root_db_user`, `root_db_password` | `roles/mysql/defaults` | compte root MySQL |
| `prestashop_db_name`, `prestashop_db_user`, `prestashop_db_password` | `roles/mysql/vars` | base + utilisateur applicatif PrestaShop |
| `prestashop_install_dir`, `prestashop_sitename`, `prestashop_webserver`, `prestashop_filename` | `roles/prestashop/defaults` | chemin d'install, nom de domaine, serveur web, archive |

Détails dans les README de chaque rôle (`roles/mysql/README.md`, `roles/prestashop/README.md`).

---

## Sécurité — secrets chiffrés avec Ansible Vault

Les mots de passe ne sont **pas stockés en clair**. Ils sont centralisés dans des variables
`vault_*` au sein de **`group_vars/all.yaml`**, fichier **chiffré avec Ansible Vault** :

| Variable d'usage | Fichier | Valeur réelle (chiffrée) |
|---|---|---|
| `ansible_become_pass` | `group_vars/production.yaml` | `vault_become_pass` |
| `root_db_password` | `roles/mysql/defaults/main.yml` | `vault_root_db_password` |
| `prestashop_db_password` | `roles/mysql/vars/main.yml` | `vault_prestashop_db_password` |

Chiffrer / gérer le fichier de secrets :

```bash
ansible-vault encrypt group_vars/all.yaml   # chiffre le fichier (une fois)
ansible-vault view    group_vars/all.yaml   # consulter
ansible-vault edit    group_vars/all.yaml   # modifier
```

Les playbooks se lancent ensuite avec `--ask-vault-pass` (voir ci-dessous).

> 🎓 **Pour la correction** : le mot de passe Vault est **transmis séparément** (dans le
> message d'envoi du projet), jamais inclus dans l'archive. En conditions réelles, il
> circulerait par un canal sécurisé distinct des données chiffrées.

---

## Déploiement

```bash
# 1. (poste local) copier le projet sur la VM de contrôle
scp -i <cle>.pem -r exam_avriln liora@<IP_VM_CONTROLE>:/home/liora

# 2. (poste local) se connecter à la VM de contrôle
ssh -i <cle>.pem liora@<IP_VM_CONTROLE>

# 3. (VM de contrôle) se placer dans le projet
cd exam_avriln

# 4. installer les collections requises
ansible-galaxy collection install -r requirements.yml

# 5. lancer le déploiement (les logs sont conservés dans logs.txt)
#    --ask-vault-pass : demande le mot de passe Vault qui déchiffre les secrets
ansible-playbook install_prestashop.yaml --ask-vault-pass | tee logs.txt
```

> `ansible.cfg` charge déjà l'inventaire (`inventaire.yaml`) et le profilage des tâches
> (`profile_tasks`) : pas besoin de `-i` ni de variable d'environnement supplémentaire.
> Lancez toujours les commandes **depuis le dossier `exam_avriln/`** pour que `ansible.cfg`
> soit pris en compte.

### Tests des rôles

Chaque rôle embarque un test (`roles/<role>/tests/test.yml`) qui s'exécute sur la **machine
cible** (groupe `production`) afin d'hériter du `become` et des secrets Vault. L'inventaire
est celui d'`ansible.cfg` (`inventaire.yaml`), donc pas besoin de `-i` :

```bash
# Test du rôle mysql (vérifie service MySQL actif + base prestashop présente)
ansible-playbook roles/mysql/tests/test.yml --ask-vault-pass | tee -a logs.txt

# Test du rôle prestashop (vérifie index.php présent + réponse HTTP 200)
ansible-playbook roles/prestashop/tests/test.yml --ask-vault-pass | tee -a logs.txt
```

### Récupération des logs

```bash
# (poste local) rapatrier le fichier de logs depuis la VM de contrôle
scp -i <cle>.pem liora@<IP_VM_CONTROLE>:/home/liora/exam_avriln/logs.txt exam_avriln/
```

---

## Après le déploiement

PrestaShop est livré sous forme d'archive « auto-installable » : la copie des fichiers est
automatisée, mais **la finalisation passe par l'installeur web**. Ouvrez
`http://<IP_VM_CIBLE>/` dans un navigateur et suivez l'assistant ; renseignez la base avec
les valeurs du rôle `mysql` (`prestashop_db_name`, `prestashop_db_user`, `prestashop_db_password`,
hôte `localhost`).

---

## Auteur

Nathalie Iara Avril — pour Liora.
[@Datiara](https://github.com/Datiara)
