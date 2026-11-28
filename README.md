# Writerstm.stream Android App

Writerstm Stream is a website and Android WebView app for discovering movies, TV series and anime.

- Browse and search titles, and keep a watchlist.
- See which official services offer a title ("Where to watch").
- Play Internet Archive films that carry a public domain or Creative Commons license.

The web page lives in `web/index.html`, with an identical copy in `app/src/main/assets/index.html`. Keep the two in sync.

## Data sources

- Title information comes from [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.
- Where-to-watch availability data is provided by [JustWatch](https://www.justwatch.com/).
- Films are played from the [Internet Archive](https://archive.org/). License labels there are set by uploaders, so check a title's rights before reusing it.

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
