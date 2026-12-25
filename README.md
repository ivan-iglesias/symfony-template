## TODO

**La configuración de producción todavía no genera una aplicación desplegable.**

- El Dockerfile no copia el código de app/.
- No ejecuta composer install --no-dev.
- El servicio Nginx no incorpora los archivos públicos de Symfony.
- El worker intenta ejecutar bin/console, pero el código todavía no está dentro de la imagen.

## Comandos habituales

```bash
# DESARROLLO
# ==========================================================================

# Arrancar los servicios sin forzar la reconstrucción
docker compose --profile dev up -d

# Construir las imágenes (modificamos Dockerfile o configuración PHP) y arrancar los servicios
docker compose --profile dev up -d --build

# PRODUCCIÓN
# ==========================================================================

# Construir las imágenes y arrancar los servicios
docker compose -f compose.yaml up -d --build

# Construir las imágenes sin arrancar los contenedores
docker compose -f compose.yaml build

# Escalar los workers a tres instancias
docker compose -f compose.yaml up -d --scale worker=3

# LOGS
# ==========================================================================

# Consultar logs de la aplicación
docker compose logs -f app

# Consultar logs de los workers
docker compose logs -f worker

# Consultar logs de todos los servicios
docker compose logs -f

# Consultar variables configuradas
docker compose exec app php bin/console debug:container --env-vars

# PARADA
# ==========================================================================

# Detener y eliminar contenedores y redes
docker compose down

# Detener y eliminar contenedores, redes y volúmenes persistentes
docker compose down -v
```

### Aplicación

```bash
# Ejecutar migraciones de Doctrine
docker compose exec app php bin/console doctrine:migrations:migrate
```

### Identificadores de usuario en desarrollo

Obtener los identificadores del usuario del sistema anfitrión para configurar `HOST_UID` y `HOST_GID` en `.env`:

```bash
id -u
id -g
```

## Estrategia de despliegue y escalabilidad

La aplicación debe poder desplegarse inicialmente en un hosting PHP compartido y evolucionar progresivamente hacia una infraestructura Docker, sin modificar la lógica de negocio.

### Etapa 1: Hosting compartido

**Objetivo:** minimizar el coste y la complejidad operativa inicial.

- Symfony ejecutándose mediante PHP-FPM del proveedor.
- MySQL gestionado por el hosting, si la aplicación necesita persistencia.
- Symfony Messenger para procesamiento asíncrono.
- Consumo de mensajes mediante tareas programadas (cron).
- Sentry para seguimiento de errores.

El consumidor de Messenger se ejecutará periódicamente mediante cron, con límites de tiempo y mensajes por ejecución. Se requiere un transporte persistente para evitar perder mensajes entre ejecuciones.

No se mantendrán procesos permanentes en segundo plano.

### Etapa 2: Migración a VPS con Docker

**Objetivo:** disponer de mayor control sobre la infraestructura y los procesos en ejecución.

Cuando las necesidades de recursos u operación lo justifiquen, se migrará a un VPS compatible con Docker.

Infraestructura prevista:

- Nginx: servidor web y proxy inverso.
- App: Symfony ejecutándose mediante PHP-FPM.
- Database: base de datos.
- Worker: consumidor permanente de Symfony Messenger.

El worker ejecutará:

```bash
php bin/console messenger:consume async --time-limit=3600 --memory-limit=128M
```

La lógica de negocio y los handlers de Messenger se mantendrán independientes del mecanismo de ejecución.

### Etapa 3: Escalado de workers

**Objetivo:** aumentar la capacidad de procesamiento asíncrono.

Si aumenta el volumen de mensajes pendientes, se podrán ejecutar varias instancias del worker en paralelo:

```bash
docker compose up -d --scale worker=3
```

Cada instancia consumirá mensajes de la misma cola, permitiendo distribuir el trabajo.

El escalado de workers no implica necesariamente escalar las instancias PHP-FPM que atienden peticiones HTTP. Ambos componentes se dimensionarán según sus necesidades.

### Requisitos arquitectónicos

Para facilitar la evolución entre etapas:

1. **Desacoplamiento:** los handlers de Messenger no deben depender del contexto de una petición HTTP.
2. **Transporte persistente:** los mensajes deben sobrevivir al fin de una ejecución de cron y a los reinicios del servidor.
3. **Idempotencia:** el procesamiento repetido de un mensaje no debe provocar efectos duplicados.
4. **Reintentos y errores:** configurar reintentos y un transporte para mensajes fallidos.
5. **Ausencia de estado local:** no depender de memoria o archivos temporales exclusivos de una instancia.
6. **Configuración independiente:** el mecanismo de consumo debe poder cambiarse sin modificar la lógica de negocio.

### Criterio de evolución

La infraestructura se ampliará únicamente cuando las necesidades reales lo justifiquen:

- **Inicio:** hosting compartido y consumo de Messenger mediante cron.
- **Crecimiento:** migración a VPS con Docker y workers permanentes.
- **Mayor carga asíncrona:** escalado horizontal de workers.

Se prioriza una arquitectura única de aplicación, capaz de funcionar con diferentes mecanismos de ejecución, evitando mantener implementaciones distintas para cada entorno.
