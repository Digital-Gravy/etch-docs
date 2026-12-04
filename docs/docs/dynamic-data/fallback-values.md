---
title: Fallback Values
sidebar_position: 60
---

# Fallback Values

A dynamic expression can name a fallback for when its value is missing or empty. Write `||` or `??` between the value and the fallback:

```html
<h2>{item.title || "Untitled"}</h2>
<p>{item.subtitle ?? "No subtitle"}</p>
```

This replaces a pair of conditions that shows the value when it exists and a default otherwise; see [Showing a Default Value](../conditional-logic/basic-conditions.md#showing-a-default-value). The fallback can be text in quotes, a number, or another dynamic data key. The builder and the published page resolve fallbacks the same way, so the canvas shows what visitors see.

## `||` and `??`

The two operators differ in which values they skip:

| Operator | Uses the fallback when the value is |
| --- | --- |
| `\|\|` | missing (`null`), `false`, `0` or an empty string `""` |
| `??` | missing (`null`) only |

Use `||` when an empty field should show the fallback, for example a title or an excerpt left blank. Use `??` when an empty string, `0` or `false` is a real value that should stay, for example a stock count of `0`:

| Expression | `item.stock` is `0` | `item.stock` is missing |
| --- | --- | --- |
| `{item.stock \|\| "n/a"}` | `n/a` | `n/a` |
| `{item.stock ?? "n/a"}` | `0` | `n/a` |

`||` follows JavaScript's rules: the text `"0"` and an empty list count as values and are kept.

## Chains

Add more operands to try several sources in order. The first value that counts wins:

```html
<p>{item.excerpt || item.acf.summary || "Read more inside."}</p>
```

When no operand has a value, the expression takes the last operand's value. A chain that ends in a key which is missing too outputs nothing in text.

You can mix both operators in one expression. `??` groups first, so `{a ?? b || c}` reads as `a`, else `b || c`.

## Where fallbacks work

Fallbacks work wherever a dynamic expression does: in text, in attributes and in component properties.

```html
<img src="{item.image.url || '/wp-content/uploads/placeholder.jpg'}" alt="{item.image.alt || item.title}" />
<a href="{item.acf.link || item.permalink}">{item.acf.link_label || "View details"}</a>
```

Each operand is a full expression, so [modifiers](./dynamic-data-modifiers/basic-modifiers.mdx) work on any of them. Here a tagline of only spaces becomes empty after `.trim()` and shows the fallback:

```html
<p>{item.acf.tagline.trim() || "Made to order."}</p>
```

`||` and `??` inside quotes or brackets stay part of that operand. `{item.list.join(" || ") || "None"}` joins with `" || "` and only then falls back.

Inside an `{#if}` condition, `||` is the [OR operator](../conditional-logic/advanced-conditions.md) and checks whether any side is true.
