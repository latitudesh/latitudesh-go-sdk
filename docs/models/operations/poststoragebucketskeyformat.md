# PostStorageBucketsKeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
)

value := operations.PostStorageBucketsKeyFormatSimplePrefix
```


## Values

| Name                                                       | Value                                                      |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| `PostStorageBucketsKeyFormatSimplePrefix`                  | SIMPLE_PREFIX                                              |
| `PostStorageBucketsKeyFormatPartitionedPrefixEventTime`    | PARTITIONED_PREFIX_EVENT_TIME                              |
| `PostStorageBucketsKeyFormatPartitionedPrefixDeliveryTime` | PARTITIONED_PREFIX_DELIVERY_TIME                           |