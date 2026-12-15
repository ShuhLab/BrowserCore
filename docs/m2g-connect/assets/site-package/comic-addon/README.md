# M2G Connect comic page — live addon

Public page: **https://m2g.pro/connect/comic/**.

Public image: **https://m2g.pro/connect/media/comic-0.4.5.12.png**.

The page provides a conventional HTML `<img>` with an absolute HTTPS source for Pinterest's native save-from-URL flow. It includes a canonical URL, Open Graph image metadata, four explanatory steps and a link to the main Connect installation page. The artwork is explicitly labelled as an illustration. There is no JavaScript; styling is a same-origin external CSS file compatible with the site's CSP.

## Public files

- `connect/comic/index.html`
- `connect/comic/comic.css`
- `connect/media/comic-0.4.5.12.png`

The image is the approved final artwork, unchanged: 1122×1402, 2281635 bytes, SHA‑256 `a95ad5541043cabc2b6901e43c4cdef5425f6194a85db3b6d72da674b6904bcc`.

Immutable source:
https://raw.githubusercontent.com/ShuhLab/BrowserCore/8e90626fbcd7795c3dc2d31ac04da33d37b64b3a/docs/m2g-connect/assets/comic-0.4.5.12.png

## Deployment and verification

Preflight confirmed that the `comic/` and `media/` target directories were absent, with no existing files or symlinks to overwrite. Deployment fetched the immutable PNG, checked its exact size and SHA, staged the three files and published the new directories without replacing existing paths.

All three HTTPS responses returned HTTP 200 with the expected content type, size and SHA. See `live-verification.json` and `addon-manifest.json`.

All six existing Connect files were hashed before and after deployment and remained unchanged. No services were restarted, and no server configuration was modified.

This is a separate addon. The original 19-file site release ZIP remains unchanged. Its old installer replaces the whole Connect directory, so any future full site deployment must include this addon to retain the comic page.

The source directory and manifests are intended for the existing M2G Connect GitHub handoff. `deploy-payload.json` is a temporary local transport file and is not part of this source addon.

## Native PNG download link

A subsequent update changed only the visible PNG anchor to `Скачать комикс PNG` with `download="comic-0.4.5.12.png"`. The page returned HTTP 200 with its updated manifest hash; the other eight existing files remained byte-identical. The source HTML and manifest here contain this final link. See the latest entry in `live-verification.json`.

## Source distribution

The PNG is not duplicated in this GitHub source folder. The `image_source` URL in `addon-manifest.json` points to the immutable existing artwork. Download it to `connect/media/comic-0.4.5.12.png` and verify the listed SHA-256 when assembling a complete deployment.
