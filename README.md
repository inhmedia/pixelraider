# PixelRaider

Free themes for Astro and Hugo. Every theme comes in both versions, with the same design and
the same demo content.

| Theme | Use it for | Astro version | Hugo version |
| --- | --- | --- | --- |
| [Plaintext](#plaintext) | A blog | [astro-theme-plaintext](https://github.com/inhmedia/astro-theme-plaintext) | [hugo-theme-plaintext](https://github.com/inhmedia/hugo-theme-plaintext) |
| [Newsstand](#newsstand) | A magazine | [astro-theme-newsstand](https://github.com/inhmedia/astro-theme-newsstand) | [hugo-theme-newsstand](https://github.com/inhmedia/hugo-theme-newsstand) |
| [Shareware](#shareware) | An app's landing page | [astro-theme-shareware](https://github.com/inhmedia/astro-theme-shareware) | [hugo-theme-shareware](https://github.com/inhmedia/hugo-theme-shareware) |
| [Dialup](#dialup) | A personal homepage | [astro-theme-dialup](https://github.com/inhmedia/astro-theme-dialup) | [hugo-theme-dialup](https://github.com/inhmedia/hugo-theme-dialup) |

There's more on each one at [pixelraider.com](https://pixelraider.com/themes/).

## Install

### Astro

You need Node 22.23.4 or later.

```sh
npm create astro@latest -- --template inhmedia/astro-theme-plaintext
```

### Hugo

You need Hugo 0.147.6 or later, and the extended edition if it's older than 0.153. From your
site's folder:

```sh
git clone --depth 1 https://github.com/inhmedia/hugo-theme-plaintext themes/plaintext
```

Then copy `themes/plaintext/exampleSite/hugo.toml` over your site's `hugo.toml` and edit it.
Some of those settings only work from your site's own config.

For another theme, swap `plaintext` for `newsstand`, `shareware` or `dialup`. The README in
each repository covers configuration and content.

## The themes

### Plaintext

A blog styled like a mailing-list post. Each post opens with a From, Date and Subject header,
and footnotes move into the margin on wide screens. It has light and dark modes.

[![Plaintext: a post with its From, Date, Tags and Series header above the title](images/plaintext.png)](https://pixelraider.com/themes/plaintext/)

### Newsstand

A magazine with a cover story, an "In this issue" column and contributor pages. Articles can
have more than one author, and each section has its own RSS feed.

[![Newsstand: the Copperline front page, with the cover story and In this issue beside it](images/newsstand.png)](https://pixelraider.com/themes/newsstand/)

### Shareware

A landing page for an app or developer tool, styled after early-'90s shareware disks. The
newest changelog entry sets the version number across the site.

[![Shareware: the Hawser demo's hero, with a download button and the app's screenshot, above two floppy-disk feature panels](images/shareware.png)](https://pixelraider.com/themes/shareware/)

### Dialup

A personal homepage in the style of the web around 1999, with a What's new log, a links page,
88x31 buttons and a webring.

[![Dialup: a homepage with a news ticker, a What's new log and a Link to me box](images/dialup.png)](https://pixelraider.com/themes/dialup/)

## Bugs and requests

Open an issue in the repository for that theme and version.

## License

Every theme is MIT licensed, © 2026 PixelRaider by [Ian Howells](https://ianhowells.com/). The
fonts bundled with the Hugo versions are under the SIL Open Font License.
