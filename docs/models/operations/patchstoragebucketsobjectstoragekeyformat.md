# PatchStorageBucketsObjectStorageKeyFormat

Format of the log object keys. Defaults to SIMPLE_PREFIX.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
)

value := operations.PatchStorageBucketsObjectStorageKeyFormatSimplePrefix
```


## Values

| Name                                                                     | Value                                                                    |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `PatchStorageBucketsObjectStorageKeyFormatSimplePrefix`                  | SIMPLE_PREFIX                                                            |
| `PatchStorageBucketsObjectStorageKeyFormatPartitionedPrefixEventTime`    | PARTITIONED_PREFIX_EVENT_TIME                                            |
| `PatchStorageBucketsObjectStorageKeyFormatPartitionedPrefixDeliveryTime` | PARTITIONED_PREFIX_DELIVERY_TIME                                         |