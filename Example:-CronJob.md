Create an elementary CronJob.

```yaml
services:
  cronjob1:
    enabled: true
    type: CronJob
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
```