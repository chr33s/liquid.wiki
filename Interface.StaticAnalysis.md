[@chr33s/liquid](../wiki/globals) / StaticAnalysis

# Interface: StaticAnalysis

Defined in: [template/analysis.ts:95](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/analysis.ts#L95)

The result of calling `analyze()`.

## Properties

### globals

> **globals**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:111](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/analysis.ts#L111)

Variables that are not in scope. These could be a "global" variables that are
expected to be provided by the application developer, or possible mistakes
from the template author.

If a variable is referenced before and after assignment, you should expect
that variable to be included in `globals`, `variables` and `locals`, each with
a different location.

***

### locals

> **locals**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:117](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/analysis.ts#L117)

Template variables that are added to the template local scope using tags like
`assign`, `capture` or `increment`.

***

### variables

> **variables**: [`Variables`](../wiki/TypeAlias.Variables)

Defined in: [template/analysis.ts:100](https://github.com/chr33s/liquid/blob/9c18a9d581293495f470ec81eb374e23fd35191b/src/template/analysis.ts#L100)

All variables, whether they are in scope or not. Including references to names
such as `forloop` from the `for` tag.
