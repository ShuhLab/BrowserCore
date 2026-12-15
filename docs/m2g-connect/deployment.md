# M2G Connect 0.4.5.12 — applied deployment receipt

## Current public deployment

**Status: applied and publicly verified.**

- Product page: [https://m2g.pro/connect/](https://m2g.pro/connect/)
- Extension ZIP: [m2g-connect-0.4.5.12.zip](https://m2g.pro/connect/releases/m2g-connect-0.4.5.12.zip)
- [Russian installation guide](README.ru.md) · [English guide](README.md) · [release notes](release-0.4.5.12.md)

The site installer completed successfully. A live HTTP check fetched all six deployed assets below and matched both their byte lengths and SHA-256 values to the final deployment package. The extension archive contains version **0.4.5.12**, 14 files and 40,128 bytes.

| Public path under `https://m2g.pro/connect/` | HTTP | Bytes | SHA-256 |
|---|---:|---:|---|
| `/` (index) | 200 | 20262 | `7a873465bfda37b1f329d2a53ea2d81e437cffa62d469cb16e74c6f902568e99` |
| `connect.css` | 200 | 26473 | `9207d089487a3e44e7e985940036dd16cf52f958933ec465ac87c1aae930f519` |
| `connect.js` | 200 | 1190 | `b5d2b456ca84c1f33ea90ac99f761249a4b11b4cc24f2b121571eabfc00cc63b` |
| `entry.css` | 200 | 1448 | `c3f75ff5fc92cd10dde86d63d96a5914cc6b57a068206c629e2ac13eb7824602` |
| `og.png` | 200 | 96799 | `17bddbbb35d403ae8e3b7ec1d31002175da1dba2422f28ac4288651a97ec1307` |
| `releases/m2g-connect-0.4.5.12.zip` | 200 | 40128 | `39cf646b194c087147704c2176adfd2d34fa244ed758c9ad1d976ed1b8d264e0` |

## Main site integration

The following changes are **applied**, with public responses checked:

- The [Russian main page](https://m2g.pro/) and [English main page](https://m2g.pro/en/) include a M2G Connect project card linking to `/connect/` and load `/connect/entry.css`.
- The main-site generator contains the card changes, so a normal rebuild preserves them.
- [Project data](https://m2g.pro/landing-assets/projects.json) includes M2G Connect.
- [robots.txt](https://m2g.pro/robots.txt) allows `/connect/`.
- [The sitemap](https://m2g.pro/sitemap.xml) includes the canonical product page.

The main-site change was backed up before applying it, and the generator rebuild completed.

## Immutable deployment artifact

[Download the exact site package](https://raw.githubusercontent.com/ShuhLab/BrowserCore/60937e68e4bbc55b61b9aef2221c7a3d005e672f/docs/m2g-connect/assets/site-package/m2g-connect-site-0.4.5.12.zip).

- File: `m2g-connect-site-0.4.5.12.zip`
- Size: **448,505 bytes**
- SHA-256: `8b590cfb5292d4c15d077e4d68e71c2b800fe1fcf40494e073d03bf372f8bca9`
- Package entries: **19**

The immutable archive includes `UNAPPLIED-main-site-changes.md`, written when the package was prepared. That filename records the build-time state. The main-site changes were subsequently applied and checked as recorded above; the archive has not been rewritten to change its history.

## Subsequent comic-page deployment

The [comic page](https://m2g.pro/connect/comic/) is also deployed. Its three files returned HTTP 200 with matching byte lengths and SHA-256 values:

| Public URL | Bytes | SHA-256 |
|---|---:|---|
| [Comic page](https://m2g.pro/connect/comic/) | 4858 | `4a4c4a63de9c547867c686259100b6ea33a591b4097ef9711fa692ee94180c34` |
| [Comic CSS](https://m2g.pro/connect/comic/comic.css) | 3624 | `aef77b860b284bf9b6445edaf13ea62c52031372e9c6f2b14f7faf3f0732e3a9` |
| [Comic PNG](https://m2g.pro/connect/media/comic-0.4.5.12.png) | 2281635 | `a95ad5541043cabc2b6901e43c4cdef5425f6194a85db3b6d72da674b6904bcc` |

The six original Connect files were hashed before and after this deployment and remained unchanged. A subsequent change added the visible PNG download link; its updated HTML checksum is shown above, with the other eight files unchanged. [Addon source and verification receipt](assets/site-package/comic-addon/README.md) are recorded separately. The PNG is referenced by its existing immutable GitHub URL and checksum, without another upload.

The original site ZIP predates this addon. Its installer replaces the whole Connect directory, so a future full-site deployment must include the comic addon to retain that page.

## Product verification and limits

The release passed **21 backend integration tests, 14 Node worker tests and 18 offline DOM checks**. A live seller synchronized six listings. A live buyer saw the Telegram control in the seller contact block and opened the expected Telegram destination tab; the first contact changed the balance from 50 to 49 and the repeat remained at 49. Loading the destination Telegram chat page did not complete during the VM check and is not claimed as verified.

This is an independent public beta. Chrome ZIP installation and updates are manual. The existing extension API and updater origin were left unchanged. A separate paid contact pack for this beta has not yet been published.

Social publication and recurring scheduling have their own receipts in the [campaign manifest](campaign-manifest.json). Site deployment does not by itself mark a social post as published or a recurring campaign as scheduled.
