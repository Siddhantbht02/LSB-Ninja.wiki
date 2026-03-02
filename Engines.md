# Steganographic Engines

Detailed logic for each format implementation found in `backend/app/services/`.

## 🖼️ Image Service (`image_steg.py`)
Uses Least Significant Bit (LSB) substitution on RGB channels.
- **Input:** PNG or BMP (Lossless).
- **Logic:** Replaces the 0th bit of each 8-bit color channel.
- **Capacity:** `(Width * Height * 3) / 8` bytes.

## 🎥 Video Service (`video_steg.py`)
Implements Spatial Steganography across frames.
- **Transcoding:** High-definition videos are often compressed (H.264), which "smears" LSB data. Crypt Stash transcodes the carrier into FFV1 inside an AVI container.
- **Process:** Frames are extracted as matrices, LSB-modified, and re-compiled into a lossless stream.

## 🎵 Audio Service (`audio_steg.py`)
Uses PCM LSB modulation.
- **Input:** Uncompressed `.wav` files.
- **Logic:** The `wave` module reads raw frames. We modify the LSB of the 16-bit or 8-bit samples.
- **Audibility:** To the human ear, this sounds like a tiny increase in the noise floor (white noise), which is usually interpreted as recording artifacts.

## 📄 Text Service (`text_steg.py`)
Uses Invisible Unicode Injection.
- **Characters:** `\u200b` (Zero-Width Space) and `\u200c` (Zero-Width Non-Joiner).
- **Logic:**
  - Binary `1` -> `\u200b`
  - Binary `0` -> `\u200c`
- **Placement:** The invisible string is prefixed to the visible carrier text.