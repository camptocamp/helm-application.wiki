Create an elementary StatefulSet.

```yaml
services:
  statefulset1:
    type: StatefulSet
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
```