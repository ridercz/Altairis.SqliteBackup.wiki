Backup processors are way how to transform performed backups (ie. compress them) and do some other actions after backup (ie. delete older files).

You may register multiple instances of the same processor, if it makes sense. Ie. two instances of `HttpUploadProcessor` to upload backup to two different URLs.

The basic set is supplied with the library:

* [GZipProcessor](GZipProcessor) - GZip compression of backups.
* [HttpUploadProcessor](HttpUploadProcessor) - upload backup to HTTP endpoint.
* [AzureStorageUploadProcessor](AzureStorageUploadProcessor) - upload backup to Azure Storage (in separate NuGet package _Altairis.SqlBackup.AzureStorage_).
* [FileCleanupProcessor](FileCleanupProcessor) - delete older files.

## Writing your own processor

To write custom processor, make a class implementing the `Altairis.SqliteBackup.IBackupProcessor` interface.

The function performed by the filter lies in the following method:

```cs
public Task<string> ProcessBackupFile(string backupFilePath, CancellationToken cancellationToken)
```

* `backupFilePath` is full backup file name received from backup service or upstream processor.
* `cancellationToken` allows you to gracefully end long-running operations when application is shutting down.
* Return value is full file name of backup, passed to downstream processor. You usually return `backupFilePath` value, unless you modified the file name somehow.

The `Priority` property is used to determine the order in which processors are registered and then called. It's used and set from outside, just implement basic property and no further action from your side is necessary.

You are also supposed to write the `WithXXX` registration extension method to register your processor and configure it. See existing methods in [`Extensions.cs`](https://github.com/ridercz/Altairis.SqliteBackup/blob/master/Altairis.SqliteBackup/Extensions.cs) for idea how to write them.