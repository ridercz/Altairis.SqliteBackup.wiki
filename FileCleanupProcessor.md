This processor deletes older backup files. It'ss usually the last in order, after all other actions were already performed.

## Usage

```cs
builder.Services.AddSqliteBackup(...)
    .WithFileCleanup(mask: "*.bak.gz", fileCount: 3);
```

## Configuration

* `mask` is file mask used to select the files to cleanup and may (and should) contain `*` and `?` wildcards.
* `fileCount` is number of files to retain.

## Remarks

The algorithm works by selecting the files matching the mask and ordering them by file name in descending order. All but `fileCount` last files are then deleted.

The expectation is that the files are named sequentially, ie. by including sortable date and time in file name (and the service does that by default).

Care should be taken with constructing the `mask`, so no files are deleted by mistake. Ie. if you select all `*.bak` files and something else makes such files in the configured folder besides the SqliteBackup service, the files may be deleted.