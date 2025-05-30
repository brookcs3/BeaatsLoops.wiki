This document describes how the Beats platform has been integrated into the Astro-based portfolio website.

## Overview

Beats is a social platform for sharing 12-second audio loops. It allows users to upload audio files, automatically detects optimal loop points, and provides a seamless playback experience. The platform has been fully integrated into the Astro framework for improved performance and consistency with the main site design.

## Directory Structure

```
/src
  /beats
    /backend           # Backend processing code
      audio_encoder.ts     # Audio processing utilities
      librosa_encoder.py   # Python-based audio analysis
      loopAnalysis.ts      # Loop detection algorithms
      analyzeSample.ts     # CLI tool for sample analysis
      streamer.ts          # Streaming service
  /components
    /beats              # Frontend components
      AudioPlayer.astro     # Audio playback component
      UploadForm.astro      # File upload interface
      Modal.astro           # Modal dialog component
  /pages
    beats.astro         # Main Beats page
    /api
      tracks.json.ts    # API endpoint for retrieving tracks
      upload.ts         # API endpoint for uploading audio
  /data
    tracks.json         # Persistent storage for track metadata
/scripts
  start-streaming.js    # Script to start the streaming service
/public
  /uploads             # Directory for raw uploaded files
  /processed           # Directory for processed audio files
```

## Key Components

### Backend Components

1. **Loop Detection (`loopAnalysis.ts`)**
   - Analyzes audio files to find optimal loop points
   - Uses cross-correlation and zero-crossing detection
   - Implemented in TypeScript for use in the Astro API routes

2. **Audio Encoder (`audio_encoder.ts`)**
   - Processes audio files using FFmpeg (when available)
   - Normalizes volume and converts to standard format
   - Generates metadata including mel spectrograms

3. **Python Integration (`librosa_encoder.py`)**
   - Optional advanced audio processing using librosa
   - Accessible from the TypeScript/JavaScript code
   - Provides high-quality audio analysis

4. **Streaming Service (`start-streaming.js`)**
   - Runs as a separate service on port 3001
   - Processes audio on demand
   - Serves processed audio files

### Frontend Components

1. **Audio Player (`AudioPlayer.astro`)**
   - Displays uploaded tracks with playback controls
   - Applies loop points for seamless playback
   - Styled to match the site design

2. **Upload Form (`UploadForm.astro`)**
   - Handles file selection and submission
   - Provides feedback during upload and processing
   - Triggers track list refresh after upload

3. **Modal Dialogs (`Modal.astro`)**
   - Reusable modal component
   - Used for the manifesto and user ambition inputs
   - Styled to match the site design

### API Endpoints

1. **Track Listing (`/api/tracks.json.ts`)**
   - Returns a list of all uploaded tracks
   - Includes metadata like filenames, URLs, and loop points
   - Used by the frontend to display available tracks

2. **File Upload (`/api/upload.ts`)**
   - Handles file uploads from the frontend
   - Processes audio files to detect loop points
   - Updates the track database

## Usage

### Development

To start the development environment with both the Astro server and streaming service:

```bash
npm run dev:all
```

This will start:

- The Astro development server on port 3000
- The streaming service on port 3001

### Production

For production deployment:

1. Build the Astro site:

   ```bash
   npm run build
   ```

2. Start the streaming service separately:

   ```bash
   npm run streaming
   ```

3. Serve the built site:

   ```bash
   npm run start
   ```

## Dependencies

- **Astro**: The core framework for the site
- **FFmpeg**: For audio processing (optional but recommended)
- **Python 3**: With librosa and soundfile libraries (optional)
- **GSAP**: For animations
- **Lenis**: For smooth scrolling

## Implementation Notes

1. **Audio Processing**: 
   - The system attempts to use FFmpeg for initial processing
   - Falls back to basic JavaScript processing if FFmpeg is not available
   - Uses Python with librosa for advanced processing when available

2. **File Storage**:
   - Raw uploads are stored in `/public/uploads`
   - Processed files are stored in `/public/processed`
   - Track metadata is stored in `/src/data/tracks.json`

3. **API Integration**:
   - The API endpoints are implemented as Astro API routes
   - They interface directly with the backend processing code
   - Both JSON and file uploads are supported

4. **Styling**:
   - Components use scoped styles that integrate with the main site theme
   - CSS variables are used for consistent colors and typography
   - Responsive design works on all screen sizes

## Future Enhancements

1. **User Authentication**:
   - Add user accounts and profile pages
   - Implement track ownership and permissions

2. **Advanced Audio Editor**:
   - Add in-browser trimming and effect controls
   - Provide visual waveform editing

3. **Social Features**:
   - Allow users to follow each other
   - Implement sharing and embedding

4. **Mobile App**:
   - Create a Progressive Web App version
   - Add offline support