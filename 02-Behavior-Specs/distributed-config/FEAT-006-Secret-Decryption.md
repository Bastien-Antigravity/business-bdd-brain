---
microservice: distributed-config
type: note
status: active
tags:
- '#service/distributed-config'
- '#type/note'
- '#state/active'
- '#zone/3-fleet'
---
# Feature: Secret Decryption (RSA-2048 OAEP SHA-256)

## 🎯 Business Intent
- **User Story**: As a security officer, I want sensitive configuration values (like API keys) to be encrypted at rest in YAML and decrypted on-demand in memory only by the authorized service so that compromised config files or central config stores never expose plaintext secrets.
- **Problem Solved**: Prevents "Secrets in Plaintext" vulnerabilities across shared YAML files and `config-server`.

## 🎬 Scenarios (Gherkin)

### Scenario 1: On-Demand Decryption of an Encrypted Key
- **Given** a YAML configuration containing an encrypted value `password: "ENC(base64_blob)"`
- **And** the corresponding RSA private key is available via the key resolution hierarchy
- **When** the configuration is loaded
- **Then** `ENC(...)` must remain encrypted in configuration memory
- **And** when the consuming service calls `Decrypt()` / `DecryptForService()` / `DecryptSecret()` (or `ProcessConfigSecrets()` on raw buffers), it must decrypt the blob using **RSA-2048 OAEP with SHA-256** and return the plaintext password

### Scenario 2: Missing Decryption Key (Fail-Fast)
- **Given** an encrypted value `ENC(...)`
- **But** no matching private key is available (or a scoped key path escapes `BASTIEN_KEYS_DIR`)
- **When** decryption (`Decrypt`, `DecryptForService`, or `ProcessConfigSecrets`) is attempted
- **Then** the library must reject the attempt and return an explicit decryption/path-validation error (never silently returning raw ciphertext as plaintext)

### Scenario 3: Malformed Encryption Blob
- **Given** an encrypted value `ENC(invalid_base64)`
- **When** decryption is attempted
- **Then** the library should detect the corruption
- **And** it should return a decryption failure error

## 🛠️ Technical Constraints
- **Algorithm**: MUST use **RSA-2048 OAEP with SHA-256** (`rsa.EncryptOAEP` / `rsa.DecryptOAEP` in `src/secret/crypto.go`).
- **Prefix**: MUST use the `ENC(...)` marker to identify encrypted values; secrets stay encrypted in config memory until on-demand decryption.
- **Key Resolution Hierarchy**:
  1. `BASTIEN_PRIVATE_KEY` (inline PEM string)
  2. `BASTIEN_PRIVATE_KEY_PATH` (or `--key`)
  3. Root-confined `os.OpenRoot` per-service key: `<BASTIEN_KEYS_DIR:-/etc/bastien/keys>/<service>.pem` (strict slug validation `^[a-z0-9]+(?:[-_][a-z0-9]+)*$`, regular-file & 1 MiB cap, explicit trusted `log-shipper` → `watchdog-agent.pem` alias)
  4. `/etc/bastien/private.pem`
  5. `./private.pem` (disabled when `APP_ENV=production`)
