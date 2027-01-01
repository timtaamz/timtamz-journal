<p align="center">
  <img src="./assets/notebook.svg" alt="Timtamz Journal">
</p>

# Timtamz Journal

Daily notes on trying things, breaking things, and learning things.

[**Timtamz Journal**](https://timtamz-journal.vercel.app) · [**Timtamz Website**](https://timtamz.vercel.app) · [**Timtamz DevTools**](https://timtamz-devtools.vercel.app) · [**Timtamz Network Guide**](https://timtamz-network.vercel.app) · [**Timtamz Mint Notes**](https://timtamz-mint.vercel.app)

## What is inside

A fullscreen static journal with six entries taken from the Explore sections of the main Timtamz website, in the same order:

1. **Network Guide** — short lessons and practice labs for understanding networks and testnets, no wallet needed.
2. **Devtools** — fourteen everyday developer tools in one notebook, running in the browser.
3. **Freemint Screener** — sources, signals, and risks for free mints, shown upfront.
4. **GamaTiles Testnet** — exploring GamaTiles on GIWA and where the Whitelist NFT fits.
5. **itskeiko** — tracking bug bounty programs, reward changes, and research notes.
6. **Building with AI** — turning a sketchbook idea into a paper tear, pixel icons, and a hidden surprise.

Features: search across titles, descriptions, categories, and entry text; category filters (Web3, Tools, AI); browser-local saved notes; a reading mode with previous/next navigation; and a dark reading theme. No backend, no build step, and no runtime dependencies.

## Run it locally

Open `index.html` in a browser, or serve the folder with any static file server.

## Edit the entries

Entries live in the `notes` array in `index.html`. Each entry has an `id`, `title`, `category`, `status`, `date`, `color`, `type`, `time`, `description`, three `sections`, and a closing `quote`.

## Deploy

Connect this repository to Vercel with the Other framework preset and an empty build command. The production site is [timtamz-journal.vercel.app](https://timtamz-journal.vercel.app).
