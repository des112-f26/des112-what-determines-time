# What Determines Time?

An almanac of sixteen engraved instruments for telling time, arranged from the most literal (a flip clock) to the most abstract (no clock at all). A guessing game unlocks them in order. The site works on wide screens as a single scaled plate and on phones and tablets as one scrolling column.

## Live links

- **Documentation site:** https://des112-f26.github.io/des112-what-determines-time/
- **Working demo:** https://des112-f26.github.io/des112-what-determines-time/app/
- **Repository:** https://github.com/des112-f26/des112-what-determines-time

## Folder layout

    README.md        this file
    src/             the app's source code
      index.html       entry point
      css/site.css     layout for wide screens and for phones/tablets
      js/runtime.js    small renderer for the page templates
      js/app.js        starts the site and keeps it sized to the screen
      js/screens/      one file per page: Home, the 16 instruments, and shared parts
      img/             favicon
    docs/            everything GitHub Pages serves
      index.html       documentation website
      assets/          icons, wordmark, and the screen recording
      app/             the built, working demo

The app is plain HTML, CSS and JavaScript with no build step, so `docs/app/` is a copy of `src/`. After you change anything in `src/`, copy it over again:

```powershell
Copy-Item -Recurse -Force src\* docs\app\
```

## Credits

- Typefaces: IM Fell English and IM Fell English SC (Igino Marini), and IBM Plex Mono (IBM), served by Google Fonts.
- _Add anyone else to credit here: classmates, instructors, references, inspiration._

## How I used AI

- **Publishing and repository setup:** I used Claude Code (Anthropic) to install the GitHub CLI and Git, organize this repository into `src/` and `docs/`, draft this README and the documentation page, and publish the site with GitHub Pages.
- _Describe in your own words how you used AI while designing and building the app (or that you didn't), and what you wrote or decided yourself._
