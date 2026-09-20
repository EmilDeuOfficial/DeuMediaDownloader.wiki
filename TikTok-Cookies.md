# TikTok cookies

TikTok blocks most anonymous downloads and DeuMediaDownloader then shows an
"Unexpected response" error. Give the app your logged-in TikTok session and it works
again. There are two ways.

## Option 1: Firefox (easiest)

1. Install Firefox, open <https://www.tiktok.com> and log in.
2. In DeuMediaDownloader open **TikTok**, click the gear icon and go to **Authentication**.
3. Set **Browser Cookies** to **Firefox (recommended)** and click **Save**.

## Option 2: cookie file (Chrome, Edge, Brave, ...)

Since 2024 Chrome and Edge encrypt their cookies so that other programs cannot read
them ("App-Bound Encryption"). Choosing Chrome or Edge under **Browser Cookies** then
fails with a "Failed to decrypt" message. Use an exported cookie file instead:

1. Install the browser extension **Get cookies.txt LOCALLY**.
2. Open <https://www.tiktok.com> and log in.
3. Click the extension and export the cookies of the page as a `.txt` file
   (Netscape format), for example `tiktok-cookies.txt`.
4. In DeuMediaDownloader: **TikTok**, gear icon, **Authentication**, **Cookie File
   (alternative)**, click **Browse**, pick the file and click **Save**.

A cookie file takes priority over **Browser Cookies**. To stop using it, click
**Remove** next to the file field.

## Good to know

- The cookie file contains your TikTok login. Keep it private, never share it and
  delete it when you no longer need it.
- If downloads start failing again after some weeks, the cookies have expired. Export
  the file again.
