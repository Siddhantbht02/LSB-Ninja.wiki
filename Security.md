# Security Architecture

## 1. Key Derivation (PBKDF2)
We do not use the user's password directly as an encryption key. Instead, we use PBKDF2 (Password-Based Key Derivation Function 2).
- **Hashing Algorithm:** HMAC-SHA256
- **Iterations:** 100,000
- **Salt:** A system-level static salt is applied to prevent pre-computed rainbow table attacks.
- **Output:** A 32-byte url-safe base64 encoded key.

## 2. AES-256 (Fernet)
Once the key is derived, we use the `cryptography.fernet` implementation of AES-256 in CBC mode with an 128-bit IV (Initialization Vector).

### Encryption Workflow
1. `Plaintext Message` + `Key` -> `Ciphertext`.
2. An EOF (End of File) delimiter `b"====END===="` is appended to the ciphertext.
3. The entire byte-string is converted to binary for the steganography engine.

## 3. Threat Model & Limitations
- **Encryption Strength:** Mathematically secure against brute force given the 100k PBKDF2 iterations.
- **Steganalysis:** While LSB is visually undetectable, statistical analysis (histogram shifts) can reveal its presence to dedicated forensic tools.
- **Compression:** Lossy compression (JPEG, MP3, H.264) will destroy LSB data. Crypt Stash uses lossless wrappers (PNG, WAV, FFV1 AVI) to mitigate this.