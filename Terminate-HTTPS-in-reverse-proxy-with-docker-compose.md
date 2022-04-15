A common use-case is to terminate the https in a reverse proxy instead of directly in the webservice. Then sys-API can be configured to not handle https.

First, remove `https` section from server in _configuration.yml_:

```yaml
server:
  maxThreads: 100
  minThreads: 1
  maxQueuedRequests: 100
  idleThreadTimeout: 1 minute
  rootPath: /api/
  adminContextPath: /admin
  applicationContextPath: /
  applicationConnectors:
    - type: http
      port: 8080
#   - type: https
#     port: 8443
#     keyStorePath: data/keystorewww.jks
#     keyStorePassword: sys-api
#     certAlias: sys-api-key
#     validateCerts: false
#     validatePeers: false
```

Then, disable self-signed certificate generation:

```yaml
selfSignedCertificates:
  enabled: false
  populateCN: true
  populateSAN: true
```

An example docker-compose.yml with [traefik](https://github.com/traefik/traefik)

```yaml
version: "3"

services:

  sys-api:
    command:
      - server
      - /config/configuration.yml
    container_name: sys-api
    entrypoint:
      - java
      - -cp
      - /resources:/classes:/libs/*
      - com.krillsson.sysapi.SysAPIApplication
    environment:
      - PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
      - LANGUAGE=en_US:en
      - LC_ALL=en_US.UTF-8
      - JAVA_HOME=/opt/java/openjdk
      - JAVA_VERSION=jdk8u322-b06
      - LANG=en_US.UTF-8
    image: krillsson/sys-api:latest
    pid: "host"
    volumes:
      - ./data:/data
      - ./config:/config
      - /var/run/docker.sock:/var/run/docker.sock
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.sysapi.entrypoints=websecure"
      - "traefik.http.routers.sysapi.rule=Host(`<your-domain-name>`)"
      - "traefik.http.routers.sysapi.tls.certresolver=lets-encr"
      - "traefik.http.services.sysapi.loadbalancer.server.port=8080"
    restart: always

networks:
  default:
    external:
      name: <your-traefik-net>
```

replace:
- `<your-domain-name>` with your subdomains
-  `<your-traefik-net>` with the name of your traefik installation