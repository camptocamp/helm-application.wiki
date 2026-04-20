Welcome to the helm-application wiki!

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
- Be able to create a metadata ConfigMap.

Documentation:
* [[Images]].
* [[Environment variables]].
* [[Affinity]].
* [[Helpers]].

It can create:
* Data:
  * [ConfigMap](https://github.com/camptocamp/helm-application/blob/master/templates/configmap.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-ConfigMap)).
  * [Secret](https://github.com/camptocamp/helm-application/blob/master/templates/secret.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-Secret)).
  * [ConfigMap metadata](https://github.com/camptocamp/helm-application/blob/master/templates/cm_metadata.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-ConfigMap-metadata)).
  * [Secret for Docker container registries](https://github.com/camptocamp/helm-application/blob/master/templates/secret-docker-registry.yaml).
  * [External secret](https://github.com/camptocamp/helm-application/blob/master/templates/external-secret.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-External-secret)).
* Pod:
  * [Deployment](https://github.com/camptocamp/helm-application/blob/master/templates/deployment.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-Deployment)).
  * [CronJob](https://github.com/camptocamp/helm-application/blob/master/templates/cronjob.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-CronJob)).
  * [Job](https://github.com/camptocamp/helm-application/blob/master/templates/job.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-Job)).
  * [StatefulSet](https://github.com/camptocamp/helm-application/blob/master/templates/statefulset.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-StatefulSet)).
  * [PodDisruptionBudget](https://github.com/camptocamp/helm-application/blob/master/templates/pdb.yaml).
  * [HorizontalPodAutoscaler](https://github.com/camptocamp/helm-application/blob/master/templates/hpa.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-HorizontalPodAutoscaler)).
* Network:
  * [Ingress](https://github.com/camptocamp/helm-application/blob/master/templates/ingress.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-Ingress)).
  * [Service](https://github.com/camptocamp/helm-application/blob/master/templates/service.yaml).
* Monitoring:
  * [PodMonitor](https://github.com/camptocamp/helm-application/blob/master/templates/podmonitor.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-PodMonitor)).
  * [Traefik middleware](https://github.com/camptocamp/helm-application/blob/master/templates/traefik-middleware.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-Traefik-middleware)).
* Security:
  * [ServiceAccount](https://github.com/camptocamp/helm-application/blob/master/templates/serviceaccount.yaml) ([Example](https://github.com/camptocamp/helm-application/wiki/Example:-ServiceAccount)).

Examples:
* [Variable substitution](https://github.com/camptocamp/helm-application/wiki/Example:-Variable-substitution).
* [Config container](https://github.com/camptocamp/helm-application/wiki/Example:-Config-container).
* [Apache with monitoring](https://github.com/camptocamp/helm-application/wiki/Example:-Apache-with-monitoring).
* [Internal or external secrets](https://github.com/camptocamp/helm-application/wiki/Example:-Internal-or-external-secrets).

[Reference Documentation](https://github.com/camptocamp/helm-application/blob/master/values.md).