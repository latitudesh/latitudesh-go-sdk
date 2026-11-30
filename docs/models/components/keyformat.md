# KeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
)

value := components.KeyFormatSimplePrefix
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `KeyFormatSimplePrefix`                  | SIMPLE_PREFIX                            |
| `KeyFormatPartitionedPrefixEventTime`    | PARTITIONED_PREFIX_EVENT_TIME            |
| `KeyFormatPartitionedPrefixDeliveryTime` | PARTITIONED_PREFIX_DELIVERY_TIME         |