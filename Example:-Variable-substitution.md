Create a Container with an environment variable built from a ConfigMap attribute.

```yaml
configMaps:
  content:
    data1: value1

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
            type: configMap
            name: self
            key: data1
          USED_ENV:
            value: prefix-$(env1)-postfix
            order: 1
```