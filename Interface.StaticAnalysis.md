[@chr33s/liquid](../wiki/globals) / StaticAnalysis

# Interface: StaticAnalysis

Defined in: [template/analysis.ts:94](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L94)

The result of calling `analyze()`.

## Properties

### globals

> **globals**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:110](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L110)

Variables that are not in scope. These could be a "global" variables that are
expected to be provided by the application developer, or possible mistakes
from the template author.

If a variable is referenced before and after assignment, you should expect
that variable to be included in `globals`, `variables` and `locals`, each with
a different location.

***

### locals

> **locals**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:116](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L116)

Template variables that are added to the template local scope using tags like
`assign`, `capture` or `increment`.

***

### variables

> **variables**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:99](https://github.com/chr33s/liquid/blob/ffa03ba85c4b3860731c466cb03b407560636df2/src/template/analysis.ts#L99)

All variables, whether they are in scope or not. Including references to names
such as `forloop` from the `for` tag.
