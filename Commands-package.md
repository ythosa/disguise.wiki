## Package commands 


Package commands provides functions for CLI commands

```go
import "github.com/ythosa/disguise/src/commands"
```

<br>

#### Functions

```go
func GetDirHref(filehref, dirname string) string
    // GetDirHref gets href to file and returns link to dir where this file placed.
```

```go
func GetHelp()
    // GetHelp returns help for help CLI command.
```

```go
func GetIgnoreDirs(toIgnore string) []string
    // GetIgnoreDirs returns dirs which should be ignored.
```

```go
func GetMarkdown(url, extension, toIgnore string, cfg MarkDownConfig)
    // GetMarkdown is CLI command which prints into file generated markdown for this repository.
```

```go
func IsContains(elements []string, some string) bool
    // IsContains checks whether an item is in a list or in a list item.
```

```go
func ParseHrefAttr(href, extension string) (bool, bool, string)
    // ParseHrefAttr get href and file extension and returns is this item mdFile or mdDir and dirname.
```

<br>

#### Types

```go
type MarkDownConfig struct {
        Files string // Files prefix in markdown
        Dirs  string // Directories prefix in markdown
}
    // MarkDownConfig is type which defines markdown output struct.
```