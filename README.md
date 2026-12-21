<h1 align="center">
  <a href="https://github.com/jolicode/docker-starter"><img src="https://jolicode.com/media/original/oss/headers/docker-starter.png" alt="Docker Starter"></a>
  <br />
  Docker Starter
  <br />
  <sub><em><h6>A docker-based infrastructure wrapped in an easy-to-use command line, oriented for PHP projects.</h6></em></sub>
</h1>

This repository contains a collection of Dockerfile and docker-compose configurations
for your PHP projects with built-in support for HTTPS, custom domain, databases, workers...
and is used as a foundation for our projects at [JoliCode](https://jolicode.com/).

> [!WARNING]
> You are reading the README of version 4 that uses [Castor](https://castor.jolicode.com).

* If you are using [Invoke](https://www.pyinvoke.org/), you can read the [dedicated README](https://github.com/jolicode/docker-starter/tree/v3.11.0);
* If you are using [Fabric](https://www.fabfile.org/), you can read the [dedicated README](https://github.com/jolicode/docker-starter/tree/v2.0.0);

## Project configuration

Before executing any command, you need to configure a few parameters in the
`castor.php` file, in the `create_default_variables()` function:

* `project_name` (**required**): This will be used to prefix all docker objects
(network, images, containers);

* `root_domain` (optional, default: `project_name + '.test'`): This is the root
domain where the application will be available;

* `extra_domains` (optional): This contains extra domains where the application
will be available;

* `php_version` (optional, default: `8.6`): This is the PHP version installed inside the containers.

For example:

```php
function create_default_variables(): array
{
    $projectName = 'app';
    $tld = 'test';

    return [
        'project_name' => $projectName,
        'root_domain' => "{$projectName}.{$tld}",
        'extra_domains' => [
            "www.{$projectName}.{$tld}",
            "admin.{$projectName}.{$tld}",
            "api.{$projectName}.{$tld}",
        ],
        'php_version' => 8.6,
    ];
)
```

Will give you `https://app.test`,  `https://www.app.test`,
`https://api.app.test` and `https://admin.app.test` pointing at your
`application/` directory.

> [!NOTE]
> Some castor tasks have been added for DX purposes. Checkout and adapt
> the tasks `install`, `migrate` and `cache_clear` to your project.

## Git worktree support

When running `castor` commands inside a [git worktree](https://git-scm.com/docs/git-worktree),
the stack is **automatically isolated** from other worktrees:

- Docker Compose **project name**, **volumes**, and **networks** are suffixed with `-wt-<worktree-name>`
- **Ports** are derived from the worktree name (use `castor docker:ports` to display them)

This allows running multiple feature branches in parallel without conflicts.

## Usage documentation

We provide a [README.dist.md](./README.dist.md) to bootstrap your project
documentation, with everything you need to know to start and interact with the
infrastructure.

If you want to install a Symfony project, you can run (before `castor init`):

```bash
castor symfony [--web-app]
```

To replace this README with the dist, and remove all unnecessary files, you can
run:

```bash
castor init
```

> [!NOTE]
> This command can be run only once

The GitHub Actions workflows of `.github/` are kept as the CI of your project:
`castor init` only removes their "docker-starter only" blocks, which test
docker-starter itself (PHP versions matrix, demo application...).

Also, in order to improve your usage of castor scripts, you can install console
autocompletion script.

If you are using bash:

```bash
castor completion | sudo tee /etc/bash_completion.d/castor
```

If you are using something else, please refer to your shell documentation. You
may need to use `castor completion > /to/somewhere`.

Castor supports completion for `bash`, `zsh` & `fish` shells.

## Cookbooks

### How to install third party tools with Composer

<details>

<summary>Read the cookbook</summary>

If you want to install some third party tools with Composer, it is recommended to install them in their dedicated directory.
PHPStan and PHP-CS-Fixer are already installed in the `tools` directory.

We suggest to:

1. create a composer.json which requires only this tool in `tools/<tool name>/composer.json`;

1. create an executable symbolic link to the tool from the root directory of the project: `ln -s ../<tool name>/vendor/bin/<tool bin> tools/bin/<tool bin>`;

> [!NOTE]
> Relative symlinks works here, because the first part of the command is relative to the second part, not to the current directory.

Since `tools/bin` path is appended to the `$PATH`, tools will be available globally in the builder container.

</details>

### How to change the layout of the project

<details>

<summary>Read the cookbook</summary>

If you want to rename the `application` directory, or even move its content to
the root directory, you have to edit each reference to it. Theses references
represent each application entry point, whether it be over HTTP or CLI.
Usually, there is three places where you need to do it:

* In Nginx configuration file (shared by the dev and production images):
  `infrastructure/docker/services/php/nginx/conf.d/default.conf`. You need
  to update  `server.root` option to the new path. For example:
  ```diff
  - root /var/www/application/public;
  + root /var/www/public;
  ```
* In all workers configuration file:
  `infrastructure/docker/docker-compose.worker.yml`:
  ```diff
  - command: php -d memory_limit=1G /var/www/application/bin/console messenger:consume async --memory-limit=128M
  + command: php -d memory_limit=1G /var/www/bin/console messenger:consume async --memory-limit=128M
  ```
* In the builder, to land in the right directory directly:
  `infrastructure/docker/services/php/Dockerfile`:
  ```diff
  - WORKDIR /var/www/application
  + WORKDIR /var/www
  ```
* In the production images: the `app` build context in
  `infrastructure/docker/docker-compose.prod.yml` and the
  `/var/www/application` paths of the "Production stages" of
  `infrastructure/docker/services/php/Dockerfile`.

</details>

### How to use MariaDB instead of PostgreSQL

<details>

<summary>Read the cookbook</summary>

In order to use MariaDB, you will need to apply this patch:

```diff
diff --git a/infrastructure/docker/docker-compose.yml b/infrastructure/docker/docker-compose.yml
index e891ada..a49a99d 100644
--- a/infrastructure/docker/docker-compose.yml
+++ b/infrastructure/docker/docker-compose.yml
@@ -8,7 +8,7 @@ x-templates:
         environment:
             - APP_ENV
         depends_on:
-            postgres:
+            mariadb:
                 condition: service_healthy
         volumes:
             - "../..:/var/www:cached"
@@ -16,23 +16,25 @@ x-templates:
             - worker

 volumes:
-    postgres-data: {}
+    mariadb-data: {}
     # # Needed if $XDG_ env vars have been overridden
     # builder-yarn-data: {}

 services:
-    postgres:
-        image: postgres:18
+    mariadb:
+        image: mariadb:12
         environment:
-            - POSTGRES_USER=app
-            - POSTGRES_PASSWORD=app
-        volumes:
-            - postgres-data:/var/lib/postgresql
+            - MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1
+            - MARIADB_USER=app
+            - MARIADB_PASSWORD=app
+            - MARIADB_DATABASE=app
         healthcheck:
-            test: ["CMD-SHELL", "pg_isready -U postgres"]
+            test: "mariadb-admin ping -h localhost"
             interval: 5s
             timeout: 5s
-            retries: 5
+            retries: 10
+        volumes:
+            - mariadb-data:/var/lib/mysql
         profiles:
             - default

@@ -49,7 +51,7 @@ services:
             - "../..:/var/www:cached"
             - "../../.home:/home/app:cached"
         depends_on:
-            postgres:
+            mariadb:
                 condition: service_healthy
         profiles:
             - default
@@ -90,6 +92,6 @@ services:
             # of $XDG_DATA_HOME
             # - "builder-yarn-data:/data/yarn"
         depends_on:
-            - postgres
+            - mariadb
         profiles:
             - builder
diff --git a/infrastructure/docker/services/php/Dockerfile b/infrastructure/docker/services/php/Dockerfile
index e9e95fd..8f00745 100644
--- a/infrastructure/docker/services/php/Dockerfile
+++ b/infrastructure/docker/services/php/Dockerfile
@@ -35,7 +35,7 @@ RUN apt-get update \
         "php${PHP_VERSION}-iconv" \
         "php${PHP_VERSION}-intl" \
         "php${PHP_VERSION}-mbstring" \
-        "php${PHP_VERSION}-pgsql" \
+        "php${PHP_VERSION}-mysql" \
         "php${PHP_VERSION}-uuid" \
         "php${PHP_VERSION}-xml" \
         "php${PHP_VERSION}-zip" \
```

</details>

### How to use MySQL instead of PostgreSQL

<details>

<summary>Read the cookbook</summary>

In order to use MySQL, you will need to follow the same steps as for MariaDB, but with the following configuration for the database service:

```
    mysql:
        image: mysql:8
        environment:
            - MYSQL_ALLOW_EMPTY_PASSWORD=1
        healthcheck:
            test: "mysqladmin ping -h localhost"
            interval: 5s
            timeout: 5s
            retries: 10
         volumes:
            - mysql-data:/var/lib/mysql
```

</details>

### How to use with Webpack Encore

<details>

<summary>Read the cookbook</summary>

> [!NOTE]
> this cookbook documents the integration of webpack 5+. For older version
> of webpack, use previous version of the docker starter.

If you want to use Webpack Encore in a Symfony project,

1. Follow [instructions on symfony.com](https://symfony.com/doc/current/frontend/encore/installation.html#installing-encore-in-symfony-applications) to install webpack encore.

    You will need to follow [these instructions](https://symfony.com/doc/current/frontend/encore/simple-example.html) too.

2. Create a new service for encore:

    Add the following content to the `docker-compose.yml` file:

    ```yaml
    services:
        encore:
            build:
                context: services/php
                target: builder
            volumes:
                - "../..:/var/www:cached"
            command: >
                yarn run dev-server
                    --hot
                    --host 0.0.0.0
                    --public https://encore.${PROJECT_ROOT_DOMAIN}
                    --allowed-hosts ${PROJECT_ROOT_DOMAIN}
                    --allowed-hosts encore.${PROJECT_ROOT_DOMAIN}
                    --client-web-socket-url-hostname encore.${PROJECT_ROOT_DOMAIN}
                    --client-web-socket-url-port 443
                    --client-web-socket-url-protocol wss
                    --server-type http
            labels:
                - "project-name=${PROJECT_NAME}"
                - "traefik.enable=true"
                - "traefik.http.routers.${PROJECT_NAME}-encore.rule=Host(`encore.${PROJECT_ROOT_DOMAIN}`)"
                - "traefik.http.routers.${PROJECT_NAME}-encore.tls=true"
                - "traefik.http.services.encore.loadbalancer.server.port=8000"
            healthcheck:
            test: ["CMD", "curl", "-f", "http://localhost:8000/build/app.css"]
            profiles:
                - default
    ```

If the assets are not reachable, you may accept self-signed certificate. To do so, open a new tab
at https://encore.app.test and click on accept.

</details>

### How to use with AssetMapper

<details>

<summary>Read the cookbook</summary>

1. Follow [instructions on symfony.com](https://symfony.com/doc/current/frontend/asset_mapper.html#installation) to install AssetMapper.

1. Remove these lines in the `infrastructure/docker/services/php/Dockerfile` file:

    ```diff
    SHELL ["/bin/bash", "-o", "pipefail", "-c"]

    - ARG NODEJS_VERSION=18.x
    - RUN curl -s https://deb.nodesource.com/gpgkey/nodesource.gpg.key | gpg --dearmor > /usr/share/keyrings/nodesource.gpg \
    -     && echo "deb [signed-by=/usr/share/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODEJS_VERSION} bullseye main" > /etc/apt/sources.list.d/nodejs.list

    # Default toys
    RUN apt-get update \
        && apt-get install -y --no-install-recommends \
            git \
            make \
    -       nodejs \
            sudo \
            unzip \
        && apt-get clean \
    -   && npm install -g yarn@1.22 \
        && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*
    ```
</details>

### How to use with Symfony Reprise (Vite)

<details>

<summary>Read the cookbook</summary>

[Symfony Reprise](https://github.com/symfony/reprise) builds the assets with
Vite (or Rsbuild) and renders their tags in Twig, like Webpack Encore. In dev, a
dedicated container runs the Vite dev server, with Hot Module Replacement.

1. Install the bundle and the Vite plugin, and add the `dev` and `build`
   scripts to `application/package.json` (the production image runs
   `npm run build` or `yarn build`):

    ```bash
    castor builder -- composer require symfony/reprise
    castor builder -- npm install --save-dev vite @symfony/reprise
    castor builder -- npm pkg set scripts.dev=vite scripts.build="vite build"
    ```

2. Create the `application/vite.config.mjs` file:

    ```js
    import { defineConfig } from 'vite'
    import Symfony from '@symfony/reprise/vite'

    export default defineConfig({
        input: {
            app: './assets/app.js',
        },
        plugins: [
            Symfony({
                // Enable the Stimulus controllers and Symfony UX, if you use them
                // stimulus: './assets/controllers.json',

                // The browser reaches the dev server on the port published on
                // the host, which differs for each git worktree
                devServerOrigin: `http://localhost:${process.env.PROJECT_VITE_PORT ?? 5173}`,
            }),
        ],
        server: {
            host: true,
            port: 5173,
            strictPort: true,
            cors: true,
            watch: {
                // The project is mounted in /var/www: a "**/var/**" pattern
                // would match every file and silently disable HMR
                ignored: ['**/vendor/**', '**/application/var/**', '**/public/**'],
            },
        },
    })
    ```

3. Render the tags of the entry in your layout. The `templates/base.html.twig`
   file of the Twig recipe already does it:

    ```twig
    {% block stylesheets %}
        {{ reprise_entry_link_tags('app') }}
    {% endblock %}

    {% block javascripts %}
        {{ reprise_entry_script_tags('app') }}
    {% endblock %}
    ```

4. Add the dev server to the `infrastructure/docker/docker-compose.dev.yml`
   file:

    ```yaml
    services:
        vite:
            image: "${PROJECT_NAME}-builder"
            user: "${USER_ID}:${USER_ID}"
            restart: unless-stopped
            command: bash -c "until [ -d node_modules/.bin ]; do echo 'Waiting for node_modules' && sleep 2; done; npm run dev"
            environment:
                - "PROJECT_VITE_PORT=${PROJECT_VITE_PORT:-5173}"
            volumes:
                - "../..:/var/www:cached"
            ports:
                - "127.0.0.1:${PROJECT_VITE_PORT:-5173}:5173"
            # Healthy once the dev server answers: it has then written
            # public/build/entrypoints.json, that "castor start" waits for
            healthcheck:
                test: ["CMD", "curl", "-fsS", "-o", "/dev/null", "http://localhost:5173/build/@vite/client"]
                interval: 5s
                timeout: 3s
                retries: 3
                start_period: 60s
                start_interval: 1s
            profiles:
                - default
    ```

    The service reuses the image of the `builder` service, and its working
    directory, `/var/www/application`.

5. Declare its port in the `get_port_specs()` function of the
   `.castor/docker.php` file, so that each git worktree gets its own:

    ```diff
            'admin' => ['env' => 'PROJECT_ADMIN_PORT', 'default' => 8080, 'label' => 'Traefik admin'],
    +       'vite' => ['env' => 'PROJECT_VITE_PORT', 'default' => 5173, 'label' => 'Vite dev server'],
    ```

Run `castor start`: the pages load their assets from the dev server, at
http://localhost:5173.

> [!NOTE]
> The dev server writes `application/public/build/entrypoints.json` when it
> starts, and a build replaces it. So do not run `vite build` in `castor start`,
> and to try a production build:
>
> 1. stop the dev server: `castor stop --service=vite`
> 2. build the assets: `castor builder -- npm run build`
> 3. go back to the dev server: `castor up --service=vite`

</details>

### How to add Elasticsearch and Kibana

<details>

<summary>Read the cookbook</summary>

In order to use Elasticsearch and Kibana, you should add the following content
to the `docker-compose.yml` file:

```yaml
volumes:
    elasticsearch-data: {}

services:
    elasticsearch:
        image: elasticsearch:7.8.0
        volumes:
            - elasticsearch-data:/usr/share/elasticsearch/data
        environment:
            - "discovery.type=single-node"
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-elasticsearch.rule=Host(`elasticsearch.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-elasticsearch.tls=true"
        healthcheck:
            test: "curl --fail http://localhost:9200/_cat/health || exit 1"
            interval: 5s
            timeout: 5s
            retries: 5
        profiles:
            - default

    kibana:
        image: kibana:7.8.0
        depends_on:
            - elasticsearch
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-kibana.rule=Host(`kibana.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-kibana.tls=true"
        profiles:
            - default
```

Then, you will be able to browse:

* `https://kibana.<root_domain>`
* `https://elasticsearch.<root_domain>`

In your application, you can use the following configuration:

* scheme: `http`;
* host: `elasticsearch`;
* port: `9200`.

</details>

### How to use with Sylius

<details>

<summary>Read the cookbook</summary>

If you want to install a Sylius project, you can run (before `castor init`):

```bash
castor sylius
```

</details>

### How to add RabbitMQ and its dashboard

<details>

<summary>Read the cookbook</summary>

In order to use RabbitMQ and its dashboard, you should add a new service:

```Dockerfile
# services/rabbitmq/Dockerfile
FROM rabbitmq:3-management-alpine

COPY etc/. /etc/
```

And you can add specific RabbitMQ configuration in the `services/rabbitmq/etc/rabbitmq/rabbitmq.conf` file:
```
# services/rabbitmq/etc/rabbitmq/rabbitmq.conf
vm_memory_high_watermark.absolute = 1GB
```

Finally, add the following content to the `docker-compose.yml` file:
```yaml
volumes:
    rabbitmq-data: {}

services:
    rabbitmq:
        build: services/rabbitmq
        volumes:
            - rabbitmq-data:/var/lib/rabbitmq
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-rabbitmq.rule=Host(`rabbitmq.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-rabbitmq.tls=true"
            - "traefik.http.services.rabbitmq.loadbalancer.server.port=15672"
        healthcheck:
            test: "rabbitmqctl eval '{ true, rabbit_app_booted_and_running } = { rabbit:is_booted(node()), rabbit_app_booted_and_running }, { [], no_alarms } = { rabbit:alarms(), no_alarms }, [] /= rabbit_networking:active_listeners(), rabbitmq_node_is_healthy.' || exit 1"
            interval: 5s
            timeout: 5s
            retries: 5
        profiles:
            - default
```

In order to publish and consume messages with PHP, you need to install the
`php${PHP_VERSION}-amqp` in the `php` image.

Then, you will be able to browse:

* `https://rabbitmq.<root_domain>` (username: `guest`, password: `guest`)

In your application, you can use the following configuration:

* host: `rabbitmq`;
* username: `guest`;
* password: `guest`;
* port: `rabbitmq`.

For example in Symfony you can use: `MESSENGER_TRANSPORT_DSN=amqp://guest:guest@rabbitmq:5672/%2f/messages`.

</details>

### How to add Redis and its dashboard

<details>

<summary>Read the cookbook</summary>

In order to use Redis and its dashboard, you should add the following content to
the `docker-compose.yml` file:

```yaml
volumes:
    redis-data: {}
    redis-insight-data: {}

services:
    redis:
        image: redis:5
        healthcheck:
            test: ["CMD", "redis-cli", "ping"]
            interval: 5s
            timeout: 5s
            retries: 5
        volumes:
            - "redis-data:/data"
        profiles:
            - default

    redis-insight:
        image: redislabs/redisinsight
        volumes:
            - "redis-insight-data:/db"
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-redis.rule=Host(`redis.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-redis.tls=true"
        profiles:
            - default

```

In order to communicate with Redis, you need to install the
`php${PHP_VERSION}-redis` in the `php` image.

Then, you will be able to browse:

* `https://redis.<root_domain>`

In your application, you can use the following configuration:

* host: `redis`;
* port: `6379`.

</details>

### How to add Mailpit

<details>

<summary>Read the cookbook</summary>

In order to use Mailpit and its dashboard, you should add the following content
to the `docker-compose.yml` file:

```yaml
services:
    mail:
        image: axllent/mailpit
        environment:
            - MP_SMTP_BIND_ADDR=0.0.0.0:25
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-mail.rule=Host(`mail.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-mail.tls=true"
            - "traefik.http.services.mail.loadbalancer.server.port=8025"
        profiles:
            - default
```

Then, you will be able to browse:

* `https://mail.<root_domain>`

In your application, you can use the following configuration:

* scheme: `smtp`;
* host: `mail`;
* port: `25`.

For example in Symfony you can use: `MAILER_DSN=smtp://mail:25`.

</details>

### How to add Mercure

<details>

<summary>Read the cookbook</summary>

In order to use Mercure, you should add the following content to the
`docker-compose.yml` file:

```yaml
services:
    mercure:
        image: dunglas/mercure
        environment:
            - "MERCURE_PUBLISHER_JWT_KEY=password"
            - "MERCURE_SUBSCRIBER_JWT_KEY=password"
            - "ALLOW_ANONYMOUS=1"
            - "CORS_ALLOWED_ORIGINS=*"
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-mercure.rule=Host(`mercure.${PROJECT_ROOT_DOMAIN}`)"
            - "traefik.http.routers.${PROJECT_NAME}-mercure.tls=true"
        profiles:
            - default
```

If you are using Symfony, you must put the following configuration in the `.env` file:

```
MERCURE_PUBLISH_URL=http://mercure/.well-known/mercure
MERCURE_JWT_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZXJjdXJlIjp7InN1YnNjcmliZSI6W10sInB1Ymxpc2giOltdfX0.t9ZVMwTzmyjVs0u9s6MI7-oiXP-ywdihbAfPlghTBeQ
```

</details>

### How to add redirection.io

<details>

<summary>Read the cookbook</summary>

The [redirection.io](https://redirection.io) agent runs as a reverse proxy
between the router and the frontend: `router (TLS) -> redirectionio -> frontend`.

Add the following file `infrastructure/docker/services/redirectionio/Dockerfile`
(redirection.io publishes no Docker image; take the version and the SHA-256 sums
from https://packages.redirection.io/dist/stable/3/any/):

```Dockerfile
FROM alpine:3.23

ARG AGENT_VERSION=3.4.0
ARG AGENT_SHA256_AMD64=49fa312aaf3b5bd1baa087b1791710499ca9e76f5fe02e54176ed5ffcf2558d0
ARG AGENT_SHA256_AARCH64=0f75b2dda30a1a6f8204fd7845f754af862250f72998bdc85e055d0d23989f65
ARG TARGETARCH

RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) arch=amd64; sha256="${AGENT_SHA256_AMD64}" ;; \
        arm64) arch=aarch64; sha256="${AGENT_SHA256_AARCH64}" ;; \
        *) echo "Unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    apk add --no-cache ca-certificates; \
    wget -q -O /tmp/agent.tar.gz "https://packages.redirection.io/dist/stable/3/any/${AGENT_VERSION}/redirectionio-agent_${AGENT_VERSION}-1_any_${arch}.tar.gz"; \
    echo "${sha256}  /tmp/agent.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/agent.tar.gz -C /tmp; \
    install -m 0755 /tmp/redirection-agent/redirectionio-agent /usr/local/bin/redirectionio-agent; \
    rm -rf /tmp/agent.tar.gz /tmp/redirection-agent /tmp/.scripts; \
    mkdir -p /var/lib/redirectionio

COPY agent.yml /etc/redirectionio/agent.yml

CMD ["/usr/local/bin/redirectionio-agent"]
```

Add `infrastructure/docker/services/redirectionio/agent.yml`:

```yaml
instance:
    name: "${REDIRECTIONIO_INSTANCE_NAME}"
    # No traffic logs from a development stack
    logging: false

reverse_proxy:
    listen:
        - "tcp://0.0.0.0:80"
    trusted_proxies:
        x_forwarded_for: true
        x_forwarded_host: true
        x_forwarded_proto: true
    agent:
        project_key: "${REDIRECTIONIO_PROJECT_KEY}"
        # Adds X-RedirectionIo-RuleIds to the responses
        add_rule_ids_header: true
    forward:
        address: "frontend:8080"
        tls: false
        preserve_host: true
        forwarded_for: "legacy"
```

In `docker-compose.yml`, add the service, and **move** the `traefik.*` labels of
`frontend` to it, so that the router sends the traffic to the agent:

```yaml
services:
    redirectionio:
        build:
            context: services/redirectionio
        environment:
            - REDIRECTIONIO_PROJECT_KEY
            - REDIRECTIONIO_INSTANCE_NAME=local-${PROJECT_NAME}
        depends_on:
            - frontend
        healthcheck:
            test: ["CMD", "nc", "-z", "127.0.0.1", "80"]
            interval: 5s
            timeout: 3s
            retries: 10
        profiles:
            - default
        labels:
            - "traefik.enable=true"
            - "project-name=${PROJECT_NAME}"
            - "traefik.http.routers.${PROJECT_NAME}-frontend.rule=Host(${PROJECT_DOMAINS})"
            - "traefik.http.routers.${PROJECT_NAME}-frontend.tls=true"
            - "traefik.http.routers.${PROJECT_NAME}-frontend-unsecure.rule=Host(${PROJECT_DOMAINS})"
            - "traefik.http.routers.${PROJECT_NAME}-frontend-unsecure.middlewares=redirect-to-https@file"
            - "traefik.http.services.${PROJECT_NAME}-redirectionio.loadbalancer.server.port=80"
```

The project key is a secret: never commit it. Export `REDIRECTIONIO_PROJECT_KEY`
in your shell (and in a secret of the CI), or add it to `get_compose_environment()`
in `.castor/docker.php`, read from a file ignored by git.

With Symfony, the agent is a proxy: `TRUSTED_PROXIES` (e.g. `private_ranges`)
must cover it, as it covers the router.

Check that a rule applies:

```bash
curl -skI https://<root_domain>/an-old-url | grep -i -e '^location' -e '^x-redirectionio'
```

</details>

### How to add Blackfire.io

<details>

<summary>Read the cookbook</summary>

In order to use Blackfire.io, you should add the following content to the
`docker-compose.yml` file to run the agent:

```yaml
services:
    blackfire:
        image: blackfire/blackfire
        environment:
            BLACKFIRE_SERVER_ID: FIXME
            BLACKFIRE_SERVER_TOKEN: FIXME
            BLACKFIRE_CLIENT_ID: FIXME
            BLACKFIRE_CLIENT_TOKEN: FIXME
        profiles:
            - default

```

Then you'll need `wget`. In
`infrastructure/docker/services/php/Dockerfile`, in stage `base`:

```Dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        wget \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*
```

You can group this command with another one.

Then, **after** installing PHP, you need to install the probe:

```Dockerfile
RUN wget -q -O - https://packages.blackfire.io/gpg.key | gpg --dearmor > /usr/share/keyrings/blackfire.io.gpg \
    && sh -c 'echo "deb [signed-by=/usr/share/keyrings/blackfire.io.gpg] http://packages.blackfire.io/debian any main" > /etc/apt/sources.list.d/blackfire.list' \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        blackfire-php \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/* \
    && sed -i 's#blackfire.agent_socket.*#blackfire.agent_socket=tcp://blackfire:8707#' /etc/php/${PHP_VERSION}/mods-available/blackfire.ini
```

If you want to profile HTTP calls, you need to enable the probe with PHP-FPM.
So in `infrastructure/docker/services/php/Dockerfile`:

```Dockerfile
RUN phpenmod blackfire
```

Here also, You can group this command with another one.

</details>

### How to add Chrome Headless

<details>

<summary>Read the cookbook</summary>

If you want to enable Headless Chrome in your project, run the following command (before `castor init`):

```bash
castor chrome
```

If your project is already initialized, you can manually update the `docker-compose.dev.yml` file:

```yaml
services:
  # ...
  chrome:
    image: ghcr.io/browserless/chromium
    ports:
      - "9222:3000"
```

</details>

### How to add support for crons?

<details>

<summary>Read the cookbook</summary>

In order to set up crontab, you should add a new container:

```Dockerfile
# services/php/Dockerfile

FROM php-base AS cron

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        cron \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*

COPY --link cron/crontab /etc/cron.d/crontab
COPY --link cron/entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]

CMD ["cron", "-f"]
```

And you can add all your crons in the `services/php/crontab` file:
```crontab
* * * * * php -r 'echo time().PHP_EOL;' > /tmp/cron-stdout 2>&1
```

And you can add the following content to the `services/php/entrypoint.sh` file:
```bash
#!/bin/bash
set -e

groupadd -g $USER_ID app
useradd -M -u $USER_ID -g $USER_ID -s /bin/bash app

crontab -u app /etc/cron.d/crontab

# Wrapper for logs
FIFO=/tmp/cron-stdout
rm -f $FIFO
mkfifo $FIFO
chmod 0666 $FIFO
while true; do
  cat /tmp/cron-stdout
done &

exec "$@"
```

Finally, add the following content to the `docker-compose.yml` file:
```yaml
services:
    cron:
        build:
            context: services/php
            target: cron
            cache_from:
                - "type=registry,ref=${REGISTRY:-}/cron:cache"
        # depends_on:
        #     postgres:
        #         condition: service_healthy
        env_file: .env
        environment:
            USER_ID: ${USER_ID}
        volumes:
            - "../..:/var/www:cached"
            - "../../.home:/home/app:cached"
        profiles:
            - default
```

</details>

### How to run workers?

<details>

<summary>Read the cookbook</summary>

In order to set up workers, you should define their services in the `docker-compose.worker.yml` file:

```yaml
services:
    worker_my_worker:
        <<: *worker_base
        command: /var/www/application/my-worker

    worker_date:
        <<: *worker_base
        command: watch -n 1 date
```

</details>

### How to use PHP FPM status page?

<details>

<summary>Read the cookbook</summary>

If you want to use the [PHP FPM status
page](https://www.php.net/manual/en/fpm.status.php) you need to remove a
configuration line in the
`infrastructure/docker/services/php/nginx/conf.d/default.conf` file:

```diff
         # Remove this block if you want to access to PHP FPM monitoring
         # dashboard (on URL: /php-fpm-status). WARNING: on production, you must
         # secure this page (by user IP address, with a password, for example)
         location = /php-fpm-status {
-            deny all;
```

And if your application uses the front controller pattern, and you want to see
the real request URI, you also need to uncomment the following configuration
block:

```diff
-            # # Uncomment if you want to use /php-fpm-status endpoint **with**
-            # # real request URI. It may have some side effects, that's why it's
-            # # commented by default
-            # fastcgi_param SCRIPT_NAME $request_uri;
+            # Uncomment if you want to use /php-fpm-status endpoint **with**
+            # real request URI. It may have some side effects, that's why it's
+            # commented by default
+            fastcgi_param SCRIPT_NAME $request_uri;
```

</details>

### How to pg_activity for monitoring PostgreSQL

<details>

<summary>Read the cookbook</summary>

In order to install pg_activity, you should add the following content to the
`infrastructure/docker/services/postgres/Dockerfile` file:

```Dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        pg-activity \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*
```

Then, you can add the following content to the `castor.php` file:

```php
#[AsTask(description: 'Monitor PostgreSQL', namespace: 'app:db')]
function pg_activity(): void
{
    docker_compose(['exec', 'postgres', 'pg_activity', '-U', 'app');
}
```

Finally you can use the following command:

```
castor app:db:pg-activity
```

</details>

### Docker For Windows support

<details>

<summary>Read the cookbook</summary>

This starter kit is compatible with Docker for Windows, so you can enjoy native Docker experience on Windows. You will have to keep in mind some differences:

- You will be prompted to run the env vars manually if you use PowerShell.
</details>

### How to access a container via hostname from another container

<details>

<summary>Read the cookbook</summary>

Let's say you have a container (`frontend`) that responds to many hostnames:
`app.test`, `api.app.test`, `admin.app.test`. And you have another container
(`builder`) that needs to call the `frontend` with a specific hostname - or with
HTTPS. This is usually the case when you have a functional test suite.

To enable this feature, you need to add `extra_hosts` to the `builder` container
like so:

```yaml
services:
    builder:
        # [...]
        extra_hosts:
            - "app.test:host-gateway"
            - "api.app.test:host-gateway"
            - "admin.app.test:host-gateway"
```

</details>

### How to connect networks of two projects

<details>

<summary>Read the cookbook</summary>

Let's say you have two projects `foo` and `bar`. You want to run both projects a
the same time. And containers from `foo` project should be able to dialog with
`bar` project via public network (host network).

In the `foo` project, you'll need to declare the `bar_default` network in
`docker-compose.yml`:

```yaml
networks:
    bar_default:
        external: true
```

Then, attach it to the the `foo` router:

```yaml
services:
    router:
        networks:
            - default
            - bar_default
```

Finally, you must remove the constraints on the router so it'll be able to
discover containers from another docker compose project:

```diff
--- a/infrastructure/docker/services/router/traefik/traefik.yaml
+++ b/infrastructure/docker/services/router/traefik/traefik.yaml
 providers:
   docker:
     exposedByDefault: false
-    constraints: "Label(`project-name`,`{{ PROJECT_NAME }}`)"
   file:
```

Finally, you must :

1. build the project `foo`
1. build the project `bar`
1.  Create the network `bar_default` (first time only)
    ```
    docker network create bar_default
    ```
1. start the project `foo`
1. start the project `bar`

</details>

### How to use FrankenPHP

<details>

<summary>Read the cookbook</summary>

Migrating to FrankenPHP involves a lot of changes. You can take inspiration from
the following [repostory](https://github.com/lyrixx/async-messenger-mercure)
and specifically [this commit](https://github.com/lyrixx/async-messenger-mercure/commit/9ac8776253f3950a6c57d457b3742923f9e096a7).

</details>

### How to build production images

<details>

<summary>Read the cookbook</summary>

The application can ship as two self-contained Docker images, built from the
"Production stages" of `infrastructure/docker/services/php/Dockerfile`:

* `php`: php-fpm listening on the unix socket `/var/run/php/php-fpm.sock`,
  with the code and the vendors baked in, `APP_ENV=prod`, running as a
  non-root user. It is also the CLI image: database migrations, cron jobs and
  workers run with it;
* `nginx`: the official nginx image, the `public/` directory and the site
  configuration, forwarding PHP requests to that socket.

The application code comes from the `application/` directory
(`application/.dockerignore` lists what must not be baked in). Each build step
(`composer install`, `yarn build` / `npm run build`, AssetMapper compilation,
cache warmup) only runs when the application needs it: adapt the `app-build`
stage to your project.

Both images use the php-fpm and nginx configuration of the dev `frontend`
container (`services/php/php/` and `services/php/nginx/`); what production does
differently is in `services/php/php/mods-available/app-prod.ini`. Everything
else (secrets, database, ...) is provided through environment variables at
runtime.

The `prod` castor context runs the usual tasks on a dedicated compose stack
(`docker-compose.prod.yml`: postgres + the two images, no bind mount, no
router), independent from the development one:

```bash
castor build -c prod       # builds the php and nginx images
castor start -c prod       # starts the stack (and runs the migrations)
# -> http://127.0.0.1:8000 (HTTP_PORT=18000 castor start -c prod to change the port)
castor builder -c prod     # opens a shell in the php image
castor destroy -c prod     # removes the containers and the volumes
```

It uses dummy secrets: to test with real ones, put them in an
`application/.env.prod.local` file (ignored by git, loaded by the php
container).

`castor docker:push --tag=...` also pushes the images themselves (not only
their build cache). On every push to `main` (and on every git tag), the
`.github/workflows/build-push.yml` workflow pushes both images to
`ghcr.io/<repository>/php` and `ghcr.io/<repository>/nginx`, tagged with the
short commit sha, `latest` on `main`, and the tag name when there is one. This
workflow is disabled by default (and in docker-starter itself): set the
`PUSH_PRODUCTION_IMAGES` repository variable to `true` to enable it (Settings >
Secrets and variables > Actions > Variables). To push from your machine (you need to be logged in to the registry, and a buildx
builder able to export a registry cache, e.g. `docker buildx create --use`):

```bash
REGISTRY=ghcr.io/<org>/<repo> castor docker:push -c prod --tag=my-test
```

</details>

### How to use a docker registry to cache images layer

<details>

<summary>Read the cookbook</summary>

You can use a docker registry to cache images layer, it can be useful to speed
up the build process during the CI and local development.

First you need a docker registry, in following examples we will use the GitHub
registry (ghcr.io).

Then add the registry to the context variable of the `castor.php` file:

```php
function create_default_variables(): Context
{
    return [
        // [...]
        'registry' => 'ghcr.io/your-organization/your-project',
    ];
}
```

Once you have the registry, you can push the images to the registry:

```bash
castor docker:push
```

> Pushing image cache from a dev environment to a registry is not recommended,
> as cache may be sensitive to the environment and may not be compatible with
> other environments. It happens, for example, when you add some build args
> depending on your environment. It is recommended to push the cache from the CI
> environment.

This command will generate a bake file with the images to push from the
`cache_from` directive of the `docker-compose.yml` file. If you want to add more
images to push, you can add the `cache_from` directive to them.

```yaml
services:
    my-service:
        build:
            cache_from:
                - "type=registry,ref=${REGISTRY:-}/my-service:cache"
```

#### How to use cached images in a GitHub action

##### Pushing images to the registry from a GitHub action

1. Ensure that the github token have the `write:packages` scope:

```yaml
permissions:
    contents: read
    packages: write
```

2. Install Docker buildx in the github action:

```yaml
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
```

3. Login to the registry:

```yaml
    - name: Log in to registry
      shell: bash
      run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
```

##### Using the cached images in GitHub action

By default images are private in the GitHub registry, you will need to login to
the registry to pull the images:

```yaml
    - name: Log in to registry
      shell: bash
      run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
```

</details>

## Credits

Docker-starter logo was created by [Caneco](https://twitter.com/caneco).

<br><br>
<div align="center">
<a href="https://jolicode.com/"><img src="https://jolicode.com/media/original/oss/footer-github.png?v4" alt="JoliCode is sponsoring this project"></a>
</div>
