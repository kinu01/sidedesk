# Sidedesk

Sidedesk is a Chrome extension that shows your pinned pages, recent pages, and projects in one small panel, on every page you visit.

**Install:** [Sidedesk on the Chrome Web Store](https://chromewebstore.google.com/detail/sidedesk/acplcfkcdkoffgaclfkeccgppleckmak)

- Product page: https://kinu01.github.io/sidedesk/
- Older test builds: see [Releases](https://github.com/kinu01/sidedesk/releases).

![Pinned pages and recent pages in the panel](docs/screenshot-1.jpg)
![Searching your pages from the panel](docs/screenshot-2.jpg)
![Pages grouped into projects](docs/screenshot-3.jpg)

## How it works

1. A small dot sits in the corner of every page. Click it to open the panel.
2. Sidedesk keeps a list of the pages you open, using only the address and title Chrome shows in the tab.
3. The Recent tab shows your pinned pages first, then your recent pages, newest first.
4. Type in the search box to find a page and switch to it.
5. The Projects tab lets you group pages under a name.

## Decisions

- **Everything stays on your computer,** because the project's first privacy rule is that your data lives on your device. Your pages, pins, and projects are kept in the browser's IndexedDB storage. Sidedesk makes no network calls, and it has no account and no analytics.
- **Sidedesk does not read the text of your pages in this version.** Page reading is built, but a feature switch keeps it off for this release, so the extension never reads page content. The security review lists the reason to be careful: stored page text from every site, including bank and health sites, has no way yet to exclude a site or forget one.
- **Permissions are only `tabs` and `storage`, with no host permissions,** because the code needs nothing that host permissions add, such as fetching other sites or running scripts in tabs. The unused `tabGroups` permission was also removed in version 0.2.3, because nothing called it.
- **The panel floats on the page, inside a Shadow DOM,** so the page's styles cannot change the panel, and the panel cannot change the page. A floating panel shrinks to a dot and takes no browser width, unlike Chrome's side panel.
- **Tracking parameters are removed before two addresses are compared,** because a link and its tracking copy (`utm_*`, `gclid`, `fbclid`) showed up as the same page twice. Real query keys, such as `q` or `tab`, are kept.
- **The panel shows the last saved list first, then updates,** so opening it never waits for Sidedesk to scan your tabs.

## Privacy

Read the [privacy policy](https://kinu01.github.io/sidedesk/privacy/) for what Sidedesk stores and how to delete it.

## Built with

TypeScript, React 18, Plasmo (Chrome Manifest V3), Tailwind CSS 4, IndexedDB, and my own package `@kinu01/canonical-url`.

This repository holds the product page and the release builds. The source code is in a separate, private repository.
