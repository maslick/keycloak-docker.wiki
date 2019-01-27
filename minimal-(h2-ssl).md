```
version: '3'

services:
    keycloak:
        image: my_keycloak_image:4.8.3.Final
        restart: on-failure
        environment:
            - KEYCLOAK_USER=admin
            - KEYCLOAK_PASSWORD=admin
            - ROOT_LOGLEVEL=INFO
        ports:
            - "8080:8080"
            - "443:8443"
```