# Archion9 — Secret Bouncing Popup

The existing secret trigger is preserved:
- Type `blink`, or
- Click the profile picture 5 times within 2.5 seconds.

When triggered, the page opens a small same-site browser popup. The existing Stop Blinking animation runs inside that popup, and the popup window uses `window.moveTo()` to bounce around the available screen area.

## Hosting
Upload the contents of this folder to the same GitHub repository / Cloudflare Pages deployment as before. No backend or build step is required.

## Browser notes
- The popup must be allowed by the visitor's browser.
- The popup must be created by `window.open()`; browsers generally do not let a website move an ordinary existing tab.
- Browser and operating-system policies can still limit movement. Some environments (including mobile browsers and certain Linux display systems) may ignore `window.moveTo()`.
- If the popup is blocked, the original in-page secret animation is used as a fallback.
- Press Escape while the popup is focused to close it.

The popup contains the same site page and existing secret animation; no project media or data files were removed.
