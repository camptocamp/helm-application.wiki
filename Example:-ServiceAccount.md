Create a Deployment with a ServiceAccount.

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