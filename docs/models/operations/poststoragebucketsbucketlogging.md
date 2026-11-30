# PostStorageBucketsBucketLogging

Delivers the access logs of this bucket to another bucket. Only supported for high_performance storage.


## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `StorageID`                                                                                       | `string`                                                                                          | :heavy_check_mark:                                                                                | Bucket that receives the access logs, in the same project and region.                             |
| `Prefix`                                                                                          | `*string`                                                                                         | :heavy_minus_sign:                                                                                | Prefix for the log objects.                                                                       |
| `KeyFormat`                                                                                       | [*operations.PostStorageBucketsKeyFormat](../../models/operations/poststoragebucketskeyformat.md) | :heavy_minus_sign:                                                                                | Format of the log object keys. Defaults to SIMPLE_PREFIX.                                         |