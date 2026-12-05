# Crypto inventory: Wally registry and CLI (PQC advisory sweep)

- **Date:** 2026-12-05
- **Trigger:** NSA advisory PP-26-4956, "Immediate Actions to Push Toward Post-Quantum" (2026-12-02).
- **Working assumption:** 256-bit elliptic curves (P-256, X25519/Ed25519) are treated as **weakened (inferred, unconfirmed)** and rated P0. Other RSA/ECC is P1 because of harvest-now-decrypt-later risk. Hybrid `X25519MLKEM768` is the target for TLS key exchange.
- **Scope:** this repo (`wally` CLI, `wally-registry-backend`, `wally-registry-frontend`, Dockerfile, compose files, CI) and the live endpoint `wally.pathos.gg:443`.

## Method

- Ran the playbook's ripgrep patterns over the repo, excluding lockfiles and `node_modules`. The patterns cover P-256, the Curve25519 family, secp256k1 and pairing curves, RSA sizes, DSA and DH, TLS group and version settings, SSH algorithms, ACME and KMS key types, JOSE, WebAuthn and cosign. **None matched.**
- Searched for key and cert files (`*.pem|crt|cer|der|pub|key|p12|pfx|jks|csr`) and `BEGIN ... PRIVATE KEY` in the tree. Searched git history for private keys, GitHub PATs and committed `.env`, `.pem` or `.key` files. **None found.**
- Used `cargo tree -i` (host and `x86_64-unknown-linux-gnu`) on `rustls`, `ring`, `native-tls`, `openssl-sys`, `jsonwebtoken` and `libssh2-sys`, and read the feature graph for `reqwest`. Read reqwest 0.11.27 `TlsBackend::default()` to see which TLS backend runs.
- Read the code that handles auth, GitHub calls, git transport, publish, login, the lockfile and storage.
- Checked the trixie OpenSSL version on sources.debian.org (3.5.7 and 3.5.9).
- Read the release lockfile and `release.yml` for upstream `UpliftGames/wally` v0.3.2 (read-only, with `gh api`). This is the CLI version the Pathos repos pin in `rokit.toml`.
- Probed `wally.pathos.gg:443` with OpenSSL 3.2.4 (cert chain, TLS versions; it has no ML-KEM). Then built a throwaway probe with rustls 0.23.48 + aws-lc-rs (the same stack as the CLI change PR) and logged the **negotiated** key-exchange group against `wally.pathos.gg`, `api.github.com`, `github.com`, `discord.com` and `api.wally.run`.

## Findings

### Registry server (`wally-registry-backend`, Docker image, behind Cloudflare and Traefik at wally.pathos.gg)

| Location | Primitive / params | Use | Tier | Secret lifetime | Upgradable? | Deadline | Proposed fix | Owner / blast radius |
|---|---|---|---|---|---|---|---|---|
| `wally.pathos.gg:443` (Cloudflare edge cert, CN `pathos.gg`, SAN `*.pathos.gg`, issuer LE `YE1`, expires 2027-01-15) | Leaf ECDSA **P-256** | Leaf TLS server auth | **P0** (inferred, unconfirmed) | Cert life about 90 days. Integrity of every package download depends on it (see "Package integrity") | Cloudflare cert config (vendor-constrained) | Renewal before 2027-01-15. The Chrome 2027-03-15 CA-key date does **not** apply, because the chain is P-384/RSA-4096 | Get a **P-384** (or RSA-3072) edge cert for `*.pathos.gg`, using a Cloudflare custom or Advanced cert if the plan allows. Otherwise track Cloudflare's PQ/MTC roadmap | Infra/Cloudflare owner. Shared wildcard, so every `*.pathos.gg` host is affected |
| `wally.pathos.gg:443` chain: `YE1` → `Root YE` → `ISRG Root X2` → (cross) `ISRG Root X1` | ECDSA P-384 intermediates and roots, cross-sign from RSA-4096 | CA chain | interim | Years | n/a (Let's Encrypt) | none | No action. Watch Let's Encrypt MTC (about 2027-02) | none |
| `wally.pathos.gg:443` key exchange (Cloudflare edge) | TLS 1.3: **`X25519MLKEM768` negotiated** when the client offers it (confirmed with the rustls/aws-lc-rs probe); X25519 for classical clients. **TLS 1.2 also accepted** (`ECDHE-ECDSA-CHACHA20-POLY1305`, X25519) | Kex for every CLI→registry request, including bearer tokens | OK for PQ-capable clients. **P1** for TLS 1.2 or classical-only clients (see the CLI rows) | Bearer tokens are long-lived (GitHub OAuth tokens don't expire by default; CI key until rotated) | Cloudflare setting | none | **Do not** set minimum TLS 1.3 yet. The upstream macOS CLI uses SecureTransport, which supports TLS 1.2 at most, so it would break. Fix the clients first (below) | Infra owner |
| Cloudflare → origin (Traefik on the host; not in this repo; `docker-compose.yml` only has router labels) | Unknown: origin cert type, origin TLS version and groups, Traefik version | Kex and auth for the second hop | **Unknown → needs a human** | Same tokens as above | Traefik/host config | — | Confirm SSL mode is Full (strict). Confirm Traefik is built with Go ≥ 1.24 so `X25519MLKEM768` is on by default, and that no `curvePreferences` override removes it. Check the origin cert key type (Traefik ACME defaults to `EC256`; Cloudflare Origin CA is RSA-2048 or P-256) and move it to P-384 or RSA-3072 | Infra owner |
| Server outbound HTTPS: `reqwest 0.11.27` with `default-tls` → `native-tls 0.2.18` → system OpenSSL (`Dockerfile:27,31` `debian:trixie-slim`, OpenSSL **3.5.x**). Calls to `api.github.com` (`github.rs:62,85,198`), Discord webhook (`audit.rs:108`), GCS | OpenSSL 3.5 default groups put `X25519MLKEM768` first with a keyshare. native-tls and the `openssl` crate leave the groups alone | Outbound TLS kex carrying the server PAT, the OAuth client secret (Basic auth) and users' tokens | Discord: **OK** (probe negotiated `X25519MLKEM768`). **GitHub: P0 kex (inferred), vendor-fixed.** The probe offered `X25519MLKEM768` first and `api.github.com` and `github.com` still picked **X25519**, so the PAT, the OAuth client secret and user tokens cross a classical-only exchange (harvest-now-decrypt-later) | PAT up to 1 year; client secret until rotated | Base image (our side is ready); GitHub controls the rest | none | Our side needs no change. Keep the runtime on trixie or newer. Do **not** go back to bookworm (OpenSSL 3.0, no ML-KEM). After deploy, check from the container with `openssl s_client -groups X25519MLKEM768` | Registry maintainer |
| Server git fetch and push to `wally-index` (`git_util.rs:33`, `main.rs:247,284`): `git2 0.21` / libgit2 1.9.7, HTTPS through OpenSSL 3.5 on Linux | Same as above | Kex protecting the server PAT (userpass) and index pushes | Our side OK. **GitHub negotiates X25519 only** (see above): P0 kex (inferred), vendor-fixed | PAT up to 1 year | Vendor-fixed (GitHub) | none | Monitor GitHub's PQ TLS rollout. Keep fine-grained PAT lifetimes short | Registry maintainer |
| `rustls 0.21.12` + `ring 0.17` (`hyper-rustls 0.24`) compiled in through `cloud-storage-lite`'s `rustls-tls` feature | rustls 0.21 has **no** `X25519MLKEM768`. That needs rustls ≥ 0.23 with `aws-lc-rs` or the PQ provider | Not used at runtime: with `default-tls` enabled, reqwest 0.11 picks native-tls (`reqwest/src/tls.rs` `TlsBackend::default`), and nothing calls `use_rustls_tls()` | OK (dormant) | — | Library bump | none | No action. If anyone switches reqwest to rustls, require rustls ≥ 0.23 with `aws-lc-rs` (hybrid on by default), not ring-only | Registry maintainer |
| `cloud-storage-lite 0.1.9` → `jsonwebtoken 7.2` (`ring 0.16`), `main.rs:314-330` | **RS256**, Google service-account key (RSA-2048) | OAuth JWT assertion to Google, **only** when `storage = gcs` | P1, **vendor-fixed**, dormant (production uses `storage = local`, see `Rocket.toml` and the `packages` volume in `docker-compose.yml`) | SA key until rotated | Vendor-fixed (Google) | none | Monitor. If GCS is ever turned on, prefer Workload Identity over SA JSON keys. `ring 0.16` is unmaintained, so consider removing the GCS dependency if it will never be used | Registry maintainer |
| `rusoto_core/rusoto_s3 0.48` (feature `s3-storage`, off by default) | Not compiled in default builds | S3 storage | n/a | — | — | — | No action (rusoto is deprecated; use the AWS SDK if S3 is ever needed) | — |
| Auth (`auth.rs`, `github.rs`): API keys, `WALLY_ci_publish_key`, `WALLY_legacy_api_key` (constant-time compare, `auth.rs:86`), GitHub OAuth tokens checked against the GitHub API | Opaque bearer secrets (256-bit random). **No JWTs and no signing keys issued by this service** | Authentication | **OK** (symmetric/opaque). Exposure depends on the transport rows | Long-lived | — | none | No crypto change. Operationally, rotate the CI key and retire the legacy key, as `REGISTRY_SETUP.md` already plans | Registry maintainer |
| CI `.github/workflows/build-package.yml` | Ephemeral `GITHUB_TOKEN`; no image signing or provenance | GHCR image publish | OK / info | — | — | — | If image signing is added later, note that Sigstore/cosign defaults to P-256. Prefer P-384 keys or track PQ signing | Registry maintainer |

### Client (`wally` CLI used by developers and CI)

| Location | Primitive / params | Use | Tier | Secret lifetime | Upgradable? | Deadline | Proposed fix | Owner / blast radius |
|---|---|---|---|---|---|---|---|---|
| **Version actually in use:** upstream `UpliftGames/wally@0.3.2` pinned in the Pathos repos' `rokit.toml` (for example `libs/Overture/rokit.toml:8`, `game/Pathos-III-Proxy/rokit.toml:8`), **not this fork** | reqwest 0.11.18 `default-tls`; git2 0.16.1 / libgit2 1.5.1. Upstream `release.yml`: Linux statically links the runner's OpenSSL (`OPENSSL_STATIC=1`, 2023-era ubuntu-latest → OpenSSL 3.0.x, inferred) → **no ML-KEM**. macOS: native-tls and libgit2 use Security.framework SecureTransport, **TLS 1.2 max, classical ECDHE only**. Windows: SChannel/WinHTTP, PQ depends on the OS build (unconfirmed) | TLS kex for `wally login` (GitHub device flow), `install`, `publish` (bearer token), index clone | **P1** (harvest-now-decrypt-later for long-lived GitHub OAuth tokens and the CI publish key over classical kex) | GitHub OAuth tokens: no expiry by default. CI key: until rotated | Library bump + new release. The upstream binary is vendor-controlled | none (NSS dates n/a); end-2027 Cloudflare/industry PQ targets | Ship a Pathos build of the CLI from this fork with **rustls ≥ 0.23 + aws-lc-rs**, which gives `X25519MLKEM768` on every OS. Separate PR `security/pqc-cli-rustls-2026-12` moves the CLI to reqwest 0.13, whose default is rustls 0.23 + aws-lc-rs + platform verifier. Note that reqwest 0.12's `rustls-tls` is ring-only and has **no** ML-KEM. Or, at minimum, vendor OpenSSL ≥ 3.5 on Linux and move macOS off SecureTransport. Then switch `rokit.toml` pins. Separate PR, with interop testing (corporate proxies or custom roots) | Tooling owner. Every developer and CI job |
| This fork's CLI, if built (`Cargo.toml:40,46,70-71`) | reqwest 0.11.27 `default-tls` → OS stack (same per-OS behaviour as above). Linux with `--features vendored-openssl` uses `openssl-src 300.5.4+3.5.4` (hybrid PQ available); system OpenSSL otherwise. git2 0.21 / libgit2 1.9.7: SecureTransport on macOS, WinHTTP on Windows, OpenSSL on Linux | Same | P1 on macOS and older Linux; OK on Linux with OpenSSL ≥ 3.5 | Same | Library bump | — | Same as above (rustls + aws-lc-rs for reqwest; libgit2 on macOS still needs an OpenSSL or rustls-based transport, or the system `git` CLI) | Tooling owner |
| SSH transport: `git2` feature `ssh` → `libssh2-sys 0.3.3` (libssh2 1.11.x) | libssh2 has **no** `mlkem768x25519-sha256` or `sntrup761x25519` kex. Host and user key types are up to the user | Git index over SSH | OK / info: **not usable in practice**. The credentials callback (`git_util.rs:22-48`) never supplies SSH keys, and the registry index is `https://` | — | — | — | No action. If SSH support is ever added, shell out to system OpenSSH ≥ 10 instead of libssh2 | — |
| Package integrity (`lockfile.rs:67`, `checksum: None`; no package signatures; index commits unsigned, `git_util.rs:163`) | **No public-key crypto at all** | Package authenticity | OK / info: nothing to migrate. Integrity depends entirely on TLS to the registry and GitHub (P-256 leaf certs above) | — | — | — | Hardening, not PQ: record SHA-256/BLAKE3 checksums in `wally.lock` (hashes are PQ-safe) so a TLS compromise can't swap package contents silently | Tooling owner |
| `package_index.rs:273` | BLAKE3 | Cache dir naming | OK | — | — | — | none | — |

### Third-party, vendor-fixed (monitor only)

| Location | Primitive / params | Use | Tier | Upgradable? | Proposed fix |
|---|---|---|---|---|---|
| `api.github.com:443` / `github.com:443` | Leaf ECDSA P-256 (Sectigo E36). Kex: **X25519 only** (probe 2026-12-05; hybrid offered and not chosen) | GitHub API, device flow, index git | P0 leaf (inferred, unconfirmed), **vendor-fixed** | Vendor-fixed | Monitor GitHub's PQ and cert plans |
| Discord webhook (`WALLY_audit_webhook`) | Kex `X25519MLKEM768` (probe) | Audit notifications | OK, vendor-fixed | Vendor-fixed | Monitor |
| Google OAuth (GCS SA, dormant) | RS256 | — | P1 vendor-fixed | Vendor-fixed | See the GCS row |

### Frontend (`wally-registry-frontend`)

`wrangler.toml` deploys to Cloudflare Pages, and Cloudflare terminates TLS (hybrid PQ is on by default at the edge). It still points `NEXT_PUBLIC_WALLY_API_URL` at upstream `api.wally.run`, so it does not look deployed for Pathos. The frontend has no crypto code (no `crypto.subtle`, JWT or signing). **OK / not in scope.**

## Not in scope / checked and clean

- No P-256, Ed25519/X25519, secp256k1, pairing-curve, RSA key-size, DSA or DH literals in source or config.
- No TLS group lists, `MinVersion` or cipher settings in this repo. TLS is terminated by Cloudflare and Traefik outside the repo.
- No SSH configs, no `known_hosts`, no SSH or GPG signing setup.
- No certificate, key, keystore or CSR files. **No private keys or live tokens in the tree or in git history** (`.env` is gitignored; `.example.env` holds placeholders only).
- No JWT issuance or JWKS, no WebAuthn, no cosign/Sigstore, no KMS or Terraform.
- Symmetric primitives (HMAC, BLAKE3, AES inside TLS) are unchanged on purpose.

## Needs a human

- [ ] Cloudflare: can the `*.pathos.gg` edge cert be P-384 (custom or ACM cert)? It is P-256 now and expires 2027-01-15.
- [ ] Cloudflare: keep minimum TLS at 1.2 until the macOS CLI no longer uses SecureTransport. After that, consider TLS 1.3 only.
- [ ] Origin leg: SSL mode, Traefik version (Go ≥ 1.24 → hybrid PQ default), any `curvePreferences`, origin cert key type.
- [ ] Decide whether Pathos ships its own CLI build (rustls + aws-lc-rs) instead of upstream `UpliftGames/wally@0.3.2`.
- [ ] Token hygiene: rotate `WALLY_ci_publish_key`, retire `WALLY_legacy_api_key`, and consider making members re-run `wally login` after the client moves to PQ TLS. Tokens already sent over classical TLS could be recorded now and decrypted later.

## Sources

- NSA press release: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- Filippo Valsorda: https://words.filippo.io/nsa-advisory/
- Mozilla: https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- Let's Encrypt: https://letsencrypt.org/2026/12/03/crypto-algorithms
- Cloudflare: https://blog.cloudflare.com/project-quantum-leap
- Chrome P-256 CA distrust (secondary): https://computingforgeeks.com/chrome-p256-ca-distrust-check-certificate-chain/
