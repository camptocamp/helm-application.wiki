Create an elementary Deployment.

```yaml
serviceAccount:
  create: true
  name: serviceaccount1

services:
  deployment1:
    enabled: true
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
```