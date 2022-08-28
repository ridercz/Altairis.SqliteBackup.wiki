Sqlite is well-known embedded database, usable also in ASP.NET Core. It's "good enough" for many applications, but of course has its drawbacks compared to traditional databases like Microsoft SQL Server. One of them is the absence of proper automated backup.

Embedded database can be backed up by copying its database file, but does not contain any mechanism to do it automatically and while the application is running.

This library takes care of that. When set-up, the application will regularly perform backup of its data file and optionally upload it to external or cloud storage.

## How it works

By registering the appropriate services, the application will periodically backup the Sqlite database file to given folder. Optionally, using the backup processor, it can upload the backup to external storage, ie. Azure.

* Having _local backup_ will protect your application against corruption of database file or deletions of data in it.
* _External_ or _cloud backup_ will additionally protect you against hard disk or server failure, where purely local backup will not suffice.

## Getting started

* [Configuring local backup](Local-Backup)
* [Configuring external backup](External-Backup) using HTTP file upload
* [Configuring cloud backup](Cloud-Backup) to Microsoft Azure Storage