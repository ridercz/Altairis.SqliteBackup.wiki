This processor uploads the backup file using HTTP POST method to specified URL.

## Usage

```cs
builder.Services.AddSqliteBackup(...)
    .WithHttpUpload(targetUri: "https://www.example.com/upload-handler");
```

## Configuration

The `targetUri` is the location where the file should be uploaded.

Use overload of the `WithHttpUpload` method to supply the following options:

Name | Meaning | Default
---- | ------- | -------
`ContentType` | MIME type of uploaded file | `application/vnd.sqlite3`
`FieldName` | Form field name with uploaded file | `backupFile`
`GetHttpClient` | Custom method for getting the `HttpClient` class | `new HttpClient()`

## Remarks

* Use the `GetHttpClient` option to specify details of HTTP upload, ie. adding of authentication headers, setting custom timeouts etc.
* See [sample application](https://github.com/ridercz/Altairis.SqliteBackup/blob/master/Altairis.SqliteBackup.Demo/Controllers/HomeController.cs) for guidance on how to write the handler to received the posted file and process it.