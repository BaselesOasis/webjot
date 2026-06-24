# WebJot

WebJot is a fast, offline-capable note-taking application powered by **Svelte 5**, **Vite**, and the **Djot** lightweight markup language.

It features a unique **hybrid live-preview editor** that renders your notes beautifully, while still allowing you to edit the raw markup of individual blocks simply by clicking on them.

## ✨ Features

- 📝 **Hybrid Block Editor**: View your notes fully rendered. Click on any block (paragraph, list, heading) to instantly reveal and edit the raw `djot` markup.
- 🎨 **Dynamic Theming & Customization**: Built-in support for Light, Dark, and Auto themes. Easily change the primary accent color using the built-in color picker to match your style perfectly.
- ⚡ **Lightning Fast Search**: Search through all your notes (both titles and contents) instantly from the sidebar.
- 📱 **Offline-Capable PWA**: WebJot is a Progressive Web App. Install it on your desktop or phone and use it completely offline!
- 📓 **Djot Markup**: Writes using `djot`, a cleaner, more rigorous alternative to Markdown. Includes a handy built-in cheat sheet so you never forget the syntax.
- 💅 **Pico CSS**: Beautiful, minimal, and fully responsive out of the box.

## 🚀 Getting Started

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) and `pnpm` installed.

### Installation

1. Clone the repository and navigate into the directory:
   ```bash
   git clone https://github.com/yourusername/webjot.git
   cd webjot
   ```

2. Install the dependencies:
   ```bash
   pnpm install
   ```

3. Start the development server:
   ```bash
   pnpm run dev
   ```

4. Build for production (compiles the PWA service workers):
   ```bash
   pnpm run build
   ```
   You can preview the production build locally with `pnpm run preview`.

## 🛠️ Technology Stack

- **Framework**: [Svelte 5](https://svelte.dev/)
- **Bundler**: [Vite](https://vitejs.dev/)
- **Styling**: [Pico CSS](https://picocss.com/)
- **Markup Parser**: [Djot](https://djot.net/)
- **Icons**: [Lucide Svelte](https://lucide.dev/)
- **PWA Capabilities**: `vite-plugin-pwa`

## 📄 License

MIT License. Do what you want with the code!
