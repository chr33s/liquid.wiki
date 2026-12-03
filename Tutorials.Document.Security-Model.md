[@chr33s/liquid](../wiki/globals) / [Tutorials](../wiki/Document.Tutorials) / Security Model

LiquidJS provides DoS-oriented limits (`parseLimit`, `templateLimit`, `outputLengthLimit`, `maxDepth`, `nestingLimit`) to reduce risk. This page summarizes those limits, [\`ownPropertyOnly\`](../wiki/Interface.LiquidOptions#ownpropertyonly), custom [\`Drop\`](../wiki/Class.Drop) usage, and the security boundary to assume in production.

## At a glance

LiquidJS ships a thin cooperative DoS layer:

- [parseLimit](../wiki/Interface.LiquidOptions#parselimit): limit total template size per `parse()` call.
- [templateLimit](../wiki/Interface.LiquidOptions#templatelimit): limit total tag/HTML/output nodes rendered per `render()` call.
- [outputLengthLimit](../wiki/Interface.LiquidOptions#outputlengthlimit): limit total output length per `render()` call.
- [maxDepth](../wiki/Interface.LiquidOptions#maxdepth): limit nesting depth of `{% render %}`, `{% include %}`, and `{% layout %}`.
- [nestingLimit](../wiki/Interface.LiquidOptions#nestinglimit): limit parse-time nesting depth of tags and parenthesized expressions.
- Strftime numeric pad widths in the `date` filter are capped at `1_000_000` (1M) per conversion.
- Range bounds outside JavaScript's safe integer range, including infinities, are rejected to prevent non-terminating numeric iteration.

These are cooperative safeguards, not runtime isolation—see <a href="#production-guidance">Production guidance</a> below for host-level limits and online-service hardening.

## Limit details

### parseLimit

[parseLimit](../wiki/Interface.LiquidOptions#parselimit) restricts the size (character length) of templates parsed in each `.parse()` call, including referenced partials and layouts. Since LiquidJS parses template strings in near O(n) time, limiting total template length is usually sufficient.

A typical PC handles `1e8` (100M) characters without issues.

### templateLimit

Restricting template size alone is insufficient because dynamic loops with large counts can occur during rendering. [templateLimit](../wiki/Interface.LiquidOptions#templatelimit) mitigates this by limiting the number of tag, HTML literal, and output nodes rendered in each `render()` call.

```liquid
{%- for i in (1..10000000) -%}
    order: {{i}}
{%- endfor -%}
```

Each template node (the `for` tag, literal `order: `, output `{{i}}`, and so on) counts toward the limit. In the above example, a limit of `30000000` would be exceeded before the loop finishes.

`templateLimit` is checked before each node render, so compute-intensive filters/tags/user-defined functions between checks can still cause DoS.

### outputLengthLimit

[outputLengthLimit](../wiki/Interface.LiquidOptions#outputlengthlimit) caps the cumulative length of output written during a `render()` call, including output from partials rendered via `{% render %}`.

### maxDepth

[maxDepth](../wiki/Interface.LiquidOptions#maxdepth) limits how deeply `{% render %}`, `{% include %}`, and `{% layout %}` can nest. Defaults to `128`. This limit applies to asynchronous rendering as a DoS guard.

### nestingLimit

[nestingLimit](../wiki/Interface.LiquidOptions#nestinglimit) limits how deeply tags (such as `{% if %}` inside `{% if %}`) and parenthesized ranges or groups can nest at parse time. Defaults to `100`, the nesting limit of Shopify Liquid. A block tag parses its body recursively, so without this limit a template within `parseLimit` can overflow the call stack, and whether it does depends on the runtime's stack size. The limit makes the outcome deterministic: a [LiquidLimitError](../wiki/Class.LiquidLimitError) with `nesting depth limit exceeded`.

The `memoryLimit` option was removed in v11; enforce memory limits at the host or process level instead.

## `ownPropertyOnly` and scope data

With [\`ownPropertyOnly\`](../wiki/Interface.LiquidOptions#ownpropertyonly) `true` (default), plain scope objects only expose **own** properties (no inherited / `Object.prototype` keys), and reads of `__proto__`, `constructor`, and `prototype` are blocked (own and inherited) as a prototype-pollution defense. With `false`, inherited properties and those keys are allowed—sanitize untrusted scope data (e.g. with [bourne](https://www.npmjs.com/package/bourne)) before passing it as scope. LiquidJS also uses null-prototype objects for managed scope frames (e.g. `{% capture %}`, `{% assign %}`) so internal frames do not inherit from `Object.prototype`.

Not restricted: [\`Drop\`](../wiki/Class.Drop) values, iteration via `Symbol.iterator`, `.size`/`.first`/`.last`, filters, and custom tags.

Use `true` for untrusted objects; add [\`strictVariables\`](../wiki/Interface.LiquidOptions#strictvariables) if missing paths should error. Override per render via [\`RenderOptions\`](../wiki/Interface.RenderOptions#ownpropertyonly). This is a read policy for scope data—not a sandbox for filters, tags, or your code.

## Custom `Drop` classes

[\`Drop\`](../wiki/Class.Drop) values are not restricted the same way: LiquidJS still reads the prototype chain and may call [\`liquidMethodMissing\`](../wiki/Class.Drop#liquidmethodmissing). **You** control what a drop exposes; narrow APIs and never feed unsafe data into drops unless the class is built for template access. `ownPropertyOnly` alone does not harden custom drops—audit them like any privileged code.

## Production guidance

LiquidJS does not sandbox template code—custom filters, tags, and scope helpers run as ordinary JavaScript with your process privileges. Built-in DoS limits are one layer; production deployments, especially online services that accept template input, need additional hardening:

- **Prefer curated templates** over fully user-defined Liquid when possible; if users need customization, offer a restricted subset rather than open template editing.
- Run each render in a **worker thread or child process** with a wall-clock timeout; **kill** the worker on expiry. Libraries such as [paralleljs][paralleljs] can help for heavy single-template work.
- Enforce **container/Kubernetes cgroup limits**, `ulimit`, or equivalent on the renderer process for memory and CPU.
- Apply **request rate limits** at the API or gateway layer.
- **`node:vm`, `isolated-vm`, and Jinja/Twig-style sandbox modes are not a security boundary**—template logic runs in the same JS runtime as your app, with your privileges.

[paralleljs]: https://www.npmjs.com/package/paralleljs
