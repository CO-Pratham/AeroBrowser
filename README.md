# Aero Browser

An AI-powered productivity browser designed for developers, founders, and students who constantly juggle tabs, docs, and tools.

## Project Structure

```
src/
├── main/           # Main process (Electron)
│   ├── main.js     # Entry point for Electron main process
│   ├── services/   # Backend services
│   └── utils/      # Utility functions
├── preload/        # Preload scripts for secure IPC
│   └── preload.js  # Exposes safe APIs to renderer
├── renderer/       # Renderer process (React)
│   ├── App.jsx     # Main React component
│   ├── main.js     # Entry point for React app
│   ├── components/ # Reusable React components
│   ├── screens/    # Screen components
│   ├── styles/     # CSS and Tailwind files
│   └── utils/      # Frontend utility functions
└── shared/         # Shared code between processes
```

## Development

1. Install dependencies:

   ```
   npm install
   ```

2. Run in development mode:

   ```
   npm run dev
   ```

3. Build for production:

   ```
   npm run build
   ```

4. Package as executable:
   ```
   npm run package
   ```

## Features

- **AI Sidebar Assistant**: Floating or docked panel available on every tab
- **Smart Tab Manager**: Automatically groups tabs by topic or intent
- **AI Page Summarizer**: Built-in "Summarize Page" button on toolbar
- **Smart Notes & Memory**: Built-in Notes panel synced with your AI
- **Focus Mode**: Distraction-free mode that hides social tabs and notifications

## Technology Stack

- **Frontend/UI**: React + Tailwind CSS
- **App Shell**: Electron.js
- **Build Tool**: Vite
- **AI Layer**: OpenAI GPT-4o / Claude API (to be integrated)
# AeroBrowser
