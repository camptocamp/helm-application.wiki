Create a Secret with one value and use it in a container as an environment variable.

```yaml
secrets:
  content:
    secret1: value1

services:
  deployment1:
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
        env:
          env1:
            type: configMap
            name: self-secret
            key: secret1
```