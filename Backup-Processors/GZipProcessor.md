This processor performs GZip compression, changes file name by adding configurable extension (usually from `.bak` to `.bak.gz`) and deletes the original file.

This processor is usually the first in order, so further processors work with compressed data.

## Usage

```cs
builder.Services.AddSqliteBackup(...)
    .WithGZip();
```

## Configuration

Use overload of the `WithGZip` method to supply the following options:

Name | Meaning | Default
---- | ------- | -------
`CompressionLevel` | Compression level [as defined in .NET](https://docs.microsoft.com/en-us/dotnet/api/system.io.compression.compressionlevel?view=net-6.0) | `Optimal`
`AddExtension` | Extension to be added to backup file | `.gz`
`DeleteUncompressedFile` | Sets if the original uncompressed file should be deleted | `true`