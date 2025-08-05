# Aplicación de Votación Roxs

Este proyecto es una aplicación de votación distribuida simple que demuestra el uso de múltiples servicios orquestados con Docker Compose. Permite a los usuarios votar entre dos opciones (Gatos o Perros) y ver los resultados en tiempo real.

## Estructura del Proyecto

La aplicación se compone de varios servicios:

*   **`vote`**: Una aplicación Python Flask que sirve la interfaz de usuario de votación y acepta votos. Envía los votos a Redis.
*   **`result`**: Una aplicación Node.js que muestra los resultados de la votación en tiempo real, obteniendo datos de la base de datos PostgreSQL.
*   **`worker`**: Un worker de Node.js que consume votos de Redis y los persiste en la base de datos PostgreSQL. También se encarga de la creación inicial de la tabla `votes` si no existe.
*   **`redis`**: Una instancia de Redis utilizada como intermediario de mensajes para los votos.
*   **`database`**: Una base de datos PostgreSQL utilizada para almacenar los resultados de la votación.

## Tecnologías Utilizadas

*   **Frontend (UI de Votación)**: Python Flask, HTML, CSS
*   **Frontend (UI de Resultados)**: Node.js, Angular.js, Socket.IO
*   **Backend (Servicio de Votación)**: Python Flask
*   **Backend (Servicio Worker)**: Node.js
*   **Base de Datos**: PostgreSQL
*   **Intermediario de Mensajes**: Redis
*   **Contenerización**: Docker, Docker Compose

## Configuración e Instalación

Para poner el proyecto en marcha, asegúrate de tener Docker y Docker Compose instalados en tu sistema.

1.  **Clona el repositorio (si aún no lo has hecho):**
    ```bash
    git clone <url_del_repositorio>
    cd roxs-voting-app
    ```

2.  **Crea un archivo `.env`:**
    El proyecto utiliza variables de entorno para la configuración de la base de datos y Redis. Crea un archivo llamado `.env` en el directorio raíz del proyecto con el siguiente contenido:

    ```
    REDIS_HOST=redis
    REDIS_PORT=6379
    DATABASE_HOST=database
    DATABASE_USER=postgres
    DATABASE_PASSWORD=postgres
    DATABASE_NAME=votes
    ```
    *Nota: Puedes cambiar estos valores según sea necesario, pero asegúrate de que coincidan con las configuraciones deseadas de tu base de datos y Redis.*

3.  **Construye y ejecuta los contenedores Docker:**
    Navega al directorio raíz del proyecto (donde se encuentra `docker-compose.yml`) y ejecuta:

    ```bash
    docker-compose build
    docker-compose up -d
    ```
    *   `docker-compose build`: Este comando construye las imágenes Docker para los servicios `vote`, `result` y `worker` basándose en sus respectivos Dockerfiles.
    *   `docker-compose up -d`: Este comando inicia todos los servicios definidos en `docker-compose.yml` en modo separado (en segundo plano).

## Acceso a la Aplicación

Una vez que todos los servicios estén en funcionamiento:

*   **Aplicación de Votación (UI de Votación)**: Accede a la interfaz de votación en `http://localhost:5000/`
*   **Aplicación de Resultados (UI de Resultados)**: Accede al panel de resultados en `http://localhost:3000/`

## Comprobaciones de Salud (Health Checks)

El `docker-compose.yml` incluye comprobaciones de salud para los servicios `redis` y `database`. Esto asegura que los servicios dependientes (`vote`, `result`, `worker`) solo se inicien una vez que Redis y PostgreSQL estén completamente saludables y listos para aceptar conexiones, mejorando la estabilidad general del inicio de la aplicación.

*   **Comprobación de Salud de Redis**: Verifica que Redis responde usando `redis-cli ping`.
*   **Comprobación de Salud de PostgreSQL**: Verifica que PostgreSQL está listo para aceptar conexiones usando `pg_isready`.

## Detener la Aplicación

Para detener y eliminar todos los contenedores en ejecución, redes y volúmenes creados por Docker Compose, ejecuta:

```bash
docker-compose down -v
```
*   `-v`: Esta bandera también elimina el volumen `pgdata`, que almacena los datos de la base de datos PostgreSQL. Úsala si deseas un estado limpio para tu base de datos. Si deseas conservar los datos de la base de datos, omite `-v`.
