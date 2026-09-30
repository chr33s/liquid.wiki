[@chr33s/liquid](../wiki/globals) / [Filters](../wiki/Document.Filters) / upcase

**Since:** v1.9.1

Makes each character in a string uppercase. It has no effect on strings which are already all uppercase.

Input
```liquid
{{ "Parker Moore" | upcase }}
```

Output
```text
PARKER MOORE
```

Input
```liquid
{{ "APPLE" | upcase }}
```

Output
```text
APPLE
```
