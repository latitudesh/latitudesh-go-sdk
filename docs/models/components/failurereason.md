# FailureReason

Why the endpoint is `degraded` or `failed`

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
)

value := components.FailureReasonRetriesExhausted

// Open enum: custom values can be created with a direct type cast
custom := components.FailureReason("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `FailureReasonRetriesExhausted` | retries_exhausted               |
| `FailureReasonNoGpuSizing`      | no_gpu_sizing                   |
| `FailureReasonReplicaLost`      | replica_lost                    |
| `FailureReasonNoCapacity`       | no_capacity                     |
| `FailureReasonModelUnavailable` | model_unavailable               |