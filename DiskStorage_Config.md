# DiskStorage.Config

Represents the config used in a `DiskStorage`.

``` swift
public struct Config 
```

## Initializers

### `init(name:sizeLimit:fileManager:directory:)`

Creates a config value based on given parameters.

``` swift
public init(
            name: String,
            sizeLimit: UInt,
            fileManager: FileManager = .default,
            directory: URL? = nil)
```

#### Parameters

  - name: The name of cache. It is used as a part of storage folder. It is used to identify the disk storage. Two storages with the same `name` would share the same folder in disk, and it should be prevented.
  - sizeLimit: The size limit in bytes for all existing files in the disk storage.
  - fileManager: The `FileManager` used to manipulate files on disk. Default is `FileManager.default`.
  - directory: The URL where the disk storage should live. The storage will use this as the root folder, and append a path which is constructed by input `name`. Default is `nil`, indicates that the cache directory under user domain mask will be used.

## Properties

### `sizeLimit`

The file size limit on disk of the storage in bytes. 0 means no limit.

``` swift
public var sizeLimit: UInt
```

### `expiration`

The `StorageExpiration` used in this disk storage. Default is `.days(7)`,
means that the disk cache would expire in one week.

``` swift
public var expiration: StorageExpiration 
```

### `pathExtension`

The preferred extension of cache item. It will be appended to the file name as its extension.
Default is `nil`, means that the cache file does not contain a file extension.

``` swift
public var pathExtension: String? = nil
```

### `usesHashedFileName`

Default is `true`, means that the cache file name will be hashed before storing.

``` swift
public var usesHashedFileName = true
```

### `autoExtAfterHashedFileName`

Default is `false`
If set to `true`, image extension will be extracted from original file name and append to
the hased file name and used as the cache key on disk.

``` swift
public var autoExtAfterHashedFileName = false
```
