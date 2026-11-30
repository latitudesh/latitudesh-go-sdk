# User

Provider-side IAM user the access key belongs to.


## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `UserID`                                                     | `any`                                                        | :heavy_minus_sign:                                           | Provider user ID (a string for Wasabi, an integer for VAST). |
| `Username`                                                   | `*string`                                                    | :heavy_minus_sign:                                           | Provider user name.                                          |
| `Arn`                                                        | `*string`                                                    | :heavy_minus_sign:                                           | Provider user ARN or identifier.                             |