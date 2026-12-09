# Firefox port

Version: 6.1.4 / p15

The Firefox build keeps the exporter, UI, storage, batching, ZIP generation and ChatGPT content extraction logic unchanged.

Firefox-specific changes:
- Manifest V3 background uses `background.scripts` because Firefox does not support `background.service_worker`.
- `offscreen.js` is loaded as an ordinary background script; this replaces Chrome's `chrome.offscreen` document API.
- The Blob URL validation accepts Firefox `blob:moz-extension://...` URLs.
- Added `browser_specific_settings.gecko.id`.

Source: Mozilla MDN WebExtensions compatibility documentation.
