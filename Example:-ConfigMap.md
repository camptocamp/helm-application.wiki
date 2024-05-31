Create a ConfigMap with one value and use it in a container as an environment variable.

```yaml
configMaps:
  content:
    data1: value1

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
            name: self-metadata
            key: data1
```