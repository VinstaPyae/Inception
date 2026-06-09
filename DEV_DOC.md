# Developer documentation — Inception

## Set up the environment from scratch

### Prerequisites

- Linux VM (required by the subject)
- Docker Engine 20.10 or newer
- Docker Compose v2
- `make`
- Internet access during build and first startup

Verify your tools:
```bash
docker --version
docker compose version
make --version
```

### Clone the repository

```bash
git clone <repo_url> Inception
cd Inception
```

### Create the secret files

The `secrets/` directory is gitignored and must be created manually:

```bash
mkdir -p secrets
printf '%s\n' 'rootPass123'     > secrets/db_root_password.txt
printf '%s\n' 'wordpressDbPass'  > secrets/db_password.txt
printf '%s\n' 'adminSecretPW'    > secrets/wp_admin_pw.txt
printf '%s\n' 'editorSecretPW'   > secrets/wp_user_pw.txt
printf '%s\n' 'wpConnectorPass'  > secrets/wp_db_password.txt
```

Important:
- `db_password.txt` is the MariaDB password for the `wpuser` account.
- `wp_db_password.txt` must match `db_password.txt` because WordPress connects to MariaDB using that password.

### Review configuration files

- `srcs/.env` — non-secret configuration values.
- `srcs/docker-compose.yml` — Compose service definitions, networks, and volumes.
- `srcs/requirements/nginx/Dockerfile` and `srcs/requirements/nginx/conf/nginx.conf` — NGINX build and HTTPS proxy configuration.
- `srcs/requirements/wordpress/Dockerfile` and `srcs/requirements/wordpress/tools/setup.sh` — WordPress image and startup script.
- `srcs/requirements/mariadb/Dockerfile` and `srcs/requirements/mariadb/tools/entrypoint.sh` — MariaDB image and initialization logic.

### Set hostname resolution

Add to `/etc/hosts`:
```bash
127.0.0.1  pzaw.42.fr
```

## Build and launch the project

### Start the stack

```bash
make build
```

`make build` will:
- create host directories used for persistent data,
- build the Docker images,
- start the Compose stack in detached mode.

### Restart the stack later

```bash
make up
```

This brings the services back up without recreating host data directories.

### Stop and clean

- `make down` — stop containers and remove them from Compose.
- `make clean` — stop containers and remove Docker volumes.
- `make fclean` — stop containers, remove volumes, and delete `/home/pzaw/data/` host directories.

## Container and volume management

### Check running containers

```bash
docker compose -f srcs/docker-compose.yml ps
```

### Follow service logs

```bash
docker compose -f srcs/docker-compose.yml logs -f
```

### Inspect one service

```bash
docker compose -f srcs/docker-compose.yml logs -f wordpress
```

### Enter a container shell

```bash
docker exec -it mariadb bash
docker exec -it wordpress bash
docker exec -it nginx bash
```

### Restart a single service

```bash
docker compose -f srcs/docker-compose.yml restart wordpress
```

### Remove volumes

```bash
make clean
```

To remove everything, including host data:

```bash
make fclean
```

## Data storage and persistence

This project stores persistent data on the host through Docker volumes mapped to:

- `/home/pzaw/data/mariadb` for MariaDB data
- `/home/pzaw/data/wordpress` for WordPress files

Data persists because the containers remount the same host directories on restart. Removing containers does not delete data unless `make fclean` is run.

### Inspect persisted data

```bash
docker volume ls
docker volume inspect inception-main_DB
docker volume inspect inception-main_WordPress
ls /home/pzaw/data/mariadb
ls /home/pzaw/data/wordpress
```

## Notes on configuration and secrets

`srcs/docker-compose.yml` defines the stack services, internal network, and volume mapping.

`srcs/.env` stores configuration such as `URL`, `WP_ADMIN_NAME`, `MARIADB_DATABASE`, and port values.

Secrets are stored in `secrets/` and mounted into containers at runtime. They are not stored in Docker images or committed to git.

### Secret files

| File | Purpose |
|------|---------|
| `secrets/db_root_password.txt` | MariaDB root password |
| `secrets/db_password.txt` | MariaDB password for `wpuser` |
| `secrets/wp_admin_pw.txt` | WordPress admin password for `pmaster` |
| `secrets/wp_user_pw.txt` | WordPress regular user password for `wpeditor` |
| `secrets/wp_db_password.txt` | Password WordPress uses to connect to MariaDB |
