> [!NOTE] 
> Requires version 2.4

Create a Secret from a secret store with one value and use it in a container as an environment variable.

```yaml
externalSecret:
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
            name: self-external
            key: secret1
```