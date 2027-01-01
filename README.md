<!--
Status: current. Last verified: 2026-12-25 (docs cleanup classification).
Owner: this README owns install instructions only. What is actually
published (packages, suites, architectures, versions) is owned by dists/
and pool/, and the signing key by key.asc. If they disagree with this file,
they win. Docs index and write rules: AGENTS.md.
-->
# apt: signed APT repository for Gustavo Marcelino's open source Linux apps

This is a signed APT package repository, served from GitHub Pages, for installing
Gustavo Marcelino (medhub) open source Linux apps on Ubuntu with `apt`, so updates
arrive with your normal system updates instead of manual downloads.

Currently published: [Speedready](https://github.com/cYoren/speedready), the speed
reading epub app for language learners, for Ubuntu 24.04 (noble), amd64 and arm64.
That is the only suite and the only package right now: `dists/` and `pool/` in this
repository are the source of truth for what is published.

## Install Speedready on Ubuntu 24.04

```sh
curl -fsSL https://cyoren.github.io/apt/key.asc | sudo gpg --dearmor -o /etc/apt/keyrings/cyoren.gpg
echo "deb [signed-by=/etc/apt/keyrings/cyoren.gpg] https://cyoren.github.io/apt noble main" | sudo tee /etc/apt/sources.list.d/cyoren.list
sudo apt update && sudo apt install speedready
```

The repository signing key is `key.asc` (ed25519, fingerprint
`2E8B5D35C3D9774B1CCEF0D84E5D34C9AC97B322`). Check that fingerprint against the key
you downloaded before trusting the repository. The `signed-by` option scopes the key
to this repository only.

## Remove

```sh
sudo apt remove speedready
sudo rm /etc/apt/sources.list.d/cyoren.list /etc/apt/keyrings/cyoren.gpg
sudo apt update
```

## License

Apache-2.0 for the repository packaging and metadata, see [LICENSE](LICENSE) and
[NOTICE](NOTICE). Copyright Gustavo Marcelino (medhub). Packaged applications remain
under their own licenses, for example Speedready under AGPL-3.0.
