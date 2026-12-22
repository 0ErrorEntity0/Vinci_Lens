# About The Project

Vinci Lens is a whiteboard that combines features I found helpful and useful for taking notes, solving problems, and tutoring.

## Features (to be done)

### Canvas, Navigation & Organization
- [ ] **Infinite canvas & page templates** – Infinite Canvas plus fixed-size formats (A4, A5, grid, ruled, dotted, music staff, planners).
- [ ] **Multi-page support** – Multiple pages and tabs within a single file or board.
- [ ] **Hybrid rendering engine** – HTML5 Canvas / WebGL for vector graphics paired with a DOM overlay for text, tables, and widgets.
- [ ] **Spatial indexing (`RBush` / R-tree)** – Viewport culling (rendering only visible elements) and fast hit-testing.
- [ ] **Frames & Sections** – Grouping board areas into containers that act as presentation slides.
- [ ] **Minimap (Radar)** – Overview of the entire board in the corner of the screen for quick navigation.
- [ ] **Hierarchy & organization** – Folders, notebooks, sections, page tagging, outlines, and bookmarks.
- [ ] **Grid & Smart Snapping** – Magnetic alignment of objects to each other and to the grid.
- [ ] **Object & layer locking** – Pinning backgrounds or elements to prevent accidental movement.

### Drawing & Stylus Input (Stylus / Ink)
- [ ] **Low-latency stylus input** – Utilizing `PointerEvent.getCoalescedEvents()` and `perfect-freehand`.
- [ ] **Brush Engine** – Fountain pen, ballpoint, pencil, highlighter, and watercolor with pressure and tilt sensitivity.
- [ ] **Stroke stabilization** – Algorithmic smoothing to reduce hand jitter while writing.
- [ ] **Hold-to-Shape** – Automatically snapping rough hand-drawn lines, circles, rectangles, and arrows into crisp geometric shapes.
- [ ] **Smart erasers** – Pixel eraser, object eraser (deletes entire strokes), and highlighter-only eraser.
- [ ] **Freehand Lasso** – Moving, scaling, copying, and recoloring selected strokes and objects.
- [ ] **Stylus & touch gestures** – Scribble-to-erase, two-finger tap to undo, and long-press as a laser pointer.
- [ ] **Palm Rejection** – Ignoring palm touches resting on the tablet screen while writing with a stylus.

### Text, Math, OCR & Documents
- [ ] **Rich Text, Markdown & Code blocks** – Headings, lists, quotes, Markdown syntax, and syntax-highlighted code blocks.
- [ ] **Math rendering (LaTeX / KaTeX / MathJax)** – Embedding and fast rendering of math equations on the canvas.
- [ ] **OCR (Optical Character Recognition)** – Indexing handwriting and text inside images/PDFs for search (`Ctrl+F`).
- [ ] **Ink-to-Text** – Converting handwritten notes into typed text on the fly or from a lasso selection.
- [ ] **Ink-to-Math / Solver** – Recognizing handwritten equations, converting to LaTeX, solving, and graphing.
- [ ] **PDF & document annotations (`pdf.js`)** – Importing multi-page PDFs, PPTX slides, or Word documents and writing directly over them.
- [ ] **Audio Sync** – Recording audio synced with stroke timestamps (clicking a stroke jumps playback to when it was written).
- [ ] **Media Embeds** – Iframes (YouTube, Figma, Google Docs, web pages) and pasting screenshots with background removal.

### Diagrams, Widgets & Facilitation
- [ ] **Smart Connectors** – Orthogonal and curved arrows bound to shapes that automatically reroute as elements move.
- [ ] **Diagrams as Code (`Mermaid.js`, PlantUML)** – Generating flowcharts, sequence diagrams, and ERDs from text.
- [ ] **Mind Maps** – Fast branching via keyboard shortcuts (`Tab` / `Enter`) with automatic tree layout.
- [ ] **Sticky Notes** – Quick notes with automatic grid alignment and author attribution.
- [ ] **Asset libraries & Stickers** – Icon packs (AWS, Kubernetes, UI) and cropping image regions into stickers.
- [ ] **Task cards, tables & Kanban** – Built-in tables, Kanban boards, cards with due dates, and Gantt charts.
- [ ] **Facilitation tools** – Countdown timer, voting sessions, polls, reactions, stamps, and audio/video huddles.

### Live Collaboration (Multiplayer) & Sync
- [ ] **CRDT Engine (`Yjs`)** – Conflict-free real-time document synchronization across users.
- [ ] **Live cursors** – Real-time visibility of other users' cursors and strokes with name labels.
- [ ] **Follow / Spotlight mode** – Syncing all participants' viewports to follow the presenter's screen.
- [ ] **Laser Pointer** – Temporary fading trail on screen for highlighting during presentations.
- [ ] **Comments & threads** – Pinning discussions to canvas coordinates with `@mentions` and thread resolution.
- [ ] **Version History** – Reverting the board to a previous snapshot and viewing changes over time.
- [ ] **Firewall-resilient sync (`y-websocket` + Cloudflare)** – WSS relay over port 443 on Cloudflare Workers (bypasses strict university networks like eduroam).
- [ ] **P2P fallback (`y-webrtc`)** – Direct Peer-to-Peer connections on home networks alongside WebSocket sync.

### Hybrid AI (Runtime Switchable)
- [ ] **`AIProvider` adapter (Strategy Pattern)** – UI dropdown to switch AI backends on the fly without reloading.
- [ ] **Mode 1: Local Browser (Offline, $0)** – `Tesseract.js` (WASM OCR) and `Transformers.js` / Whisper (transcription and small LLMs via WebGPU).
- [ ] **Mode 2: Self-Hosted Server (Ollama / LM Studio)** – Connecting to a home GPU (e.g., via Cloudflare Tunnel or Tailscale) for heavier tasks.
- [ ] **Mode 3: Cloud Free Tier / BYOK** – Bring-your-own API key (Gemini, Groq, or OpenAI-compatible) stored strictly in `localStorage`.
- [ ] **AI use cases** – Generating diagrams/wireframes, sticky note clustering, summarization, handwriting spellcheck, flashcards, and quizzes.

### Architecture, Storage & Export
- [ ] **Local-First & Offline (`IndexedDB`)** – Local persistence via `y-indexeddb` for instant startup without a paid cloud database.
- [ ] **Local disk file storage** – File System Access API for direct `.canvas.json` import and export.
- [ ] **Multi-format export** – Vectors (`SVG`, `PDF`), rasters (`PNG` with or without background), `JSON`, and copy-to-clipboard.
- [ ] **End-to-End Encryption (E2EE)** – Client-side encryption for live sessions and saved boards.
- [ ] **External integrations** – Two-way sync with Jira, Trello, Asana, Notion, Google Drive, and OneDrive.
- [ ] **Zero-cost hosting ($0)** – Static frontend on GitHub Pages or Cloudflare Pages + relay on Cloudflare Workers.

### Tech Stack
- [ ] **Frontend** – Vite, React 19, TypeScript (strict), Tailwind CSS, Lucide Icons, Zustand.
- [ ] **Canvas & media** – HTML5 Canvas, `perfect-freehand`, `rbush`, `pdfjs-dist`, `katex`, `mermaid`.
- [ ] **Sync & backend** – `Yjs`, `y-indexeddb`, `y-websocket`, `y-webrtc`, Cloudflare Workers + Durable Objects (`wrangler.toml`).
- [ ] **AI & OCR** – `Tesseract.js`, `Transformers.js` (WebGPU/WASM), Ollama / Gemini / Groq.

## Target devices

- Android devices (tablets)
- Windows devices

## Getting Started
There are two ways  on running this app.

- Web preview: (to be done)    <!-- github pages -->
- Local installation
    ```bash
    npm install
    npm run dev
    ```

## Structure

```
src/
  engine/          core canvas, ink logic & camera (framework-agnostic, no React)
  components/      UI components
  store/           UI state management (Zustand)
docs/
  adr/             Architecture Decision Records
  journal.md       development journal / devlog
CHANGELOG.md       release history
LICENSE.txt        project license
```
