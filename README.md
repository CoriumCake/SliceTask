# SliceTask — Calm AI Task Management

SliceTask is a 100% client-side, privacy-focused task manager that helps you slice big goals into actionable steps using AI. It combines a robust Kanban board with a Pomodoro timer and seamless Google Drive synchronization.

## ✨ Features

- **BYOK AI Integration**: Use your own Gemini or Groq API keys for AI task breakdowns.
- **Persistent Kanban**: Drag-and-drop workflow that saves instantly to your browser's IndexedDB.
- **Accurate Pomodoro**: A Web Worker-powered timer that stays precise even in background tabs.
- **Cloud Sync**: Optional backup to the hidden appDataFolder of your own Google Drive.
- **Offline First**: Installable PWA; the board and timer work offline (AI breakdowns and Drive sync need a connection).
- **No Backend**: Tasks and API keys are stored in your browser. Requests go directly from the browser to the AI provider you choose and, if enabled, to Google Drive.

## 🚀 Tech Stack

- **Framework**: React 19 (Vite)
- **Language**: TypeScript (Strict Mode)
- **State**: Zustand (with Persist Middleware)
- **Database**: Dexie.js (IndexedDB)
- **Drag & Drop**: @dnd-kit
- **Icons**: Lucide React
- **PWA**: Vite PWA Plugin + Workbox

## 🛠️ Getting Started

### Prerequisites
- Node.js 20.19+ or 22.12+ (required by Vite 8)
- npm or pnpm

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## 🔑 Configuration

### AI Providers
To enable task breakdowns, go to **Settings > AI Provider**:
- **Google Gemini**: Get a key from the [Google AI Studio](https://aistudio.google.com/).
- **Groq**: Get a key from the [Groq Console](https://console.groq.com/).

### Google Drive Sync
Drive sync is optional. It is enabled when the `VITE_GOOGLE_CLIENT_ID` environment variable is set at build time (read in `src/App.tsx`); without it the Cloud Sync settings show "Google Client ID not configured".
1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/).
2. Enable the **Google Drive API**.
3. Configure the OAuth consent screen with the `drive.appdata` scope.
4. Create an OAuth 2.0 Client ID (Web Application) and add your domain (and `http://localhost:5173` for development) to "Authorized JavaScript origins".
5. Copy `.env.example` to `.env` and set `VITE_GOOGLE_CLIENT_ID` to that client ID. For a hosted build, set the same variable in your hosting provider's environment settings.

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `N` | Focus AI Input / New Session |
| `Space` | Start / Pause Pomodoro |
| `B` | Switch to Board |
| `H` | Switch to History |
| `P` | Switch to Pomodoro Widget |
| `S` | Open Settings |
| `1`, `2`, `3` | Switch Kanban Columns (Mobile) |
| `Esc` | Close Modal / Deselect Task |

## 📜 License
MIT
