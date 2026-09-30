[@chr33s/liquid](../wiki/globals) / [Tutorials](../wiki/Document.Tutorials) / The Liquid Template Language

Liquid is a template language originally implemented in Ruby and used by Shopify, Jekyll, and GitHub Pages. LiquidJS implements it in JavaScript; see [Differences with Shopify/liquid](../wiki/Tutorials.Document.Differences-with-Shopify-Liquid) for compatibility notes.

There are 2 types of markups in LiquidJS:

- **Tags**. A tag consists of a tag name and optional arguments wrapped between `{%` and `%}`.
- **Outputs**. An output consists of a value and a list of filters, which is optional, wrapped between `{{` and `}}`.

> **Live Demo**
>
> Before going into the details, here are runnable demos to play around with: <https://github.com/chr33s/liquid/tree/main/demo>.

## Outputs

**Outputs** are used to output variables, which can be transformed by filters, into HTML. The following template will insert the value of `username` into the input's value:

```liquid
<input type="text" name="user" value="{{username}}">
```

Values in output can be transformed by **filter**s before output. To append a string after the variable:

```liquid
{{ username | append: ", welcome to LiquidJS!" }}
```

Filters can be chained:

```liquid
{{ username | append: ", welcome to LiquidJS!" | capitalize }}
```

A complete list of filters supported by LiquidJS can be found [here](../wiki/Document.Filters).

## Tags

**Tags** are used to control the template rendering process, manipulating template variables, interacting with other templates, etc. For example `assign` can be used to define a variable that can be later used in the template:

```liquid
{% assign foo = "FOO" %}
```

Typically tags appear in pairs with a start tag and a corresponding end tag. For example:

```liquid
{% if foo == "FOO" %}
    Variable `foo` equals "FOO"
{% else %}
    Variable `foo` does not equal "FOO"
{% endif %}
```

A complete list of tags supported by LiquidJS can be found [here](../wiki/Document.Tags).
