# AggioLabs.app

The page at <https://aggiolabs.app>: it leads to each application of
[Aggio Labs](https://aggiolabs.com) that runs in the browser (Bandolo, Trama,
Ordito), in French and in English.

## Try It

The page is served as it is, with nothing to build. With Python 3:

```sh
python3 -m http.server --directory Site
```

Then open the address it shows.

## Publish It

Each push to `main` that changes `Site` publishes it on GitHub Pages
(`.github/workflows/pages.yml`). It is set up once:

1. In Settings, Pages: the source is **GitHub Actions**, the custom domain
   `aggiolabs.app`, with **Enforce HTTPS**.
2. Where the DNS of the domain is kept, the records of
   [GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
   for `aggiolabs.app`, and a `CNAME` of `www` to `aggio-labs.github.io`. The
   records of the applications (`bandolo`, `trama`, `ordito`) stay as they are.

## Credits

| What | By | What it is used for |
| --- | --- | --- |
| [GitHub Pages](https://docs.github.com/en/pages) and [GitHub Actions](https://docs.github.com/en/actions) | GitHub | Host the page and publish it |
| [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | Florian Karsten, SIL Open Font License 1.1 ([text](Site/fonts/OFL.txt)) | The font of the page and of Aggio Labs |

Aggio Labs is not affiliated with these companies or projects; their names and
marks belong to their owners.

## Licence

This website is free software, under the
[GNU General Public License v3](LICENSE).

## The Folders

| Folder or file | What it holds |
| --- | --- |
| `Site` | The French page, the English one in `en`, the style sheet, the icon and the font |
| `Conventions` | The rules of this repository |
| `AGENTS.md` | What an AI model reads first in this repository |
| `.github` | The workflows and the settings of the linters |
