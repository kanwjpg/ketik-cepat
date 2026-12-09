# Ketik Cepat

A typing speed test that uses **Bahasa Indonesia** words. Most typing tests only offer English. This one uses 298 everyday Indonesian words: *rumah, sambal, nusantara, semangat*.

**Try it:** https://kanwjpg.github.io/ketik-cepat/

## Features

- 15, 30 and 60 second modes
- WPM (only fully correct words count), accuracy, and a personal best saved in the browser
- **Challenge a friend:** the share link carries your score (`?lawan=52&t=30`), and the page shows the target when your friend opens it
- **Result card** as a 1080×1350 PNG, ready for an Instagram feed or story
- Works on phone keyboards (driven by the `input` event, not `keydown`)
- Shortcuts: `Tab` restart, `Esc` new words, `Backspace` to go back and fix a mistyped word

## Stack

Vanilla HTML, CSS and JavaScript. The result card is drawn on `<canvas>`.

---
Made by [@kanwjpg](https://github.com/kanwjpg) · [kanawa.id](https://kanawa.id)
