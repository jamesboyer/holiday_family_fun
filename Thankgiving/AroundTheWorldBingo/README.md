# 🦃 Thanksgiving Around the World Bingo

A printable, playable bingo game that teaches kids how 24 countries celebrate harvest festivals and Thanksgiving traditions around the world.

Built as a single self-contained HTML file — no internet connection, installation, or dependencies required.

---

## 📋 What's in the Game

A 5×5 bingo board with **24 country squares + 1 free space** in the middle. Each square shows a flag, an icon, the country name, and a fun fact:

| Region | Countries |
|---|---|
| North America | 🇺🇸 USA · 🇨🇦 Canada · 🇲🇽 Mexico · 🇵🇷 Puerto Rico |
| South America | 🇧🇷 Brazil |
| Europe | 🇩🇪 Germany · 🇳🇱 Netherlands · 🇬🇧 UK |
| Asia | 🇯🇵 Japan · 🇰🇷 South Korea · 🇮🇳 India · 🇨🇳 China · 🇻🇳 Vietnam · 🇵🇭 Philippines · 🇲🇾 Malaysia · 🇮🇱 Israel |
| Africa | 🇱🇷 Liberia · 🇷🇼 Rwanda · 🇬🇭 Ghana |
| Caribbean & Oceania | 🇬🇩 Grenada · 🇧🇧 Barbados · 🇱🇨 Saint Lucia · 🇦🇺 Australia (Norfolk Island) |

Examples of the facts included: Japan's Labor Thanksgiving Day, Korea's Chuseok, India's Pongal, Israel's Sukkot huts, Ghana's Homowo festival, and more.

---

## 🎮 How to Play (On Screen)

1. Open the HTML file in any modern browser.
2. The board starts **shuffled** — every player can get a different layout with **🔄 New Game (Shuffle)**.
3. **Tap any square** to mark it (a turkey stamp ✔ appears).
4. **Win** by completing five in a row — **rows, columns, or diagonals all count**, and the free space helps you!
5. Winning lines light up and glow with a BINGO banner.

### 🎲 Group Play Mode ("Call Me a Country!")

For classroom or family play — one caller, multiple players:

1. Press **🔄 New Game (Shuffle)** on every player's device (or print one board per player — see below).
2. The caller presses **🎲 Call Me a Country!** to randomly announce one of the 24 countries.
3. Players find the matching square on their own board and tap it.
4. First player to complete five in a row shouts **BINGO!** and wins.

> Tip: On a projector or shared tablet, one person can run the whole game.

---

## 🖨️ How to Print

Printing is handled entirely by your **browser's print feature** — there is no print button by design.

1. Open the file in its own browser tab (for the cleanest result, don't print from inside a chat/preview pane).
2. Press **Ctrl + P** (Windows/Linux) or **Cmd + P** (Mac), or use the browser menu → *Print*.
3. Choose your printer and print.

### What happens automatically when you print

- ✅ **A fresh, shuffled board** is generated the instant printing begins — every printout is a unique arrangement (works via the browser's `beforeprint` event, with a Safari fallback).
- ✅ **Buttons, status messages, and win banners are hidden** — the paper shows only the header and the board.
- ✅ **Everything fits on one page** — compact A4-portrait sizing (fixed cell heights, tightened fonts and gaps).
- ✅ Thanksgiving colors are preserved if *"Background graphics"* is enabled in the print dialog (on by default in most browsers).

### Printing tips

| Issue | Fix |
|---|---|
| Board spills onto a second page | Lower the print scale to ~95% in the print dialog |
| Squares print without colors | Enable *"Background graphics"* in the print dialog's "More settings" |
| Printed from a preview/chat pane | Open the file in a real browser tab first |
| Want boards to share between two kids | Print twice — you'll get two different shuffles each time |

---

## ✨ Features Summary

- Single self-contained HTML file — works offline, portable via USB stick or email
- Shuffling board with fresh layouts on demand and at print time
- Tap-to-mark squares with turkey stamps
- Win detection for all 12 lines (5 rows, 5 columns, 2 diagonals), glowing winner highlight
- Random country caller for group play
- One-page A4 print layout with clean output (no UI elements on paper)
- Responsive design — plays well on phones and tablets too

## 💡 Classroom Ideas

- **Fact hunt:** read a fact aloud and have students guess the country before marking it.
- **Geography tie-in:** after a win, ask players to name the continent of every square on their winning line.
- **Compare & contrast:** which countries celebrate closest to the US date? Which have mooncakes?
- **Cultural thankfulness:** each student picks one country's tradition and shares one thing they're thankful for.

---

*Recommended: print on A4 paper, portrait orientation. Requires any modern browser (Chrome, Firefox, Safari, Edge).*
