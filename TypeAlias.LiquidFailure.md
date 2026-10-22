[@chr33s/liquid](../wiki/globals) / LiquidFailure

# Type Alias: LiquidFailure

> **LiquidFailure** = [`TokenizationError`](../wiki/Class.TokenizationError) \| [`ParseError`](../wiki/Class.ParseError) \| [`RenderError`](../wiki/Class.RenderError) \| [`UndefinedVariableError`](../wiki/Class.UndefinedVariableError) \| [`LiquidErrors`](../wiki/Class.LiquidErrors) \| [`LiquidOptionError`](../wiki/Class.LiquidOptionError) \| [`LiquidLimitError`](../wiki/Class.LiquidLimitError) \| [`LiquidLookupError`](../wiki/Class.LiquidLookupError)

Defined in: [util/error.ts:116](https://github.com/chr33s/liquid/blob/b7b0ae1e7d75b3bd1d46a988fad30a5d2f28a6a6/src/util/error.ts#L116)

Template, option, limit, and lookup failures. Narrow with [isLiquidFailure](../wiki/Function.isLiquidFailure). Lookup failures keep `code` set to `ENOENT`.
