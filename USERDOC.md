# Inception-42 User Documentation

## Overview
This project sets up a LEMP stack (Linux, Nginx, MariaDB, PHP-FPM) to host a dynamic WordPress website alongside a static HTML/CSS website, with additional services for caching, database administration, file transfer and monitoring.

## Quick Start
1. **Prerequisites**: Ensure Docker, Make, and git are installed.
2. You will need `srcs/.env` file with usernames for the database and wordpress startup.
3. You will also create `secrets/` directory and place each password for each service in separately named files.
4. Port Forward each address if running inside headless VM.
	- HTTPS 443
	- SSH 22
	- FTP 21
	- FTP1 21100
	- FTP2 21101
	- KUMA 3001
5. **Start the project**:
   ```bash
   make up
   ```
   This will build the images and start the containers.
6. Uptime Kuma requires manual set up at https://127.0.0.1:3001
7. **Stop the project**:
   ```bash
   make down
   ```
*Steps 2, 3, and 5 only happen on a fresh run when project has no persistent data to run.*
## Accessing the Application
- **Website**: [https://clouden.42.fr:443](https://clouden.42.fr:443) (or `https://localhost:443` if `etc/hosts` file not configured)
- **Admin Panel**: [https://clouden.42.fr:443/wp-admin](https://clouden.42.fr:443/wp-admin)
## Credentials
Credentials are stored securely in `srcs/.env`.
   ```bash
   DOMAIN=clouden.42.fr
   TZ=Europe/Madrid

   MYSQL_DATABASE=wordpress
   MYSQL_USER=clouden

   WP_ADMIN_USER=root
   WP_ADMIN_EMAIL=root@student.com
   
   WP_USER=clouden
   WP_EMAIL=clouden@student.com

   FTP_USER=clouden
   ```

## Secrets
You must run the two commands below and the only text that each new file must contain is the password for each user profile you are creating. Provide a dummy password such as `changeme` in each to get started quickly.
 ```bash
 mkdir secrets/ && cd secrets/
 touch db_root_password.txt db_password.txt wp_admin_password.txt wp_user_password.txt ftp_password.txt
 ```

## Start Project
   ```bash
   make up
   ```
Final, output should show "up" status for each container of the 7 services:
- nginx
- php-fpm
- mariadb
- ftp
- redis
- adminer
- kuma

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

## Stop Project
```bash
make down
```
This will preserve all the memory that was created during the sessions.

## Full Clean
```bash
make fclean
```
This will remove everything from your system after testing it out, including any persistent memory which will create a clean slate. **DO NOT RUN THIS IF YOU WANT TO KEEP YOUR DATA.** 