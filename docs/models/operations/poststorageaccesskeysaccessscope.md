# PostStorageAccessKeysAccessScope

`fullaccess` grants access to all of the project's buckets. `limited_access` restricts the key to the buckets listed in `bucket_permissions`.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
)

value := operations.PostStorageAccessKeysAccessScopeFullaccess
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `PostStorageAccessKeysAccessScopeFullaccess`    | fullaccess                                      |
| `PostStorageAccessKeysAccessScopeLimitedAccess` | limited_access                                  |