> Note: For complete package documentation on all functions, structs, etc....please visit the official [GoDoc page](https://godoc.org/github.com/scottdware/go-panos).

* List all tags:

```Go
tags, _ := pa.Tags()

for _, t := range tags.Tags{
    fmt.Println(t.Name)
    fmt.Println(t.Color)
    fmt.Println(t.Comments)
}
```