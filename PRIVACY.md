# DesignOS browser extension privacy policy

Effective December 15, 2026.

The DesignOS extension sends what you choose to save to the DesignOS app on your own computer. It has no servers, accounts, analytics or advertising, and nothing it handles is sent to us or to anyone else.

## What the extension reads

When you act:

- **Toolbar and right-click actions.** The address and title of the current page, the image, link or video you chose, or a screenshot of the visible page or of an area you select.
- **Saving a post on X, Instagram, Cosmos, Pinterest or LinkedIn.** When you click that site's own Save or Bookmark button, the extension reads the post already shown on the page: its link, author, text, and image or video addresses, or a still of a playing video that has no cover image. For any post on X or Instagram, it then looks the post up in your own saved list on that site (see below) to find the video file's address, complete carousel media or, for an X Article, the article's title, text and picture addresses.
- **Import saves.** For X and Instagram, the extension reads your own saved list on that site, page by page, until it has the number you chose or reaches the end. If it can't, or for Pinterest, LinkedIn and Cosmos, it reads the posts on your saved-posts page and scrolls that page, opening it in a new tab if you're not on it. It runs only after you click a source in the popup and stops when you click Stop. Saved-list imports can continue while you use another tab; page-scrolling imports also stop when you leave the source tab or navigate away.

In the background, without you clicking anything:

- **Auto-sync controls.** Auto-sync is on by default. Turn it off per platform in the popup to stop background checks for that platform. The preference stays in this browser. Manual imports and explicit saves still work.
- **X bookmarks, Instagram saves and Pinterest pins.** The extension schedules checks every 30 seconds using this browser’s signed-in sessions. Saves on another device can arrive when you use the same account. After pairing or upgrading, the first successful check includes the latest page of unsent saves. Later checks look for new posts and can follow available pagination to catch up. If signed out, the extension checks again after an hour or when you reopen the site. Pinterest checks use your last opened Pinterest domain and cache the signed-in username. The extension remembers the request X sends for bookmarks, including its address and authorization and anti-forgery headers. When that request is unavailable or outdated, it fetches your X Bookmarks page in the background and looks for embedded bookmark data.
- **LinkedIn Saved posts and Cosmos collections.** Once paired, the extension checks the LinkedIn Saved posts page and only Cosmos collections you previously imported. Every 30 seconds it requests those pages and reads up to 25 saved cards per page. A local offscreen document parses the HTML without running the site’s scripts. If the response lacks readable cards, the extension can check the same page in an existing tab. Background checks never open a tab, scroll or click controls.

It does not read website cookies, website passwords, form fields or your browser's history database. Apart from these saved-list checks and lookups, and imports you start, it makes no requests to the sites you visit, and it does nothing on other sites until you click it.

This handling includes website content; names and usernames shown on selected posts; the URLs, titles and save times of selected references; the Save/Bookmark actions needed to capture them; and the local connection code you enter to pair the app. It does not record unrelated browsing, mouse movement, your own scrolling, or keystrokes. The connection code authenticates only your local DesignOS app, not any website account.

## Where the data goes

For duplicate checks, the paired extension sends platform names and post IDs to the local app. Captures are sent only to the DesignOS app over your computer's local loopback address (`127.0.0.1`). The app and extension authenticate each other with a connection code copied from the app; captures and acknowledgments are encrypted. They never leave your computer through the extension. To save an image or video, the DesignOS app downloads it from the public address the post or page already uses. For an X video saved without its file's address, the app asks X's public embed service for that post's video addresses, sending only the post's ID. For a Pinterest video that streams, the app asks Pinterest's public pin data the same way, sending only the pin's ID.

## What the extension stores

In the browser's local extension storage:

- captures waiting for the app to open, and failed captures until you retry or clear them
- up to 5,000 recently delivered post identifiers, plus the addresses of imported Cosmos collections and recent card identifiers for saved pages
- for the background check: the IDs of up to 2,000 posts per site it has already seen, when it last checked, and for X the remembered bookmarks request with its headers (no cookies)
- the connection code, accessible only to trusted extension contexts
- the app's local address, and the last status message

Removing the extension deletes this storage. Everything you save lives in your DesignOS library on your computer, under your control.

## Permissions

At installation the extension asks for access to x.com, api.x.com, instagram.com and Pinterest's own domains (to read your own saved lists), linkedin.com and cosmos.so (to read saved posts and imported collections), and to observe requests (only to note X's bookmarks request). It already runs on those five sites to notice your Save clicks. Use the switches in the popup to stop individual background checks.

## Sharing and sale

We do not sell, share or transfer your data, use it for advertising, or use it for any purpose other than saving your references into DesignOS. Our use of this information follows the Chrome Web Store User Data Policy, including its Limited Use requirements.

## Changes and contact

If this policy changes, the new version will be published at this address with a new effective date. Questions: [DesignOS support](https://github.com/dhruv465/DesignOS/issues). Please do not include private references, connection codes, or other credentials in a public issue.
