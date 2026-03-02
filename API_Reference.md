# API Reference

## 1. Image Encoding
- **Endpoint:** `POST /image/encode`
- **Content-Type:** `multipart/form-data`
- **Parameters:**
  - `file`: The carrier image.
  - `secret_text`: Message to hide.
  - `password`: For AES encryption.
- **Returns:** A `StreamingResponse` (The encoded image file).

## 2. Image Decoding
- **Endpoint:** `POST /image/decode`
- **Parameters:**
  - `file`: The stego-image.
  - `password`: Decryption password.
- **Returns:** `{"secret_text": "..."}`

## 3. Health Check
- **Endpoint:** `GET /`
- **Returns:** `{"status": "online", "app": "CryptStash"}`

## Error Codes
- `400`: File too small for the payload.
- `403`: Incorrect password / Invalid Token.
- `500`: Processing error (corrupt carrier).