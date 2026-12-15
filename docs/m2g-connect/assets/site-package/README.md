# M2G Connect 0.4.5.12 — site deployment package

[Download site ZIP](https://raw.githubusercontent.com/ShuhLab/BrowserCore/main/docs/m2g-connect/assets/site-package/m2g-connect-site-0.4.5.12.zip) · [SHA256SUMS](SHA256SUMS)

| Field | Value |
|---|---|
| Filename | `m2g-connect-site-0.4.5.12.zip` |
| Size | `448505` bytes |
| SHA-256 | `8b590cfb5292d4c15d077e4d68e71c2b800fe1fcf40494e073d03bf372f8bca9` |
| Packaged entries | 19 |
| Included Chrome extension | 0.4.5.12, 40128 bytes, SHA-256 `39cf646b194c087147704c2176adfd2d34fa244ed758c9ad1d976ed1b8d264e0` |

The package includes the product page, CSS/JavaScript, a preview image, the existing public extension ZIP, deployment instructions, an installer and local validation records. The FAQ states explicitly that no separate paid contact pack has been published for this public beta.

**The site is now deployed:** [m2g.pro/connect](https://m2g.pro/connect/). The [applied deployment receipt](../../deployment.md) records the six public HTTP/checksum checks and the applied main-site integration in Russian and English, project data, robots.txt and sitemap.

Read `DEPLOYMENT.md` inside the package before using the installer elsewhere. The archive's `UNAPPLIED-main-site-changes.md` reflects its build-time state; those changes have since been applied and verified. This immutable package is retained byte-for-byte. Production secrets, browser profiles and backend databases are absent.

## Subsequent comic addon

The [comic page](https://m2g.pro/connect/comic/) was deployed after this immutable package. [Source and verified hashes](comic-addon/README.md) are recorded separately. The original installer replaces the whole Connect directory; include the addon in any future full-site deployment to preserve that page. The existing PNG is referenced by its immutable source URL and SHA-256, without duplication.
