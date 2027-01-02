<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/timtamz-journal.png">
  <img src="./assets/timtamz-journal-lite.webp" width="100%" alt="Timtamz">
</picture>

# Timtamz Journal

**Daily notes on trying things, breaking things, and learning things.**

A little corner of the internet for the ideas, experiments and observations behind Timtamz. The main website introduces the projects; the Journal opens them up as short personal field notes. It brings together the six entries from the Explore page in their original order, so a reader can revisit the motivation, the work in progress, and the details worth remembering.

The Journal is a full-width, responsive notebook. It does not require an account, a wallet, or a backend.

[**Journal**](https://timtamz-journal.vercel.app) · [**Website**](https://timtamz.vercel.app) · [**DevTools**](https://timtamz-devtools.vercel.app) · [**Network Guide**](https://timtamz-network.vercel.app) · [**Mint Notes**](https://timtamz-mint.vercel.app)

[1. Read a note](#1-how-to-read-a-note) · [2. Notebook index](#2-notebook-index) · [3. Features](#3-features) · [4. Privacy](#4-privacy-and-local-storage) · [7. Maintenance](#7-maintenance)

## 1. How to read a note

Start on the journal cover and select **Open the journal**. The featured note, **Devtools: fourteen tools in one notebook**, is also available under **On the desk**.

1. Browse **All notes**, or filter by Web3, Tools, or AI.
2. Search for a project, a phrase, or an idea from the entry.
3. Open **Read note** to see the full entry, its status, and its original Explore date.
4. Use **Previous note** or **Next note** to move through the original sequence. These controls are disabled at the ends of the notebook.
5. Save a note using **☆ Save** or **Save note** in the reader. Revisit it from **Saved notes**.
6. Toggle **Reading mode** in the header to switch between the light notebook and the darker reading palette.

> **Margin note · A notebook, not a scoreboard**
>
> Completed and In progress describe the project statuses recorded in the journal. A status or date is not a promise of a future release, a reward, or a verified onchain outcome.

## 2. Notebook index

The six entries match the Explore order and metadata recorded in the site source. Each entry contains a short introduction, three titled passages, and a closing quote.

| # | Entry | Category | Status | Date | What the note is about |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. | **Network Guide** | Web3 | In progress | 1 Jan 2027 | Learning network and testnet concepts through short lessons and practice labs without connecting a wallet. |
| 2. | **Devtools** | Tools | Completed | 1 Jan 2027 | Fourteen browser-based utilities for formatting, encoding, hashing, converting, and generating. Featured on the cover. |
| 3. | **Freemint Screener** | Tools | Completed | 31 Dec 2026 | Examining free-mint announcements, comparing supporting signals, and showing risks upfront. |
| 4. | **GamaTiles Testnet** | Web3 | In progress | 31 Dec 2026 | Exploring GamaTiles on GIWA and understanding where the Whitelist NFT fits into the testnet experience. |
| 5. | **itskeiko** | Tools | In progress | 31 Dec 2026 | Keeping self-hosted bug bounty programs, reward comparisons, and research notes together. |
| 6. | **Building with AI** | AI | In progress | 31 Dec 2026 | Turning a sketchbook into a paper-tear interaction, pixel icons, and a hidden surprise on the main website. |

These notes are the recorded project stories, not live synchronization with the other sites. Maintaining the Journal means updating its entries deliberately when the owner has new information.

## 3. Features

| Feature | What it does |
| :--- | :--- |
| **Fullscreen notebook** | A full-width cover with the original blue-shirt character, grid-paper texture, illustrated cards, and subtle motion; the layout stacks on smaller screens. |
| **Featured note** | A dedicated cover card introduces Devtools and opens the same entry as the corresponding note in the index. |
| **Search** | A case-insensitive search matches titles, descriptions, categories, statuses, quotes and the text of each section. |
| **Category filters** | All, Web3, Tools and AI narrow the visible notes without changing the original order. |
| **Saved notes** | Save or remove entries from a personal reading collection. The collection uses stable entry IDs and is stored locally. |
| **Article reader** | A focused, paper-like reading view with metadata, titled passages, closing quote, and previous/next navigation. |
| **Dark reading theme** | The Reading mode control changes the overall palette and remembers the preference on the current browser. |
| **Motion preferences** | CSS respects reduced-motion settings for animations, transitions and scrolling. |
| **Static architecture** | The interface and content are in a single HTML document; no runtime dependencies or server-side processing are needed. |

## 4. Privacy and local storage

The Journal uses the browser's local storage for two small preferences.

| Storage key | Contents |
| :--- | :--- |
| `timtamz-journal-saved` | A JSON array of stable entry IDs saved by the reader. |
| `timtamz-journal-dark` | Whether the dark reading palette is enabled. |

The Journal itself does not upload saved notes, request wallet access, require sign-in, or use a server-side database. Local preferences are specific to the browser and site origin, so they do not automatically synchronize to a different device, browser profile, preview URL, or production origin. Clearing site data removes them. If storage is unavailable, changes can still work during the current page session but may not persist after a reload.

External project links leave the Journal and are subject to the destination's own privacy practices. The site host may keep its own access logs separately from the Journal's local preferences.

## 5. Page guide

The Journal is a single-page static website; these are interface views, not separate URL routes.

| View | How to find it | What it contains |
| :--- | :--- | :--- |
| Home | Select **Home** or the Timtamz Journal name | Notebook cover, featured Devtools note, and the reading-list entry point |
| All notes | Select **All notes** or **Open the journal** | Search, category filters, and all six note cards |
| Saved notes | Select **Saved notes** | Saved entries, with the same search and category controls |
| Article reader | Select **Read note** | One entry with status, date, description, three sections, and a quote |
| Reading theme | Select **Reading mode** | Light or dark palette; the preference applies across the interface |

## 6. Repository guide

| Path | Responsibility |
| :--- | :--- |
| [index.html](./index.html) | All HTML markup, responsive CSS, SVG note illustrations, six-entry data array, search, filtering, bookmarks, reader and theme behavior. |
| [assets/notebook.svg](./assets/notebook.svg) | Original animated full-width README hero. Preserve this asset. |
| `assets/timtamz.png` | Owner-provided character artwork referenced by the HTML, favicon and social metadata. |
| [README.md](./README.md) | Project overview, entry index, usage and maintenance instructions. |

## 7. Maintenance

### Add an entry

Find the `const notes = [...]` array inside the script in `index.html`. Add a new object following the same schema used by the existing six notes.

| Field | Expected content |
| :--- | :--- |
| `id` | Unique, stable slug. Do not reuse another entry's ID or rename it casually; saved notes rely on it. |
| `title` | Reader-facing title. |
| `category` | One of the existing menu categories: Web3, Tools or AI. |
| `status` | The actual project status, such as In progress or Completed. |
| `date` | The recorded Explore date, not a guessed publication date. |
| `color` | Notebook-card background color consistent with the theme. |
| `type` | An existing SVG illustration key: book, magnify, code, network, palette or light. |
| `time` | Displayed reading-time label. |
| `description` | A short, accurate summary. |
| `sections` | Three pairs of section heading and paragraph text; the quote is inserted after the second section. |
| `quote` | Closing thought associated with the entry. |

Keep the entries in the intended Explore order. If adding a category, update the filter list as well. If changing the featured entry, update both the hand-written cover card (including its metadata and `data-read` value) and the corresponding data object so the cover and reader agree.

### Review checklist

- Confirm that names, dates, statuses, and claims match the actual project record.
- Check that the new ID is unique, and test an existing saved note after the edit.
- Test search, category filtering, saved notes, reading mode, and previous/next controls.
- Check desktop and mobile layouts, plus the original character image and favicon.
- Keep this README index in sync with the data; avoid introducing unsupported project claims.
- Review the entry metadata and reader rendering before accepting changes.

## 8. More from Timtamz

| Project | Purpose |
| :--- | :--- |
| [Timtamz Website](https://timtamz.vercel.app) | The front page for projects and experiments. |
| [Timtamz DevTools](https://timtamz-devtools.vercel.app) | Browser-based developer utilities. |
| [Timtamz Network Guide](https://timtamz-network.vercel.app) | Learning blockchain networks and testnets. |
| [Timtamz Mint Notes](https://timtamz-mint.vercel.app) | Researching mint sources, signals, and risks. |
| [Timtamz GitHub](https://github.com/timtaamz) | Source repositories and the broader project notebook. |

## 9. Artwork and credits

The original Timtamz character artwork and animated notebook hero belong to the project owner. Preserve the provided artwork and do not substitute a new character or banner without permission.

This project is licensed under the [Timtamz License](LICENSE).

<sub>Timtamz · Trying things. Breaking things. Learning things.</sub>
