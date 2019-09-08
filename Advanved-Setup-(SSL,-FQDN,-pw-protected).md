_Thanks to @Helmi for creating this setup: https://github.com/adriankumpf/teslamate/issues/153_

**What is different to the basic example:**

 - everything sits behind a reverse proxy that also acts as an SSL terminator (Traefik)
 - every custom setting in the compose file is put to an env file
 - everything publicly accessible uses an FQDN (Fully qualified domain name) and automatically acquires a Let's Encrypt certificate.

**Getting Started**

1. Setup your custom stuff in the .env file and put it in the same directory as the docker-compose.yml
2. create a directory called 'acme' in the same directory. this is where your SSL cert information will be stored
3. create a .htpasswd file in your directory containing user and password for the teslamate settings access. You can do it on the web if you don't have apache tools installed (e.g. http://www.htaccesstools.com/htpasswd-generator/)

_docker-compose.yml_
```YAML
version: '3'

networks:
  proxynet:
    driver: bridge
  webgateway:
    external: true

services:
  teslamate:
    image: teslamate/teslamate:latest
    restart: unless-stopped
    depends_on:
      - database
    environment:
      - DATABASE_USER=${TM_DB_USER}
      - DATABASE_PASS=${TM_DB_PASS}
      - DATABASE_NAME=${TM_DB_NAME}
      - DATABASE_HOST=database
      - MQTT_HOST=mosquitto
      - VIRTUAL_HOST=${FQDN_TM}
      - TZ={$TM_TZ}
    networks:
      - proxynet  
    ports:
      - 4000
    cap_drop:
      - all
    labels:
      - 'traefik.enable=true'
      - 'traefik.docker.network=${COMPOSE_PROJECT_NAME}_proxynet' # you need to change pd_ to something else if you use a different stack name when starting
      - 'traefik.port=4000'
      - 'traefik.backend=teslamate'
      - 'traefik.backend.loadbalancer.method=drr'
      - 'traefik.frontend.rule=Host:${FQDN_TM}' # change this to your hostname. That hostname needs to point to your server
      - 'traefik.domain=${FQDN_TM}' # change this to your hostname. That hostname needs to point to your server
      - 'traefik.frontend.auth.basic.usersFile=/auth/.htpasswd'

  database:
    image: postgres:11
    environment:
      - POSTGRES_USER=${TM_DB_USER}
      - POSTGRES_PASSWORD=${TM_DB_PASS}
      - POSTGRES_DB=${TM_DB_NAME}
    volumes:
      - teslamate-db:/var/lib/postgresql/data
    networks:
      - proxynet
    ports:
      - 5432

  grafana:
    image: teslamate/grafana:latest
    environment:
      - DATABASE_USER=${TM_DB_USER}
      - DATABASE_PASS=${TM_DB_PASS}
      - DATABASE_NAME=${TM_DB_NAME}
      - DATABASE_HOST=database
      - GRAFANA_PASSWD=${GRAFANA_PW}
      - GF_SECURITY_ADMIN_USER=${GRAFANA_USER}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PW}
      - GF_AUTH_BASIC_ENABLED=true
      - GF_AUTH_ANONYMOUS_ENABLED=false
      - GF_SERVER_ROOT_URL=https://${FQDN_GRAFANA}
    networks:
      - proxynet
    ports:
      - 3000
    volumes:
      - teslamate-grafana-data:/var/lib/grafana
    labels:
      - 'traefik.enable=true'
      - 'traefik.docker.network=${COMPOSE_PROJECT_NAME}_proxynet' # you need to change pd_ to something else if you use a different stack name when starting
      - 'traefik.port=3000'
      - 'traefik.backend=grafana'
      - 'traefik.backend.loadbalancer.method=drr'
      - 'traefik.frontend.rule=Host:${FQDN_GRAFANA}' # change this to your hostname. That hostname needs to point to your server
      - 'traefik.domain=${FQDN_GRAFANA}' # change this to your hostname. That hostname needs to point to your server

  mosquitto:
    image: eclipse-mosquitto:1.6
    networks:
      - proxynet
    ports:
      - 1883
      - 9001
    volumes:
      - mosquitto-conf:/mosquitto/config
      - mosquitto-data:/mosquitto/data

  proxy:
    image: traefik
    restart: always
    command:
      - '--loglevel=WARN'
      - '--api'
      # - "--entrypoints=Name:http Address::80"
      - '--entrypoints=Name:http Address::80 Redirect.EntryPoint:https'
      - '--entrypoints=Name:https Address::443 TLS'
      - '--defaultentrypoints=http,https'
      - '--acme'
      - '--acme.storage=/etc/acme/acme.json'
      - '--acme.entryPoint=https'
      - '--acme.onHostRule=true'
      - '--acme.httpChallenge'
      - '--acme.httpChallenge.entryPoint=http'
      - '--acme.email=${LETSENCRYPT_EMAIL}'
      ## comment out the next line to request a real certificate
      #- "--acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory" # uncomment this line if you want to test the lets encrypt certificate generation
      - '--docker'
      - '--docker.exposedByDefault=false'
      - '--docker.endpoint=unix:///var/run/docker.sock'
      - '--docker.watch'
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./.htpasswd:/auth/.htpasswd
      - ./acme/:/etc/acme/
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - proxynet
      - webgateway

volumes:
    teslamate-db:
    teslamate-grafana-data:
    mosquitto-conf:
    mosquitto-data:
```

_.env file_
```env
COMPOSE_PROJECT_NAME=tm

LETSENCRYPT_EMAIL=yourperson@lemail.com

TM_DB_USER=yourdbuser
TM_DB_PASS=yourdbpass
TM_DB_NAME=yourdbname
TM_TZ=Europe/Berlin

GRAFANA_USER=youruser
GRAFANA_PW=yoursupersecretpw

FQDN_GRAFANA=your.host.for.grafana.com
FQDN_TM=your.host.for.teslamate.com
```