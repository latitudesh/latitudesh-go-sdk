# ObjectStorageUpdatePayloadKeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
)

value := components.ObjectStorageUpdatePayloadKeyFormatSimplePrefix
```


## Values

| Name                                                               | Value                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `ObjectStorageUpdatePayloadKeyFormatSimplePrefix`                  | SIMPLE_PREFIX                                                      |
| `ObjectStorageUpdatePayloadKeyFormatPartitionedPrefixEventTime`    | PARTITIONED_PREFIX_EVENT_TIME                                      |
| `ObjectStorageUpdatePayloadKeyFormatPartitionedPrefixDeliveryTime` | PARTITIONED_PREFIX_DELIVERY_TIME                                   |