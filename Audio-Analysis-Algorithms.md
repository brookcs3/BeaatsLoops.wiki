This document explains the audio analysis algorithms implemented in the Beats platform for loop detection and audio processing.

## Loop Detection

The Beats platform includes sophisticated algorithms to automatically detect optimal loop points in audio samples, allowing for seamless playback when looping.

### Cross-Correlation Analysis

The core loop detection algorithm uses cross-correlation to find the best matching points between the beginning and end of an audio sample:

```typescript
// From loopAnalysis.ts
export async function analyzeLoop(filePath: string) {
  const buffer = await Bun.file(filePath).arrayBuffer();
  const { sampleRate, data: channelData } = decodeWav(buffer);
  const totalSamples = channelData.length;
  const window = Math.min(Math.floor(sampleRate * 0.5), Math.floor(totalSamples / 2));
  const startSlice = applyHannWindow(channelData.subarray(0, window));
  const endSlice = applyHannWindow(channelData.subarray(totalSamples - window));
  let bestOffset = 0;
  let bestScore = -Infinity;
  for (let offset = 0; offset < window; offset++) {
    let score = 0;
    for (let i = 0; i < window - offset; i++) {
      score += startSlice[i] * endSlice[i + offset];
    }
    if (score > bestScore) {
      bestScore = score;
      bestOffset = offset;
    }
  }
  const startIndex = findZeroCrossing(channelData, 0);
  const endIndex = findZeroCrossing(channelData, totalSamples - window + bestOffset);
  return {
    loopStart: startIndex / sampleRate,
    loopEnd: endIndex / sampleRate,
  };
}
```

#### How Cross-Correlation Works

1. **Window Selection**: The algorithm analyzes segments (windows) at the beginning and end of the audio file.
2. **Windowing Function**: A Hann window is applied to smooth the signal edges and avoid discontinuities.
3. **Correlation Calculation**: For each possible offset, it calculates how well the start and end sections match.
4. **Optimal Offset Finding**: The offset with the highest correlation score is selected as the best match.

### Zero Crossing Detection

After finding the best offset using cross-correlation, the algorithm refines the loop points by finding zero crossings - points where the audio signal crosses from positive to negative or vice versa:

```typescript
function findZeroCrossing(data: Float32Array, start: number) {
  for (let i = start; i < data.length - 1; i++) {
    if (data[i] <= 0 && data[i + 1] > 0) {
      return i;
    }
  }
  return start;
}
```

This ensures that loops begin and end at points where the audio amplitude is zero, minimizing clicks and pops during playback.

### Hann Window Application

A Hann window is applied to the audio segments to improve analysis accuracy:

```typescript
function applyHannWindow(data: Float32Array): Float32Array {
  const N = data.length;
  const out = new Float32Array(N);
  for (let i = 0; i < N; i++) {
    const w = 0.5 * (1 - Math.cos((2 * Math.PI * i) / (N - 1)));
    out[i] = data[i] * w;
  }
  return out;
}
```

The Hann window gradually reduces the amplitude at the edges of the sample window, which improves the accuracy of spectral analysis and reduces artifacts.

## WAV Decoding

The platform includes a lightweight WAV decoder that extracts audio data from files:

```typescript
function decodeWav(buffer: ArrayBuffer): { sampleRate: number; data: Float32Array } {
  const view = new DataView(buffer);
  const sampleRate = view.getUint32(24, true);
  const dataSize = view.getUint32(40, true);
  const samples = dataSize / 2; // 16-bit
  const data = new Float32Array(samples);
  for (let i = 0; i < samples; i++) {
    const s = view.getInt16(44 + i * 2, true);
    data[i] = s / 0x8000;
  }
  return { sampleRate, data };
}
```

This function:

1. Reads the WAV file header to get the sample rate
2. Calculates the number of samples based on the data size
3. Converts 16-bit PCM audio data to normalized floating-point values (-1.0 to 1.0)

## Python-Based Audio Processing

For more advanced audio processing, the platform uses Python with the librosa library:

```python
def encode(input_path: Path, out_audio: Path, out_meta: Path, target_sr: int = 44100) -> None:
    y, _ = librosa.load(str(input_path), sr=target_sr, mono=True)
    max_len = target_sr * 12
    if len(y) > max_len:
        y = y[:max_len]
    else:
        y = librosa.util.fix_length(y, max_len)

    y = librosa.util.normalize(y)
    sf.write(str(out_audio), y, target_sr)

    mel = librosa.feature.melspectrogram(y=y, sr=target_sr)
    data = {
        "duration": librosa.get_duration(y=y, sr=target_sr),
        "mel_spectrogram": mel.mean(axis=1).tolist(),
    }
    out_meta.write_text(json.dumps(data))
```

This Python function:

1. Loads an audio file using librosa, converting to mono and resampling if necessary
2. Trims or pads the audio to exactly 12 seconds
3. Normalizes the amplitude
4. Generates a mel spectrogram for visualization
5. Saves the processed audio and metadata

## Mel Spectrogram Generation

The platform calculates mel spectrograms for visualizing the frequency content of audio:

### JavaScript Implementation

```typescript
function computeMelSpectrogram(samples: Float32Array, sr: number, nMels = 40, frameSize = 2048, hopSize = 512): number[] {
  const mel = new Float32Array(nMels);
  let frames = 0;
  for (let i = 0; i + frameSize <= samples.length; i += hopSize) {
    const frame = samples.subarray(i, i + frameSize);
    const mag = dft(frame);
    const binSize = Math.floor(mag.length / nMels);
    for (let m = 0; m < nMels; m++) {
      let sum = 0;
      const start = m * binSize;
      const end = start + binSize;
      for (let b = start; b < end; b++) sum += mag[b];
      mel[m] += sum / binSize;
    }
    frames++;
  }
  for (let m = 0; m < nMels; m++) mel[m] /= frames || 1;
  return Array.from(mel);
}
```

### Python Implementation

```python
mel = librosa.feature.melspectrogram(y=y, sr=target_sr)
```

The mel spectrogram is a representation of the audio's frequency content, mapped to the mel scale which approximates human hearing perception.

## Crossfading for Smooth Loops

To ensure seamless looping, the platform applies crossfades at the beginning and end of audio:

```typescript
export function applyCrossfade(buffer: AudioBuffer, fadeSeconds = 0.05) {
  const sr = buffer.sampleRate;
  const fade = Math.min(Math.floor(fadeSeconds * sr), buffer.length / 2);
  for (let c = 0; c < buffer.numberOfChannels; c++) {
    const data = buffer.getChannelData(c);
    for (let i = 0; i < fade; i++) {
      const fadeIn = i / fade;
      const fadeOut = (fade - i) / fade;
      data[i] *= fadeIn;
      data[data.length - 1 - i] *= fadeOut;
    }
  }
  return buffer;
}
```

This function:

1. Calculates the fade length in samples
2. Applies a linear fade-in to the beginning of the audio
3. Applies a linear fade-out to the end of the audio
4. Works on all channels if the audio is stereo

## Integration with Web Audio API

The frontend uses the Web Audio API for playback with the detected loop points:

```javascript
// Creates a buffer source with loop points
createSampler(url, loopStart = 0, loopEnd = null) {
  const node = this.context.createBufferSource();
  return fetch(url)
    .then(res => res.arrayBuffer())
    .then(buf => this.context.decodeAudioData(buf))
    .then(audioBuffer => {
      node.buffer = audioBuffer;
      node.loop = true;
      node.loopStart = loopStart;
      node.loopEnd = loopEnd !== null ? loopEnd : audioBuffer.duration;
      this.nodes.push(node);
      return node;
    });
}
```

## Conclusion

The Beats platform combines multiple audio analysis techniques to provide seamless loop playback:

1. **Cross-correlation** to find similar segments in the audio
2. **Zero-crossing detection** to refine loop points and minimize artifacts
3. **Windowing functions** to improve analysis accuracy
4. **Normalization** to ensure consistent volume levels
5. **Mel spectrograms** for audio visualization
6. **Crossfading** for smooth transitions when looping
7. **Web Audio API integration** for high-quality playback

These algorithms work together to create a seamless looping experience, automatically detecting the best loop points in audio samples without requiring manual editing.