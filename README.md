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
hashstone anchor status <anchor-id>

# Display verification report in human-readable format
hashstone report show ./verification-report.json
```

---

## Output

A successful verification looks like this:
