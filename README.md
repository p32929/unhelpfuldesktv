# Unhelpful Desk

<img src="brand/header-wide.webp" alt="Unhelpful Desk: very bad advice for your tech" width="100%">

The link-in-bio page for **Unhelpful Desk** (before: Cacheline), a channel of funny videos with very bad advice for your tech. Please do not follow it. It lives at **https://p32929.github.io/unhelpfuldesktv/**.

Instead of one link that only goes to one app, this page shows the Unhelpful Desk videos, each with its thumbnail and every place you can watch it. People land here from any social profile and pick the app they already use.

<img src="brand/cacheline-logo-512.png" alt="Unhelpful Desk logo: a smiling man with orange glasses in a red no-entry sign" width="160">

## What is on the page

1. **The latest video up top,** with its date and a "Watch it on" list.
2. **Every video,** newest first, with its thumbnail, title and how many apps it is on.
3. **Every place to watch each one:** tap a video to see its links, for example YouTube, TikTok, Instagram, Facebook, Threads, Pinterest or Tumblr.
4. **Direct links to one video:** `?v=<slug>` opens that story straight away, handy for sharing.
5. **Follow links** to all Unhelpful Desk profiles, plus the WhatsApp channel, the Telegram channel and the Discord server, in one place.
6. **A "Message us on WhatsApp" button** for sponsors and questions.
7. **Light and dark mode.**

The videos up to December 1, 2026 are older true stories: their facts come from the sources in each video's description. The new videos are jokes with bad advice. The date is `LAST_FACT_VIDEO` in `index.html`.

## How it works

It is one static page with no build step and no server.

1. `index.html` is the whole page.
2. `videos.json` holds the list of videos, with the date, title, thumbnail and the links to each post.
3. `thumbs/` has the video thumbnails, and `brand/` has the logo, the header pictures, the app icons, the letters and the preview card.
4. A new preview card needs a new file name (now `brand/preview-2026-12-29.jpg`), or apps keep showing the old one.

To add a video, add an entry to `videos.json` and its thumbnail to `thumbs/`, then push. GitHub Pages publishes the change.

## Contributing

Contributions are very welcome, thank you! Before you start on a pull request, please open an issue and tell me what you would like to add or change. That way we can agree on it first, and your time is not wasted on something that might not fit.

## You might also like

<p><a href="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/0"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/0-dark.svg"><img src="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/0-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (1)"></picture></a><a href="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/1"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/1-dark.svg"><img src="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/1-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (2)"></picture></a><br><a href="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/2"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/2-dark.svg"><img src="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/2-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (3)"></picture></a><a href="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/3"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/3-dark.svg"><img src="https://openstore.cc.cd/more/p32929/unhelpfuldesktv/personal/3-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (4)"></picture></a></p>

<p><a href="https://p32929.github.io/share/?repo=unhelpfuldesktv"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-share-dark.svg"><img src="https://p32929.github.io/readme/footer-share-light.svg" width="50%" align="top" alt="Share this project with your friends in one click"></picture></a><a href="https://p32929.github.io/support/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-support-dark.svg"><img src="https://p32929.github.io/readme/footer-support-light.svg" width="50%" align="top" alt="If you like my work and want to support me, feel free to support"></picture></a><br><a href="https://openstore.cc.cd/add"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-join-dark.svg"><img src="https://p32929.github.io/readme/footer-join-light.svg" width="100%" align="top" alt="Put your own apps on OpenStore: free, your listing lives in your own repo"></picture></a></p>
