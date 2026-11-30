# KubernetesClusterCreateResponseAttributes


## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `Name`                                                 | `string`                                               | :heavy_check_mark:                                     | The cluster name                                       |
| `Status`                                               | `string`                                               | :heavy_check_mark:                                     | The cluster status (always 'provisioning' on creation) |
| `ControlPlaneEndpoint`                                 | `*string`                                              | :heavy_minus_sign:                                     | The URL endpoint for the Kubernetes API server         |