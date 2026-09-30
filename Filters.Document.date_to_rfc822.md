[@chr33s/liquid](../wiki/globals) / [Filters](../wiki/Document.Filters) / date\_to\_rfc822

Since v10.13.0.

Convert a Date into the RFC-822 format used for RSS feeds, same as Jekyll filter `date_to_rfc822`.

Input
```liquid
{{ site.time | date_to_rfc822 }}
```

Output
```text
Mon, 07 Nov 2008 13:07:54 -0800
```

Note that JavaScript `Date` has not timezone information, see [date][date] filter for details.

[date]: Filters.Document.date.md
