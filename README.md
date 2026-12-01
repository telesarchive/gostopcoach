# Go-Stop Coach 고스톱

Learn Korean **Go-Stop** by playing against two computer opponents, with a coach that explains every move in English and Korean.

## Features
- Full 48-card Hwatu deck (화투) with month and type labels you can turn off as you learn
- 3-player standard rules: 7 cards each, 6 on the table, capture by month
- Special plays: 쪽 Jjok, 뻑 Ppeok, 따닥 Ttadak, 싹쓸이 Sweep, 폭탄 Bomb, 흔들기 Shake
- Scoring: Brights, Godori, 홍단/청단/초단, Animals, Ribbons, Junk (쌍피 and the flexible sake cup)
- Go / Stop with Go bonuses, plus 피박, 광박, 고박 penalties and 나가리 doubling
- Two opponents: 👦 Minho (beginner) and 👵 Halmeoni (expert)
- Coach: 💡 Hint, 🧑‍🏫 Explain (with alternatives), 🤖 Play for me, a review after each move, and Go/Stop advice
- Card Guide, Practice quiz (repeats the cards you miss more often), Rules & Korean word list with 🔊 pronunciation
- Saves your game and scores on your device; works offline after the first visit

## Publish on GitHub Pages
1. Create a repository (for example `go-stop-learning`).
2. Upload **all** files in this folder to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. Open `https://YOUR-USERNAME.github.io/go-stop-learning/` in Safari on your iPhone → Share → **Add to Home Screen**.

`index.html` works on its own too. The other files add the home-screen icon and offline play.

## Updating
After you upload a new `index.html`, open the app once while you're online and it will pick up the new version.
If you change the app a lot, bump `CACHE = 'gostop-v1'` in `sw.js` to `v2`.
