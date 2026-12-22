ARG PHP_VERSION=8.5
FROM php:${PHP_VERSION}-fpm-bookworm

# System libraries required by the PHP extensions below.
RUN apt-get update && apt-get install -y --no-install-recommends \
        git \
        unzip \
        libicu-dev \
        libzip-dev \
        libpng-dev \
        libjpeg62-turbo-dev \
        libfreetype6-dev \
        libwebp-dev \
        libonig-dev \
    && docker-php-ext-configure gd \
        --with-freetype \
        --with-jpeg \
        --with-webp \
    && docker-php-ext-install -j"$(nproc)" \
        bcmath \
        exif \
        gd \
        intl \
        pcntl \
        pdo_mysql \
        zip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN pecl install redis \
    && docker-php-ext-enable redis

ARG PUID=1000
ARG PGID=1000

RUN groupmod -o -g ${PGID} www-data \
    && usermod -o -u ${PUID} www-data

# Composer is copied from its official image.
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

COPY php.ini /usr/local/etc/php/conf.d/99-custom.ini
COPY www.conf /usr/local/etc/php-fpm.d/zz-www.conf

WORKDIR /var/www
