# Getting started

## Install

1. Download `mE-Publishing.zip` from the [latest release](https://github.com/ekancepts/mE-Publishing/releases/latest).
2. Open the zip and move **mE - Publishing** to Applications.
3. Open it.

It needs macOS 14 or later, on Apple silicon or Intel. Publishing also needs git, which comes with Apple's Command Line Tools: run `xcode-select --install` in Terminal once. Reading needs neither.

## The first screen

When mE opens for the first time it offers three choices:

- **Create a new site.** Choose an empty folder and type the site's title, its web address (for example `https://www.example.com/`), your name, your email and a one-line description. mE makes a starter site there with an About page and a draft welcome post.
- **Open a site folder.** Choose a folder made by mE before. A site folder is one with `site.json` in it.
- **Just read.** Use the reader only. You can make or open a site later in **Settings › Publishing**.

To switch to another site later, use **Settings › General › Site folder › Choose…**.

## The three rooms

mE has three screens. Move between them with the switch at the top of the window, or the keyboard:

| Screen | Key | What it is for |
|---|---|---|
| Home | ⌘0 | Today's note from the front desk, and the newest stories from what you read |
| Write | ⌘1 | Your posts: the list, the editor and the finished page |
| Read | ⌘2 | The sites you follow |

Press **⌘P** to go straight to any post, source, screen or action by typing part of its name. Press **⌘/** to see every shortcut.

## What is in a site folder

Everything about your site is plain files in one folder. You can open them in any editor, and back them up or move them like any other folder.

```
my-site/
  site.json               the site's settings (see below)
  content/
    blog/
      2026-12-18-hello/   one folder per post
        index.md          the post: a few settings, then Markdown
        photo.jpg         its images, beside it
    about/
      index.md            a page: example.com/about/
  site/                   the theme: how the site looks (see Themes)
    base.html  home.html  post.html  list.html  style.css  redirects.txt
    static/               files copied to the site as they are: favicons, a logo
  _site/                  the built site; mE remakes it on every build
```

Don't edit `_site/` by hand: each build deletes and rewrites it.

## The site's settings: site.json

```json
{
  "title": "My Notebook",
  "url": "https://www.example.com/",
  "description": "Notes on what I'm reading",
  "author": { "name": "Sam", "email": "sam@example.com", "url": "https://www.example.com/" },
  "language": "en",
  "postsOnHome": 5,
  "imageWidths": [1600, 800]
}
```

| Setting | What it does |
|---|---|
| `title` | The site's name, in the header, page titles and feeds |
| `url` | The site's web address. Feeds, the sitemap and share links are built from it |
| `description` | One line for the home page, search results and feeds |
| `author` | Your name, email and address, for the feeds |
| `language` | The language of the pages, such as `en` or `fr` |
| `postsOnHome` | How many of the newest posts the home page lists in full |
| `imageWidths` | The widths, in pixels, that images in posts are resized to |

Sites made with mE 0.1.1 or earlier have this file under an older name. They keep working as they are, and you can rename the file to `site.json` once you have mE 0.1.2 or later.

**Settings › General** shows these values. To change them, edit the file in any text editor; you can change the address in **Settings › Publishing** too. The new values take effect at the next build.

## Updates

mE checks for a new version when it opens, and from **mE › Check for Updates…**. When there is one, it offers the download page; it doesn't replace itself.
