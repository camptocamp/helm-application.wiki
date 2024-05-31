Welcome to the helm-custom-pod wiki!

This project will offer everything needed to host a simple application in Kubernetes.

It can create:
* Data:
  * [ConfigMap](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/configmap.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ConfigMap))
  * [Secret](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret.yaml)
  * [ConfigMap metadata](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cm_metadata.yaml)
  * [Secret for Docker container registries](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret-docker-registry.yaml)
* Pod:
  * [Deployment](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/deployment.yaml)
  * [CronJob](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cronjob.yaml)
  * [Job](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/job.yaml)
  * [StatefulSet](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/statefulset.yaml)
  * [PodDisruptionBudget](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/pdb.yaml)
* Network:
  * [Ingress](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/ingress.yaml)
  * [Service](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/service.yaml)
* Monitoring:
  * [PodMonitor](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/podmonitor.yaml)
* Security:
  * [ServiceAccount](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/serviceaccount.yaml)

Examples:
* [Apache with monitoring](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Apache-with-monitoring)
* [Config container](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-config-container)

[Reference Documentation](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md).