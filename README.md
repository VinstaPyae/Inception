*This project has been created as part of the 42 curriculum by pzaw.*

# Inception

## Description

Inception is a Docker-based web hosting project that deploys a small WordPress site with a secure reverse proxy and a database backend.

The goal is to provide a complete containerized environment where:
- `nginx` terminates HTTPS traffic,
- `wordpress` runs the PHP application,
- `mariadb` stores all site content and user data.

The stack is managed with Docker Compose and uses persistent storage plus secret files to keep credentials out of source control.

## Instructions

### Prerequisites

- Docker Engine 20.10 or newer
- Docker Compose v2
- Linux host or VM
- A host entry for `pzaw.42.fr` in `/etc/hosts`:
  ```bash
  127.0.0.1  pzaw.42.fr
  ```

### Setup and execution

1. Clone the repository:
   ```bash
   git clone https://github.com/VinstaPyae/Inception.git
   ```

2. Create the required secret files:
   ```bash
   mkdir -p secrets
   echo "your_root_password"  > secrets/db_root_password.txt
   echo "your_db_password"    > secrets/db_password.txt
   echo "your_admin_password" > secrets/wp_admin_pw.txt
   echo "your_user_password"  > secrets/wp_user_pw.txt
   echo "your_wp_db_password" > secrets/wp_db_password.txt
   ```

3. Build and start the stack:
   ```bash
   make build
   ```

4. Open a browser and visit:
   ```text
   https://pzaw.42.fr
   ```

Accept the self-signed certificate warning to continue.

### Useful commands

- `make build` — create data directories, build images, and start containers
- `make up` — start the stack without recreating host data directories
- `make down` — stop containers and remove them from Compose
- `make clean` — stop containers and delete Docker volumes
- `make fclean` — remove containers, volumes, and persistent host data
- `make restart` — rebuild the stack from scratch

## Project description

### What is included

This repository includes the following sources:
- `srcs/docker-compose.yml` — service definitions, volumes, and networks
- `srcs/.env` — non-sensitive configuration values
- `srcs/requirements/nginx/Dockerfile` — NGINX image build instructions
- `srcs/requirements/nginx/conf/nginx.conf` — HTTPS reverse proxy configuration
- `srcs/requirements/wordpress/Dockerfile` — WordPress image build instructions
- `srcs/requirements/wordpress/tools/setup.sh` — WordPress installation and PHP-FPM startup script
- `srcs/requirements/mariadb/Dockerfile` — MariaDB image build instructions
- `srcs/requirements/mariadb/tools/entrypoint.sh` — database initialization script
- `secrets/` — gitignored password files used by Docker secrets

### Main design choices

- Use Docker Compose to orchestrate the three service containers.
- Keep sensitive values in `secrets/` rather than in the image or repository.
- Persist data via volumes so WordPress content and database state survive container restarts.
- Expose only NGINX publicly on port 443 and keep WordPress/MariaDB private.

### Virtual Machines vs Docker

Virtual machines run a full guest OS with their own kernel, which uses more disk, memory, and slower startup times.

Docker containers share the host kernel and only package the application and required libraries. They start faster and use fewer resources. For this project, Docker is the better choice because it provides lightweight isolation and simple service composition.

### Secrets vs Environment Variables

Environment variables are convenient for non-sensitive settings like service ports or hostnames, but they can be visible in process listings and Docker inspect output.

Secrets are stored in files under `secrets/` and mounted into containers at runtime. This keeps passwords out of build context and repository history, which is more secure for credentials.

### Docker Network vs Host Network

Host networking gives containers direct access to the host network stack and removes network isolation.

A Docker bridge network keeps containers isolated and allows them to communicate using service names internally. In this project, only NGINX is exposed to the host, while WordPress and MariaDB are reachable only from inside the Compose network.

### Docker Volumes vs Bind Mounts

Bind mounts link a host directory directly into a container, which ties the container to the host path structure.

Docker volumes are managed by Docker and offer a cleaner separation between container storage and host file layout. This project uses Docker volumes with mapped host paths so data remains persistent without baking the host directory into the container configuration.

## Resources

### Documentation
- Docker: https://docs.docker.com/
- Docker Compose: https://docs.docker.com/compose/compose-file/
- NGINX: https://nginx.org/en/docs/
- WordPress CLI: https://developer.wordpress.org/cli/commands/
- MariaDB: https://mariadb.com/kb/en/documentation/
- Docker secrets: https://docs.docker.com/engine/swarm/secrets/

### AI usage

AI assistance supported the project in the following ways:

- Conceptual explanations: Understanding Docker networking, volume persistence, TLS configuration, and PID 1 behaviour in containers
- Code review: Checking Dockerfiles and entrypoint scripts against the evaluation rules (no background processes, no infinite loops, no passwords in images)
- Documentation: Help structure documentation
- Helping to describe the design decisions around Docker networking, volumes, and secrets versus environment variables.
- Checking that the documentation covered the required comparisons between Virtual Machines and Docker, Docker Network and Host Network, and volumes versus bind mounts.

