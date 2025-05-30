## Goal

Develop a lightweight library for Bun-based applications that manages short audio loops with smooth, dynamic playback. The design takes inspiration from AudioNodes.com's modular approach while staying minimal and fast.

## Key Points from AudioNodes

- **Node Graph Architecture**: AudioNodes exposes audio operations as nodes that can be connected in a graph. This allows flexible routing and effects.
- **In-browser Processing**: Uses the Web Audio API to run entirely client side, keeping latency low.
- **Modular Effects**: Provides modules for filters, delays, and sequencing.

## Proposed Library Features

1. **Modular Node System**
   - Create simple wrapper classes for common Web Audio nodes (Gain, Filter, Sampler).
   - Nodes expose a `.connect()` method so they can be chained dynamically.
2. **Bun-Friendly Build**
   - Written in TypeScript and bundled with Bun for fast builds.
   - Exports both ESM and IIFE bundles for easy browser use.
3. **12-Second Loop Utility**

- Include helpers that automatically trim or loop audio files to 12 seconds.
 - Provide smooth crossfade at loop boundaries.
  - Detect approximate loop start and end points with windowed cross-correlation (Hann window) so clips loop naturally without clicks.
  - Expose a CLI script (`backend/analyzeSample.ts`) for testing loop detection on local files.

4. **Reactive Visual Hooks**
   - Expose an API that returns FFT/spectrum data for visualizers.
5. **Minimal Footprint**
   - Keep the core under 5KB gzipped by focusing only on short-loop functionality.

## Next Steps

- Prototype basic node wrappers (`SamplerNode`, `FilterNode`, `GainNode`).
- Integrate bundling with the existing Bun backend.
- Experiment with exporting a track's node graph as JSON for sharing.
