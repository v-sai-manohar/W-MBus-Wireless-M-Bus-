# W-MBus-Wireless-M-Bus-
# W-MBus (OMS) AES-128 Decrypt Example

This project includes a basic C++ example that shows how to:

1. Generate an ephemeral encryption key (Kenc) with the OMS Key Derivation Function (KDF) (CMAC-based).
2. Decrypt an AES-128-CBC-encrypted payload with Kenc and the IV defined by the OMS spec for the selected Security Mode.

> Important: This snippet addresses the cryptographic operations (KDF, CMAC, AES-CBC decryption) outlined in OMS Volume 2. Correct extraction of the Device ID and the Message Counter (`C`) from an raw W-MBus telegram involves parsing the frame structure (CI-Fields, AFL, etc.) according to the OMS spec; this code assumes you will supply `device_id` and `message_counter` as inputs (see below).


## References (primary)

- Open Metering System (OMS) Specification, Volume 2 – Primary Communication, Issue 5.0.1 (2023). See:
  - Security profiles and AES usage (Table of profiles). :contentReference[oaicite:4]{index=4}  
  - Security Mode 7: AES-CBC with ephemeral key and IV = 00h (static IV). :contentReference[oaicite:5]{index=5}  
  - Key Derivation Function (KDF) using CMAC (RFC4493); formula: `K = CMAC(CSK, DC || C || ID || padding)`. :contentReference[oaicite:6]{index=6}



## What this code does

- Reads:
  - `CSK` — Communication Security Key (persistent key) as 16 bytes (hex).  
  - `ciphertext` — the encrypted payload bytes (hex).  
  - `device_id` — device identification bytes (hex) used by the KDF.  
  - `message_counter` — the message counter used in KDF (hex).  

- Performs:
1. Constructs KDF input: `DC || C || ID || 07h padding` (according to OMS §9.2.5).
2. Calculates `K = CMAC(CSK, input)` (AES-CMAC).
3. Employes `K` as AES-128 key to decrypt ciphertext with AES-128-CBC and IV = 16×`00h` (security mode 7).
4. Prints derived Kenc and plaintext.

---

## Build & run

### Prerequisites

- g++ (C++17)
- OpenSSL development libraries (`libssl-dev` on Debian/Ubuntu)

### Build

```bash
g++ -std=c++17 wmbus_decrypt.cpp -o wmbus_decrypt -lcrypto
```
