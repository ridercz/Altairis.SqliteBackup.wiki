Sqlite is well-known embedded database, usable also in ASP.NET Core. It's "good enough" for many applications, but of course has its drawbacks compared to traditional databases like Microsoft SQL Server. One of them is the absence of proper automated backup.

Embedded database can be backed up by copying its database file, but does not contain any mechanism to do it automatically and while the application is running.

This library takes care of that. When set-up, the application will regularly perform backup of its data file and optionally upload it to external or cloud storage.

## How it works

By registering the appropriate services, the application will periodically backup the Sqlite database file to given folder. Optionally, using the backup processor, it can upload the backup to external storage, ie. Azure.

* Having _local backup_ will protect your application against corruption of database file or deletions of data in it.
* _External_ or _cloud backup_ will additionally protect you against hard disk or server failure, where purely local backup will not suffice.

## Getting started

Enabling backup is extremely simple. This is the fairly typical code to be added to service registration section of `Program.cs`:

```cs
builder.Services.AddSqliteBackup(builder.Configuration.GetConnectionString("DefaultConnection"))
    .WithGZip()
    .WithHttpUpload("http://localhost:5000/receive-file")
    .WithAzureStorageUpload(builder.Configuration.GetConnectionString("AzureStorageSAS"))
    .WithFileCleanup("*.bak.gz", 3);
```

This code uses all the common features with sensible defaults and will:

* Take care for database specified by connection string `DefaultConnection`.
* Backup the database once per day, while checking for backup every 15 minutes.
* Store the backup and related files in the same folder where the original database file is stored.
* Compress the backup with GZip to make them smaller ([more](GZipProcessor)).
* Upload the backup file to specified URL ([more](HttpUploadProcessor)). Here the backup goes to the same application it backs up, which does not make any sense. Usually it would be some different app on different server.
* Upload the backup file to Azure Storage specified by connection string `AzureStorageSAS` ([more](AzureStorageUploadProcessor)).
* Delete older `*.bak.gz` files, retaining only three newest ones ([more](FileCleanupProcessor)).

## Further reading

* [Backup Service](Backup-Service) - how the core backup service works and how it can be configured.
* [Backup Processors](Backup-Processors) - how to configure pipeline for processing the backups, ie. to upload them somewhere.
* [Health Check](Health-check) - how to monitor that the backup was successful.