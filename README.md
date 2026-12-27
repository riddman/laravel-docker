# Laravel Docker infrastructure (ARM64 / Oracle Cloud)

A standalone Docker Compose repository for running a Laravel application with
Nginx, PHP-FPM, on-demand PHP CLI/Composer, and MySQL.

## Components

- Ubuntu 24.04 LTS is the **host OS** on Oracle Cloud.
- PHP 8.5 FPM and CLI use the official PHP Debian Bookworm image.
- Nginx uses the official Alpine image.
- MySQL 8.4.
- Compose file and infrastructure configuration live in this repository.
- Laravel application code lives in a separate directory/repository selected
  with `APP_CODE_PATH`.

The images are multi-platform; Docker will select ARM64 variants on Ampere A1.
The stack has not been pre-built on your Oracle instance, so perform the
validation steps below after deployment.

## Repository layout

```text
laravel-docker/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── nginx/
    ├── /sites
│   └── default.conf
└── php/
    ├── Dockerfile
    ├── php.ini
    └── www.conf
```

## 1. Configure

Clone this repository:

```bash
git clone <YOUR_DOCKER_REPOSITORY_URL> laravel-docker
cd laravel-docker
cp .env.example .env
nano .env
```

Set `APP_CODE_PATH` to the application directory. It can be an absolute path,
or a relative path resolved from the directory containing `docker-compose.yml`.
Set `PUID` and `PGID` to the numeric owner UID and GID of that directory so
`www-data` in the PHP containers can access it. Find them on the host with:

```bash
stat -c '%u %g' /path/to/your/application
```

MySQL is available to the application over Docker's private `database` network
by default, but is not published on a host port and is not attached to the
general `app` network. For local development only, uncomment `MYSQL_PORT` in
`.env`; this automatically adds the local Compose override to publish that port
and attach MySQL to `app`. Leave `MYSQL_PORT` unset on servers to keep MySQL
unreachable from outside the Docker network.

After changing these values, rebuild the PHP image with `docker compose build`.

Examples:

```dotenv
APP_CODE_PATH=../my-laravel-app
```

or:

```dotenv
APP_CODE_PATH=/home/ubuntu/projects/my-laravel-app
```

Set unique values for `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD`.
Do not commit `.env`.

## 2. Create or clone the Laravel application

For an existing project, clone it into the location configured by
`APP_CODE_PATH`.

For a new Laravel 13 project, create the target directory first, set
`APP_CODE_PATH` to it, then run:

```bash
docker compose build
docker compose run --rm --no-deps php-cli \
  composer create-project laravel/laravel:^13.0 .
```

If the target directory is not writable by the current user, fix its ownership
before running Composer. Avoid running Composer on the host if you want to keep
the PHP toolchain inside Docker.

## 3. Build and start

```bash
docker compose config
docker compose build --pull
docker compose up -d
docker compose ps
```

The `php-cli` service is in the `tools` profile and is run on demand. It does
not stay running as a background service.

## 4. Configure Laravel

In the Laravel application's own `.env` file, use the Compose service name
`mysql` as the database host:

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=http://YOUR_PUBLIC_IP

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=THE_SAME_VALUE_AS_MYSQL_PASSWORD_IN_INFRA_ENV
```

The infrastructure `.env` and Laravel's `app/.env` are two separate files:
- `laravel-docker/.env` configures Docker Compose and initializes MySQL.
- `my-laravel-app/.env` configures Laravel itself.

Then:

```bash
docker compose run --rm php-cli artisan key:generate
docker compose run --rm php-cli artisan migrate --force
```

For a production deployment, also consider:

```bash
docker compose run --rm php-cli artisan config:cache
docker compose run --rm php-cli artisan route:cache
docker compose run --rm php-cli artisan view:cache
```

## 5. Useful commands

```bash
# Status and logs
docker compose ps
docker compose logs -f nginx
docker compose logs -f php-fpm
docker compose logs -f mysql

# Composer
docker compose run --rm php-cli composer install --no-dev --optimize-autoloader

# Artisan
docker compose run --rm php-cli artisan migrate --force
docker compose run --rm php-cli artisan cache:clear

# Rebuild after Dockerfile or PHP configuration changes
docker compose build --pull
docker compose up -d

# Stop containers (keeps MySQL data)
docker compose down

# Stop containers AND delete MySQL data (destructive)
docker compose down -v
```

## 6. Oracle Cloud networking

In the instance's VCN Security List or Network Security Group, allow inbound:
- TCP 22 from your trusted public IP.
- TCP 80 from the internet.
- TCP 443 from the internet when HTTPS is configured.

Also ensure the Ubuntu host firewall allows the required ports if UFW is
enabled. Do not publish MySQL port 3306 or PHP-FPM port 9000.

This repository currently exposes HTTP only. Before serving a real production
site, configure HTTPS (for example, with a reverse proxy/certificate setup)
and set `APP_URL` to the HTTPS URL.

## 7. Deploy infrastructure updates

Keep this repository separate from the Laravel application repository.

```bash
cd /path/to/laravel-docker
git pull
docker compose build
docker compose up -d
```

The `.env` file remains local and is not overwritten by `git pull`.

Deploy application code separately in its own directory, then run Composer,
migrations, and cache commands as appropriate.

## Notes

- MySQL data is stored in a named Docker volume, so `docker compose down`
  does not delete it. A volume is not a backup; configure off-instance backups.
- The database network is internal and MySQL has no published host port.
- Nginx mounts the application read-only. PHP-FPM and CLI mount it read-write.
- The Nginx configuration only executes `/index.php` and denies other PHP
  files and hidden files.
- PHP-FPM pool sizing is a conservative starting point. Tune `pm.max_children`
  to the RAM available on your Ampere A1 instance and your application's load.
- `APP_CODE_PATH` must point to an existing directory on the host.
