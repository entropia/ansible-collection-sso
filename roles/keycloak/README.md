# `entropia.sso.keycloak` ansible role
Builds and installs keycloak using docker

## Providers

`keycloak_providers` lists the jars to build into the image. Other files in the
build's providers directory are removed.

```yaml
keycloak_providers:
  - name: keycloak-select-username.jar
    url: https://github.com/entropia/keycloak-select-username/releases/download/v26.8.4-r0/keycloak-select-username.jar
    checksum: sha256:...
```
