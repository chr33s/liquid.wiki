[@chr33s/liquid](../wiki/globals) / [Filters](../wiki/Document.Filters) / strip\_html

**Since:** v1.9.1

Removes any HTML tags from a string.

> **Not safe for HTML output**
>
> This filter removes tags by string scanning; it does not parse HTML5 the way a browser does, and it is not a sanitizer. The result may still be unsafe when inserted into HTML. Use [escape](../wiki/Filters.Document.escape), [escape_once](../wiki/Filters.Document.escape), or [`outputEscape: "escape"`](../wiki/Tutorials.Document.Options) for untrusted output.

Input
```liquid
{{ "Have <em>you</em> read <strong>Ulysses</strong>?" | strip_html }}
```

Output
```text
Have you read Ulysses?
```
