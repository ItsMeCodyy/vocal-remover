# Unvoice

A local-first AI vocal remover. Upload a browser-decodable audio file (up to 10 minutes, 150 MB, mono or stereo), choose a separation mode, preview the original and both separated stems, and save WAV files. The audio is never sent to a server. The first run downloads model weights (~67 MB) from Hugging Face. Results vary by recording and inference may be slow or memory-intensive on older hardware.

## Development

    npm install
    npm run dev
    npm run build

Vercel framework: Vite. No secrets or server required. Cross-origin isolation enables multithreaded WASM where supported. Recent Chrome/Edge recommended.

## Engine

Uses [web-audio-separation](https://github.com/incidentist/web-audio-separation) (MIT) and ONNX Runtime Web, with MDX models from the Ultimate Vocal Remover ecosystem. The default prefers the instrumental-primary model where available and falls back to Kim_Vocal_2. Weights are downloaded from the upstream public model repository; check upstream model terms before redistributing weights. No model weights are bundled here. Use audio you have permission to process.
