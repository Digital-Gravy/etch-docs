---
title: Querying Content
sidebar_position: 10
---

# Querying Content

`queryContent()` reads your project's own content: pages, and any
[content type](README.md) you've defined. It's available inside a
[JavaScript data source](../data-sources/javascript.md), and nowhere else.

These examples use [Flat Records](README.md#flat-records). With that setting
off, use `fields.` for custom field reads, filters and sorts.

```js
return await queryContent({
	type: 'course',
	where: { level: 'beginner' },
	orderBy: 'title',
	order: 'asc',
	limit: 10
});
```

Whatever it returns becomes the value of `data('key')`, ready to loop:

<!-- prettier-ignore -->
```html
{#loop data('beginnerCourses') as course}
  <article>
    <h2>{course.title}</h2>
    <p>{course.level}</p>
    <a href="{getPath(course.id)}">Read more</a>
  </article>
{/loop}
```

## The query

Every clause is optional. `queryContent()` with no arguments reads every page.

| Clause          | Type                | Meaning                                                                       |
| --------------- | ------------------- | ----------------------------------------------------------------------------- |
| `type`          | string              | A content type's **key**. Defaults to `page`.                                 |
| `where`         | object              | Filters, keyed by field name.                                                 |
| `orderBy`       | string              | The field to sort by.                                                         |
| `order`         | `'asc'` \| `'desc'` | Sort direction.                                                               |
| `limit`         | number              | How many to take. `-1` means all of them.                                     |
| `offset`        | number              | How many to skip.                                                             |
| `relationDepth` | number `0`–`5`      | Levels of [relationship links](#relationship-fields) to resolve. Default `3`. |
| `omit`          | string[]            | A record's own keys to [leave out](#leaving-keys-out) of every item.          |

The query runs **in the database**. A `limit` of 10 fetches ten rows, not a
thousand rows filtered down to ten afterwards, so paging and filtering stay
cheap as a project grows.

## `where`

Keys are field names, values are conditions. A bare value means equality:

```js
where: {
	level: 'beginner'
}
```

Everything else is an operator object:

| Operator     | Example                                       | Matches                 |
| ------------ | --------------------------------------------- | ----------------------- |
| `not`        | `{ level: { not: 'beginner' } }`               | Not equal to            |
| `in`         | `{ level: { in: ['beginner', 'advanced'] } }`  | Any of                  |
| `contains`   | `{ title: { contains: 'guide' } }`             | Substring               |
| `gt` / `gte` | `{ id: { gte: 100 } }`                         | Greater than / or equal |
| `lt` / `lte` | `{ id: { lt: 50 } }`                           | Less than / or equal    |

Multiple keys are combined, and all of them must match:

```js
return await queryContent({
	where: {
		id: { gte: 12 },
		title: { contains: 'guide' }
	},
	orderBy: 'createdAt',
	order: 'desc'
});
```

`in` takes at least one value. `gt`/`gte`/`lt`/`lte` take numbers; `contains`
takes a string.

## Which fields you can filter and sort by

With Flat Records on, use built-in keys `id`, `title`, `contentTypeId`,
`createdAt` and `updatedAt`, or a custom field's key, such as `level`. `slug`
refers to an authored field, not a URL decided by a route:

```js
return await queryContent({
	type: 'course',
	where: { level: 'beginner', duration: { lte: 60 } },
	orderBy: 'duration'
});
```

Built-in and custom keys can be mixed in `where` and `orderBy`. Values compare
as the field's type: a number field compares as a number, a boolean as a
boolean.

With Flat Records off, write `where: { 'fields.level': 'beginner' }` and
`orderBy: 'fields.duration'`. In that mode, bare `slug` refers to the legacy
[route-derived slug](../routing/README.md#thisslug-and-thisishomepage-deprecated).

**An item with no value for the field matches nothing** — not even `not`. A
valid field key that no item has also matches nothing. Check your spelling
in the Data Manager preview if a filter returns fewer items than expected.

## What comes back

An array of records. With Flat Records on, custom field values sit beside
built-in keys. For example, one record from a query with `omit: ['content']`
looks like this (some keys omitted for clarity):

```json
{
  "id": 12,
  "title": "Morning Vinyasa",
  "contentTypeId": 4,
  "level": "beginner",
  "duration": 45,
  "createdAt": "2026-08-01T09:12:00.000Z",
  "updatedAt": "2026-08-04T14:03:00.000Z"
}
```

Read `{course.level}` in markup. With Flat Records off, read
`{course.fields.level}` instead. To link to the page in either mode, use
`{getPath(course.id)}` in the template. `getPath()` isn't available inside
a JavaScript data source, so return the ID if the template needs a link.

The Data Manager's preview pane shows the real records for your query, which is
the quickest way to confirm a shape before writing the loop.

## Relationship fields

A relationship field resolves to the record it links to, in the same project
shape as the rest of the results. That record's own links are resolved too,
three levels deep by default. A link past the last resolved level is the
`id` it points at.

On a densely linked content model the payload multiplies with every level and
can exhaust the sandbox's memory. Pass `relationDepth` to resolve less:

```js
return await queryContent({
	type: 'course',
	relationDepth: 1
});
```

| `relationDepth` | Result                                             |
| --------------- | -------------------------------------------------- |
| `0`             | Every link stays the `id` it points at             |
| `1`             | Only directly linked records are resolved          |
| `3`             | The default                                        |
| `5`             | The maximum; anything higher is an `invalid query` |

## Leaving keys out

`omit` lists a record's own keys to leave out of every item, linked records
included. `content` is the one that matters: a block tree is most of a record,
so a menu or listing that doesn't need the block tree can leave it out:

```js
return await queryContent({ type: 'course', omit: ['content'] });
```

Supported keys are `title`, `contentTypeId`, `contentType`, `content`,
`createdAt`, `updatedAt`, `fields`, `slug` and `isHomepage`. `id` always stays.
Use `omit: ['fields']` to leave out all custom field values and skip resolving
relationship links, in either mode. On a flat project, `slug` and `isHomepage`
are already absent unless you defined fields with those names. A key you
omit can still be used in `where` and `orderBy` if it is queryable.

If a loop needs only a few values, return a compact projection instead of the
raw records:

```js
const courses = await queryContent({
	type: 'course',
	relationDepth: 1,
	omit: ['content']
});

return courses.map((course) => ({
	title: course.title,
	id: course.id,
	instructor: course.instructor?.title
}));
```

## Errors

`queryContent()` throws, which fails the data source and shows the reason in the
Data Manager:

| Message                                                                                                                     | Cause                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `content type "course" does not exist`                                                                                      | No type with that key in this project                                                                           |
| `invalid query: Unknown field …` | A filter or sort key that isn't valid for this project: check the `fields.` prefix and the built-in keys listed above. |
| `invalid query: limit: must be a positive number, or -1 for no limit`                                                       | A malformed clause; the message names the problem                                                               |
| `queryContent failed: …`                                                                                                    | Anything else                                                                                                   |

Catch it yourself if you'd rather degrade quietly:

```js
try {
	return await queryContent({ type: 'course', limit: 6 });
} catch {
	return [];
}
```

## Recipes

### The N most recent pages

```js
return await queryContent({
	orderBy: 'createdAt',
	order: 'desc',
	limit: 3
});
```

### One course by an authored slug field

If your flat `course` type defines a text field keyed `slug`, look it up by
that value:

```js
const [slug] = args;
const [course] = await queryContent({ type: 'course', where: { slug }, limit: 1 });

return course;
```

Used as `{data('courseBySlug', 'morning-vinyasa').title}`. This does not look
up a published path.

### Paged listing driven by arguments

```js
const [page = 1, perPage = 10] = args;

return await queryContent({
	type: 'course',
	orderBy: 'title',
	order: 'asc',
	limit: Number(perPage),
	offset: (Number(page) - 1) * Number(perPage)
});
```

### A type's pages, grouped

See [grouping content for nested loops](../data-sources/javascript.md#grouping-content-for-nested-loops).

## Remember when this runs

Queries resolve **while the site is being built**, not when a visitor arrives.
The deployed site is static HTML with the results already in it. Add a page and
the live site won't show it until the next deploy.

## Next

- [JavaScript sources](../data-sources/javascript.md): the sandbox queries run in
- [Content Types](README.md): defining the types you query
- [Data Sources](../data-sources/README.md): using the result across your site
