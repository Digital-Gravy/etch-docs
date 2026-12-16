---
title: Rich Text Editor
sidebar_position: 30
---

# Rich Text Editor

The **Rich Text Editor** lets you write a Content Hub item's text in a clean
writing view, without opening the Builder. It edits the same blocks the Builder
does: headings, paragraphs, lists, quotes, links and media you write here show
up on the canvas, in previews and in the published site exactly as if you had
added them in the Builder. There is no second copy of your content.

:::caution Experimental
The Rich Text Editor is experimental. It may change before it's final. Turn it
on per project in **Settings → Experimental → Content Hub Rich Text Editor**.

Turning the switch off only hides the editor. Nothing you've already saved
changes.
:::


## Open an item in Rich Text

1. In the **Content Hub**, open an item.
2. In the **Etch content** card, select **Open in Rich Text**.

![The Etch content card with the Open in Rich Text button](./img/rich-text-open.png)

The item opens in a writing view with the title at the top. Select **Open in
Builder** at any time to work on the canvas instead; unsaved text carries over.

### When Rich Text isn't offered

Rich Text only opens an item it can rebuild **exactly as it is**. Before
offering the button, Studio converts the item and checks that nothing would
change. If it can't promise that, the button doesn't appear, and the card says
why, so you can edit the item in the Builder instead. The reasons are:

- The content holds **components, loops** or other Builder blocks.
- It holds **elements Rich Text can't edit yet** (a `<figure>` or a caption, for
  example, or a `<video>` with `<source>` children).
- It **nests sections and containers** in a way Rich Text can't keep fixed.
- It holds **dynamic data**: any `{` in text or attributes.
- It couldn't be edited without changing it.

This is deliberately strict. Two text blocks side by side, or an empty
`<strong>`, will keep an item in the Builder even though the HTML would look the
same.

## Writing

### Block types

Type these at the start of a line, or use the slash menu (below):

| Type    | Result            |
| ------- | ----------------- |
| `# `    | Heading 1         |
| `## ` … `###### ` | Heading 2 to 6 |
| `- `    | Bulleted list     |
| `1. `   | Numbered list     |
| `> `    | Quote             |
| `---`   | Divider           |

Turning a block into another type keeps its classes, attributes and styles.

### Slash menu

Type <kbd>/</kbd> at the start of a block or after a space to open the menu,
then keep typing to filter it (`/heading 2`, `/img`, `/hr`). Use the arrow keys
and <kbd>Enter</kbd> to pick, <kbd>Esc</kbd> to close it.

The menu has three groups:

- **Text blocks**: Paragraph, Heading 1–6, Bulleted list, Numbered list, Quote,
  Divider.
- **Media**: Image or video, Embed from URL.
- **Inline**: Bold, Italic, Underline, Strikethrough, Link. With nothing
  selected, an inline format applies to the text you type next.

![The slash menu listing the text blocks](./img/rich-text-slash-menu.jpg)

Picking a command is its own undo step, so <kbd>Cmd/Ctrl</kbd> + <kbd>Z</kbd>
gives you back what you typed.

### Formatting text

Select text and the formatting toolbar appears above it:

![The formatting toolbar over selected text](./img/rich-text-toolbar.jpg)

| Format        | Shortcut                                              | Markdown   |
| ------------- | ----------------------------------------------------- | ---------- |
| Bold          | <kbd>Cmd/Ctrl</kbd> + <kbd>B</kbd>                    | `**text**` |
| Italic        | <kbd>Cmd/Ctrl</kbd> + <kbd>I</kbd>                    | `*text*`   |
| Underline     | <kbd>Cmd/Ctrl</kbd> + <kbd>U</kbd>                    |            |
| Strikethrough | <kbd>Cmd/Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | `~~text~~` |

To reach the toolbar from the keyboard, press <kbd>Alt</kbd> + <kbd>F10</kbd>;
<kbd>Esc</kbd> returns you to the text.

While you write, <kbd>Cmd/Ctrl</kbd> + <kbd>I</kbd> is Italic, not the
Command Bar's shortcut, and <kbd>Cmd/Ctrl</kbd> + <kbd>S</kbd> saves the whole
item: title, fields and text.

If a `<strong>` was written as `<b>` in the Builder, it stays `<b>`. Bold,
italic and the other formats keep the element they were created with.

### Empty lines

<kbd>Enter</kbd> on a paragraph at the top level, or inside a section or
container, leaves an empty line that is saved as a `<br>`, not an empty `<p>`.
Typing in it turns it into a paragraph. Everywhere else, <kbd>Enter</kbd>
splits the block and carries bold or italic on to the next line.

### Links

Select text and choose **Link** in the toolbar, or use `/link`, to set a
destination. Only web, email, telephone and relative destinations are accepted.

![The link address field](./img/rich-text-link.jpg)

Changing where a link goes keeps its `target`, `rel`, class and styles.

Select a link to preview it: its title, description and image. Studio reads them
from the page on its servers, only from the public web, and only briefly. If the
page can't be read, you see the address alone. A page path opens on the
project's published site, so **Open** appears only when the project has a site
URL.

Links already in the content can't be followed from the editor.

### Lists, quotes and dividers

- Lists nest. An item holds its own text and then any nested lists, as an Etch
  `<li>` does.
- A quote holds paragraphs. A quote that holds anything else, a heading for
  example, keeps the item in the Builder.
- A divider stands between blocks. The cursor can't enter it, but the block bar
  can move, copy and delete it.

## Block controls

Hover a block to get its **block bar**; select **Block options** or press
<kbd>Alt</kbd> + <kbd>Enter</kbd> with the cursor in the block to open its menu.
![The block menu open on a paragraph](./img/rich-text-block-menu.jpg)

Depending on the block you can:

- **Duplicate**, always below the original, which keeps its attributes. The copy
  starts without the original's `id`, so no `id` is duplicated.
- **Move up** / **Move down**.
- **Delete**.
- Change the block type, or turn it into a **Bulleted list** or **Numbered
  list**.
- **Remove list formatting** or **Remove quote formatting**.

Select several paragraphs to turn them into one list: each paragraph becomes an
item of its own. A selection that contains a heading can't become a list.

| Action          | Shortcut                                                   |
| --------------- | ---------------------------------------------------------- |
| Move up / down  | <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd>               |
| Duplicate above / below | <kbd>Shift</kbd> + <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> |
| Duplicate below | <kbd>Cmd/Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd>      |

When you delete a block, an **Undo** notice appears. Every block action is its
own undo step.

## Images, videos and embeds

Use `/` → **Image or video** or **Embed from URL**.

- **Image or video** opens the **Asset Manager**. An image is added the way the
  Builder adds one, by asset, so it keeps working with responsive images; a
  video is added by its asset URL.
- **Embed from URL** takes an address and picks the right element for it: a
  YouTube page becomes a privacy-friendly `youtube-nocookie.com` embed, a Vimeo
  page a Vimeo player embed, and a video or image file a `<video>` or `<img>`.
  Anything else is refused with _Enter a YouTube, Vimeo, video or image URL_.

Media appears as a preview you can't type into, with **Replace Content** and
**Remove Content** buttons over it. The block menu has Replace too (**Replace media** for library
files, **Replace content** for addresses). Replace asks the way the media was
added: from the Asset Manager, or for an address.

- Replacing media with media **of the same kind** keeps the block's classes and
  styles, and drops what described the old file.
- Replacing it with **another kind** (an image with a video) starts a new block.

## Sections and containers

If your item has sections or containers, you write inside them, but you can't
remove, merge, split or move them. A change that would touch more than one of
them (a block type or format applied across a boundary, for instance) is refused
as a whole, and the editor tells you why. Use the Builder to change the layout.

## Saving, discarding and undo

- **Save** in the writing view saves the text. <kbd>Cmd/Ctrl</kbd> + <kbd>S</kbd>
  saves the whole item: title, fields and text.
- **Discard** puts the text back to what was last saved.
- Leaving the item with unsaved text asks first, as it does for the title and
  fields. **Exit** appears only when nothing has changed.
- Everything you do in one Rich Text session is a **single undo step** on the
  Builder's canvas. Inside the editor, undo and redo work as usual; leaving the
  writing view ends that history.
- Unsaved changes on the canvas are taken into account: add a component on the
  canvas and Rich Text is no longer offered for that item.
