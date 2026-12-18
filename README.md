# freedomincluded.org

Source for [freedomincluded.org](https://freedomincluded.org), the Freedom Included website. Its main job is to point to [fiefd.com](https://fiefd.com) ([`frdminc/fiefd`](https://github.com/frdminc/fiefd)); it also carries a short history of Freedom Included.

- `site/` is plain HTML and CSS with no JavaScript. [`.github/workflows/pages.yml`](.github/workflows/pages.yml) deploys it to GitHub Pages on pushes to `main` that touch `site/**`.
- DNS for the bare domain and `www` is managed in Cloudflare.
- `site/logo.svg` is the Freedom Included logo redrawn as vector paths, using outlines of the GNU FreeMono typeface so it renders the same everywhere.

## Preview locally

```sh
python3 -m http.server -d site 8000
```

## Licensing

Site content is GPL-3.0-or-later. The two photos of Richard Stallman are CC BY-SA 3.0 by their photographers (credited on the page), and the 2009 FSF staff photo is not under a free license. See [`REUSE.toml`](REUSE.toml) and [`LICENSES/`](LICENSES/).
