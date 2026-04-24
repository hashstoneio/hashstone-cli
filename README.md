# hashstone-cli

**Verify software integrity from your terminal.**  
A command line interface for the Hashstone Protocol verification engine.

---

## What This Is

hashstone-cli is the command line interface for hashstone-verify — the
open-source Hashstone Protocol verification engine. It allows developers,
security engineers, and system administrators to verify software artifact
integrity directly against the Bitcoin blockchain from any terminal
environment.

It is the simplest way to ask the most important question in software
security: is this software what it claims to be?

---

## Usage

```bash
# Verify a single artifact
hashstone verify ./artifact.tar.gz

# Verify with a specific anchor tier minimum
hashstone verify ./artifact.tar.gz --min-tier confirmed

# Verify and display thermodynamic cost estimate
hashstone verify ./artifact.tar.gz --show-energy

# Verify against a specific Bitcoin node
hashstone verify ./artifact.tar.gz --node https://your-bitcoin-node:8332

# Verify and output a signed report
hashstone verify ./artifact.tar.gz --report ./verification-report.json

# Check the status of a known anchor
hashstone anchor status 

# Display verification report in human-readable format
hashstone report show ./verification-report.json
```

---

## Output

A successful verification looks like this:
hashstone-cli v0.1.0
Artifact:     ./firmware-v2.1.4.bin
SHA-256:      a3f8c2d1e9b4...
✓ Merkle proof valid
✓ Bitcoin anchor confirmed — block 834,291 (depth: 847)
✓ Anchor tier: Confirmed (6+ confirmations)
✓ Vendor signature valid
✓ Hashstone signature valid
Thermodynamic guarantee:
Energy to alter: ~2.4 petawatt-hours
Equivalent to:   approximately 9 hours of global electricity consumption
VERIFIED — This artifact matches its thermodynamic anchor.
Verification performed without contacting Hashstone servers.

A failed verification looks like this:
hashstone-cli v0.1.0
Artifact:     ./firmware-v2.1.4.bin
SHA-256:      b7d4a1f2c8e3...
✗ No anchor found for this artifact hash.
This artifact does not match any thermodynamic anchor on the
Bitcoin blockchain. Do not deploy.
If you believe this is an error, contact your software vendor
and request the verification package for this release.

---

## Installation

```bash
# pip
pip install hashstone-cli

# npm
npm install -g hashstone-cli

# cargo
cargo install hashstone-cli

# Homebrew
brew install hashstone-cli
```

**This package is not yet available.** Installation instructions are
provided here to document the intended distribution model. Watch this
repository to be notified when the first release is available.

---

## Configuration

hashstone-cli looks for a configuration file at `~/.hashstone/config.toml`:

```toml
[bitcoin]
# Bitcoin node to use for verification
# Defaults to a public node if not specified
node = "https://your-bitcoin-node:8332"

[verification]
# Minimum anchor tier to accept
# Options: standard (1 conf), confirmed (6 conf), deep (100 conf)
min_tier = "confirmed"

# Show thermodynamic energy estimate by default
show_energy = true

[reporting]
# Directory for verification reports
report_dir = "~/.hashstone/reports"

# Sign reports with a local key
sign_reports = true
key_path = "~/.hashstone/signing.key"
```

---

## Scripting and Automation

hashstone-cli is designed for integration into automated workflows.
Exit codes follow standard UNIX conventions:
0  — Verification successful
1  — Verification failed — artifact does not match anchor
2  — No anchor found for this artifact
3  — Bitcoin node unreachable — verification could not complete
4  — Invalid verification package

Example shell script:

```bash
#!/bin/bash
hashstone verify ./release.tar.gz --min-tier confirmed
if [ $? -ne 0 ]; then
    echo "Integrity verification failed. Halting deployment."
    exit 1
fi
echo "Verification passed. Proceeding with deployment."
```

---

## Relationship to hashstone-verify

hashstone-cli is the command line interface for the hashstone-verify
engine. The engine handles all verification logic. The CLI handles
input, output, configuration, and user experience.

Both are open-source under the MIT license. Both are maintained in
the hashstoneio GitHub organization.

- Verification engine:
[hashstoneio/hashstone-verify](https://github.com/hashstoneio/hashstone-verify)
- Protocol specification:
[hashstoneio/hashstone-protocol](https://github.com/hashstoneio/hashstone-protocol)

---

## Status

**This repository is pre-release.** hashstone-cli is currently in
design. Watch this repository to be notified when the first release
is available.

Security vulnerabilities should be reported to security@hashstone.io
rather than through public issues.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Hashstone — Aptos, California — April 2026*
*christopher@hashstone.io*
