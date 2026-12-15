# M2G Connect 0.4.5.12

**Product:** [m2g.pro/connect](https://m2g.pro/connect/)  
**Status:** public beta  
**Setup:** [English](README.md) · [Русский](README.ru.md)

This is the M2G Connect Chrome extension release. Browser Core has its own versions and release channel.

## Changes

- Public buyer flow: discover a published seller contact and open its Telegram link without a private buyer invitation.
- A Telegram control in the Avito seller contact block, with current-page status in the extension popup.
- Seller publication after the existing manual approval and explicit saved consent; the existing 12-character marker is retained.
- Synchronization of loaded active-listing cards, including the professional cabinet.
- A starting balance of 50 contacts, one debit per unique normalized Telegram, and free repeat and own-contact openings.
- Collapsed seller and additional settings, retained installation settings, and retryable revocation/deactivation.

## Verified artifact

| Field | Value |
|---|---|
| Filename | `m2g-connect-0.4.5.12.zip` |
| Chrome manifest version | `0.4.5.12` |
| Size | `40128` bytes |
| Package contents | 14 extension files |
| SHA-256 | `39cf646b194c087147704c2176adfd2d34fa244ed758c9ad1d976ed1b8d264e0` |
| Installation/update | Manual unpacked Chrome extension |

[Download ZIP](https://m2g.pro/connect/releases/m2g-connect-0.4.5.12.zip) · [Download mirror](https://match2go.tech/m2g-connect/pilot-c7aa1cd4f798e3f11f7c1f8fa8694a25f4d63cac1d5cbe13/releases/m2g-connect-0.4.5.12.zip) · [SHA256SUMS](SHA256SUMS) · [Machine-readable metadata](release-0.4.5.12.json)

## Validation

- **21 backend integration tests:** signed requests, approval and consent, seller scoping, concurrent disclosure, credit accounting, redeem, revocation, cancellation and deactivation.
- **14 Node tests:** service-worker behavior using mocked Chrome APIs and server responses.
- **18 offline browser DOM checks:** seller extraction, placement, recommendation exclusions, inserted control and retention of the native button.
- **Live Russian VM:** six real listing IDs synchronized; the existing approval and marker remained in place.
- **Live buyer profile:** after refreshing the Avito page, the blue Telegram control appeared in the seller block. Clicking it created the expected `t.me` tab. The first opening changed the balance **50 → 49**; a repeat remained **49 → 49**, checked against the database.

The Telegram destination page remained loading during that VM check; successful loading of a Telegram chat was not confirmed. The automated test counts above describe their stated test environments.

## Operating scope

Seller approval uses manual moderation. Additional listing IDs are seller-scoped reports from the extension, rather than independent server checks of every Avito page. This release publishes Telegram contacts; Avito ↔ Telegram+ message forwarding is a separate integration. Automatic installation of ZIP updates is not provided.

The public beta offers the starting contact allowance. The implementation supports code redemption, but paid contact packs are not yet listed for public checkout.

## Public site deployment

The product page and primary archive are live at [m2g.pro/connect](https://m2g.pro/connect/). See the [applied deployment receipt](deployment.md) for verified HTTP responses, checksums and main-site integration.
