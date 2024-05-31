Create an elementary Job.

```yaml
services:
  job1:
    enabled: true
    type: Job
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
```