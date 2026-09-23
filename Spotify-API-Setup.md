# Spotify API setup

The Spotify downloader reads track, playlist and album information through the free
Spotify Web API. For that it needs a **Client ID** and a **Client Secret** of your own
(free, takes about two minutes).

## Steps

1. Open <https://developer.spotify.com/dashboard> and log in with your Spotify account.
2. Click **Create app**.
   - **App name** and **description**: anything you like. Spotify shows the app name when
     you log in, so `DeuMediaDownloader` is a good choice (it can be changed later under
     **Settings** of the app in the dashboard).
   - **Redirect URI**: `http://127.0.0.1:8888/callback` (click **Add**). It must match
     exactly. The app shows the same value in its settings so you can copy it.
   - **Which API/SDKs**: tick **Web API**, and **Web Playback SDK** if you want to use
     [[Spotify Recording|Spotify-Recording]].
   - Accept the terms and click **Save**.
3. Open your new app, then **Settings**. Copy the **Client ID** and click **View client
   secret** to copy the **Client Secret**.
4. In DeuMediaDownloader open **Spotify**, click the gear icon and paste both values
   under **Spotify API Credentials**. Click **Save**.

The first time the app talks to Spotify, your browser opens once and asks you to allow
access to your playlists. Confirm it; the login is remembered afterwards.

## Troubleshooting

- **"Spotify auth error"**: check that Client ID and Client Secret have no spaces and
  that the Redirect URI is exactly `http://127.0.0.1:8888/callback`.
- Playlists of other users work as long as they are public.
- The recording mode uses the same credentials and additionally needs a Spotify Premium
  account, see [[Spotify Recording|Spotify-Recording]].
