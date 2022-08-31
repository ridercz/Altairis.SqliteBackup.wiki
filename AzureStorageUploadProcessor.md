This processor uploads the backup file to Microsoft Azure Blob Storage.

## Usage

```cs
builder.Services.AddSqliteBackup(...)
    .WithAzureStorageUpload(connectionString: "...");
```

## Configuration

The `connectionString` argument is storage account connection string or shared access signature connection string.

Use overload of the `WithAzureStorageUpload` method to supply the following options:

Name | Meaning | Default
---- | ------- | -------
`ContainerName` | Name of storage container | `sqlitebackup`
`ContentType` | MIME type of uploaded file | `application/vnd.sqlite3`

## Remarks

If possible, use SAS (shared access signatures) instead of account key. In case of server compromise, key can be used to fully manipulate your data, including corrupting them or delete the backups. Limited SAS will allow only uploading of new files.