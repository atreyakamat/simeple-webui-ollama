# OllaDesk

A minimal, modern, Ollama-native chat interface.

## Tech Stack

- **React** (Vite) + **TypeScript**
- **Tailwind CSS** — utility-first styling
- **Zustand** — lightweight state management
- **IndexedDB** (via `idb`) — chat persistence

## Prerequisites

- [Ollama](https://ollama.ai) must be running locally at `http://localhost:11434`
- At least one model pulled (e.g., `ollama pull llama3.2`)

## Installation

```bash
npm install
npm run dev
```

The app will be available at [http://localhost:5173](http://localhost:5173).

## Features

- **Auto-detect Ollama** — connects to `localhost:11434`, shows connection status
- **Dynamic model selection** — picks up all models from `/api/tags`
- **Streaming responses** — real-time token-by-token display
- **Chat persistence** — all conversations saved in IndexedDB
- **Minimal dark UI** — zinc palette, Inter font, no visual noise
- **Create / delete chats** — full chat management
- **Copy messages** — one-click copy on any assistant message
- **Auto-scroll** — follows streaming output smoothly

- **Settings** — temperature, top-p, answer length, system prompt and display options
- **Shortcuts** — `Ctrl+K` new chat, `Ctrl+B` sidebar, `Ctrl+,` settings

## Desktop app

OllaDesk also runs as a desktop app through [Tauri](https://tauri.app). You need Rust installed.

```bash
npm run tauri:dev      # try it
npm run tauri:build    # build an installer
```

Tagged versions are built for Windows, macOS and Linux by GitHub Actions. See [RELEASING.md](RELEASING.md).

## Architecture

```
src/
├── components/
│   ├── chat/        # Chat area, input, message bubbles
│   ├── common/      # Buttons, sliders, toggles
│   ├── layout/      # Sidebar, top bar, right panel
│   ├── settings/    # Settings window
│   ├── AppLayout.tsx
│   └── LandingPage.tsx
├── hooks/           # Auto-scroll, shortcuts, Ollama connection
├── lib/             # Ollama calls, search, storage
├── store/           # Chat, settings and UI state
└── types/
src-tauri/           # Desktop app
```
