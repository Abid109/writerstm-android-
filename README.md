# Writerstm.stream Android App

Writerstm Stream is a website and Android WebView app for discovering movies, TV series and anime.

- Browse and search titles, and keep a watchlist.
- See which official services offer a title ("Where to watch").
- Play Internet Archive films that carry a public domain or Creative Commons license.

The web page lives in `web/index.html`, with an identical copy in `app/src/main/assets/index.html`. Keep the two in sync. The desktop app in `desktop/` packages the `web` folder directly.

## Data sources

- Title information comes from [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.
- Where-to-watch availability data is provided by [JustWatch](https://www.justwatch.com/).
- Films are played from the [Internet Archive](https://archive.org/). License labels there are set by uploaders, so check a title's rights before reusing it.

## Run it on your device

### iPhone and iPad (web app)

The website must be published over HTTPS first. Merging to `main` runs the **Deploy Website** workflow, which publishes the `web` folder to GitHub Pages.

1. Open the site in Safari.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.

### PC or Mac from the browser (web app)

Open the site in Chrome or Edge and choose the install icon in the address bar.

### PC desktop app

The **Build Desktop Apps** workflow builds a Windows installer and portable `.exe`, a macOS `.dmg` and a Linux `.AppImage`. Download them from the finished workflow run under **Actions**. The apps are not code signed, so Windows and macOS show a warning the first time.

To run or build locally with Node.js 22 or newer:

```bash
cd desktop
npm ci
npm start      # run the app
npm run dist   # build an installer for this computer
```

## Build APK on GitHub

1. Create a new GitHub repository.
2. Upload all files from this project ZIP.
3. Push/commit the files to the `main` branch.
4. Open the **Actions** tab.
5. Open **Build Android APK**.
6. Run the workflow if it did not start automatically.
7. Wait for the build to finish.
8. Open the completed workflow run.
9. Download `Writerstm-stream-debug-apk`.
10. Extract the downloaded artifact ZIP and install `app-debug.apk`.

## Important

The application requires internet access to load title information, images, fonts and videos.

The APK is a debug APK. GitHub Play Store publishing requires a properly signed release build and additional store compliance work.
