# Laravel Postgres Docker

## Usage

To get started, make sure you have [Docker installed](https://docs.docker.com/docker-for-mac/install/) on your system, and then clone this repo.

Next, navigate in your terminal to the directory you cloned this. 
create a self-signed certificate for the nginx-server (only for development, for production use a real certificate)

```
mkdir ./ssl/certs
```

```
mkdir ./ssl/private
```

```
Get-ChildItem -Path "C:\Program Files", "C:\Program Files (x86)" -Filter "openssl.exe" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
```

```
$env:PATH += ";C:\Program Files\Git\usr\bin"
```

```
openssl version
```

```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./ssl/private/localhost.key -out ./ssl/certs/localhost.crt -config ./ssl/localhost.conf
```

To get started:

Clone your project or copy all of the files directly into this src directory.

To install a brand new Laravel project by running:

```
docker compose run --rm  --user $(1000 -u):$(1000 -g) composer create-project template
```

Development env:

```
docker compose --env-file src/.env down --remove-orphans;docker compose --env-file src/.env down -v;docker compose -f docker-compose.yml -f docker-compose-dev.yml --env-file src/.env up -d --build
```

Production env:

```
docker compose --env-file src/.env down --remove-orphans;docker compose --env-file src/.env down -v;docker compose -f docker-compose.yml --env-file src/.env up -d --build
```

```
docker compose --env-file src/.env run --remove-orphans --rm composer install
```

```
docker compose --env-file src/.env run --remove-orphans --rm artisan migrate
```

add dev command in `package.json`:

```json
"scripts": {
  "dev": "vite --host 0.0.0.0",
  "build": "vite build"
},
```

install your dependencies 

```
docker compose --env-file src/.env run --remove-orphans --rm npm install
```

Start the dev server:

```
docker compose --env-file src/.env run --remove-orphans --rm npm run dev
```

Production env:

```
docker compose --env-file src/.env run --remove-orphans --rm npm run build
```

https://localhost/
  
The following are built for our web server, with their exposed ports detailed:

-   **portainer** - `:9090`
-   **nginx** - `:443`
-   **postgres** - `:5432`
-   **php** - `:9000`
-   **redis** - `:6379`
-   **adminer** - `:8080`
-   **pgadmin** - `:8090`

## Docker exec container

Access container as interactive shell and see output:

```
docker exec -it <container id> sh
```

Tip: You may use /bin/bash or just bash so after installing bash, you should inspect your image to understand CMD part and change current
option to whatever you want. For this purpose run:

```
docker inspect [imageID]
```

## Makefile

There is a `makefile` which can help you to run every docker or artisan command easily. If you're not familiar with [GNU Makefile](https://www.gnu.org/software/make/manual/make.html) it's ok and you can still use this repository (even you can delete `makefile`), but with `makefile` you can manage different commands easier and better! Before using a `makefile` just install it from [GNU Makefile](https://www.gnu.org/software/make/manual/make.html) and run `make` command in repository root directory and you will see a help result to use it. some of `make` command example to simplify workflow:

```
# run docker compose up -d
make up

# run docker compose down --volumes
make down-volumes

# run php artisan make:contoller
make contoller

# run php artisan make:resource
make resource

# run migrations
make migrate

# run tinker
make tinker

# run artisan commands
make art db:seed

# and more.. 
```
