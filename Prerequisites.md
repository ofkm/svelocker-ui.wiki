# Prerequisites 

The main requirement to use Svelocker is a distribution/registry conatiner setup.

Note that you need to add the below env variables to the `Registry` container. 

```env
REGISTRY_HTTP_HEADERS_Access-Control-Allow-Origin: '[https://svelocker.example.com]'
REGISTRY_HTTP_HEADERS_Access-Control-Allow-Methods: '[HEAD,GET,OPTIONS,DELETE]'
REGISTRY_HTTP_HEADERS_Access-Control-Allow-Credentials: '[true]'
REGISTRY_HTTP_HEADERS_Access-Control-Allow-Headers: '[Authorization,Accept,Cache-Control]'
REGISTRY_HTTP_HEADERS_Access-Control-Expose-Headers: '[Docker-Content-Digest]'
```

Below is a full example of a registry container compose file:

```yaml
services:
  registry:
    image: registry:2
    container_name: registry
    environment:
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Origin: '[https://svelocker.example.com]'
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Methods: '[HEAD,GET,OPTIONS,DELETE]'
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Credentials: '[true]'
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Headers: '[Authorization,Accept,Cache-Control]'
      REGISTRY_HTTP_HEADERS_Access-Control-Expose-Headers: '[Docker-Content-Digest]'
    ports:
      - 5000:5000
    volumes:
      # Mount the password file
      - /opt/docker/registry/registry.password:/auth/registry.password
      # Mount the data directory
      - /opt/docker/registry/data:/data
      - /opt/docker/registry/config.yml:/etc/docker/registry/config.yml
      - /opt/docker/registry/config.yml:/etc/distribution/config.yml
      - /opt/docker/registry/ssl:/certs
```