Librosa is a popular Python library for analyzing audio, but it was designed for desktop use. To bring its capabilities into a Bun + Web Audio environment, we will need to reimplement key pieces in JavaScript or WebAssembly.

## Why Rewrite

- **Performance**: Python in the browser is heavy. A lightweight JS/wasm approach keeps the app fast.
- **Integration**: We can tie analysis functions directly into our existing Web Audio nodes.
- **Portability**: By recreating only the features we need, the library can ship as part of the frontend bundle.

## Core Features to Port

1. **Time/Frequency Conversion** – STFT, mel spectrogram, and tempo estimation utilities.
2. **Beat Tracking** – Detect beat positions for aligning loops.
3. **Pitch Detection** – Useful for visualizers that react to musical notes.

## Implementation Sketch

- Start with basic FFT routines using the Web Audio API's `AnalyserNode`.
- For more advanced calculations, compile portions of the existing Librosa codebase to WebAssembly, or translate them to TypeScript.
- Expose an interface similar to Librosa, but optimized for short 10‑second clips.

## Next Steps

- Audit Librosa's dependencies to see which algorithms are lightweight enough to port.
- Prototype a `librosa-lite` module inside the frontend package.
- Connect analysis outputs to our visual libraries like @react-three/fiber and GSAP.
