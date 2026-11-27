<div align="center">

# 🐟 The Great Fish Rescue

**A 3D storybook set in the desert: find the hidden ponds, then sort and count fish in two games bound into the book.**

[![Live demo](https://img.shields.io/badge/▶_Play-live_demo-00C7B7?style=for-the-badge)](https://fishrescue.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<img src="assets/thumbnail.webp" width="100%" alt="The Great Fish Rescue cover: the title in blue and pink lettering with four cartoon fish, a boy and a princess on a sandy desert beach">

</div>

## About

The Great Fish Rescue is an interactive picture book that opens like a real hardcover.
Children turn the pages, watch short narrated story clips, discover four coloured ponds
in the desert, and then help the fish get home in two mini games played between the pages.
It is made for young learners in the early school years and practises colour matching,
sorting, and counting objects one by one.

## Highlights

- **A real 3D book**: the cover swings open on its spine and pages turn with a paper curl
  (drag a corner, tap the arrows or use the ← → keys)
- **Ten narrated video pages** with first-frame posters, so every scene shows straight away
- **Pond discovery on page 2**: tap the pink, green, yellow and red ponds, each with a chime and a voice line
- **Two games bound into the book**, guided by Gogo the genie:
  - *Fish Mix-Up*: tap Up or Down to steer each fish into the stream of its colour
  - *Fish Counting*: pick a pond and tap each fish one by one to count it
- **Guided pacing**: the Next arrow stays hidden until the page's video and activity are
  finished, then glows to say "turn me"; pages already completed stay open on the way back
- **Loading bar on the cover** that preloads every file before Play, so nothing stalls mid-story
- **Kid-sized controls** that are kept clear of the book on any screen shape, plus a
  landscape lock with a rotate prompt on phones and tablets
- Video and voice-over pause when the tab is hidden, and **Replay** on THE END page closes
  the book back to its cover

## How to play

1. Open the [live demo](https://fishrescue.vercel.app) (landscape on phones and tablets).
2. Wait for the loading bar on the cover to fill, then tap **Play**.
3. Watch each page's clip. When the forward arrow glows, turn the page.
4. On page 2, tap all four ponds to find them.
5. After page 6, play **Fish Mix-Up**: guide every fish to the stream that matches its colour.
6. After page 8, play the counting game: count the fish in each pond by tapping them.
7. Read on to THE END and tap **Replay** to start again.

## Tech stack

- Plain **HTML, CSS and JavaScript**: no framework and no build step
- **CSS 3D transforms** for the hardcover, the cover swing and the page curl
- **HTML5 video** (WebM) for the narrated pages, with WebP posters
- **Web Audio API** for page-flip sounds (inlined as base64 Ogg in `sfx-data.js`)
- **Fetch streams and blob URLs** for the byte-accurate preloader
- **iframes and `postMessage`** to embed the two games (`embed-bridge.js` in each game)
- **Google Fonts**: Fredoka, Patrick Hand and Caveat (book); Lalezar, Lilita One and Baloo 2 (games)
- A small **Node.js + headless Chrome** script that renders each game's title poster
- Hosted on **Vercel**

## Run locally

The site is static, but it loads its media and game manifests with `fetch`, so serve it
over HTTP instead of opening the file directly:

```bash
git clone https://github.com/aniketchauhan-star/fishrescue.git
cd fishrescue
npx serve .
```

Then open the address it prints (usually http://localhost:3000).

After changing a game's title screen, regenerate its page-turn poster (needs Node.js and
Google Chrome or Chromium installed):

```bash
node tools/gen-title-card.mjs
```

## Project structure

```
fishrescue/
├── index.html            # Book markup: 3D cover, loading bar, arrows, game overlay
├── styles.css            # Book, cover, page-turn, control and loading-bar styles
├── script.js             # Page list, flip engine, pond game, page gating, preloader
├── sfx-data.js           # Page-flip and cover sounds inlined as base64 Ogg
├── preload-manifest.js   # File and size table that drives the loading bar
├── assets/               # Page clips (WebM), posters, cover art, pond art, Play button
├── sfx/                  # Page-flip sounds, pond chime and pond voice lines
├── LBD 1/                # Fish Mix-Up: steer fish into the stream of their colour
├── LBD 2/                # Fish Counting: count the fish in each pond
└── tools/
    └── gen-title-card.mjs  # Renders each game's title screen as its page-turn poster
```

## Credits

- Design & development: **Aniket Chauhan** — UI/UX Designer & Developer
- **Karan** ([Karan26-web](https://github.com/Karan26-web)): tablet performance work on both
  games (lighter fish and SVG animations), smoother video priming and button placement,
  a first-paint cover for the game frame, and full title-screen posters for the page turn
  onto each game
