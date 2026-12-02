# Fruit Tracker (PWA)

The same fruit tracker as the web version, packaged as a Progressive Web App
(PWA). It can be installed on an Android phone and opens full screen from its
own icon, without the browser address bar.

Entries are saved to the same Google Sheet and Drive folder as the web version.
The backend (`apps-script/Code.gs`) is unchanged.

## Structure

```
fruit-tracker-pwa/
├── index.html              The page
├── app.js                  Form, GPS, photos, submit, and service worker registration
├── app.json                Settings and field definitions
├── styles.css              Page styles
├── manifest.webmanifest    App name, icons, colours, and display mode
├── sw.js                   Service worker (offline support)
├── icons/                  App icons (192px and 512px)
├── apps-script/Code.gs     Google Apps Script backend (Sheet + Drive)
└── README.md
```

## Setup

Complete the Google Sheet, Drive folder, and Apps Script steps exactly as in the
web version's README. Then set `backend.endpointUrl` and `backend.apiToken` in
`app.json`.

## Hosting (required for installing)

A PWA must be served over **HTTPS**. Chrome on Android will only offer to install
the app from an HTTPS address. Use GitHub Pages:

1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main`
   and `/ (root)`, and save.
3. The app will be at `https://<your-user>.github.io/<repo>/`.

Opening the page from a local address (`http://localhost`) works for testing on
a computer, but not for installing on a phone.

## Installing on Android

1. Open the app's HTTPS address in **Chrome** on your phone.
2. Wait a few seconds for the page to load fully.
3. Tap the **⋮** menu (top right), then **Install app** (or **Add to Home screen**).
4. Confirm. The app icon appears on your home screen and opens without the
   browser bar.

If the menu doesn't offer an install option, check that you're on the HTTPS
address, not a local or `http://` one.

## Updating

The service worker checks the network first, so when you push changes to GitHub
the phone picks them up the next time it's online. Close and reopen the app to
see them.

## Offline behaviour

- The app shell (the page, scripts, styles, settings, and icons) is cached on
  first visit, so the app opens without a connection.
- The form still works offline, but **saving needs a connection**. Entries are
  not queued for later. If you save while offline, the app shows an error and
  keeps what you entered, so you can save again once you're back online.
- GPS and the address lookup need a connection for the address, but the GPS
  coordinates are captured without one.

## Customizing the app name, icon, and colours

- **Name and colours:** `manifest.webmanifest` (`name`, `short_name`,
  `theme_color`, `background_color`), and the matching `app.title` and
  `theme.accent` in `app.json`.
- **Icon:** replace `icons/icon-192.png` and `icons/icon-512.png` with your own
  PNG files at the same sizes.
- **Cache version:** if you change which files make up the app shell, change
  `CACHE` in `sw.js` (for example `fruit-tracker-pwa-v2`) so old caches are removed.

## Notes and limitations

- **Token security:** `app.json` is served as a plain file, so the `apiToken` is
  visible to anyone who opens the site. Keep the repository and token private.
- **Redeploying the backend:** after editing `Code.gs`, use **Deploy > Manage
  deployments > Edit > New version** so the `/exec` URL keeps working.
- **Addresses:** the first time you deploy the backend, Apps Script asks you to
  authorize Google Maps access. Approve it, or the **Address** column stays blank.
- **Columns:** new fields add sheet columns only on the first save. For a sheet
  that already has data, add the column headers yourself, in the same order as
  the fields in `app.json`.
