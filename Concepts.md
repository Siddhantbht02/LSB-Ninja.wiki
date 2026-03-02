# Concepts & Fundamentals

## What is Steganography?
Steganography is the practice of concealing a file, message, image, or video within another file. Unlike cryptography, which aims to make a message unreadable, steganography aims to hide the very existence of the message.

## Why "Dual-Layered" Security?
The primary weakness of steganography is that if the hiding method is discovered (Steganalysis), the secret is exposed. Crypt Stash solves this by first encrypting the data.

## The Crypt Stash Philosophy
1. **Confidentiality (AES-256):** If someone extracts the data, they see gibberish.
2. **Deniability (Steganography):** Most observers won't even realize there is data to extract.

## Comparison of Media Carriers

| Carrier | Capacity | Detectability | Best Use Case |
|---|---|---|---|
| Image | High | Very Low | General secret sharing. |
| Video | Massive | Low | Large files/Archives. |
| Audio | Medium | Low | Covert audio messaging. |
| Text | Low | High (if copy-pasted) | Quick, simple notes. |