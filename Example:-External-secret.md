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
            name: self-external-my-secret
            key: secret1
```