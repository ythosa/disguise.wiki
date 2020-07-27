## Package checks

Package checks provides functions check passed into CLI arguments.

```go
import "github.com/ythosa/disguise/src/checks"
```

<br>

#### Functions

```go
func CheckExtension(ext string) error
    // CheckExtension checks for correctness files extension.
```

```go
func CheckFilePrefix(folderPrefix string) error
    // CheckFilePrefix checks for correctness file markdown prefix.
```

```go
func CheckFolderPrefix(folderPrefix string) error
    // CheckFolderPrefix checks for correctness folder markdown prefix.
```

```go
func CheckInputData(url, ext, folderPrefix, filePrefix string) error
    // CheckInputData checks for correctness all passed arguments.
```

```go
func CheckRepositoryURL(url string) error
    // CheckRepositoryURL checks for correctness repository url.
```

<br>

#### Types

```go
type InvalidInputError struct {
        Name string // Name of passed argument
}
    // InvalidInputError is error type if passed argument is invalid.
```

```go
func (e InvalidInputError) Error() string
    Error returns formatted InvalidInputErr.
```