# SilentScribe 360

**Zero-Trust Meeting Intelligence** — A state-of-the-art React + TypeScript application demonstrating **on-device AI in the browser** using the [`@runanywhere/web`](https://www.npmjs.com/package/@runanywhere/web) SDK.

SilentScribe 360 is a fully private, offline-capable assistant that captures meetings, transcribes audio in real-time, extracts text from documents, and generates personalized briefings. All inference runs locally via WebAssembly and WebGPU — no servers, no API keys, and 100% data privacy.

## Features

| Feature | Description |
|-----|-------------|
| **🎙️ Capture** | Capture voice memos and real-time meeting transcripts. Utilizes on-device VAD (Voice Activity Detection) and STT (Speech-to-Text). Also includes **Visual Context** tools to extract text from images via an on-device VLM. |
| **📋 Briefing** | Generate intelligent, concise daily briefings from your captured contexts using a local LLM (LFM2 350M). Supported by TTS (Text-to-Speech) for audio playback. |
| **⚙️ Setup** | A comprehensive diagnostics and model management tab. Check the download progress, cache status, and readiness of all AI models (LLM, STT, TTS, VLM, VAD). |

*(Note: The repository also includes components for isolated Chat, Voice, and Vision interactions, serving as modular building blocks for the main application).*

## Technologies & Models Used

Under the hood, SilentScribe 360 relies on `@runanywhere/web` to orchestrate multiple powerful open-source models:

- **LLM**: Liquid AI LFM2 350M (Q4_K_M) via `llama.cpp` for chat and briefing generation.
- **VLM**: LFM2-VL 450M via a dedicated Web Worker bridge for image text extraction and visual understanding.
- **STT**: Whisper Tiny English via `sherpa-onnx` for real-time transcription.
- **TTS**: Piper TTS (US English / Lessac) for reading out generated briefings.
- **VAD**: Silero VAD v5 to intelligently detect when you start and stop speaking.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). 

> **Important**: Upon first load, the application will transparently download and cache the necessary AI models into your browser's Origin Private File System (OPFS). Subsequent loads will instantly utilize the cached models, enabling complete offline functionality.

## Project Structure

```
src/
├── main.tsx              # React root entry point
├── App.tsx               # Main application layout & Tab Navigation (Capture | Briefing | Setup)
├── runanywhere.ts        # SDK initialization & Model Catalog orchestration
├── hooks/
│   └── useModelLoader.ts # Shared hooks for intelligent model download/load tracking
├── workers/
│   └── vlm-worker.ts     # Dedicated Web Worker for off-thread Vision model execution
├── components/
│   ├── CaptureTab.tsx    # VAD + STT meeting capture interface
│   ├── BriefingTab.tsx   # LLM briefing generation interface
│   ├── SetupTab.tsx      # Multi-model health & loading diagnostics
│   ├── VisualContext.tsx # Modular component for image uploads -> VLM text extraction
│   └── ...               # Additional modular components (Chat, Voice, Vision)
└── styles/
    └── index.css         # Dark-themed, premium CSS system
```

## Deployment Support

SilentScribe 360 heavily utilizes `SharedArrayBuffer` for optimal WebAssembly performance across heavy AI models. Therefore, your deployment strategy **must** include cross-origin isolation headers.

### Vercel (Included)

```bash
npm run build
npx vercel --prod
```

The included `vercel.json` automatically sets the required headers:
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Cross-Origin-Embedder-Policy", "value": "require-corp" },
        { "key": "Cross-Origin-Opener-Policy", "value": "same-origin" }
      ]
    }
  ]
}
```

### Static Hosts

If deploying to another static host (like Netlify, GitHub Pages, or AWS S3/Cloudfront), ensure your server responds with:
```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Browser Requirements

- Chrome 120+ or Edge 120+ (Highly Recommended)
- WebAssembly support
- System memory capable of handling ~1GB of loaded models.
- Support for Origin Private File System (OPFS) for persistent model caching.

## License

MIT
