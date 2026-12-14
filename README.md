# Low-Dimensional Topology Cryptographic Priority Commitments (2026-12-14)

**Author:** Fereydoun Memarzanjany (Department of Electrical Engineering, Colorado School of Mines, `fereydoun_memarzanjany@mines.edu`)

This repository publishes cryptographic hash commitments, Bitcoin OpenTimestamps (`.ots`) proofs, and NIST SP 800-38D **AES-256-GCM** encrypted ciphertext archives (`github_chunks/*.part*`) establishing mathematical and algorithmic priority as of `2026-12-14` UTC for follow-up computational low-dimensional topology work beyond the public Tier-1 census release ([`knot-census-15-19-certificates`](https://github.com/Thraetaona/knot-census-15-19-certificates)).

Decryption keys and per-leaf 256-bit Merkle salts are held offline and will be selectively or fully released as follow-up manuscripts conclude.

---

# Cryptographic Priority Commitment (`2026-12-14` UTC)

This document records cryptographic hash commitments establishing mathematical and algorithmic priority as of **`2026-12-14` UTC** without disclosing unrevealed plaintext filenames, sizes, or theorem statements.

## 1. Salted Selective-Disclosure Merkle Root (`SHA-256`)

- **`salted_merkle_root_sha256`:**
  `e824800b796254944571f5d26e1629e1c6be966036b2f153c415efe6e0f40c62`
- **Tree Specification:** Domain-separated binary Merkle tree (`0x00` leaf prefix with independent 256-bit CSPRNG per-leaf salt; `0x01` internal-node prefix; power-of-2 random blinding padding). Individual items can be selectively disclosed by providing `(relative_path, file_bytes, 256-bit_salt, inclusion_path)`, while unrevealed sibling leaves remain information-theoretically / random-oracle hidden.

## 2. Sealed Plaintext Bundle Digests (`SHA-256`)

- **`tier2_tar_gz_sha256`:**
  `1cf5d114ff61b64c5d915fcfeee05cdb1ae430cf2ace1a5a9686be6561373670`
- **`tier3_tar_gz_sha256`:**
  `b5d8d40d9a773e0aec70866d827fbd729b0c58caf112a7a3fc34c4f73512300d`

## 3. Authenticated NIST AES-256-GCM Ciphertext Digests (`SHA-256`)

- **`tier2_aes256gcm_sha256`:**
  `754d2364993df15958fd09f64a898d27d3faee46e556f7078de4c24b90f67886`
- **`tier3_aes256gcm_sha256`:**
  `bf9ad3dc7afbb0ce232043d73b11bf8e16ba30c12d0b68973012a2eb57c1cf19`

## 4. Machine-Readable Commitment Manifest Digest (`SHA-256`)

- **`PRIORITY_COMMITMENT_2026_12_14.json` (`SHA-256`):**
  `e36321570e1e5c8631829be0ba6eef46e75e95563e2490a7e8eb47db84e0ceb5`


---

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
