This service runs alongside the main Bun backend to deliver processed audio clips.
It bridges the TypeScript server with the Python `librosa_encoder.py` script.

## How it Works

1. Incoming requests to `/stream/<filename>` are checked against the `uploads` directory.
2. If a processed `.wav` file doesn't exist in `backend/processed`, the service
   invokes `librosa_encoder.py` to trim, normalize and generate metadata.
3. The resulting WAV file is streamed back with proper audio headers.

## Running

```bash
bun streamer.ts
```

It listens on port **3001** by default. Set `STREAM_PORT` to override.

Use `/stream/myfile.mp3` (replace with your actual upload name) to retrieve the
processed stream. Metadata is saved as a JSON file in the `processed` folder.