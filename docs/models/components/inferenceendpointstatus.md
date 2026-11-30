# InferenceEndpointStatus

Where the endpoint is in its lifecycle

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
)

value := components.InferenceEndpointStatusProvisioning

// Open enum: custom values can be created with a direct type cast
custom := components.InferenceEndpointStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `InferenceEndpointStatusProvisioning` | provisioning                          |
| `InferenceEndpointStatusRunning`      | running                               |
| `InferenceEndpointStatusDegraded`     | degraded                              |
| `InferenceEndpointStatusFailed`       | failed                                |