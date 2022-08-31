Backup Service is the core of scheduled backup. It caters for performing backup itself and running any configured backup processors.

> Backup Service on itself performs only the most basic task - backing up the database. The database is stored in the file system of the running server, most likely right next to original database. Which usually does not make any sense, because it does not give any protection against failure. Also the backups are stored for eternity, slowly eating disk space. You want to use backup processors to upload the backup files somewhere and delete old local backups.

## Configuration

You can use overload of the `AddSqliteBackup` method to configure the service, ie.:

```cs
builder.Services.AddSqliteBackup(builder.Configuration.GetConnectionString("DefaultConnection"), options => {
    options.BackupInterval = TimeSpan.FromHours(1);
    options.CheckInterval = TimeSpan.FromMinutes(10);
    options.FolderName = "App_Data/Backup";
})
    .WithGZip()
    .WithHttpUpload("http://localhost:5000/receive-file")
    .WithAzureStorageUpload(builder.Configuration.GetConnectionString("AzureStorageSAS"))
    .WithFileCleanup("*.bak.gz", 3);
```

Property | Explanation | Default
-------- | ----------- | -------
`BackupInterval` | Time between backups | 8 hours
`CheckInterval` | Time between backup checks | 15 minutes
`FolderName` | Folder where backups are stored | original database folder
`FileExtension` | Extension of backup file | `.bak`
`UseLocalTime` | Use local timezone instead of UTC for generating filenames | `false`
`UseChecksum` | Use SHA256 checksum to determine if backup has changed | `true`

### Backup Interval and Check Interval

Immediatelly after application starts, check is performed and if the last known backup is older than `BackupInterval` (or no backup exists at all), new backup is performed. The same check is performed every time `CheckInterval` elapses.

There is no guarantee that backup will be performed every `BackupInterval`. If the application is not running (ie. is shutdown after some time of inactivity), the backup will not be done and will be performed next time the application starts. To ensure that the application data are backed up, the application has to be used regularly, either by real users or it has to be kept alive by other means (like appropriate IIS settings).

Time of last backup performed is stored in file with `.lastTime` extension stored in backup folder. Ie. for `demo.db` the file would be named `demo.lastTime`.

## Backup file name

The name of the backup file will be derived from name of the original file and date when the backup was performed. Backup of `App_Data/data.db` performed on 2022-08-28 21:02:17 would be named `App_Data/data_20220828210217.bak` by default. To restore the backup, simply copy this file on place of the original `data.db`.

> Universal (UTC) time is used by default. Can be changed to local time with `UseLocalTime` option.

The file name can be changed by backup processors. Ie. the `GZipProcessor` would by default add the `.gz` extension and delete the original uncompressed file, so the resulting file from above example would be named `App_Data/data_20220828210217.bak.gz`.

## Checksum use

We expect that Sqlite database files would not be changed very often. Maybe they would be updated less frequently than the backup interval. The SqliteBackup contains checksum mechanism, which does not perform further steps when the current backup does not differ from last backup.

Unless disabled by setting `UseChecksum` to `false`, SHA256 backup of last backup is stored in `*.lastHash` file in backup folder. If the hash of newly created backup does not differ from the last one, the backup is deleted and no further action is performed (no backup processors are called).

You may consider disabling this feature in the following cases:

* You expect that the database will be modified frequently and want to skip the SHA256 checksum computation.
* The database is fairly big and you want to skip the SHA256 checksum computation, because uploading the database is cheaper than computing the hash (which it usually isn't).
* You expect that the database will be modified very unfrequently and you delete older backups from your storage after a short period of time (which you shouldn't).

