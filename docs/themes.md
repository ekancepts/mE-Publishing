# Themes

How your site looks is set by the files in its `site/` folder. A new site starts with mE's starter theme: a hand-drawn sky across the top, vines down the sides and a garden at the foot of each page. Change any of these files and the next build, and the preview in Write, use them.

```
site/
  base.html      the frame around every page: head, header, footer
  home.html      the home page
  post.html      a post or a page
  list.html      the archive, the tags list and each tag's page
  style.css      the styles, put inside every page
  redirects.txt  old addresses to new ones
  static/        files copied to the site as they are
```

## Adding a logo, favicons and other files

Needs mE 0.1.1 or later.

Anything you put in `site/static/` is copied into the built site unchanged, keeping its folder structure. Use it for favicons, a logo, a social card image, or a downloadable file.

```
site/static/favicon.ico          →  example.com/favicon.ico
site/static/favicon.svg          →  example.com/favicon.svg
site/static/apple-touch-icon.png →  example.com/apple-touch-icon.png
site/static/brand/logo.png       →  example.com/brand/logo.png
```

Then point to them from `base.html`, inside `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

And put the logo in the header wherever you like:

```html
<a href="/" class="logo"><img src="/brand/logo.png" alt="" width="64" height="64"></a>
```

A few rules:

- Files and folders whose names start with a dot, such as `.DS_Store` or `.well-known/`, are skipped.
- If a static file has the same name as a file mE makes (such as `index.html` or `feed/feed.xml`), mE's own file wins.

## Templates

Templates are HTML with a few placeholders:

| Write | Gets |
|---|---|
| `{{name}}` | the value as text, made safe for HTML |
| `{{{name}}}` | the value as HTML, unchanged |
| `{{#name}} … {{/name}}` | what is between, only when the value isn't empty |

That's the whole language: there are no loops or conditions beyond this. mE writes the lists (latest posts, archive, tags) as HTML for you.

### Values in base.html

| Value | What it is |
|---|---|
| `title` | This page's title, with the site's name after it |
| `description` | This page's description: a post's standfirst, or its first words |
| `canonical` | This page's full address. Empty on the 404 page |
| `body` | The page itself, from `home.html`, `post.html` or `list.html` |
| `kind` | `home`, `post`, `list` or `page` |
| `pageName` | This page's own name: `home`, `about`, `blog`, `tags`, `tags-travel`, `blog-my-post`, `404`. Needs mE 0.1.1 or later |
| `ogType` | `article` for posts, `website` for everything else |
| `published` | A post's date and time, for feeds and share cards. Empty on other pages |
| `siteTitle`, `siteDescription`, `siteUrl`, `language` | From `ekancepts.json` |
| `year` | The current year, for a copyright line |
| `css` | The contents of `style.css` |
| `sky`, `titleCloud`, `navArt`, `skyScript`, `growthLeft`, `growthRight`, `rootsLeft`, `rootsRight` | The starter theme's drawings and the small script that moves the sky. Leave them out if you don't want them |

### Values in the other templates

| Template | Values |
|---|---|
| `home.html` | `siteTitle`, `siteDescription`, `latest` (the newest posts, as many as `postsOnHome`, with their standfirst, date and tags), `byYear` (every post, grouped by year) |
| `post.html` | `title`, `date` (such as 18 December 2026), `dateHtml` (the same, for a `<time>` tag), `tags` (links), `content` (the post), `nextprev` (links to the previous and next posts). Pages use it too, with no date, tags or links |
| `list.html` | `heading`, `intro`, `list` |

## Styling one page

`base.html` can put the page's kind and name on the `<body>`:

```html
<body class="kind-{{kind}} page-{{pageName}}">
```

Then `style.css` can style a single page. For example, to show a picture above the About page only:

```css
.page-about main::before {
  content: ""; display: block; width: 320px; aspect-ratio: 1; margin: 0 auto 24px;
  background: url(/brand/portrait.png) center / contain no-repeat;
}
```

## Colours and dark mode

The starter theme's colours are four values at the top of `style.css`:

```css
:root {
  --ink: #111111;    /* text and drawings */
  --paper: #ffffff;  /* background */
  --grey: #555555;   /* dates and small print */
  --rule: #cfcfcf;   /* lines and boxes */
}
@media (prefers-color-scheme: dark) {
  :root { --ink: #ffffff; --paper: #111111; --grey: #b0b0b0; --rule: #3a3a3a; }
}
```

The drawings use the ink colour, so changing these four lines recolours the whole site, light and dark. The night sky has its own colour in `.sky-night`.

## What a theme can load

On Netlify and Cloudflare Pages, the security headers mE writes (see [Publishing](publishing.md#security-headers)) let a page load:

- images from your site and from anywhere on the web;
- audio and video from your site and from the web;
- styles and scripts written inside the page.

They block stylesheets, scripts and web fonts loaded from separate files. So keep styles in `style.css`, which mE puts inside every page, and scripts inside a `<script>` tag in `base.html`. Use fonts the reader's computer already has, such as `Georgia, serif` or `system-ui, sans-serif`.

## Starting over

The starter theme is built into mE. To get a fresh copy, make a new site (**Settings › Publishing › Create a new site**) in an empty folder and copy its `site/` folder across.
