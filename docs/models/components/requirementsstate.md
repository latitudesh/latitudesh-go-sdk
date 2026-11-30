# RequirementsState

draft while they're being prepared; awaiting_signature to review, change and sign; signed once an owner or administrator signs. Signed requirements are locked: changing them or their node groups answers 409 REQUIREMENTS_SIGNED until your Latitude.sh contact reopens them.

## Example Usage

```go
import (
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
)

value := components.RequirementsStateDraft
```


## Values

| Name                                 | Value                                |
| ------------------------------------ | ------------------------------------ |
| `RequirementsStateDraft`             | draft                                |
| `RequirementsStateAwaitingSignature` | awaiting_signature                   |
| `RequirementsStateSigned`            | signed                               |