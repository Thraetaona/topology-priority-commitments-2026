# Encrypted Priority-Commitment Deposit (`2026-12-14` UTC)

This directory contains NIST SP 800-38D **AES-256-GCM** authenticated encrypted archives (`ciphertext || 16-byte_GCM_tag`) corresponding to the public cryptographic commitment `PRIORITY_COMMITMENT_2026_12_14.json`:

- **Salted Selective-Disclosure Merkle Root (`SHA-256`):** `e824800b796254944571f5d26e1629e1c6be966036b2f153c415efe6e0f40c62`
- **`tier2_priority_20261214.tar.gz.aes256gcm` (`SHA-256`):** `754d2364993df15958fd09f64a898d27d3faee46e556f7078de4c24b90f67886`
- **`tier3_priority_20261214.tar.gz.aes256gcm` (`SHA-256`):** `bf9ad3dc7afbb0ce232043d73b11bf8e16ba30c12d0b68973012a2eb57c1cf19`

## Deposit Layouts Provided

1. **Zenodo Restricted / Embargoed DOI Deposit (up to 50 GB per record):**
   Upload the monolithic ciphertext archives `tier2_priority_20261214.tar.gz.aes256gcm` and `tier3_priority_20261214.tar.gz.aes256gcm` together with `.zenodo.restricted.json`, `README_ENCRYPTED_DEPOSIT.md`, and `SHA256SUMS.txt`.
2. **GitHub Encrypted Repository Push (`< 85 MB` per file):**
   To push directly to a GitHub repository without Git LFS (`< 100 MB` per-file limit), commit `github_chunks/*.part*` (`80.0 MB` deterministic shards), `README_ENCRYPTED_DEPOSIT.md`, and `SHA256SUMS.txt` (excluding the monolithic `> 100 MB` `.aes256gcm` files via `.gitignore` if pushing to public/private GitHub). Concatenate `github_chunks/<archive>.part*` in lexicographic order to recover the bit-exact `.aes256gcm` file.
