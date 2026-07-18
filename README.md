# VComic-share-frontend

GitHub Pages hop for VComic comic share links.

Social apps open this **HTTPS** page; the page then launches the app via:

```text
vcomic://comic/{sourceKey}/{comicId}?title={title}
```

## Public URL

After enabling Pages on this repository:

```text
https://vcomic-org.github.io/VComic-share-frontend/?s={sourceKey}&i={comicId}&t={title}
```

| Query | Meaning |
|-------|---------|
| `s` | Comic source key (e.g. `Komiic`) |
| `i` | Comic id |
| `t` | Optional title |

Aliases also accepted: `sourceKey` / `source`, `comicId` / `id`, `title`.

## Enable GitHub Pages

1. Push this repo to `VComic-org/VComic-share-frontend`
2. **Settings → Pages**
3. Source: **Deploy from a branch**
4. Branch: `main` (or `master`), folder: **`/ (root)`**
5. Save and wait for the site to go live

## Keep in sync with the app

VComic builds share links with:

```text
https://vcomic-org.github.io/VComic-share-frontend/
```

See `VComicDeepLink.WEB_OPEN_BASE` / `AppConstants.SHARE_WEB_OPEN_BASE` in the VComic app repo.
