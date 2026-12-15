# M2G Connect — Telegram contacts on Avito

**Public beta · 0.4.5.12**

M2G Connect is a standalone Chrome extension that adds a **Telegram** button to an Avito listing's seller contact block when that seller has confirmed their profile and permitted publication of their Telegram username.

**[Download 0.4.5.12](https://match2go.tech/m2g-connect/pilot-c7aa1cd4f798e3f11f7c1f8fa8694a25f4d63cac1d5cbe13/releases/m2g-connect-0.4.5.12.zip)** · **[Инструкция на русском](README.ru.md)** · **[Release notes and verification](release-0.4.5.12.md)**

The extension works in ordinary Chrome on your own computer. Browser Core and a virtual machine are optional. Use a connection on which Avito opens normally.

## For buyers

1. Install the extension and complete its activation screen.
2. Open an Avito listing. When a published seller contact is available, a **Telegram** button appears in the contact block.
3. Click the button to open the seller's `t.me` link.

New installations start with **50 contact credits**. The first opening of a unique Telegram username uses one credit; opening that same contact again is free, including from another listing. Opening your own published contact is also free. Your remaining balance appears in the extension.

The public beta includes the starting allowance. Paid contact packs are not currently offered in the public store. A buyer invitation or M2GT test code is not required.

## For sellers

1. Open the extension's collapsed **Продавец** section.
2. Enter your Telegram username, enable the publication permission and save.
3. Get your personal **12-character code**. Put it on a separate line at the end of one active listing's description, where Avito's rules permit this.
4. Paste that listing's public URL into the extension and submit it for review.
5. After manual approval, the extension publishes your contact while your saved permission is enabled. Open your own active listings and scroll to load more cards for synchronization.

The verification code stays the same and may remain in that listing for later checks. It is a public ownership marker, not a password. Review concerns the seller's public profile and the submitted listing; additional listing IDs come from the extension's scan of the seller's active listings.

Use the extension's revoke control to remove your publication. Cancelling the review or deactivating the extension also removes the public association.

## Install in Chrome

1. [Download the ZIP](https://match2go.tech/m2g-connect/pilot-c7aa1cd4f798e3f11f7c1f8fa8694a25f4d63cac1d5cbe13/releases/m2g-connect-0.4.5.12.zip) and extract it to a permanent folder.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Choose **Load unpacked** and select the extracted folder containing `manifest.json`.
4. Open M2G Connect and refresh the relevant Avito tab.

The popup shows the balance and current page status. Seller settings and additional controls are collapsed by default.

## Update an existing installation

1. Download and extract the new archive.
2. Replace the extension files **inside the same folder that Chrome already loads**.
3. Open `chrome://extensions` and click **Reload** on M2G Connect.
4. Refresh the Avito tab. The extension version should show **0.4.5.12**.

Keep the existing extension installation and its folder to retain local settings and the installation identity used by the seller review. This ZIP uses manual installation and updating; it does not install itself automatically.

## Product scope

- Contacts appear for sellers who have connected M2G Connect, passed the review and permitted publication.
- The extension reads the current listing and the seller's loaded active-listing cards. It does not import Avito passwords or cookies.
- Seller verification currently uses manual moderation.
- This product publishes a Telegram contact. Avito ↔ Telegram+ message forwarding is a separate integration.
- M2G Connect is an independent M2G product and is not affiliated with Avito.

The archive contains the Chrome extension. This repository section contains its public guide and release metadata.
