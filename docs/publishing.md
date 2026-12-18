# Publishing

## How it works

mE builds your whole site on your Mac into the `_site/` folder: plain HTML pages, your images, an Atom feed (`/feed/feed.xml`), a JSON feed (`/feed/feed.json`), a sitemap and a 404 page. It then saves the site folder with git and pushes it to a repository online. Your host watches that repository and serves `_site/` each time you push. Nothing is built on the host, so there is nothing to set up there except the folder name.

mE uses your Mac's own git and SSH key. It stores no passwords.

## Setting up, once

Open **Settings › Publishing** and follow its numbered steps.

**1. Start a git repository.** If the site folder isn't a git repository yet, press **Start a git repository**.

**2. Connect a remote.** Make an empty repository on GitHub, GitLab or Bitbucket (without a README). Paste its SSH address (for example `git@github.com:you/my-site.git`), press **Save**, then **Test connection**.

If the test says *Permission denied*, your Mac has no SSH key that the host knows. In Terminal, run:

```
ssh-keygen -t ed25519
```

Then add the contents of `~/.ssh/id_ed25519.pub` to your account's SSH keys on the host's website, and test again.

**3. Set the site's address.** Type the address readers will use, such as `https://www.example.com/`, and save. Feeds, the sitemap and share links are built from it.

**4. Pick a host.** Choose one below. For Netlify and GitHub Pages, mE can write the one settings file the host needs; press its button, then publish once so the file is in the repository.

### Netlify

1. Let mE write `netlify.toml`, and publish once.
2. On app.netlify.com: **Add new project › Import an existing project**, then your git host and this repository.
3. Netlify reads `netlify.toml`: publish directory `_site`, no build command. Deploy.
4. Under **Domain management › Add a domain**, add your own address. Put the same address in step 3 above.

### GitHub Pages

1. Let mE write `.github/workflows/pages.yml`, and publish once.
2. On GitHub, in the repository's **Settings › Pages › Build and deployment**, set **Source** to **GitHub Actions**.
3. Each push now runs the workflow, which puts `_site/` online. The **Actions** tab shows each run.

GitHub Pages ignores `_headers` and `_redirects`, so redirects from old addresses don't work there. Pages from a private repository needs a paid GitHub plan.

### Cloudflare Pages

1. On dash.cloudflare.com: **Workers & Pages › Create › Pages › Connect to Git**, then this repository.
2. Framework preset: **None**. Build command: leave it empty. Build output directory: `_site`.
3. **Save and Deploy**. Cloudflare Pages reads `_headers` and `_redirects`, like Netlify.
4. Under **Custom domains**, set up your address, then put it in step 3 above.

### Vercel

1. On vercel.com: **Add New › Project**, and import this repository.
2. Framework Preset: **Other**. Override the Build Command and leave it empty. Output Directory: `_site`.
3. Deploy. Vercel doesn't read `_headers` or `_redirects`, so redirects from old addresses don't work there.
4. Under **Settings › Domains**, add your address, then put it in step 3 above.

### Your own server

Any web server can serve `_site/` as it is. The simplest way is to copy it up after publishing:

```
rsync -av --delete _site/ you@server:/var/www/site/
```

To make it automatic, give the server a bare git repository with a `post-receive` hook that checks out the pushed commit and copies `_site/` into the web root. Then use that repository as the remote in step 2.

## Publishing

Press **⇧⌘P** (or **File › Publish…**). mE:

1. **Builds** the site, and lists every file that will change.
2. **Checks** the posts going out (see [Writing](writing.md#checks-before-publishing)).
3. **Commits** the site folder, with a message you can change.
4. **Pushes** it to your remote.
5. **Waits** until the live page matches what was built, and tells you when it does. This usually takes a minute or two.

Without a remote, mE commits on your Mac only and skips the last two steps.

A draft's text is saved in git when you publish, but it isn't on the site until you switch it to Ready.

## Sharing a post

When a post is live, the publish window shows **Share it**. The share menu on the Write screen does the same. Each button opens the network's own posting page in your browser, filled in with the title, standfirst and link; you check it and press Post there. mE needs no accounts, keys or logins for this.

It offers X, Bluesky, Mastodon, Threads, LinkedIn, Facebook, Reddit, Hacker News and WhatsApp. Mastodon has no single address, so set your server (for example `mastodon.social`) in **Settings › General › Sharing**.

## Moving a post

If you change the address of a post that is already online, list the old address in `site/redirects.txt`, one per line:

```
/blog/old-name/   /blog/new-name/   301
```

Netlify and Cloudflare Pages follow these. GitHub Pages and Vercel ignore them.

## Security headers

Each build also writes a `_headers` file. Hosts that read it (Netlify and Cloudflare Pages) send headers that stop other sites from framing your pages and limit what a page can load. Pages can show images from anywhere, but load styles and scripts only from inside the page itself. [Themes](themes.md#what-a-theme-can-load) explains what that means for a theme.
