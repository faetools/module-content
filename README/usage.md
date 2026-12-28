Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-content
```

Then use the partial in the site's layouts in place of `{{ .Content }}`:

```go-html-template
{{ partialCached "content" . . }}
```

Every non-breaking space goes, one written as `&nbsp;` on purpose too.
