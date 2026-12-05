# MDMan website

Static site for [MDMan](https://mdman.hiimobapps.cn/), a Markdown reader and editor for Mac: landing page, privacy policy and support in 8 languages (English at `/`, others at `/<lang>/`). Served by GitHub Pages from `main`; custom domain via `CNAME`.

Edit copy in `tools/i18n/<lang>.json` and the layout in `tools/build.py`, then run `python3 tools/build.py`. Screenshots in `assets/<lang>/` come from the app repository's App Store workflow (`docs/app-store.md`). No analytics, cookies or third-party requests.
