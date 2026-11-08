# YouTube cookies

Some YouTube videos only play for a signed-in account: age-restricted videos ("Sign in to
confirm your age") and members-only videos. Without a sign-in DeuMediaDownloader shows
"YouTube sign-in needed". Give the app your logged-in YouTube session and these videos work.
There are two ways.

For age-restricted videos the account itself has to be age verified (adult). Open the video
once in your browser while logged in: if YouTube plays it there, the app can download it too.

## Option 1: Firefox (easiest)

1. Install Firefox, open <https://www.youtube.com> and log in.
2. In DeuMediaDownloader open **YouTube**, click the gear icon and go to
   **Sign-in (age-restricted videos)**.
3. Set **Browser Cookies** to **Firefox (recommended)** and click **Save**.

## Option 2: cookie file (Chrome, Edge, Brave, ...)

Since 2024 Chrome and Edge encrypt their cookies so that other programs cannot read
them ("App-Bound Encryption"). Choosing Chrome or Edge under **Browser Cookies** then
fails with a "Failed to decrypt" message. Use an exported cookie file instead:

1. Install the browser extension **Get cookies.txt LOCALLY**.
2. Open <https://www.youtube.com> and log in.
3. Click the extension and export the cookies of the page as a `.txt` file
   (Netscape format), for example `youtube-cookies.txt`.
4. In DeuMediaDownloader: **YouTube**, gear icon, **Sign-in (age-restricted videos)**,
   **Cookie File (alternative)**, click **Browse**, pick the file and click **Save**.

A cookie file takes priority over **Browser Cookies**. To stop using it, click
**Remove** next to the file field.

The Spotify downloader gets its audio from YouTube and uses the same sign-in.

## Good to know

- The cookie file contains your YouTube (Google) login. Keep it private, never share it and
  delete it when you no longer need it.
- YouTube can rotate the cookies of an open browser session. If downloads start failing
  again, export the file again (a private window that you close right after exporting keeps
  the exported cookies valid longer).
- Without a sign-in everything else keeps working; it is only needed for these videos.
