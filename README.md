# mE - Publishing

A Mac app for writing a blog and following the sites you like, made to feel like a small newspaper office.

<img src="docs/screenshot.png" width="880" alt="The Write screen in mE - Publishing: a list of posts on the left, a Markdown draft in the middle and the finished page beside it">

*Writing a post, with the finished page beside it. The blog shown is an example.*

- **Write.** Posts are plain Markdown files in a folder on your Mac, with a live preview of the finished page beside the text. Drop in images, keep drafts, and use focus mode when you only want the words.
- **Publish.** mE builds your site as plain web pages, shows which files will change, then commits and pushes them with git. Any host that serves a folder of files works, and the app has steps for Netlify, GitHub Pages, Cloudflare Pages, Vercel and your own server.
- **Read.** Follow RSS, Atom and JSON feeds. The mE Daily lays out the newest stories as a front page. Star articles, write about them, and import your subscriptions as OPML.
- **Get around fast.** Press ⌘P to go to any post, source, screen or action. Press ⌘/ for every shortcut.

## Install

1. Download `mE-Publishing.zip` from the [latest release](https://github.com/ekancepts/mE-Publishing/releases/latest).
2. Open the zip and move **mE - Publishing** to Applications.
3. Open it, then choose **Create a new site**, **Open a site folder** or **Just read**.

Needs macOS 14 or later, on Apple silicon or Intel. The app is signed and notarized by Apple.

Publishing also needs git, which comes with Apple's Command Line Tools (`xcode-select --install`), and a git repository you can push to. Reading needs neither.

## How to use it

The [guide](docs/README.md) covers everything: [getting started](docs/getting-started.md), [writing](docs/writing.md), [publishing](docs/publishing.md), [reading](docs/reading.md), [themes](docs/themes.md) (including your own logo and favicons) and [keyboard shortcuts](docs/shortcuts.md).

## Privacy

mE has no account, no analytics and no server of its own. Your posts stay in your site folder, and your subscriptions and reading history stay on your Mac.

It connects to the internet to fetch the feeds you follow and the pictures in them, to open pages you ask for, to look up Apple Podcasts links in your posts, to push your site and check it is live, and to ask GitHub whether there is a newer version of mE.

## Updates

mE checks for a new version when it opens and offers the download page. It does not replace itself.

## Problems and ideas

Please [open an issue](https://github.com/ekancepts/mE-Publishing/issues).

## License

mE is free to download and use. The source code is not published. © 2026 ekancepts. All rights reserved.
