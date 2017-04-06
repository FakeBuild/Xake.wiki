# Del (delete files) task
**Requires version 0.10.x**

Deletes individual files, folders and filesets.

> Eventually `rm` alias will be provided.

`Del` task accepts settings of the RmArgs type:
```fsharp
    type RmArgs = {
        dir: string
        file: string
        files: Fileset
        verbose: bool
    }
```

Command is available via both common and simplified syntax:
```fsharp
using Xake.Tasks.File
...
do! Del {RmArgs.Default with file = "samplefile"}
/// or simplified syntax:
do! del {file "samplefile"}
```

## Example: delete file
```fsharp
do! del {file "samplefile"}
```

The following code deletes file by mask:
```fsharp
do! del {file "temp*.txt"}
```
## Example: delete folder
The following code will delete folder with all its contents and subfolders:
```fsharp
do! del {dir "a"}
```

## Example: remove fileset

```fsharp
do! del {
    files (fileset {
        includes "samplefile*"
    })
}
```

## Example: verbose delete option

`verbose` settings instructs command to output each file name while removing file of directory
```fsharp
do! del {dir "a"; verbose}
```
