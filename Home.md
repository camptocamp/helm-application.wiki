Welcome to the helm-custom-pod wiki!

This project will offer everything needed to host a simple application in Kubernetes, just by writing value files.

The advantage of value files is that's easy to chain them, for example, to have a big common part between integration and production.

This HELM chart is as near as possible to the original Kubernetes files, the major things he does are:

- Transform some list into dict to be able to override them.
- Specific env definition to be able to override them.
- Specific image definition to be able to pin an image to a hash and have the tag in the metadata ConfigMap.
- Add the following standard labels to all the components:
  - `app.kubernetes.io/name`
  - `app.kubernetes.io/instance`
  - `app.kubernetes.io/component`
  - `helm.sh/chart`
  - `app.kubernetes.io/version`
  - `app.kubernetes.io/managed-by`
- Link the components using the standard following labels:
  - `app.kubernetes.io/name`
  - `app.kubernetes.io/instance`
  - `app.kubernetes.io/component`
- Use the name `self`, `self-metadata` or `self-external` on Secret/ConfigMap selector (env and volumes) to select internal Secret/ConfigMap,  ConfigMap metadata and respectively secret from external store.
- Automatically used configured Docker registries Secret configuration.
- Be able to create a metadata ConfigMap with:
  - `CHART_NAME` with the chert name
  - `RELEASE_NAME` with the release name
  - `RELEASE_NAMESPACE` with the namespace
  - `WEB_HOST` with the host of the first ingress
  - `SERVICE_<SERCICE>_NAME` with the service name
  - `SERVICE_<SERVICE>_CONTAINER_<CONTAINER>_IMAGE_TAG` with the tag of the service container image.

Documentation:
* [[Images]].
* [[Environment variables]].
* [[Affinity]].
* [[Helpers]].

It can create:
* Data:
  * [ConfigMap](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/configmap.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ConfigMap)).
  * [Secret](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Secret)).
  * [ConfigMap metadata](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cm_metadata.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ConfigMap-metadata)).
  * [Secret for Docker container registries](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/secret-docker-registry.yaml).
  * [External secret](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/external-secret.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-External-secret)).
* Pod:
  * [Deployment](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/deployment.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Deployment)).
  * [CronJob](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/cronjob.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-CronJob)).
  * [Job](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/job.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Job)).
  * [StatefulSet](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/statefulset.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-StatefulSet)).
  * [PodDisruptionBudget](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/pdb.yaml).
* Network:
  * [Ingress](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/ingress.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Ingress)).
  * [Service](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/service.yaml).
* Monitoring:
  * [PodMonitor](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/podmonitor.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-PodMonitor)).
* Security:
  * [ServiceAccount](https://github.com/camptocamp/helm-custom-pod/blob/master/templates/serviceaccount.yaml) ([Example](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-ServiceAccount)).

Examples:
* [Variable substitution](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Variable-substitution).
* [Config container](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Config-container).
* [Apache with monitoring](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Apache-with-monitoring).
* [Internal or external secrets](https://github.com/camptocamp/helm-custom-pod/wiki/Example:-Internal-or-external-secrets).

[Reference Documentation](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md).