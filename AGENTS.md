# apt: docs index and publishing rules

Status: current. Last verified: 2026-12-25.
This repository is a published APT repository (GitHub Pages), not a source
repo. This file is the docs index. There is one doc: `README.md`, the
install instructions.

## Canonical owners

- What is published (packages, versions, suites, architectures): `pool/`
  and the generated indexes under `dists/`. The README's "currently" line
  is a summary of them, never the source. When a package, suite or
  architecture is added or removed, update that line in the same commit
  that republishes.
- Signing key: `key.asc`. The fingerprint printed in the README is copied
  from it on purpose, so users can verify the key they downloaded. Rotate
  the key and the README fingerprint in the same commit, never one alone.
- Package facts (description, homepage, dependencies): the package
  metadata inside `pool/` and `dists/`, owned by the app repo that built
  the package (for example cYoren/speedready). Do not restate versions
  here, they change every republish.

Precedence: `dists/` and `pool/` as published, then `key.asc`, then
`README.md`. A doc with no status header and no mention here is unverified.

## Write rules

- Generated and signed files are never hand-edited: everything under
  `dists/` (Packages, Release, InRelease and friends) is generated and
  signed at publish time. Fix the publishing step and republish instead.
  Hand-editing breaks signatures and checksums for every user.
- Binaries under `pool/` are published artifacts, not docs. Never edit,
  rename or delete one to fix documentation.
- New doc: status header (current or historical, plus last verified),
  owner, supersedes or expiry line, and a row in this index, all in the
  same PR. No new top-level doc when the README already owns the topic.
- Snapshots (publish notes, incident reports, status) are born historical:
  date in the name, banner on top, indexed here as historical, never
  linked from the README as current install guidance.
- Entry points point at the README and the published indexes, never at a
  dated snapshot.
- No secrets anywhere in this public repository. The signing private key
  never lands here, only the public `key.asc`.
- Fix or flag a wrong doc in the PR that found it.
