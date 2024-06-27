
## Helpers present in this Chart

### `application.serviceAccountName`

Create the name of the service account to use.

Parameters:

- `root`: the root object, should be `$`.

Used values:

- [`serviceAccount`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/serviceAccount) from the values root (`$.Values`).

### `application.podConfig`

Create the pod configuration.

Parameters:

- `root`: the root object, should be `$`.
- `service`: the service object.
- `affinitySelector`: the affinity selector (optional).

Used values:

- [`image`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/globalImage) from the global values (`$.Values.global`).
- [`podSecurityContext`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/podSecurityContext) from the values root (`$.Values`).
- [`nodeSelector`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/nodeSelector) from the service object.
- [`affinity`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/affinity) from the service object.
- [`tolerations`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/tolerations) from the values root (`$.Values`).

Used Functions:

- `application.serviceAccountName`

### `application.containerConfig`

Create the container configuration.

Parameters:

- `root`: the root object, should be `$`.
- `container`: the container definition.

Used values:

- [`securityContext`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/securityContext) from the values root (`$.Values`).
- [`image`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/image) from the container object.
- [`image`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/globalImage) from the global values (`$.Values.global`).
- [`env`](https://github.com/camptocamp/helm-common/blob/master/values.md#definitions/env) from the container object.
- [`configMapNameOverride`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/configMapNameOverride) from the global values (`$.Values.global`).
- [`resources`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/resources) from the container object.

Used functions:

- `common.oneEnv`

### `application.podMetadata`

Create the metadata for the Pod.

Parameters:

- `service`: the service object.

Used values:

- [`podLabels`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/podLabels) from the service object.
- [`podAnnotations`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/podAnnotations) from the service object.

Used functions:

- `common.selectorLabels`

### `application.oneEnv`

Create one environment variable.

Parameters:

- `root`: the root object, should be `$`.
- `name`: the name of the environment variable.
- `value`: the definition of the [environment variable](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/env).
- [`configMapNameOverride`](https://github.com/camptocamp/helm-custom-pod/blob/master/values.md#definitions/configMapNameOverride): the name override of the ConfigMap to use.

Used functions:

- `common.fullname`
