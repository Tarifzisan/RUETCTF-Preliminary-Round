# Noisy Movie — Writeup

**Category:** Misc  
**Challenge:** Noisy Movie

## Flag

```text
RUETCTF{YEaah_s0_N01sEE_7Ha7_1_CanN07_seEE}
```

## 1. Challenge Overview

The challenge provided an archive named `movie.7z`. The hint suggested that reducing the volume would not help because the noise itself contained the information.

Initially, the challenge looked like an archive extraction problem followed by some kind of image or video steganography.

The actual technique was more interesting: the hidden message was encoded in the movement of random dots across consecutive frames.

## 2. Extracting the Archive

The archive was password-protected. The password was:

```text
unpack_me_yo
```

An important detail was that the 7z headers were not encrypted, but the compressed data stream was.

The archive used:

- Encryption: AES-256 (7zAES)
- Compression: LZMA2
- Key derivation: SHA-256-based 7z key derivation
- Iteration count: 2^19
- Cipher mode: AES-CBC

The key derivation process involved repeatedly hashing the password encoded in UTF-16LE together with an 8-byte little-endian counter. There was no salt, and the IV was stored in the coder properties.

After manually understanding and decoding the encrypted stream in Python, I recovered the original file.

The same result could also be obtained directly using 7-Zip:

```bash
7z x -p"unpack_me_yo" movie.7z
```

This extracted `movie.txt`, which was 16,496,316 bytes.

## 3. Decoding movie.txt

The extracted file contained a single Base64-encoded line.

After decoding it, I discovered a JSON object containing 494 entries:

```text
f0, f1, f2, ... f493
```

Each entry represented a Base64-encoded PNG image.

However, there was another obstacle: every PNG was missing its first six bytes.

The missing PNG signature bytes were:

```text
89 50 4E 47 0D 0A
```

By restoring these bytes to each decoded image, I recovered 494 valid grayscale PNG frames.

Each frame had a resolution of:

```text
512 × 512
```

All frames contained only black and white pixels (0 and 255).

## 4. Investigating the Frames

At first, I examined individual frames and calculated their average pixel values.

The results showed that the average image was statistically flat. There was no obvious text, visual pattern, or useful information in any individual frame.

I also investigated frame-to-frame XOR differences, but they did not reveal the message.

This was where the challenge hint became important:

**"The noise itself is the content."**

Instead of examining the frames independently, I needed to investigate how the pixels changed between consecutive frames.

## 5. Discovering the Hidden Motion

I converted the frames into signed binary arrays:

```python
S = 2 * (frames > 127) - 1
```

This represented white pixels as `+1` and black pixels as `-1`.

Next, I cross-correlated consecutive frames to identify any consistent movement.

The correlation analysis revealed a sharp horizontal displacement of:

```text
20 pixels
```

This meant that some pixels in the next frame matched pixels from the previous frame shifted horizontally by 20 pixels.

I then calculated the pixel-level coherence between consecutive frames:

```python
import numpy as np
from scipy.ndimage import uniform_filter

coh = lambda t: uniform_filter(
    S[t+1] * np.roll(S[t], 20, axis=1),
    size=5
)[136:322] > 0.45
```

The resulting coherence maps revealed a horizontal band, approximately between rows 136 and 322.

Within this region, certain pixels consistently followed the same movement pattern.

Those coherent pixels formed recognizable letter shapes.

The remaining background pixels were randomized between frames, making the message invisible when viewing a single frame.

This revealed the underlying technique: a **Random-Dot Kinematogram (RDK)**.

## 6. Reconstructing the Hidden Message

After discovering the movement pattern, I needed to reconstruct the text.

I applied a 5×5 box filter to smooth the coherence maps and used a threshold of 0.45 to identify the moving pixels.

However, the text itself was also moving horizontally at 20 pixels per frame.

To reconstruct the complete message, I aligned the frames using the offset:

```python
offset = (T - 1 - t) * 20
```

I then stitched the coherence maps together into a panorama approximately 10,000 pixels wide.

By averaging overlapping regions and applying a threshold of 0.5, the hidden letters became readable.

The reconstructed message was:

```text
RUETCTF{YEaah s0 N01sEE 7Ha7 1 CanN07 seEE}
```

The spaces between words represented underscores in the actual flag.

## 7. Final Flag

```text
RUETCTF{YEaah_s0_N01sEE_7Ha7_1_CanN07_seEE}
```

## 8. Takeaways

This challenge was a great example of how information can be hidden in temporal relationships rather than individual files or images.

Key lessons:

- Analyzing individual frames is not always enough in image-based steganography.
- Cross-correlation can reveal hidden motion between consecutive frames.
- Random-Dot Kinematograms can encode recognizable patterns through coherent pixel movement.
- Image alignment and temporal averaging can reconstruct information that is invisible in individual frames.
- Sometimes, noise is not something to remove — it is the actual message.

**The biggest lesson:** Don't just look at what an image contains. Investigate how it changes over time.
