# Welcome to the Crypt Stash Wiki

Crypt Stash is a state-of-the-art multi-format steganography and cryptography suite. This wiki serves as the comprehensive documentation for users, developers, and security researchers.

## 📖 Navigation

### 1. Concepts & Fundamentals
Understand the core difference between Steganography and Cryptography, and why Crypt Stash uses both.

### 2. Security Architecture
A deep dive into the AES-256 Fernet implementation, PBKDF2 key derivation, and our threat model.

### 3. Steganographic Engines
Detailed technical explanations of our four carrier implementations:
- Image: LSB substitution.
- Video: Frame-by-frame spatial steganography.
- Audio: PCM LSB modulation.
- Text: Zero-width Unicode injection.

### 4. API Reference
Documentation for the FastAPI REST endpoints, including request/response schemas for all formats.

### 5. Developer Guide
Instructions for local setup, database migrations with Alembic, and frontend component architecture.

### 6. User Manual
Step-by-step guides on how to encode and decode secrets across different media types.

---

> Crypt Stash: Privacy through Obscurity AND Mathematics.