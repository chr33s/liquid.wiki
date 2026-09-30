[@chr33s/liquid](../wiki/globals) / LiquidFailure

# Type Alias: LiquidFailure

> **LiquidFailure** = [`TokenizationError`](../wiki/Class.TokenizationError) \| [`ParseError`](../wiki/Class.ParseError) \| [`RenderError`](../wiki/Class.RenderError) \| [`UndefinedVariableError`](../wiki/Class.UndefinedVariableError) \| [`LiquidErrors`](../wiki/Class.LiquidErrors) \| [`LiquidOptionError`](../wiki/Class.LiquidOptionError) \| [`LiquidLimitError`](../wiki/Class.LiquidLimitError) \| [`LiquidLookupError`](../wiki/Class.LiquidLookupError)

Defined in: [util/error.ts:116](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/util/error.ts#L116)

Template, option, limit, and lookup failures. Narrow with [isLiquidFailure](../wiki/Function.isLiquidFailure). Lookup failures keep `code` set to `ENOENT`.
