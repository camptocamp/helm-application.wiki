> [!NOTE] 
> Requires version 2.4

> [!NOTE] 
> Non stadard Kubernetes object, requires [external secret](https://external-secrets.io/) operator.

Create a Secret from a secret store with one value and use it in a container as an environment variable.

```yaml
externalSecret:
  my-secret:
    secretStoreRef:
      name: my-secret-store
      kind: SecretStore
    data:
      secret1:
        remoteRef:
          key: my-secret1

services:
  deployment1:
    enabled: true
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
        env:
          env1:
            type: secret
            name: self-external-secret-my-secret
            key: secret1
```

Docker registries from external secrets:
```yaml
dockerregistry:
  external: true
  content:
    docker.io:
      email: docker-hub@camptocamp.com
      username: c2cgisbot
      password: '1234'
      url: docker.io
    ghcr.io:
      externalEmail: ghcr-email
      externalUsername: ghcr-username
      externalPassword: ghcr-password
      externalUrl: ghcr-url
```
The `docker.io` is directly provided, `ghcr.io` throw the external secret, all combinations are allowed.