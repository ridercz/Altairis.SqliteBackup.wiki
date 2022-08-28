Enabling local backup is extremely simple. Just add the following line to service registration section of `Program.cs`:

```cs
builder.Services.AddSqliteBackup("Data Source=App_Data/data.db");
```

In reality, the Sqlite connection string would be probably read from configuration file, amongst the lines of:

```cs
builder.Services.AddSqliteBackup(builder.Configuration.GetConnectionString("DefaultConnection"));
```

This will setup the backup with default options:

* Save backups to the same folder as the original database file.
* Perform backup daily.
* Check for backup every hour.
* Retain 7 previous backups.

## Backup file name

The name of the backup file will be derived from name of the original file and date when the backup was performed. Backup of `App_Data/data.db` performed on 2022-08-28 21:02:17 would be named `App_Data/data_20220828210217.bak`. To restore the backup, simply copy this file on place of the original `data.db`.

> Universal (UTC) time is used by default. Can be changed to local time with `UseLocalTime` option.

## Configuration

You may use overload of `AddSqliteBackupService` method to configure `BackupServiceOptions`:

```cs
builder.Services.AddSqliteBackup(builder.Configuration.GetConnectionString("DefaultConnection"), options => {
    options.BackupInterval = TimeSpan.FromHours(8);
    options.CheckInterval = TimeSpan.FromMinutes(15);
    options.BackupFolder = "App_Data/Backup";
    options.NumberOfBackupFiles = 3;
    options.BackupFileExtension = ".bak.gz";
    options.AfterBackupAction = fileName => Console.WriteLine(fileName);
    options.CompressionLevel = System.IO.Compression.CompressionLevel.Optimal;
    options.UseLocalTime = false;
});
```

Property | Explanation | Default
-------- | ----------- | -------
`BackupInterval` | Time between backups | 1 day
`CheckInterval` | Time between backup checks | 1 hour
`BackupFolder` | Folder where backups are stored | original database folder
`NumberOfBackupFiles` | Number of backups retained | 7
`BackupFileExtension` | Extension of backup file | .bak
`AfterBackupAction` | `Action<string?>` executed after backup | none
`CompressionLevel` | GZip compression level | `NoCompression`
`UseLocalTime` | Use local timezone instead of UTC for generating filenames | `false`

### Backup Interval and Check Interval

Immediatelly after application starts, check is performed and if the last known backup is older than `BackupInterval` (or no backup exists at all), new backup is performed. The same check is performed every time `CheckInterval` elapses.

There is no guarantee that backup will be performed every `BackupInterval`. If the application is not running (ie. is shutdown after some time of inactivity), the backup will not be done and will be performed next time the application starts. To ensure that the application data are backed up, the application has to be used regularly, either by real users or it has to be kept alive by other means (like appropriate IIS settings).

### After Backup Action

In this property you can specify code, which will be executed after backup is performed. Value is of type `Action<string?>` which means a `void` method taking a `string?` argument.

* If the backup was performed successfully, value is path to the created backup file.
* If the backup failed for any reason, value is `null`.

### Compression Level

By default, the backup is left _as is_ (means, as created by the Sqlite `VACUUM` command). Its size can be significantly reduced by compressing it using GZip algorithm.

* `NoCompression` - GZip compression is not used.
* `Fastest`, `Optimal`, `SmallestSize` - GZip compression level.

> If compression is enabled, consider changing the `BackupFileExtension` to `.bak.gz` or similar, to indicate the compression, as the file has be decompressed before use.