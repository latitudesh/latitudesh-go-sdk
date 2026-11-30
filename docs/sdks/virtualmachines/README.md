# VirtualMachines

## Overview

### Available Operations

* [Create](#create) - Create VM
* [List](#list) - List VMs
* [Get](#get) - Retrieve VM
* [Delete](#delete) - Destroy VM
* [UpdateVirtualMachine](#updatevirtualmachine) - Update VM
* [CreateVirtualMachineAction](#createvirtualmachineaction) - Run VM power action
* [ShowVirtualMachineMetrics](#showvirtualmachinemetrics) - Retrieve VM metrics
* [ListVirtualMachineNetworkAttachments](#listvirtualmachinenetworkattachments) - List VM network attachments
* [CreateVirtualMachineNetworkAttachment](#createvirtualmachinenetworkattachment) - Attach a network to a VM
* [DestroyVirtualMachineNetworkAttachment](#destroyvirtualmachinenetworkattachment) - Detach a network from a VM
* [LockVirtualMachine](#lockvirtualmachine) - Lock virtual machine
* [UnlockVirtualMachine](#unlockvirtualmachine) - Unlock virtual machine

## Create

Creates a new Virtual Machine.


### Example Usage: Conflict

<!-- UsageSnippet language="go" operationID="create-virtual-machine" method="post" path="/virtual_machines" example="Conflict" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Create(ctx, components.VirtualMachinePayload{
        Data: &components.VirtualMachinePayloadData{
            Type: components.VirtualMachinePayloadTypeVirtualMachines.ToPointer(),
            Attributes: &components.VirtualMachinePayloadAttributes{
                Name: latitudeshgosdk.Pointer("my-new-vm"),
                Project: latitudeshgosdk.Pointer("intelligent-paper-table"),
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```
### Example Usage: Created

<!-- UsageSnippet language="go" operationID="create-virtual-machine" method="post" path="/virtual_machines" example="Created" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Create(ctx, components.VirtualMachinePayload{
        Data: &components.VirtualMachinePayloadData{
            Type: components.VirtualMachinePayloadTypeVirtualMachines.ToPointer(),
            Attributes: &components.VirtualMachinePayloadAttributes{
                Name: latitudeshgosdk.Pointer("my-new-vm"),
                Billing: components.VirtualMachinePayloadBillingMonthly.ToPointer(),
                Project: latitudeshgosdk.Pointer("lightweight-leather-lamp"),
            },
        },
    }, latitudeshgosdk.Pointer("e7229f39-2fae-455f-913f-fb987ca14af5"))
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```
### Example Usage: CreatedWithOS

<!-- UsageSnippet language="go" operationID="create-virtual-machine" method="post" path="/virtual_machines" example="CreatedWithOS" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Create(ctx, components.VirtualMachinePayload{
        Data: &components.VirtualMachinePayloadData{
            Type: components.VirtualMachinePayloadTypeVirtualMachines.ToPointer(),
            Attributes: &components.VirtualMachinePayloadAttributes{
                Name: latitudeshgosdk.Pointer("my-new-vm"),
                Billing: components.VirtualMachinePayloadBillingMonthly.ToPointer(),
                Project: latitudeshgosdk.Pointer("lightweight-leather-lamp"),
                OperatingSystem: latitudeshgosdk.Pointer("ubuntu_24_04_x64_lts"),
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```
### Example Usage: CreatedWithUserData

<!-- UsageSnippet language="go" operationID="create-virtual-machine" method="post" path="/virtual_machines" example="CreatedWithUserData" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Create(ctx, components.VirtualMachinePayload{
        Data: &components.VirtualMachinePayloadData{
            Type: components.VirtualMachinePayloadTypeVirtualMachines.ToPointer(),
            Attributes: &components.VirtualMachinePayloadAttributes{
                Name: latitudeshgosdk.Pointer("my-new-vm"),
                Billing: components.VirtualMachinePayloadBillingMonthly.ToPointer(),
                Project: latitudeshgosdk.Pointer("lightweight-leather-lamp"),
                UserData: latitudeshgosdk.Pointer(components.CreateVirtualMachinePayloadUserDataStr(
                    "ud_abc123",
                )),
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```
### Example Usage: Unprocessable Entity

<!-- UsageSnippet language="go" operationID="create-virtual-machine" method="post" path="/virtual_machines" example="Unprocessable Entity" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Create(ctx, components.VirtualMachinePayload{
        Data: &components.VirtualMachinePayloadData{
            Type: components.VirtualMachinePayloadTypeVirtualMachines.ToPointer(),
            Attributes: &components.VirtualMachinePayloadAttributes{
                Name: latitudeshgosdk.Pointer("My new-vm"),
                Project: latitudeshgosdk.Pointer("mediocre-wool-knife"),
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `virtualMachinePayload`                                                              | [components.VirtualMachinePayload](../../models/components/virtualmachinepayload.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `xCorrelationID`                                                                     | `*string`                                                                            | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `opts`                                                                               | [][operations.Option](../../models/operations/option.md)                             | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.CreateVirtualMachineResponse](../../models/operations/createvirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## List

Show all Team's Virtual Machines.


### Example Usage

<!-- UsageSnippet language="go" operationID="index-virtual-machine" method="get" path="/virtual_machines" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.List(ctx, operations.IndexVirtualMachineRequest{
        ExtraFieldsVirtualMachines: latitudeshgosdk.Pointer("credentials"),
        XCorrelationID: latitudeshgosdk.Pointer("0ce993a3-3aa8-44b7-9d33-403f64424d82"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachines != nil {
        for {
            // handle items

            res, err = res.Next()

            if err != nil {
                // handle error
            }

            if res == nil {
                break
            }
        }
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.IndexVirtualMachineRequest](../../models/operations/indexvirtualmachinerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../models/operations/option.md)                                       | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.IndexVirtualMachineResponse](../../models/operations/indexvirtualmachineresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 400                      | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## Get

Show a Virtual Machine.


### Example Usage

<!-- UsageSnippet language="go" operationID="show-virtual-machine" method="get" path="/virtual_machines/{virtual_machine_id}" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Get(ctx, "vm_7vYAZqGBdMQ94", latitudeshgosdk.Pointer("credentials"))
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                         | Type                                                                                                                                                                              | Required                                                                                                                                                                          | Description                                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                             | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                             | :heavy_check_mark:                                                                                                                                                                | The context to use for the request.                                                                                                                                               |
| `virtualMachineID`                                                                                                                                                                | `string`                                                                                                                                                                          | :heavy_check_mark:                                                                                                                                                                | N/A                                                                                                                                                                               |
| `extraFieldsVirtualMachines`                                                                                                                                                      | `*string`                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                | Comma-separated extra attributes that are lazy-loaded. Supported values: `credentials`, `pending_restart`. Example: `extra_fields[virtual_machines]=credentials,pending_restart`. |
| `opts`                                                                                                                                                                            | [][operations.Option](../../models/operations/option.md)                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                | The options for this request.                                                                                                                                                     |

### Response

**[*operations.ShowVirtualMachineResponse](../../models/operations/showvirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## Delete

Destroys a Virtual Machine.


### Example Usage

<!-- UsageSnippet language="go" operationID="destroy-virtual-machine" method="delete" path="/virtual_machines/{virtual_machine_id}" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.Delete(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.DestroyVirtualMachineResponse](../../models/operations/destroyvirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## UpdateVirtualMachine

Updates a Virtual Machine: its display name (hostname), tags or billing cycle (200), or, sent on its
own, its `plan` for a vertical upgrade (202).


### Example Usage: OK

<!-- UsageSnippet language="go" operationID="update-virtual-machine" method="patch" path="/virtual_machines/{virtual_machine_id}" example="OK" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.UpdateVirtualMachine(ctx, "<id>", components.VirtualMachineUpdatePayload{
        Data: components.VirtualMachineUpdatePayloadData{
            Type: components.VirtualMachineUpdatePayloadTypeVirtualMachines,
            Attributes: components.VirtualMachineUpdatePayloadAttributes{},
        },
    }, latitudeshgosdk.Pointer("ca5c35c5-926e-4318-945c-78e2e44be964"))
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```
### Example Usage: Success

<!-- UsageSnippet language="go" operationID="update-virtual-machine" method="patch" path="/virtual_machines/{virtual_machine_id}" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.UpdateVirtualMachine(ctx, "vm_7vYAZqGBdMQ94", components.VirtualMachineUpdatePayload{
        Data: components.VirtualMachineUpdatePayloadData{
            Type: components.VirtualMachineUpdatePayloadTypeVirtualMachines,
            ID: latitudeshgosdk.Pointer("vm_7vYAZqGBdMQ94"),
            Attributes: components.VirtualMachineUpdatePayloadAttributes{
                Name: latitudeshgosdk.Pointer("my-updated-vm"),
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `virtualMachineID`                                                                               | `string`                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `virtualMachineUpdatePayload`                                                                    | [components.VirtualMachineUpdatePayload](../../models/components/virtualmachineupdatepayload.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `xCorrelationID`                                                                                 | `*string`                                                                                        | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `opts`                                                                                           | [][operations.Option](../../models/operations/option.md)                                         | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.UpdateVirtualMachineResponse](../../models/operations/updatevirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## CreateVirtualMachineAction

Performs a power action on a given virtual machine:
- `power_on` - Starts the virtual machine
- `power_off` - Stops the virtual machine
- `reboot` - Restarts the virtual machine

`power_on` is never blocked. A `power_off` or `reboot` returns `409 Conflict` when a backup is in progress for the virtual machine.


### Example Usage: BackupInProgress

<!-- UsageSnippet language="go" operationID="create-virtual-machine-action" method="post" path="/virtual_machines/{virtual_machine_id}/actions" example="BackupInProgress" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.CreateVirtualMachineAction(ctx, "<id>", operations.CreateVirtualMachineActionVirtualMachinesRequestBody{
        ID: "<id>",
        Type: operations.CreateVirtualMachineActionVirtualMachinesTypeVirtualMachines,
        Attributes: operations.CreateVirtualMachineActionVirtualMachinesAttributes{
            Action: operations.CreateVirtualMachineActionVirtualMachinesActionReboot,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```
### Example Usage: Created

<!-- UsageSnippet language="go" operationID="create-virtual-machine-action" method="post" path="/virtual_machines/{virtual_machine_id}/actions" example="Created" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.CreateVirtualMachineAction(ctx, "vm_5LA73qkjdaJ2o", operations.CreateVirtualMachineActionVirtualMachinesRequestBody{
        ID: "vm_5LA73qkjdaJ2o",
        Type: operations.CreateVirtualMachineActionVirtualMachinesTypeVirtualMachines,
        Attributes: operations.CreateVirtualMachineActionVirtualMachinesAttributes{
            Action: operations.CreateVirtualMachineActionVirtualMachinesActionReboot,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                          | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                                              | :heavy_check_mark:                                                                                                                                 | The context to use for the request.                                                                                                                |
| `virtualMachineID`                                                                                                                                 | `string`                                                                                                                                           | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |
| `requestBody`                                                                                                                                      | [operations.CreateVirtualMachineActionVirtualMachinesRequestBody](../../models/operations/createvirtualmachineactionvirtualmachinesrequestbody.md) | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |
| `opts`                                                                                                                                             | [][operations.Option](../../models/operations/option.md)                                                                                           | :heavy_minus_sign:                                                                                                                                 | The options for this request.                                                                                                                      |

### Response

**[*operations.CreateVirtualMachineActionResponse](../../models/operations/createvirtualmachineactionresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 409, 422                 | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## ShowVirtualMachineMetrics

Retrieve a time series for a single metric of a Virtual Machine.

### Example Usage

<!-- UsageSnippet language="go" operationID="show-virtual-machine-metrics" method="get" path="/virtual_machines/{virtual_machine_id}/metrics" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.ShowVirtualMachineMetrics(ctx, "<id>", operations.MetricMemory, nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachineMetrics != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `metric`                                                 | [operations.Metric](../../models/operations/metric.md)   | :heavy_check_mark:                                       | N/A                                                      |
| `range_`                                                 | [*operations.Range](../../models/operations/range.md)    | :heavy_minus_sign:                                       | N/A                                                      |
| `forceRefresh`                                           | `*bool`                                                  | :heavy_minus_sign:                                       | N/A                                                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.ShowVirtualMachineMetricsResponse](../../models/operations/showvirtualmachinemetricsresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## ListVirtualMachineNetworkAttachments

Lists the secondary network attachments currently configured for a Virtual Machine.


### Example Usage

<!-- UsageSnippet language="go" operationID="list-virtual-machine-network-attachments" method="get" path="/virtual_machines/{virtual_machine_id}/network_attachments" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.ListVirtualMachineNetworkAttachments(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachineNetworkAttachments != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.ListVirtualMachineNetworkAttachmentsResponse](../../models/operations/listvirtualmachinenetworkattachmentsresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## CreateVirtualMachineNetworkAttachment

Attaches a virtual network (VLAN) to a Virtual Machine. Work runs asynchronously and returns 202 Accepted. A running VM restarts so the new NIC reaches the guest; a VM that is not running picks it up when it next starts.

After the restart, check the interface inside the guest (`ip -br addr`):

- VMs created with `apply_network_on_boot` enabled (the default) configure the NIC on boot, with the attachment's `address` when one was given. Nothing else to do.
- VMs created before that option existed, or with it disabled, leave the NIC without an address. Once the VM has restarted, read the attachment's `mac_address` and `address` from `GET /virtual_machines/{virtual_machine_id}/network_attachments` and configure the interface with that MAC address yourself, as described in [Private networks: configure the OS](https://www.latitude.sh/docs/networking/private-networks#step-3-configure-the-os). The NIC gets a new MAC address each time a network is attached, so update your configuration after detaching and attaching a network again.

Keep network configuration of your own in a separate file. With `apply_network_on_boot`, every boot, including a restart started inside the guest, rewrites cloud-init's own network file (for example `/etc/netplan/50-cloud-init.yaml`), so changes made there are lost. To stop that on a VM, create `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` containing `network: {config: disabled}`; cloud-init then leaves the network configuration alone on every boot, and networks attached afterwards must be configured by hand.

Some virtual machines run on older infrastructure that doesn't support network attachments. On those VMs, attaching or detaching a network returns 422 `VIRTUAL_NETWORK_ATTACHMENT_UNSUPPORTED` and leaves the VM unchanged.


### Example Usage

<!-- UsageSnippet language="go" operationID="create-virtual-machine-network-attachment" method="post" path="/virtual_machines/{virtual_machine_id}/network_attachments" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.CreateVirtualMachineNetworkAttachment(ctx, "<id>", components.VirtualMachineNetworkAttachmentCreatePayload{
        Data: components.VirtualMachineNetworkAttachmentCreatePayloadData{
            Type: components.VirtualMachineNetworkAttachmentCreatePayloadTypeVirtualMachineNetworkAttachments,
            Attributes: components.VirtualMachineNetworkAttachmentCreatePayloadAttributes{
                VirtualNetworkID: "<id>",
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                          | Type                                                                                                                               | Required                                                                                                                           | Description                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                              | :heavy_check_mark:                                                                                                                 | The context to use for the request.                                                                                                |
| `virtualMachineID`                                                                                                                 | `string`                                                                                                                           | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `virtualMachineNetworkAttachmentCreatePayload`                                                                                     | [components.VirtualMachineNetworkAttachmentCreatePayload](../../models/components/virtualmachinenetworkattachmentcreatepayload.md) | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `opts`                                                                                                                             | [][operations.Option](../../models/operations/option.md)                                                                           | :heavy_minus_sign:                                                                                                                 | The options for this request.                                                                                                      |

### Response

**[*operations.CreateVirtualMachineNetworkAttachmentResponse](../../models/operations/createvirtualmachinenetworkattachmentresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## DestroyVirtualMachineNetworkAttachment

Detaches a virtual network (VLAN) from a Virtual Machine. Work runs asynchronously and returns 202 Accepted. A running VM restarts so the NIC is removed from the guest; a VM that is not running loses it when it next starts.

On VMs created with `apply_network_on_boot` enabled, that boot also removes the NIC's configuration. If you configured the NIC yourself, remove that configuration before detaching, as described in [Private networks: configure the OS](https://www.latitude.sh/docs/networking/private-networks#step-3-configure-the-os).

Some virtual machines run on older infrastructure that doesn't support network attachments. On those VMs, attaching or detaching a network returns 422 `VIRTUAL_NETWORK_ATTACHMENT_UNSUPPORTED` and leaves the VM unchanged.


### Example Usage

<!-- UsageSnippet language="go" operationID="destroy-virtual-machine-network-attachment" method="delete" path="/virtual_machines/{virtual_machine_id}/network_attachments/{id}" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.DestroyVirtualMachineNetworkAttachment(ctx, "<id>", "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `id`                                                     | `string`                                                 | :heavy_check_mark:                                       | The VLAN id_hash to detach                               |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.DestroyVirtualMachineNetworkAttachmentResponse](../../models/operations/destroyvirtualmachinenetworkattachmentresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## LockVirtualMachine

Locks the virtual machine. A locked virtual machine cannot be deleted or modified and no actions can be performed on it.

### Example Usage

<!-- UsageSnippet language="go" operationID="lock-virtual-machine" method="post" path="/virtual_machines/{virtual_machine_id}/lock" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.LockVirtualMachine(ctx, "vm_GMy1DbW0ON50m")
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.LockVirtualMachineResponse](../../models/operations/lockvirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## UnlockVirtualMachine

Unlocks the virtual machine. A locked virtual machine cannot be deleted or modified and no actions can be performed on it.

### Example Usage

<!-- UsageSnippet language="go" operationID="unlock-virtual-machine" method="post" path="/virtual_machines/{virtual_machine_id}/unlock" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.VirtualMachines.UnlockVirtualMachine(ctx, "vm_0MoLqJZ0q57pY")
    if err != nil {
        log.Fatal(err)
    }
    if res.VirtualMachine != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `virtualMachineID`                                       | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.UnlockVirtualMachineResponse](../../models/operations/unlockvirtualmachineresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |