# Role Ansible WordPress

## Contexte

Ce role transforme le script `Install_wordpress.sh` en role Ansible propre, maintenable et idempotent.

Il automatise le deploiement de WordPress avec MariaDB sur des serveurs Ubuntu et Rocky Linux dans un environnement conteneurise.

## Fonctionnalites

- Installation des paquets selon l'OS avec `apt` ou `dnf`
- Demarrage de MariaDB en arriere-plan avec `mysqld_safe`
- Securisation simple de MariaDB
- Creation idempotente de la base WordPress
- Creation idempotente de l'utilisateur MariaDB
- Telechargement et extraction de WordPress
- Generation de `wp-config.php` avec Jinja2
- Configuration Apache/httpd avec un template Jinja2
- Demarrage Apache2 sur Ubuntu avec `service apache2 start`
- Demarrage httpd sur Rocky avec `/usr/sbin/httpd -DFOREGROUND`
- Handler de redemarrage du serveur web

## Structure

```text
.
├── defaults/main.yml
├── handlers/main.yml
├── handlers/restart_webserver.yml
├── meta/main.yml
├── tasks/main.yml
├── tasks/packages.yml
├── tasks/mariadb.yml
├── tasks/wordpress.yml
├── tasks/apache.yml
├── tasks/webserver.yml
├── templates/wp-config.php.j2
├── templates/wordpress.conf.j2
├── vars/main.yml
├── tests/test.yml
└── playbook-wordpress.yml
```

## Variables

| Variable | Valeur par defaut | Description |
| --- | --- | --- |
| `wordpress_db_name` | `wordpress` | Nom de la base MariaDB |
| `wordpress_db_user` | `example` | Utilisateur MariaDB WordPress |
| `wordpress_db_password` | `examplePW` | Mot de passe MariaDB WordPress |
| `wordpress_root_password` | `examplerootPW` | Mot de passe root MariaDB |
| `wordpress_db_host` | `localhost` | Hote MariaDB |
| `wordpress_url` | `https://wordpress.org/latest.tar.gz` | Archive WordPress |
| `wordpress_document_root` | `/var/www/html` | Racine web du site |
| `wordpress_mariadb_datadir` | `/var/lib/mysql` | Dossier de donnees MariaDB |
| `wordpress_mariadb_socket` | `/run/mysqld/mysqld.sock` | Socket MariaDB dans le conteneur |
| `wordpress_server_admin` | `admin@localhost` | Adresse ServerAdmin Apache |

## Packages installes

Ubuntu :

```yaml
- apache2
- libapache2-mod-php
- php-mysql
- mariadb-server
- tar
```

Rocky Linux :

```yaml
- httpd
- php
- php-fpm
- php-mysqlnd
- mariadb-server
- tar
```

## Exemple de playbook

```yaml
---
- name: Deployer WordPress avec MariaDB
  hosts: all
  become: true

  roles:
    - wordpress
```

Un playbook d'exemple est fourni dans `playbook-wordpress.yml`.

## Execution dans le lab

Depuis le conteneur Ansible, avec l'inventaire du lab :


ansible-playbook playbook-wordpress.yml


Dans le lab Docker, les sites sont accessibles depuis la machine hote avec les ports publies :

- `client1` : http://localhost:8083
- `client2` : http://localhost:8084
- `client3` : http://localhost:8085
- `client4` : http://localhost:8086

## Publication sur Ansible Galaxy

1. Publier ce dossier dans un depot GitHub public.
2. Verifier que `meta/main.yml` est present a la racine du role.
3. Se connecter sur https://galaxy.ansible.com.
4. Importer le depot depuis l'interface Galaxy ou avec la commande :

```bash
ansible-galaxy role import <namespace_github> <nom_du_depot>
```
