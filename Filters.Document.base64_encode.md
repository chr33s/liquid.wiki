[@chr33s/liquid](../wiki/globals) / [Filters](../wiki/Document.Filters) / base64\_encode

**Since:** v10.24.0

Encodes a string into Base64 format.

Input
```liquid
{{ "one two three" | base64_encode }}
```

Output
```text
b25lIHR3byB0aHJlZQ==
```

Input
```liquid
{{ "Hello, World! @#$%" | base64_encode }}
```

Output
```text
SGVsbG8sIFdvcmxkISBAIyQl
```
