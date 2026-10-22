[@chr33s/liquid](../wiki/globals) / [Tutorials](../wiki/Document.Tutorials) / API Stability

LiquidJS has two supported layers. Everything else exported from the package root is unstable: it stays available, but it can change without a major version.

## Caller API

Use these from application code:

- Construct a [Liquid](../wiki/Class.Liquid) and call `parse`, `render`, `parseAndRender`, `parseFile`, `renderFile`, `renderToStream`, `renderFileToStream`, or `evalValue`.
- Pass [LiquidOptions](../wiki/Interface.LiquidOptions) to the constructor. Per-render overrides are [RenderOptions](../wiki/Interface.RenderOptions) and [RenderFileOptions](../wiki/Interface.RenderFileOptions).
- Inspect templates with `analyze()` or `parseAndAnalyze()`. Both return a [StaticAnalysis](../wiki/Interface.StaticAnalysis). That object is the analysis contract. `variables`, `fullVariables`, `variableSegments`, `globalVariables`, `globalFullVariables`, and `globalVariableSegments` only project `variables` and `globals` from it. `globals` on an analysis means names the template did not assign. `globals` on options means the fallback scope. They are not the same value.
- Register extensions with `registerTag`, `registerFilter`, `unregisterTag`, `unregisterFilter`, and `plugin`.
- Adapt Express with `express()`. See [Use in Express](../wiki/Tutorials.Document.Use-in-Express).

`render`, `parseAndRender`, and `renderFile` return a string. `evalValue` returns the expression's value. A top-level `break` or `continue` does not escape as a symbol from those string methods.

Rendering again with the same [Context](../wiki/Class.Context) is not a retry. `assign`, `increment`, and `decrement` mutate that scope, so a second render is a different run.

Invalid constructor options throw [LiquidOptionError](../wiki/Class.LiquidOptionError). The message text is the contract; `name` is `LiquidOptionError` and `code` is `OPTION_ERROR`. A missing template throws [LiquidLookupError](../wiki/Class.LiquidLookupError) with `code` still set to `ENOENT`. Limit failures throw [LiquidLimitError](../wiki/Class.LiquidLimitError) (`LIMIT_EXCEEDED`) unless render wraps them as [RenderError](../wiki/Class.RenderError). Template failures use [TokenizationError](../wiki/Class.TokenizationError), [ParseError](../wiki/Class.ParseError), [RenderError](../wiki/Class.RenderError), [UndefinedVariableError](../wiki/Class.UndefinedVariableError), or [LiquidErrors](../wiki/Class.LiquidErrors). Those classes, plus the option, limit, and lookup errors, are [LiquidFailure](../wiki/TypeAlias.LiquidFailure). Narrow with [isLiquidFailure](../wiki/Function.isLiquidFailure).

`AssertionError` is not a template or option failure. Do not catch it to handle user input.

Each engine gets its own `globals` and `operators` when you omit them. Mutating `defaultOptions.globals` or `defaultOptions.operators` does not affect engines created afterwards.

## Extension protocol

Tags, filters, drops, and filesystem adapters use this layer:

- Subclass [Tag](../wiki/Class.Tag). The engine calls the constructor with the tag token, remaining tokens, the [Liquid](../wiki/Class.Liquid) instance, and the current parser. The parser is the fourth argument. [Tag](../wiki/Class.Tag) does not store it, and `Liquid.parser` is deprecated.
- `render` may return a value, a Promise, or a generator. The same three shapes apply to filters and to [FS](../wiki/Interface.FS) methods (`readFile`, `exists`, `contains`). Yield or await [Emitter.write](../wiki/Interface.Emitter#write). See [Sync and Async](../wiki/Tutorials.Document.Sync-and-Async).
- Generator methods on `Liquid` (`_render`, `_parseAndRender`, `_parseFile`, `_parsePartialFile`, `_parseLayoutFile`, `_renderFile`, `_evalValue`) are that protocol. The underscore is not privacy.
- Tag implementations use [Value](../wiki/Class.Value), [Hash](../wiki/Class.Hash), [Context](../wiki/Class.Context), [TagToken](../wiki/Class.TagToken), and [TopLevelToken](../wiki/TypeAlias.TopLevelToken).
- Drops subclass [Drop](../wiki/Class.Drop). A custom filesystem implements [FS](../wiki/Interface.FS).

Re-register a built-in filter from the exported `filters` object. That object is a snapshot of the built-in handlers, not a live view of an engine.

## Unstable exports

Tokenizer, token classes other than the tag and top-level types above, `evalToken`, `evalTokenValue`, `assert`, `toPromise`, `createTrie`, `TypeGuards`, `pendingLoads`, and `renderer` are not a supported API. Importing them from the package root still works. Do not depend on their shape.
