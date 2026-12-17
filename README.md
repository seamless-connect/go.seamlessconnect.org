# go.seamlessconnect.org

The vanity import host for the Go modules of Seamless Connect, served by
GitHub Pages. `go get go.seamlessconnect.org/seamless/...` reads the
`go-import` meta tag here and fetches the code from
[seamless-connect/seamless](https://github.com/seamless-connect/seamless).

- `404.html` answers every path. The `go` command reads `go-import` tags from a
  404 response too, so no file is needed per package.
- `index.html` and `seamless/index.html` are copies of it that answer with
  200 for the host and the module root.
- A browser that opens an import path is sent to its page on pkg.go.dev.

## Adding a module

Add a `go-import` line for it to all three HTML files, which stay identical:

```html
<meta name="go-import" content="go.seamlessconnect.org/<module> git https://github.com/seamless-connect/<repo>">
```

## Checking it

```sh
curl -s 'https://go.seamlessconnect.org/seamless/dc/signature?go-get=1' | grep go-import
GOPROXY=direct go list -m go.seamlessconnect.org/seamless@latest
```
