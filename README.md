# Free AI Chatbot (OpenRouter + Vercel)

A simple chatbot that uses free OpenRouter models and runs on Vercel's free Hobby plan.

## Files

- `index.html` – the chat page, including the animated winter background and the light/dark theme toggle
- `artwork.webp` – the character artwork used for the background and favicon
- `avatar.webp` – the profile picture used for the bot avatar in the header and chat
- `splash.webp` – the CL66Y launch artwork shown by the cinematic splash screen (1600×900, unmodified)
- `api/chat.js` – serverless function that calls OpenRouter (keeps your key secret)
- `vercel.json` – gives the function a 30s time limit (free models can be slow)
- `.env.example` – shows the variable names; copy to `.env.local` for local testing only
- `.vercelignore` / `.gitignore` – keep local-only files and secrets out of the deploy and out of GitHub
- `package.json` – tells Vercel to treat the function as an ES module
- `serve.mjs` – local preview server (`npm run dev`), stubs `/api/chat` so the page runs without a key

## The background

The character is never redrawn: the same artwork is layered over itself and only moved.

- **Hair** – two masked copies of the artwork clip to the hair and pivot near the head, so the strands and braid sway while the face, pose and proportions stay exactly where they were.
- **Body** – a slow breathing scale and a long, low sway on the whole figure, plus a light sweep across the hair.
- **Environment** – a single canvas draws far/mid/near snowflakes at different sizes, speeds and opacities, with a few slow glowing motes; it pauses on hidden tabs and does not run under `prefers-reduced-motion`.
- **Themes** – dark (navy/charcoal, icy highlights, glowing snow) and light (winter white, pastel ice, soft snow). The toggle sits in the header, remembers your choice, and follows the system theme the first time.

The backdrop is a single full-bleed painting (`bg-field.webp`, 1600×900) that fills the whole page, not just the gutters: it drifts slowly (52s zoom/pan), a second and third masked copy of the same frame shift a fraction of a percent over the pampas grass so the wind reads as movement, and the snow canvas falls in front of it. A theme-driven veil over the painting keeps both palettes readable. Reduced-motion users get the still frame.

## Launch screen

`index.html` opens with a full-screen dark splash (`#splash`, z-index 90) built around `splash.webp`. The artwork is used exactly as delivered: the same file bytes, `object-fit: contain`, its own 16:9 aspect ratio read from the image at runtime, no filters and no cropping. Everything else is a separate overlay on top of it.

- **Butterflies** – seven inline-SVG butterflies (one `<symbol>`, so no extra downloads) fly over the artwork with three independent CSS paths (`bflyA/B/C`, 13–21s), a wing-flap animation and staggered opacity. They are positioned by percentage inside the artwork box and sit in the side margins, away from the face and the Discord emblem. Three are hidden below 640px so the phone layout never feels crowded.
- **Branding** – a separate `CL66Y` heading, the tagline, the `OPENAI CHATBOT POWERED BY CL66Y` line and a thin blue sweep bar with status text, all below the artwork. The Discord emblem and CL66Y lettering that already exist inside the painting are untouched; nothing duplicates them.
- **Phases** – dark → artwork fades up with a slight scale → butterflies start → branding fades in (staggered) → loading bar → dissolve (`opacity` + `scale(.965)`) into the chat.

### How the transition is triggered

Readiness is real, not a timer:

1. `artReady` resolves when `splash.webp` has actually decoded (`img.complete && naturalWidth`, otherwise its `load`/`error` event).
2. `uiReady` resolves on the window `load` event — the chat shell, theme, snow canvas and intro message are all mounted by then.
3. The splash holds for a **minimum of 2.6s** so the phases read as a sequence; if either signal is slower than that, it simply waits longer. Nothing is announced as ready before those two promises resolve.

While the splash is up the `.app` shell is `inert` and `aria-hidden`, so the chat cannot be focused or clicked through it. On dismissal both are cleared and the overlay node is removed from the DOM, so it never intercepts input afterwards.

Failure handling: if the artwork fails (or does not decode within 12s) the splash shows an error state with **Retry** (reload) and **Enter anyway** instead of hanging. `prefers-reduced-motion` shortens the hold to 0.9s and drops all motion to static frames; a hidden tab pauses the butterflies and the bar, and removes the overlay as soon as it is dismissed (a background tab never freezes on it).

To use a different launch image, replace `splash.webp` — keep the file name and let it stay at its natural aspect ratio; the CSS reads the ratio from the image itself, so nothing needs editing.

## 0. Character artwork

`artwork.webp` is already in place. If you swap it, keep the same portrait framing — the hair animation is masked to that composition. The bot avatar is a separate image, `avatar.webp` — a 512×512 square crop of the pfp art (head, hand and shoulders), so the browser only ever downscales it and it stays crisp at 34–46px and on high-DPI screens. It is the full 1080×1080 pfp art, uncropped and only downscaled to 512×512, so nothing is lost from the composition. If you swap it, keep the whole square image and resize it to 512px with a good resampler (e.g. `ffmpeg -vf "scale=512:512:flags=lanczos" -quality 95`).

## 1. Get an OpenRouter API key

1. Sign up at https://openrouter.ai
2. Go to **Keys** and create a new key (starts with `sk-or-...`)
3. No credit card is needed for free models

## 2. Pick a free model

Free models have `:free` at the end of their ID. Browse them at https://openrouter.ai/models?q=free

The default in `api/chat.js` is `openrouter/free`. Free model lists change over time, so if you get a "model not found" error, pick a current one and set it via the `OPENROUTER_MODEL` environment variable (below).

Free models have rate limits (a limited number of requests per minute and per day), which is the trade-off for zero cost.

## 3. Deploy to Vercel (free)

### Option A: Vercel dashboard (easiest)

1. Push this folder to a GitHub repository.
2. Go to https://vercel.com/new and import the repo.
3. Before clicking Deploy, open **Environment Variables** and add:
   - `OPENROUTER_API_KEY` = your key
   - `OPENROUTER_MODEL` = a `:free` model ID (optional)
4. Click **Deploy**.

### Option B: Vercel CLI

```bash
npm i -g vercel
cd openrouter-chatbot
vercel
vercel env add OPENROUTER_API_KEY
vercel --prod
```

## Run locally (optional)

```bash
npm run dev
```

Open http://127.0.0.1:4173. The page, themes and animations are fully live; `/api/chat` is stubbed because there is no key locally.

For real answers locally, use `vercel dev` and create a `.env.local` file with `OPENROUTER_API_KEY=sk-or-...`.

## Important

- Never put your API key in `index.html` or commit it to GitHub. It belongs only in Vercel's environment variables.
- Anyone with your site URL can use your free quota. If you share it widely, consider adding a simple password or rate limit.
