Rôle : prestashop
=================

Installe le serveur web et déploie la boutique **PrestaShop**. Le rôle :

1. installe **PHP-FPM** et les extensions requises (`php-mysql`, `php-curl`, `php-gd`,
   `php-mbstring`, `php-xml`, `php-zip`, `php-intl`) ;
2. installe **nginx** ;
3. nettoie la page par défaut, crée le répertoire d'installation et déploie l'archive
   PrestaShop (extraction de `files/…zip`) ;
4. configure un **virtual host nginx** (port 80) à partir d'un template, en détectant
   automatiquement la version de PHP-FPM installée ;
5. (re)démarre `php-fpm` et `nginx`.

> ℹ️ Le rôle déploie les **fichiers** de PrestaShop. La **finalisation** se fait ensuite via
> l'installeur web (`http://<IP_cible>/`), où l'on renseigne la base créée par le rôle `mysql`.

Pourquoi l'archive est-elle embarquée dans `files/` ?
-----------------------------------------------------

> J'ai mis le zip de PrestaShop en dur dans le dossier `files/`.
> En vrai j'aurais bien voulu le télécharger direct dans le playbook, mais sur le site
> officiel faut donner son email + une raison pour récupérer le zip, donc j'ai pas trouvé
> comment le faire en automatique. Du coup je l'ai téléchargé à la main une bonne fois pour
> toutes, comme ça le déploiement marche partout, même sans internet.

En clair, c'est un **choix assumé** : le pack « édition » officiel passe par un formulaire
(email + motif), il n'est donc pas récupérable en `get_url`. L'embarquer garantit un
déploiement **reproductible et hors-ligne**. Alternative possible : un `get_url` depuis les
*releases GitHub* du projet, au prix d'une dépendance réseau et d'un format différent.

> 📦 **Dépôt public** : l'archive (~118 Mo) **dépasse la limite GitHub de 100 Mo/fichier**,
> elle est donc exclue du dépôt (`.gitignore`). Pour faire tourner le rôle, télécharge le
> pack PrestaShop et place-le dans `roles/prestashop/files/` sous le nom défini par
> `prestashop_filename` (voir `defaults/main.yml`).

Requirements
------------

- Le rôle **`mysql`** doit avoir été exécuté avant (base + utilisateur applicatif).
- L'archive PrestaShop doit être présente dans `files/` (à télécharger — voir ci-dessus).

Role Variables
--------------

`defaults/main.yml` :

| Variable | Valeur par défaut | Description |
|---|---|---|
| `prestashop_filename` | `prestashop_edition_basic_version_9.1.4-5.0.zip` | nom de l'archive dans `files/` |
| `prestashop_install_dir` | `/var/www/html/prestashop` | répertoire d'installation **et** `root` nginx |
| `prestashop_sitename` | `liora.fr` | `server_name` du virtual host |
| `prestashop_webserver` | `nginx` | serveur web utilisé (tâches nginx conditionnées dessus) |

> ⚠️ `prestashop_install_dir` doit rester cohérent avec le `root` du template nginx
> (`templates/nginx-vhost.j2`) : c'est le même chemin, ne pas le dédoubler avec `/prestashop`.

Dependencies
------------

Dépend fonctionnellement du rôle **`mysql`** (la boutique a besoin de sa base). L'ordre est
garanti par le playbook `install_prestashop.yaml`.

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
ansible-playbook -i roles/prestashop/tests/inventory roles/prestashop/tests/test.yml
```

Le test vérifie la présence de `index.php` dans le répertoire d'installation et que le
serveur web répond en HTTP.

License
-------

BSD

Author Information
------------------

Nathalie Iara Avril — pour Liora. [@Datiara](https://github.com/Datiara)
