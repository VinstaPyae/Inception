# User documentation — Inception

## What services are provided

This stack delivers a small web hosting platform composed of three services:

- `nginx` — the public HTTPS entry point and reverse proxy.
- `wordpress` — the PHP application container hosting the WordPress site.
- `mariadb` — the database server storing WordPress data.

Only `nginx` is exposed on port 443. `wordpress` and `mariadb` communicate internally through Docker and are not reachable directly from outside.

## Start and stop the project

### Start the project for the first time

Run:
```bash
make build
```

This command creates the required host directories, builds the Docker images, and starts all services.

### Start the project again after shutdown

If the stack has already been initialized, run:
```bash
make up
```

That starts the containers again and preserves existing data.

### Stop or clean the project

- `make down` — stop and remove containers, while preserving persistent data.
- `make clean` — stop containers and remove Docker volumes, preserving the host directories.
- `make fclean` — remove containers, remove volumes, and delete host data directories under `/home/pzaw/data/`.

## Access the website

1. Make sure `pzaw.42.fr` resolves to the VM by checking `/etc/hosts`:
   ```bash
   127.0.0.1  pzaw.42.fr
   ```
2. Open a browser and go to:
   ```text
   https://pzaw.42.fr
   ```
3. Accept the warning for the self-signed certificate.

The website is only available via HTTPS. `http://pzaw.42.fr` is not supported.

## Access the administration panel

1. Visit:
   ```text
   https://pzaw.42.fr/wp-admin
   ```
2. Log in with:
   - Username: `pmaster`
   - Password: the content of `secrets/wp_admin_pw.txt`

Once logged in, you can manage posts, themes, plugins, users, and site settings.

## Locate and manage credentials

Credentials are stored in the `secrets/` directory at the repository root. These files are not committed to Git.

| Secret file | What it contains |
|-------------|------------------|
| `secrets/db_root_password.txt` | MariaDB root password |
| `secrets/db_password.txt` | Password for the WordPress database user `wpuser` |
| `secrets/wp_admin_pw.txt` | WordPress admin password for `pmaster` |
| `secrets/wp_user_pw.txt` | Password for the regular WordPress user `wpeditor` |
| `secrets/wp_db_password.txt` | Password WordPress uses to connect to MariaDB |

To change a password:
1. Update the appropriate file in `secrets/`.
2. Run:
   ```bash
   make fclean
   make build
   ```

## Check services are running correctly

### Check service status
```bash
docker compose -f srcs/docker-compose.yml ps
```

All three containers (`mariadb`, `wordpress`, and `nginx`) should show `running`.

### View service logs
```bash
docker compose -f srcs/docker-compose.yml logs -f nginx
```

Replace `nginx` with `wordpress` or `mariadb` to inspect other services.

### Confirm the website is reachable
```bash
curl -k https://pzaw.42.fr
```

### Confirm TLS connectivity
```bash
openssl s_client -connect pzaw.42.fr:443 -tls1_2
```

### Inspect persistent data
```bash
docker volume ls
ls /home/pzaw/data/mariadb
ls /home/pzaw/data/wordpress
```
