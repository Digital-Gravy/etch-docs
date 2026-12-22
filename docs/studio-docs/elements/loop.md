---
title: Loop
---

# Loop

The Loop element in Etch is a ghost element that provides a containing context for loop functionality and gives you access to loop controls. It does not actually output anything in the DOM/canvas itself. 

For more details on how to use loops, see the [Data Sources](../data-sources/) guide.

## Showing part of a list

Add [modifiers](../dynamic-data/dynamic-data-modifiers/basic-modifiers.mdx) to
the loop's data source to show only some of its items. You can do this in the
HTML panel or in the data source box in the loop's properties.

This only affects that loop. Other loops over the same data source still show
everything.

### Only the first few items

`.slice(0, 2)` keeps the first two items. Change the `2` to show a different
number.

<!-- prettier-ignore -->
```html
{#loop data('stories').slice(0, 2) as story}
  <h2>{story.title}</h2>
{/loop}
```

### Only the newest item

A [content query](../content-types/querying-content.md) returns the oldest items
first by default. `.reverse()` puts the newest first, and `.slice(0, 1)` keeps
just that one:

<!-- prettier-ignore -->
```html
{#loop data('stories').reverse().slice(0, 1) as story}
  <h2>{story.title}</h2>
{/loop}
```

:::tip
If the query already sets `orderBy` or `limit`, `.reverse()` only flips that
result. To get the newest items, [sort in the query](../content-types/querying-content.md#the-n-most-recent-pages)
instead.
:::

## Images in a loop

Use a Dynamic Image and pass it the `id` of the item's image field. See
[Images from the Content Hub](dynamic-image.mdx#images-from-the-content-hub).
