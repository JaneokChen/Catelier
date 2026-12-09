[简体中文](README.md) | [English](README.en.md)

# Catelier · AI Image Editor

> An online image editor built with Next.js 14 and Fabric.js, featuring text, shapes, images, freehand drawing, filters, and AI text-to-image generation via Replicate.

Catelier aims to be a lightweight Canva / Figma-style design tool: open it in the browser to lay out designs, edit images, and create with AI, then export your work as an image or a JSON project file.

## 🌐 Live Demo

No installation required — try it online 👉 **[https://catelier-canvas.vercel.app/](https://catelier-canvas.vercel.app/)**

## ✨ Features

### Canvas Editing

- Visual canvas powered by [Fabric.js](http://fabricjs.com/) with drag, scale, rotate, and multi-select
- Undo / redo backed by canvas JSON snapshots
- Copy / paste, select all, delete
- Auto-fit canvas to the window, plus manual zoom in / out / reset
- Custom canvas size (width and height) and background color

### Elements & Styling

- **Text**: text boxes and heading / subheading / paragraph presets; font family, size, bold, italic, underline, strikethrough, and alignment
- **Shapes**: circle, rectangle, rounded rectangle, triangle, inverted triangle, diamond
- **Images**: pick from Unsplash or upload local images via UploadThing
- **Freehand drawing**: adjustable brush color and width
- **Image filters**: 20+ built-in filters (grayscale, vintage, pixelate, blur, sharpen, and more)
- **Style controls**: fill, stroke color / width / dash, opacity, layer ordering, duplicate, delete

### AI

- Enter a prompt in the AI sidebar to generate images with [Replicate](https://replicate.com/)'s `google/imagen-4` model
- Add generated images straight to the canvas for further editing

### Files

- Open local JSON project files
- Export JSON (keeps the design editable), PNG, JPG, SVG

### Engineering

- Hono + Zod APIs with end-to-end type-safe client calls through Hono RPC (`hc`)
- TanStack Query for server state
- TypeScript strict mode, ESLint, Prettier

## 🛠 Tech Stack

| Category | Technology |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18 |
| Language | TypeScript |
| Canvas | Fabric.js 5 |
| Styling | Tailwind CSS, shadcn/ui-style components, lucide-react |
| Server | Hono, Zod, Vercel Adapter |
| Data fetching | TanStack Query |
| AI image generation | Replicate (`google/imagen-4`) |
| Image assets | Unsplash API |
| File upload | UploadThing |
| Package manager | pnpm |

## 🚀 Getting Started

### Requirements

- Node.js >= 18.17
- pnpm >= 8 (recommended; npm / yarn also work — the project ships a `pnpm-lock.yaml`)

### Install & Run

```bash
# Install dependencies
pnpm install

# Create .env.local in the project root and fill in the variables below
# Start the dev server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to enter the editor.

### Production Build

```bash
pnpm build
pnpm start
```

## 🔐 Environment Variables

Create `.env.local` in the project root:

```bash
# App URL (used by the Hono RPC client)
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Unsplash gallery
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY="your-unsplash-access-key"

# UploadThing file uploads (newer versions use a token)
UPLOADTHING_TOKEN="your-uploadthing-token"
# Legacy config below — keep only if needed
UPLOADTHING_SECRET="your-uploadthing-secret"
UPLOADTHING_APP_ID="your-uploadthing-app-id"

# Replicate AI image generation
REPLICATE_API_TOKEN="your-replicate-api-token"

# Reserved for authentication
AUTH_SECRET="your-auth-secret"
```

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | ✅ | Public app URL; the Hono RPC client sends requests to this address |
| `NEXT_PUBLIC_UNSPLASH_ACCESS_KEY` | ✅ | Unsplash Access Key for the image gallery |
| `UPLOADTHING_TOKEN` | ✅ | UploadThing token for image uploads |
| `UPLOADTHING_SECRET` / `UPLOADTHING_APP_ID` | ⬜ | Legacy UploadThing config; keep only if needed |
| `REPLICATE_API_TOKEN` | ✅ | Replicate API token for AI image generation |
| `AUTH_SECRET` | ⬜ | Reserved for authentication; not wired up yet |

> `.env.local` is gitignored — never commit real secrets. If a key has been exposed publicly, rotate it with the provider immediately.

## 📜 Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the dev server (port 3000 by default) |
| `pnpm build` | Build for production |
| `pnpm start` | Start the production server |
| `pnpm lint` | Run ESLint |

## 📁 Project Structure

```text
src/
├── app/
│   ├── page.tsx                     # Home page, renders the editor
│   ├── layout.tsx                   # Root layout and providers
│   ├── editor/[projectId]/page.tsx  # Open editor by project ID (placeholder)
│   └── api/
│       ├── [[...route]]/            # Hono route entry (images / ai)
│       ├── uploadthing/             # UploadThing file uploads
│       ├── hello/                   # Health-check example endpoint
│       └── project/[projectName]/   # Project API (placeholder)
├── components/
│   ├── ui/                          # Base UI components
│   ├── providers.tsx                # Global providers
│   └── hint.tsx                     # Hover tooltip
├── features/
│   ├── ai/api/                      # AI image generation mutation
│   ├── images/api/                  # Unsplash images query
│   └── editor/
│       ├── components/              # Canvas, navbar, toolbar, sidebars
│       ├── hooks/                   # useEditor, history, hotkeys, clipboard
│       ├── types.ts                 # Editor types and defaults
│       └── utils.ts                 # Filters, downloads, and other utils
└── lib/
    ├── hono.ts                      # Type-safe RPC client
    ├── replicate.ts                 # Replicate instance
    ├── unsplash.ts                  # Unsplash instance
    ├── uploadthing.ts               # UploadButton / UploadDropzone
    └── utils.ts                     # cn and shared utilities
```

## 🎮 Usage

### Basics

1. Pick a tool from the left sidebar: **Image / Text / Shapes / Draw / AI / Settings**
2. Add or edit elements on the canvas; selecting an element reveals a contextual toolbar at the top
3. Import a JSON project via **File → Open**, and export your work from **Export**
4. Use the controls in the bottom-right to zoom; **Reset** restores the auto-fit view

### Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl / Cmd + Z` | Undo |
| `Ctrl / Cmd + Y` | Redo |
| `Ctrl / Cmd + C` | Copy selected elements |
| `Ctrl / Cmd + V` | Paste |
| `Ctrl / Cmd + S` | Trigger the save callback (placeholder logic for now) |
| `Ctrl / Cmd + A` | Select all |
| `Backspace` | Delete selected elements |

## 🔌 API

The Hono app is mounted at `/api`. Server types are exported via `AppType`, and the client calls it with `hc<AppType>`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/hello` | Health check, returns `{ hello: "world" }` |
| `GET` | `/api/images` | Fetch a random batch of Unsplash images |
| `POST` | `/api/ai/generate-image` | AI image generation; body `{ prompt: string }`, returns `{ data: string }` |
| `POST` | `/api/uploadthing` | UploadThing endpoint (`imageUploader`, max 4MB per file) |
| `GET` | `/api/project/[projectName]` | Project info placeholder endpoint |

## 🧭 Known Limitations & Roadmap

The project is still under development. The following capabilities are not fully implemented yet:

- [ ] **Project persistence**: editor state lives only in memory and is lost on refresh; `/editor/[projectId]` and the project API are placeholders
- [ ] **Authentication**: UploadThing's `auth` is a fake implementation; sign-in / user accounts are not wired up
- [ ] **AI prompt forwarding**: `/api/ai/generate-image` accepts `prompt` but currently calls the model with a fixed sample prompt
- [ ] **SVG export**: export still uses a raster implementation and needs work
- [ ] **Templates**: the Design / Templates entry in the sidebar is not implemented
- [ ] **Background removal & paywall**: entry points are reserved in the types and code
- [ ] **Canvas size settings**: some fields in the Settings panel have known initialization issues

## 📄 License

No open-source license has been declared for this project yet. Please contact the author before commercial use or redistribution.

---

If you find this project useful, please consider giving it a Star ⭐.
