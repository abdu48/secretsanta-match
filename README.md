# Secret Santa: Draw Your Match

A single-file Secret Santa dashboard: participants, wish lists, group messages, exchange details and a match reveal.

- **Live site:** https://abdu48.github.io/secretsanta-match/
- `index.html` — the entire site, no build step or dependencies
- `rickroll.mp4` — reveal video (H.264 Main / AAC, 854×480, ~10 MB, faststart)
- `rickroll.mp3` — audio-only fallback (128 kbps)
- `holiday-gifts.jpg` — artwork used by the fallback player

## How it works

The dashboard loads blurred behind an "I am not a robot" prompt. Clicking the checkbox plays the
reveal video; **Close** returns to the prompt.

This is a joke page built for a prank between friends. It has no backend, makes no network
requests for analytics, and does not collect or transmit any data.
