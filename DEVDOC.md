# Inception-42 Developer Documentation

## Architecture
The project consists of 7 isolated Docker containers:
1. **MariaDB**: Stores the WordPress database.
    - Dockerfile: `srcs/requirements/mariadb/Dockerfile`
    - Port: 3306 (Internal only)
2. **WordPress + PHP-FPM**: The application logic.
    - Dockerfile: `srcs/requirements/wordpress/Dockerfile`
    - Port: 9000 (Internal only)
3. **Nginx**: The reverse proxy webserver.
    - Dockerfile: `srcs/requirements/nginx/Dockerfile`
    - Port: 443 (Mapped to host 8443 for local testing)
4. **Adminer**: Web interface for the database.
    - Dockerfile: `srcs/requirements/bonus/adminer/Dockerfile`
    - Port: 9000 (`https://127.0.0.1:443/adminer)
5. **Redis**: Cache for webdata.
    - Dockerfile: `srcs/requirements/bonus/redis/Dockerfile`
    - Port: 6379
6. **ftp**: Protocol service for uploading and downloading files.
    - Dockerfile: `srcs/requirements/bonus/ftp/Dockerfile`
    - Port: 21 (`ftp://127.0.0.1:21/`) 
7. **Uptime Kuma**: Web interface to monitor container activity and status.
    - Dockerfile: `srcs/requirements/bonus/kuma/Dockerfile`
    - Port: 3001 (`http://127.0.0.1:3001/)

## Directory Structure
```
.
├── Makefile            # Automation commands
├── secrets/            # Sensitive passwords
└── srcs/
    ├── docker-compose.yml
    ├── .env            # Configuration variables
    └── requirements/   # specific service containers
	    ├── nginx/
	    ├── wordpress/
	    ├── mariadb/
	    └── bonus/
		    ├── adminer/          # Web Database Admin
			├── redis/            # Cache for Wordpress
			├── ftp/              # File Transfer Protocol
			├── static-site/      # HTML/CSS websit
		    └── kuma/             # Container monitor
		
```

## Data Persistence
Data is stored on the host machine in the following directories:
- `/home/${USER}/data/mariadb`: Database files
- `/home/${USER}/data/webdata`: WordPress, ftp, and static-site site files
- `/home/${USER}/data/kumadata`: Uptime Kuma data files

These are mounted as named volumes using the `local` driver with `driver_opts` type `none` and `o: bind`.
## Development Commands
- `make build`: Rebuilds the Docker images without starting.
- `make clean`: Stops containers and prunes images.
- `make fclean`: **WARNING** - Deletes all containers, images, AND data in `/home/${USER}/data`.
- `make re`: Full rebuild and restart.

## Troubleshooting
- **Logs**: `docker logs <container_name>` (e.g., `docker logs wordpress`)
- **Shell Access**: `docker exec -it <container_name> /bin/sh`

## Wordpress Access
1. Navigate to website with `https://clouden.42.fr:443/index.html`
2. Navigate to admin login with `https://clouden.42.fr:443/wp-login.php`
3. Sign in with credentials from `secrets/` and `srcs/.env`

## Static Webpage Access
1. Navigate to `https://clouden.42.fr:443/static-site/`

## Adminer Access
1. Navigate to `https://clouden.42.fr:443/adminer/`
2. Access server at `maridb`
3. Enter `user` and `password` according to `secrets/` and `srcs.env`

## Kuma Setup
Uptime Kuma requires manual setup. 
1. Navigate to http://clouden.42.fr:3001/ (or http://localhost:3001/).
2. Register a `user`, `create password`, and `confirm password`.
3. Begin tracking each service clicking on `Add New Monitor` and selecting type TCP:
	- (host name) `nginx`, (port) `443`
	- `php-fpm`, `9000`
	- `mariadb`,  `3306`
	- `ftp`, `21`
	- `adminer`, `9000`
	- `redis`, `6379`
4. Each service should refresh every 60 seconds and show green for an `up` status.
