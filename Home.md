Welcome to the helm-custom-pod wiki!

This project will offer everything needed to host a simple application in Kubernetes.

It can create:
* Data:
  * [ConfigMap](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/configmap.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ConfigMap))
  * [Secret](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-secret))
  * [ConfigMap metadata](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cm_metadata.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ConfigMap-metadata))
  * [Secret for Docker container registries](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret-docker-registry.yaml)
* Pod:
  * [Deployment](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/deployment.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Deployment))
  * [CronJob](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cronjob.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-CronJob))
  * [Job](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/job.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Job))
  * [StatefulSet](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/statefulset.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-StatefulSet))
  * [PodDisruptionBudget](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/pdb.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-PodDisruptionBudget))
* Network:
  * [Ingress](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/ingress.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Ingress))
  * [Service](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/service.yaml)
* Monitoring:
  * [PodMonitor](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/podmonitor.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-PodMonitor))
* Security:
  * [ServiceAccount](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/serviceaccount.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ServiceAccount))

Examples:
* [Apache with monitoring](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Apache-with-monitoring)
* [Config container](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-config-container)

[Reference Documentation](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md).