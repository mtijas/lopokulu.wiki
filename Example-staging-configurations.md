## Files

### docker-compose.yaml:

This works directly as a Portainer Stack but might be used as a stand alone staging deployment as well.

```
version: "3.9"

services:
  lopokuluapp:
    image: mtijas/lopokulu:development
    environment:
      - DEBUG
      - POSTGRES_DB
      - POSTGRES_PORT
      - POSTGRES_HOST
      - POSTGRES_PASSWORD
      - POSTGRES_USER
      - SECRET_KEY
      - ALLOWED_HOSTS
    depends_on:
      - postgres
    volumes:
      - staticfiles:/lopokulu/static/
    restart: unless-stopped

  postgres:
    image: postgres:latest
    volumes:
      - psql-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB
      - POSTGRES_PORT
      - POSTGRES_HOST
      - POSTGRES_PASSWORD
      - POSTGRES_USER
      - PGDATA
    restart: unless-stopped

  web:
    image: nginx:latest
    volumes:
      - nginx_templates:/etc/nginx/templates
      - staticfiles:/srv/www/assets
    ports:
      - <public_ip>:8100:80
    depends_on:
      - lopokuluapp
    environment:
      - NGINX_PORT
      - NGINX_HOST
    restart: unless-stopped

volumes:
  psql-data:
  staticfiles:
  nginx_templates:
```

### default.conf.template

This file should be placed inside the _nginx\_templates_ volume.

**CONSIDER HARDENING FOR PRODUCTION**

```
upstream lopokulu_upstream_wsgi {
    server lopokuluapp:8000 fail_timeout=0;
}

server {
  listen ${NGINX_PORT};

  location /static {
    autoindex on;
    alias /srv/www/assets/;
  }

  location / {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;

    if (!-f $request_filename) {
      proxy_pass http://lopokulu_upstream_wsgi;
    }
  }
}
```

## Environment variables

**DO NOT USE THESE EXACT VALUES IN PRODUCTION**

```
DEBUG=True
ADMINER_DEFAULT_SERVER=postgres
POSTGRES_USER=lopokulu
POSTGRES_DB=lopokulu
POSTGRES_PASSWORD=lopokulu
POSTGRES_PORT=5432
POSTGRES_HOST=postgres
PGDATA=/var/lib/postgresql/data/pgdata
SECRET_KEY='django-insecure-!0#jh@%9*oz=b1^&!3khm6-5g)x2o2g89xr#i5-f0!jns&xbma'
NGINX_HOST=localhost
NGINX_PORT=80
ALLOWED_HOSTS=localhost,127.0.0.1
```

## Running and stopping

Let’s say you have the folder structure described at the top and are in the directory `lopokulu-devtest`.

**Run**: `$ docker-compose up -d`

**Migrate**: `$ docker exec -it lopokulu-devtest_lopokuluapp_1 python3 src/manage.py migrate`

**Test in browser**: `http://localhost:8080/`

Note that the database is empty with no initial user, so you will only get the login page unless you run the Django `createsuperuser` first.

**Stop**: `$ docker-compose down`

## Upgrading

**Pull** the new image: `$ docker pull mtijas/lopokulu:development`

**Stop** containers: `$ docker-compose down`

**Remove static files** volume: `$ docker volume rm <container_prefix>_staticfiles`

_This is needed to get the newest static files from the new image since existing volumes will not get pre-populated with container data at start of a container._

**Start** containers: `$ docker-compose up`