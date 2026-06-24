Rôle : mysql
============

Installe et configure un serveur **MySQL** pour héberger la base de données de la boutique
PrestaShop. Le rôle :

1. installe `mysql-server` (sur Ubuntu) et les dépendances (`php-mysql`, `python3-pymysql`) ;
2. démarre le service MySQL ;
3. initialise le mot de passe du compte **root** s'il n'est pas déjà défini (idempotent) ;
4. crée la **base de données** PrestaShop ;
5. crée un **utilisateur applicatif** dédié, avec tous les droits **uniquement** sur cette base.

Requirements
------------

- Collection **`community.mysql`** (déclarée dans le `requirements.yml` à la racine du projet) :
  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```
- Le module `community.mysql.*` s'appuie sur **PyMySQL** côté machine cible : le paquet
  `python3-pymysql` est installé par le rôle lui-même.
- Cible testée sous **Ubuntu** (la tâche d'installation est conditionnée à `distribution == 'Ubuntu'`).

Role Variables
--------------

`defaults/main.yml` (surchargeables facilement) :

| Variable | Valeur par défaut | Description |
|---|---|---|
| `root_db_user` | `root` | compte administrateur MySQL |
| `root_db_password` | `{{ vault_root_db_password }}` | mot de passe root — **chiffré via Vault** |

`vars/main.yml` (valeurs propres à l'application) :

| Variable | Valeur par défaut | Description |
|---|---|---|
| `prestashop_db_name` | `prestashop` | nom de la base créée |
| `prestashop_db_user` | `prestashop_user` | utilisateur applicatif |
| `prestashop_db_password` | `{{ vault_prestashop_db_password }}` | mot de passe applicatif — **chiffré via Vault** |

> 🔒 Les mots de passe ne sont **pas en clair** : ils pointent vers des variables `vault_*`
> définies dans **`group_vars/all.yaml`**, fichier chiffré avec **Ansible Vault**.
> Lancer les playbooks avec `--ask-vault-pass`. Voir la section « Sécurité » du README racine.

Dependencies
------------

Aucune dépendance à un autre rôle. Doit être exécuté **avant** le rôle `prestashop`
(c'est l'ordre défini dans le playbook `install_prestashop.yaml`).

Example Playbook
----------------

```yaml
- hosts: production
  become: true
  roles:
    - mysql
    - prestashop
```

Tests
-----

```bash
ansible-playbook -i roles/mysql/tests/inventory roles/mysql/tests/test.yml
```

Le test vérifie que le service MySQL tourne et que la base `prestashop` existe.

License
-------

BSD

Author Information
------------------

Nathalie Iara Avril — pour Liora. [@Datiara](https://github.com/Datiara)
