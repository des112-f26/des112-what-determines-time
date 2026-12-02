# Matter of Time

_Also called "What Determines Time?" (the project's working title and repository name)._

A web almanac that tells the real time a different way every time you open it, from a sundial to your own heartbeat to no clock at all, and asks you to guess the hour before it shows you. Sixteen engraved instruments run from the most literal (a flip clock) to the most abstract (no clock at all). Guessing the time earns points, and points unlock the instruments in order. The app works on wide screens as a single scaled plate and on phones and tablets as one scrolling column.

Payton West · DES 112 · 2026

## Live links

- **Documentation site:** https://des112-f26.github.io/des112-what-determines-time/
- **Working demo:** https://des112-f26.github.io/des112-what-determines-time/app/
- **Screen recording:** https://des112-f26.github.io/des112-what-determines-time/assets/app-demo.mp4
- **Repository:** https://github.com/des112-f26/des112-what-determines-time
- **Figma board:** https://www.figma.com/design/uEIkzKD1tc7YTiBWX0vuzU/Payton-West-s-team-library?node-id=3523-2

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
      assets/          images, icons, the stylesheet for the docs page, and the screen recording (app-demo.mp4)
      app/             the built, working demo

The app is plain HTML, CSS and JavaScript with no build step, so `docs/app/` is a copy of `src/`. After you change anything in `src/`, copy it over again:

```powershell
Copy-Item -Recurse -Force src\* docs\app\
```

## Credits

- Interviews: Sasha, Liz, Kaylee, Danielle and Kaz, whose answers became several of the instruments.
- Style reference: an engraving of two candle clocks from my Are.na reference board.
- Typefaces in the app: IM Fell English and IM Fell English SC (Igino Marini) and IBM Plex Mono (IBM), served by Google Fonts.
- Typefaces on the documentation site: Gloock, Italiana, Instrument Serif and IBM Plex Mono, served by Google Fonts.

## How I used AI

- I designed by writing. Every page, layout and interaction started as a prompt I wrote to Claude, first in Claude Design and then in Claude (Cowork) as a standalone app.
- I made the decisions: which ideas to keep, the order of the instruments, which layout each page uses, and every color and reference, including a photo of antique clock hands and the brown I chose for the pupil.
- Claude drew and coded the pages, recorded the screen recording, built the icon and wordmark from my direction, and drafted parts of the documentation site from my notes and interviews. I reviewed and edited them.
- I used Claude Code to set up this GitHub repository, organize it into `src/` and `docs/`, and publish the site with GitHub Pages.
