# WordPress + Docker Compose (RGR)

Andrii Komarychko, PP-26, Lviv Polytechnic.
Course: Operating Systems.

Three containers in the app-network bridge network:
- db-komarychko: MySQL 8.0
- wordpress-komarychko: WordPress 5.1.1 (PHP-FPM)
- webserver-komarychko: Nginx 1.15.12, HTTP to HTTPS redirect, self-signed SSL

## Run
1. cp .env.example .env (set your passwords)
2. cd nginx-conf
3. openssl genrsa -out andrii-komarychko.key 2048
4. openssl req -new -x509 -key andrii-komarychko.key -out andrii-komarychko.crt -days 365
5. cd .. and docker-compose up -d
6. Add "127.0.0.1 andrii-komarychko.local" to /etc/hosts
7. Open https://andrii-komarychko.local

Tested on Ubuntu 26.04 (VirtualBox) and on Windows with Docker Desktop.
