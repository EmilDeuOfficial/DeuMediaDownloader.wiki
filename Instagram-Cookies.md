# Instagram cookies

Instagram asks for a login for most profiles and for many reels and posts. Without it
DeuMediaDownloader shows "Instagram login problem" (the message in the log says "login required"
or "rate-limit reached"). Give the app your logged-in Instagram session and it works again.
There are two ways.

## Option 1: Firefox (easiest)

1. Install Firefox, open <https://www.instagram.com> and log in.
2. In DeuMediaDownloader open **Instagram**, click the gear icon and go to **Authentication**.
3. Set **Browser Cookies** to **Firefox (recommended)** and click **Save**.

## Option 2: cookie file (Chrome, Edge, Brave, ...)

Since 2024 Chrome and Edge encrypt their cookies so that other programs cannot read
them ("App-Bound Encryption"). Choosing Chrome or Edge under **Browser Cookies** then
fails with a "Failed to decrypt" message. Use an exported cookie file instead:

1. Install the browser extension **Get cookies.txt LOCALLY**.
2. Open <https://www.instagram.com> and log in.
3. Click the extension and export the cookies of the page as a `.txt` file
   (Netscape format), for example `instagram-cookies.txt`.
4. In DeuMediaDownloader: **Instagram**, gear icon, **Authentication**, **Cookie File
   (alternative)**, click **Browse**, pick the file and click **Save**.

A cookie file takes priority over **Browser Cookies**. To stop using it, click
**Remove** next to the file field.

## Good to know

- The cookie file contains your Instagram login. Keep it private, never share it and
  delete it when you no longer need it.
- Instagram can limit or block accounts that download a lot in a short time. Use a
  low number of parallel downloads and pick only what you need in the list that opens for
  profiles.
- Private profiles only work if the logged-in account follows them.
- If downloads start failing again after some weeks, the cookies have expired. Export
  the file again.
