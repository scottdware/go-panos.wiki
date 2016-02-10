## Examples

This page will show you various examples on how to use go-panos. First, you'll need to establish a connection to a Palo Alto firewall or Panorama:

```Go
pa, err := panos.NewSession("pa200-fw", "admin", "paloalto")
if err != nil {
    fmt.Println(err)
}
```

### Address Examples

* Retrieve a list of all address objects:

```Go

```