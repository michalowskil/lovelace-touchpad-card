# webOS Pointer Bridge Changelog

## 0.4.4
- Keep the card pointer on the full TV screen after a 2-3 second pause. This webOS firmware clamps the cursor when only one or two network pointer sessions are open. Version 0.4.3 kept two sessions and opened a replacement after a pause, so every other reclaim left the cursor in a small area. The bridge now keeps two unused spare sessions plus the active session, and after a pause opens a newer active session without dropping below three live sessions.

## 0.4.3
- Keep the card pointer on the full TV screen after ThinQ or another remote has used the cursor. webOS gives full range to the newest network pointer socket and clamps an older one to a small area. The bridge now keeps an unused anchor session open, opens a fresh active session after about 1.5 seconds without input, and leaves the current session alone during a short lift-and-move.

## 0.4.2
- Stop the bridge from using a full CPU core after the TV disconnects. A closed socket was treated as still open, so the reconnect loop never waited.

## 0.4.1
- Open the touchpad port before the TV handshake, so the card can connect while webOS is still waking up.
- Do not wait for the optional IME socket before pointer and button input. Some LG TVs answer that request only after about 5 minutes.
- Reconnect a dropped TV socket in the background instead of stalling every cursor and button event on that wait.

## 0.4.0
- Added support for launching webOS apps from touchpad-card app buttons.
- Report installed webOS app IDs and failed app launches back to the card.
- Added a normalized installed-app list response for the card editor's "Add from TV" picker.

## 0.3.2
- Use the current multi-arch Home Assistant base image so local add-on builds work on aarch64.
- Remove deprecated add-on architecture entries.
- Reduce log noise for retryable TV connection failures and WebSocket connection events.

## 0.3.1
- Smoother pointer movement on webOS at high sensitivity (smaller, chunked deltas).
- Much gentler default scrolling when the card scroll multiplier is 1 (lower scroll scale).

## 0.3.0
- Initial release (multi-TV support, host network).
