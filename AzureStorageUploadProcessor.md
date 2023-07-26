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
`CreateContainer` | Create container if not exists | `true`

## Remarks

If possible, use SAS (shared access signatures) instead of account key. In case of server compromise, key can be used to fully manipulate your data, including corrupting them or delete the backups. Limited SAS will allow only uploading of new files.

### Configure the processor

To limit the rights needed for SAS token, set `CreateContainer` in options to `false`. Then create the contained manually.

### Get the SAS key

There are many ways how to get the SAS key. One quite universal is trough [Azure Portal](https://portal.azure.com/). To do so, select the appropriate container in portal and:

![Screenshot](create_sas.png)

1. Click _Shared Access Token_ in left menu.
2. Check _Add_, _Create_ and _Write_ permissions.
3. Set appropriate expiration date.
4. Click _Generate SAS token and URL.
5. Copy the generated SAS token.

The connection string expected as the `connectionString` parameter would be:

    BlobEndpoint=https://<storage_account_name>.blob.core.windows.net;SharedAccessSignature=<sas_token>

ie.:

    BlobEndpoint=https://mysqlitebackup.blob.core.windows.net;SharedAccessSignature=sp=acw&st=2023-07-26T18:09:22Z&se=9999-07-27T02:09:22Z&spr=https&sv=2022-11-02&sr=c&sig=XXXXX