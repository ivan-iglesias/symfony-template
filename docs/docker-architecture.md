# Docker Architecture

## Purpose

This document describes the Docker architecture and conventions used by the project. AI assistants and developers must follow these decisions when modifying Docker configuration or infrastructure.

## Architecture

The project uses Docker Compose with separate services:

- **app**: Symfony application running on PHP-FPM.
- **nginx**: HTTP server and reverse proxy to PHP-FPM.
- **database**: MySQL database with persistent storage.
- **worker**: Symfony Messenger asynchronous message consumer.

Services communicate through an internal Docker network.

## Application structure

- The Symfony application is located in `app/`.
- Docker, documentation and infrastructure configuration remain at the repository root.
- The application directory is mounted into PHP and Nginx containers at `/var/www/html`.
- Production images must copy the contents of `app/` into `/var/www/html`.
- Do not mount the repository root into application containers.

## Configuration separation

- `compose.yaml`: shared infrastructure configuration.
- `compose.override.yaml`: local development overrides, automatically loaded by Docker Compose.
- Production deployments explicitly use `compose.yaml` without the development override.

Development-specific configuration must never leak into production.

## PHP Dockerfile

`docker/php/Dockerfile` uses multi-stage builds:

- `base`: common PHP runtime, system libraries and required extensions.
- `development`: development tools, Composer, host UID/GID mapping and development PHP configuration.
- `production`: production PHP configuration and runtime.

The PHP extensions currently installed are `intl`, `pdo_mysql` and `opcache`.

Development and production PHP settings are maintained separately:

- `docker/php/conf.d/development.ini`
- `docker/php/conf.d/production.ini`

Production images must contain the application source code and Composer dependencies. Development bind mounts must not be used in production.

## Development conventions

- Source code is mounted into PHP and Nginx containers.
- PHP runs with the host UID/GID to avoid file permission issues.
- MySQL is exposed only on `127.0.0.1` for local administration.
- Mailpit is available only in development.
- Messenger workers run independently and can be scaled horizontally.

## Production conventions

- Do not mount local source code.
- Do not expose MySQL publicly.
- Use production environment variables and secrets.
- Use a real SMTP transport.
- Build immutable application images containing the required code and dependencies.
- Apply database migrations during deployment.
- Restart or replace PHP-FPM containers after deploying new code when OPcache timestamp validation is disabled.

## Rules for AI assistants

When modifying Docker configuration:

1. Preserve the separation between development and production.
2. Do not introduce services, extensions or dependencies without a concrete requirement.
3. Keep build dependencies out of the final runtime image.
4. Do not expose internal services unnecessarily.
5. Preserve persistent database storage.
6. Keep PHP configuration environment-specific.
7. Do not assume production image builds are complete until source code, Composer dependencies and required assets are included.
8. Update this document when Docker architecture or infrastructure decisions change.
