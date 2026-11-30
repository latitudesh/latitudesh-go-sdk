# Inference

## Overview

### Available Operations

* [GetInferenceModels](#getinferencemodels) - List available inference models
* [GetInferenceAPIKeys](#getinferenceapikeys) - List inference API keys
* [PostInferenceAPIKey](#postinferenceapikey) - Create an inference API key
* [DeleteInferenceAPIKey](#deleteinferenceapikey) - Revoke an inference API key
* [GetInferenceUsage](#getinferenceusage) - Get inference usage for a project
* [GetInferenceEndpoints](#getinferenceendpoints) - List dedicated inference endpoints
* [PostInferenceEndpoint](#postinferenceendpoint) - Order a dedicated inference endpoint
* [GetInferenceEndpoint](#getinferenceendpoint) - Retrieve a dedicated inference endpoint
* [DeleteInferenceEndpoint](#deleteinferenceendpoint) - Delete a dedicated inference endpoint
* [PatchInferenceEndpoint](#patchinferenceendpoint) - Scale a dedicated inference endpoint

## GetInferenceModels

Lists the inference models available through the inference gateway. The id is the canonical model ID — send it verbatim as the "model" value in inference requests. Only enabled models are returned; availability is global unless a model is explicitly scoped by region.


### Example Usage

<!-- UsageSnippet language="go" operationID="get-inference-models" method="get" path="/inference/models" example="Success" -->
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

    res, err := s.Inference.GetInferenceModels(ctx, "proj_AoW6vRnwkvLn0")
    if err != nil {
        log.Fatal(err)
    }
    if res.InferenceModels != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `projectID`                                              | `string`                                                 | :heavy_check_mark:                                       | Project ID or Slug                                       |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.GetInferenceModelsResponse](../../models/operations/getinferencemodelsresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 401, 403, 404            | application/vnd.api+json |
| components.ErrorObject   | 503                      | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## GetInferenceAPIKeys

Lists the project's active inference API keys. The full token is never returned here — only its last characters.


### Example Usage

<!-- UsageSnippet language="go" operationID="get-inference-api-keys" method="get" path="/inference/api_keys" example="Success" -->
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

    res, err := s.Inference.GetInferenceAPIKeys(ctx, "proj_AoW6vRnwkvLn0")
    if err != nil {
        log.Fatal(err)
    }
    if res.InferenceAPIKeys != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `projectID`                                              | `string`                                                 | :heavy_check_mark:                                       | Project ID or Slug                                       |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.GetInferenceAPIKeysResponse](../../models/operations/getinferenceapikeysresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 401, 403, 404            | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## PostInferenceAPIKey

Creates an inference API key for the project. The full token is returned ONLY in this response — store it securely.
All active keys for the project can authenticate at the inference control plane. Synchronization is asynchronous: sync_status confirms that the refresh receiver observed the key; it does not acknowledge every region.


### Example Usage

<!-- UsageSnippet language="go" operationID="post-inference-api-key" method="post" path="/inference/api_keys" example="Created" -->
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

    res, err := s.Inference.PostInferenceAPIKey(ctx, components.CreateInferenceAPIKey{
        Data: components.CreateInferenceAPIKeyData{
            Type: components.CreateInferenceAPIKeyTypeInferenceAPIKeys,
            Attributes: components.CreateInferenceAPIKeyAttributes{
                ProjectID: "proj_AoW6vRnwkvLn0",
                Name: "Production inference key",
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

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [components.CreateInferenceAPIKey](../../models/components/createinferenceapikey.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../models/operations/option.md)                             | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.PostInferenceAPIKeyResponse](../../models/operations/postinferenceapikeyresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 403, 404, 422            | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## DeleteInferenceAPIKey

Revokes the inference API key and immediately removes it from active listings while retaining its audit record.
Control-plane removal is asynchronous. Other active keys remain valid. The key stops authorizing new requests after the control plane refreshes or its identity snapshot expires. Revoking an already revoked key succeeds.


### Example Usage

<!-- UsageSnippet language="go" operationID="delete-inference-api-key" method="delete" path="/inference/api_keys/{api_key_id}" example="Success" -->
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

    res, err := s.Inference.DeleteInferenceAPIKey(ctx, "proj_AoW6vRnwkvLn0", "aitok_6VE1Wd37dXnZJ")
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
| `projectID`                                              | `string`                                                 | :heavy_check_mark:                                       | Project ID or Slug                                       |
| `apiKeyID`                                               | `string`                                                 | :heavy_check_mark:                                       | Inference API key ID                                     |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.DeleteInferenceAPIKeyResponse](../../models/operations/deleteinferenceapikeyresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 403, 404                 | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## GetInferenceUsage

Returns the project's inference requests, tokens and estimated cost for the window, per model and as a time series. The estimate uses current model prices and charges cached input tokens at the cached input price.


### Example Usage

<!-- UsageSnippet language="go" operationID="get-inference-usage" method="get" path="/inference/usage" example="Success" -->
```go
package main

import(
	"context"
	"os"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/types"
	"github.com/latitudesh/latitudesh-go-sdk/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := latitudeshgosdk.New(
        latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
    )

    res, err := s.Inference.GetInferenceUsage(ctx, "proj_AoW6vRnwkvLn0", types.MustTimeFromString("2026-10-01T00:00:00Z"), types.MustTimeFromString("2026-10-02T00:00:00Z"), operations.GranularitySixh)
    if err != nil {
        log.Fatal(err)
    }
    if res.InferenceUsage != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `ctx`                                                                                 | [context.Context](https://pkg.go.dev/context#Context)                                 | :heavy_check_mark:                                                                    | The context to use for the request.                                                   |
| `projectID`                                                                           | `string`                                                                              | :heavy_check_mark:                                                                    | Project ID or Slug                                                                    |
| `from`                                                                                | [time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_check_mark:                                                                    | Start of the window (inclusive), truncated to whole seconds                           |
| `to`                                                                                  | [time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_check_mark:                                                                    | End of the window (exclusive), truncated to whole seconds; at most 31 days after from |
| `granularity`                                                                         | [operations.Granularity](../../models/operations/granularity.md)                      | :heavy_check_mark:                                                                    | Size of each series bucket                                                            |
| `opts`                                                                                | [][operations.Option](../../models/operations/option.md)                              | :heavy_minus_sign:                                                                    | The options for this request.                                                         |

### Response

**[*operations.GetInferenceUsageResponse](../../models/operations/getinferenceusageresponse.md), error**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| components.ErrorObject   | 403, 404, 422            | application/vnd.api+json |
| components.ErrorObject   | 503                      | application/vnd.api+json |
| components.APIError      | 4XX, 5XX                 | \*/\*                    |

## GetInferenceEndpoints

**Beta.** Lists the project's dedicated endpoints, newest first. Deleted endpoints aren't listed.


### Example Usage

<!-- UsageSnippet language="go" operationID="get-inference-endpoints" method="get" path="/inference/endpoints" example="Success" -->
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

    res, err := s.Inference.GetInferenceEndpoints(ctx, "proj_vYAZqG3pqMQ94", latitudeshgosdk.Pointer[int64](50), latitudeshgosdk.Pointer[int64](1), nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.InferenceEndpoints != nil {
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

| Parameter                                                                                                                             | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                 | [context.Context](https://pkg.go.dev/context#Context)                                                                                 | :heavy_check_mark:                                                                                                                    | The context to use for the request.                                                                                                   |
| `projectID`                                                                                                                           | `string`                                                                                                                              | :heavy_check_mark:                                                                                                                    | Project ID or Slug                                                                                                                    |
| `pageSize`                                                                                                                            | `*int64`                                                                                                                              | :heavy_minus_sign:                                                                                                                    | Number of items to return per page                                                                                                    |
| `pageNumber`                                                                                                                          | `*int64`                                                                                                                              | :heavy_minus_sign:                                                                                                                    | Page number to return (starts at 1)                                                                                                   |
| `statsTotal`                                                                                                                          | `*string`                                                                                                                             | :heavy_minus_sign:                                                                                                                    | Request aggregate stats in the response `meta`. Use `count` to get the total number of records, returned as `meta.stats.total.count`. |
| `opts`                                                                                                                                | [][operations.Option](../../models/operations/option.md)                                                                              | :heavy_minus_sign:                                                                                                                    | The options for this request.                                                                                                         |

### Response

**[*operations.GetInferenceEndpointsResponse](../../models/operations/getinferenceendpointsresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## PostInferenceEndpoint

**Beta.** Orders a dedicated endpoint that runs a catalog model on GPUs reserved for the project. The endpoint starts as `provisioning` and becomes `running` once its replicas are ready. Call it by sending its `name` as `model` with one of the project's inference API keys.


### Example Usage

<!-- UsageSnippet language="go" operationID="post-inference-endpoint" method="post" path="/inference/endpoints" example="Created" -->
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

    res, err := s.Inference.PostInferenceEndpoint(ctx, components.CreateInferenceEndpoint{
        Data: components.CreateInferenceEndpointData{
            Type: components.CreateInferenceEndpointTypeInferenceEndpoints,
            Attributes: components.CreateInferenceEndpointAttributes{
                ProjectID: "proj_695BdKe9DevVo",
                Label: "chat",
                Model: "qwen3-30b-a3b-fp8",
                Site: components.CreateInferenceEndpointSiteDal,
                Replicas: latitudeshgosdk.Pointer[int64](2),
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

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [components.CreateInferenceEndpoint](../../models/components/createinferenceendpoint.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][operations.Option](../../models/operations/option.md)                                 | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PostInferenceEndpointResponse](../../models/operations/postinferenceendpointresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## GetInferenceEndpoint

**Beta.** Returns one dedicated endpoint. `status` and `replicas.ready` follow the replicas running on the GPUs.


### Example Usage

<!-- UsageSnippet language="go" operationID="get-inference-endpoint" method="get" path="/inference/endpoints/{id}" example="Success" -->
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

    res, err := s.Inference.GetInferenceEndpoint(ctx, "aiep_6A05EdQ1dvKYQ")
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
| `id`                                                     | `string`                                                 | :heavy_check_mark:                                       | Endpoint ID                                              |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.GetInferenceEndpointResponse](../../models/operations/getinferenceendpointresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## DeleteInferenceEndpoint

**Beta.** Deletes the endpoint. It is gone from every listing at once, its name is never reused, and its replicas stop in the background.


### Example Usage

<!-- UsageSnippet language="go" operationID="delete-inference-endpoint" method="delete" path="/inference/endpoints/{id}" -->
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

    res, err := s.Inference.DeleteInferenceEndpoint(ctx, "<id>")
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
| `id`                                                     | `string`                                                 | :heavy_check_mark:                                       | Endpoint ID                                              |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.DeleteInferenceEndpointResponse](../../models/operations/deleteinferenceendpointresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |

## PatchInferenceEndpoint

**Beta.** Changes how many replicas the endpoint runs; nothing else about an endpoint can change. The status stays as it is while new replicas load, and `replicas.ready` catches up with `replicas.desired`. A `failed` endpoint can't be scaled: delete it and order a new one.


### Example Usage

<!-- UsageSnippet language="go" operationID="patch-inference-endpoint" method="patch" path="/inference/endpoints/{id}" example="Accepted" -->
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

    res, err := s.Inference.PatchInferenceEndpoint(ctx, "aiep_Av9BVDavORm1W", components.UpdateInferenceEndpoint{
        Data: components.UpdateInferenceEndpointData{
            Type: components.UpdateInferenceEndpointTypeInferenceEndpoints,
            Attributes: components.UpdateInferenceEndpointAttributes{
                Replicas: 3,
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

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `id`                                                                                     | `string`                                                                                 | :heavy_check_mark:                                                                       | Endpoint ID                                                                              |
| `updateInferenceEndpoint`                                                                | [components.UpdateInferenceEndpoint](../../models/components/updateinferenceendpoint.md) | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `opts`                                                                                   | [][operations.Option](../../models/operations/option.md)                                 | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*operations.PatchInferenceEndpointResponse](../../models/operations/patchinferenceendpointresponse.md), error**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| components.APIError | 4XX, 5XX            | \*/\*               |