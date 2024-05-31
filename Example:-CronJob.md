Create an elementary CronJob.

```yaml
services:
  cronjob1:
    type: CronJob
    containers:
      container1:
        image:
          repository: camptocamp/image
          tag: latest
```