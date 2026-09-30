# @chr33s/liquid

A simple, expressive, extensible Liquid template engine for JavaScript — Shopify, Jekyll and GitHub Pages compatible, for Node.js, browsers, and the CLI, with TypeScript support.

```js
import { Liquid } from '@chr33s/liquid'

const engine = new Liquid()
const html = await engine.parseAndRender(
  'Hello, {{ name | capitalize }}!',
  { name: 'liquid' }
)
//=> 'Hello, Liquid!'
```

## Where to go

- [Tutorials](../wiki/Document.Tutorials) — setup, options, partials, extension points.
- [Tags](../wiki/Document.Tags) — reference for every Liquid tag.
- [Filters](../wiki/Document.Filters) — reference for every Liquid filter.
- [Changelog](../wiki/Document.CHANGELOG) — released versions.
- API reference — the generated TypeScript API, starting at [Liquid](../wiki/Class.Liquid).

## Elsewhere

- [Repository](https://github.com/chr33s/liquid) — source, issues and runnable [demos](https://github.com/chr33s/liquid/tree/main/demo).
- [README](https://github.com/chr33s/liquid#readme) — quick start, contributors and sponsors.
- [npm package](https://www.npmjs.com/package/@chr33s/liquid)
