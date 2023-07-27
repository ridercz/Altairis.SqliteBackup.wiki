You can monitor status of the backup using the standard health check infrastructure of ASP.NET Core.

```csharp
// Add SqliteBackup health check itself to IoC/DI
builder.Services.AddSqliteBackupHealthCheck();

// Add health checks infrastructure to IoC/DI and then add the backup check
builder.Services.AddHealthChecks()
    .AddCheck<BackupServiceHealthCheck>("SqliteBackup");
```

The parameter decisive for check result is time elapsed from last successfull backup. The situation when backup is not actually performed, since database was not changed since it happened is counted as success as well.

By default, the threshold values are computed from backup interval:

* `Healthy` status means the time elapsed is less than `BackupInterval * 1.25`
* `Degraded` status means the time elapsed is less than `BackupInterval * 2.25`
* Otherwise it reports as `Unhealthy`.

The `Degraded` status is also returned when check is provided too early after application start (within the `CheckInterval` from start), so the backup had no chance to be completed yet.

## Health check configuration

You can configure these values by injecting `BackupServiceHealthCheckOptions`:

```csharp
builder.Services.Configure<BackupServiceHealthCheckOptions>(options => { 
     options.DegradedThreshold = TimeSpan.FromHours(1);
     options.HealthyThreshold = TimeSpan.FromHours(2);
});

```

## Example output

This is example output od this kind of health check when serialized to JSON:

```json
{
  "status": "Healthy",
  "checks": [
    {
      "name": "SqliteBackup",
      "status": "Healthy",
      "description": "Backup completed successfully.",
      "duration": "00:00:00.0000616",
      "exception": null,
      "data": {
        "LastSuccessTime": "2023-07-27T19:42:52.1676318+02:00",
        "TimeSinceLastSuccess": "00:00:04.7710060",
        "HealthyThreshold": "00:00:12.5000000",
        "DegradedThreshold": "00:00:22.5000000"
      }
    }
  ]
}
```

