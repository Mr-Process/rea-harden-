# Supply-chain and distribution security

Published REA distributions are security-sensitive artifacts. Maintainers must
use the following controls for every npm, plugin, MCP, or native release:

1. Build from an immutable Git revision using the repository lockfiles.
2. Verify `licenses/upstream-sources.json` with `npm run licenses:check`.
3. Generate a SHA-256 checksum manifest for every package, archive, and native
   executable.
4. Attest the build and publish provenance using GitHub artifact attestations or
   a compatible SLSA/in-toto attestation. Preserve attestations with the release.
5. Sign release metadata and all distributable executable artifacts with an
   approved maintained signing key. Record the public key/fingerprint and key
   rotation policy in the release evidence.
6. Reproduce or independently verify the package, provenance, checksums, and
   signatures before publication.

Never add a third-party engine or JAR to a package without recording its upstream
release/tag, immutable commit when available, license, exact retrieval URL, and
expected SHA-256 digest. Caller-supplied variants must retain their actual digest
and must not be attributed to the audited upstream revision.

The standard vulnerability-reporting channel and disclosure timing policy are
defined in [SECURITY.md](SECURITY.md). Do not disclose proof-of-concept payloads,
credentials, private binaries, or private project artifacts in public issues.
