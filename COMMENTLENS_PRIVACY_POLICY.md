# Privacy Policy for CommentLens

**Last updated:** June 9, 2026

## Overview

CommentLens ("the Extension") is a Chrome extension that enhances the YouTube comment experience by providing search, filtering, timestamp extraction, comment bookmarking, and spam blocking features. This privacy policy explains what data the Extension does and does not collect.

---

## Data Collection

**CommentLens collects no personal data.**

The Extension does not collect, transmit, store on external servers, or share any information about you, your identity, or your browsing activity.

---

## Local Storage

The Extension stores the following data **locally on your device only**, using Chrome's built-in `chrome.storage.local` API:

- Comments you choose to bookmark (text, author name, channel avatar URL, and the YouTube video URL and title at the time of saving)
- Words and phrases you add to your personal blocked words list
- Your settings preferences (spam filter on/off, age warning on/off)

This data:
- Never leaves your device
- Is never sent to any server
- Is never accessible by the extension developer
- Is never shared with any third party

You can delete this data at any time by removing the extension or clearing its storage via `chrome://extensions`.

---

## YouTube Page Content

CommentLens reads comment text, author names, and avatar images that are already publicly visible on YouTube pages you visit. This is done entirely within your browser to power features like search, filtering, and timestamp extraction. None of this content is transmitted anywhere — it is processed locally in your browser and never stored unless you explicitly bookmark a comment.

---

## Permissions Explained

| Permission | Why it's needed |
|---|---|
| `storage` | To save your bookmarks, blocked words, and settings locally on your device |
| `tabs` | To check if a YouTube video tab is already open when you click the popup |
| `https://www.youtube.com/*` | To inject the CommentLens panel into YouTube video pages |

No permission is used for data collection, tracking, or any purpose beyond the extension's core features.

---

## Third Parties

CommentLens does not:
- Use any third-party analytics or tracking services
- Load any external scripts or remote code
- Communicate with any external servers or APIs
- Sell, transfer, or share any data with third parties

All code is bundled entirely within the extension package.

---

## Children's Privacy

CommentLens does not knowingly collect any information from anyone, including children under the age of 13.

---

## Changes to This Policy

If this privacy policy changes in the future, the updated version will be posted here with a revised "Last updated" date. Continued use of the Extension after any changes constitutes acceptance of the updated policy.

---

## Contact

If you have any questions about this privacy policy, please open an issue on the [GitHub repository](https://github.com/your-username/commentlens-ext).

---

*CommentLens is an independent project and is not affiliated with, endorsed by, or connected to YouTube or Google LLC.*
