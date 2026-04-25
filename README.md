# Glitterbomb Garden 🌸

A private games site for Audrey and Loretta. Hosted on Cloudflare Pages with Cloudflare Access for login.

## Adding a New Game

Adding a game is a two-step operation:

**Step 1 — Drop the game folder:**
```
games/
└── your-game-slug/
    └── index.html   ← self-contained game file
```

**Step 2 — Register the game in `index.html`:**

Open `index.html` and find the `GAMES` array near the bottom in the `<script>` block:

```js
const GAMES = [
  {
    slug: "wicked-tycoon",       // must match the folder name under /games/
    title: "Wicked Tycoon 3D",   // displayed on the card
    tagline: "Build your empire, defy gravity.",
    emoji: "🧙‍♀️",                 // large display emoji on the card
    accentColor: "#7B2FBE"       // optional top-border accent; omit to use default blush gold
  },
  // ← add new game object here
];
```

Add one object. Push. Cloudflare Pages deploys automatically. Done.

## Repo Structure

```
/
├── index.html              # Home page — game launcher
├── games/
│   └── wicked-tycoon/
│       └── index.html      # Wicked Tycoon 3D (self-contained)
└── README.md
```

## Constraints

- Zero build tools — pure HTML/CSS/JS
- No npm, no bundlers
- All game files must be self-contained (single HTML file or a folder with static assets)
- Home page external dependencies: Google Fonts only (Pacifico + Nunito)
- Primary target: iPad Safari with touch input (no hover states)

## Deployment

Hosted on Cloudflare Pages. Push to `main` triggers automatic deployment.
Auth is handled by Cloudflare Access — users log in once per device.
