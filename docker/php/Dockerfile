# =========================================================
# Base
# =========================================================
FROM php:8.6-fpm-alpine3.25 AS base

ENV TZ=UTC

# Runtime dependencies and PHP extensions
RUN apk add --no-cache \
        icu-libs \
        oniguruma \
    && apk add --no-cache --virtual .build-deps \
        $PHPIZE_DEPS \
        icu-dev \
        oniguruma-dev \
    && docker-php-ext-install -j"$(nproc)" \
        intl \
        mbstring \
        pdo_mysql \
    && apk del .build-deps

# PHP-FPM environment variables
RUN sed -i 's/^;clear_env = no/clear_env = no/' \
    /usr/local/etc/php-fpm.d/www.conf

WORKDIR /var/www/html


# =========================================================
# Development
# =========================================================
FROM base AS development

ARG USER_ID=1000
ARG GROUP_ID=1000

# Development tools and host user mapping
RUN apk add --no-cache \
        git \
        unzip \
        shadow \
    && groupmod -o -g "${GROUP_ID}" www-data \
    && usermod -o -u "${USER_ID}" www-data \
    && apk del shadow

# Composer
COPY --from=composer:2.11.3 /usr/bin/composer /usr/bin/composer

# PHP configuration
RUN cp "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini"

COPY docker/php/conf.d/development.ini \
    /usr/local/etc/php/conf.d/99-app.ini


# =========================================================
# Production
# =========================================================
FROM base AS production

# PHP configuration
RUN cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

COPY docker/php/conf.d/production.ini \
    /usr/local/etc/php/conf.d/99-app.ini
