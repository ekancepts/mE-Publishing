# Writing

## A new post

Press **⌘N** (or **File › New Post**) and type a title. The post starts as a draft, dated now, in its own folder: `content/blog/2026-12-18-my-title/index.md`.

The Write screen has your posts on the left (drafts, published, and archived ones folded away), the editor in the middle and the finished page on the right. The page uses your site's own theme, so it looks the way it will online.

mE saves as you type. A post's file is only rewritten when you change something.

## The parts of a post

Above the text:

| Field | What it is |
|---|---|
| **Headline** | The post's title |
| **Dateline** | Its date and time, in UTC. **Now** sets the current time. Posts are listed newest first by this date |
| **Tags** | Words separated by commas. Each tag gets a page listing its posts. Tags you have used before are offered as you type |
| **Standfirst** | One sentence that sums up the post. Feeds, search results and share cards show it |
| **Draft / Ready** | A draft is saved but not put on the site. Switch it to Ready when the post should go out with the next publish |

Below the headline is the text, written in Markdown.

## Markdown

| You type | You get |
|---|---|
| `**bold**`, `*italic*` | **bold**, *italic* (or ⌘B, ⌘I) |
| `[a link](https://example.com)` | a link (or ⌘K) |
| `## A heading` | a heading; `###` for a smaller one |
| `- item` or `1. item` | a list |
| `> quoted words` | a quotation |
| `` `code` `` and blocks between ```` ``` ```` lines | code |
| `---` on its own line | a dividing rule |
| `![a description](photo.jpg)` | an image |

Tables work too:

```
| Year | Books |
|------|-------|
| 2025 | 31    |
```

## Images

Drag images onto the editor. Each one is copied into the post's folder and its Markdown line goes in at the cursor. mE then asks for a description: one line that screen readers read aloud and that shows when the picture can't load. You can also add or change it later from the strip of images under the editor.

When the site is built, each image is resized to the widths in `imageWidths` (in `ekancepts.json`) and saved as WebP, or JPEG on Macs that can't write WebP. Browsers pick the size that fits the screen. The original stays beside the post. It isn't put on the site, but it is saved in git, so very large files make the repository large too.

An image on the web works as well: `![a heron](https://example.com/heron.jpg)`. It is linked, not copied.

## Podcasts

Paste an Apple Podcasts link on a line of its own and it becomes a listen card with the artwork, title and length, linking to Apple. mE reads the episode's details once and saves them beside the post (`podcast-<id>.json` and `.jpg`), so the card still works if the episode goes away. Nothing from Apple loads when someone reads your page.

## A post's address

A post lives at `/blog/<name>/`, where the name is its folder name without the date: the folder `2026-12-18-my-title` gives `/blog/my-title/`.

To choose a different address, add a `slug` line to the post's file (see below). If you change the address of a post that is already online, add the old address to `site/redirects.txt` so old links still work. See [Publishing](publishing.md#moving-a-post).

## The post file

Each post is a text file you can also edit in any editor. The settings come first, between `---` lines, then the Markdown:

```
---
title: "Notes from the canal"
date: 2026-12-18T07:30:00
tags: [walks, birds]
description: "A heron, a lock keeper and a cold morning."
draft: true
---

The heron was there before me.
```

| Line | Meaning |
|---|---|
| `title` | The headline. Required |
| `date` | `2026-12-18T07:30:00`, `2026-12-18T07:30` or `2026-12-18`, in UTC. Required |
| `tags` | A list in square brackets |
| `description` | The standfirst |
| `draft` | `true` keeps the post off the site |
| `archived` | `true` puts it away (see below) |
| `slug` | Its own address, instead of the folder name |

## Drafts, archive and deleting

- **Archive Draft** (⌘⌫, or right-click a draft › **Archive**) puts away a draft you're not working on, in the folded **Archived** list. It is kept, but never published. To take a published post off the site, mark it as a draft again, then publish.
- **Restore to Drafts** brings it back.
- **Move to Trash…** (right-click an archived post) puts its folder, text and images, in the macOS Trash. You can put it back from Finder until you empty the Trash.

## Pages

A page is a post without a date, such as About. Make a folder in `content/` with an `index.md` in it: `content/now/index.md` becomes `example.com/now/`. Give it a `title` line; a `slug` line sets a different address. Pages are not listed with the posts, so link to them from your theme or a post.

## Checks before publishing

When you publish, mE looks over each post that is going out and lists anything that needs a look:

- no headline, or no standfirst;
- a date it can't read, or a date in the future (the post goes out at once anyway);
- an image that isn't in the post's folder, or one with no description;
- an image or video bigger than 8 MB;
- a link to a page on your site that doesn't exist;
- links to other sites that seem broken (mE checks them on the web).

These are suggestions. Publishing goes ahead either way.

## Focus and text size

- **⇧⌘F**: focus mode, only the text.
- **⌘=** and **⌘-**: bigger and smaller text. **⌥⌘0** goes back to the standard size.
- **⌘F**, **⌥⌘F**: find, and find and replace.
