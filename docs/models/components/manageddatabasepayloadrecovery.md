# ManagedDatabasePayloadRecovery

Restore from a source database backup (postgres only). Required: Managed Databases no longer accepts new databases, only restores.


## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `SourceDatabaseName` | `string`             | :heavy_check_mark:   | N/A                  |
| `BackupID`           | `*string`            | :heavy_minus_sign:   | N/A                  |