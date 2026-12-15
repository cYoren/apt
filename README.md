# cYoren APT repository

Debian packages for cYoren's open-source Linux apps. Currently: Speedready for
Ubuntu 24.04 (noble), amd64 and arm64.

## Install Speedready

```sh
curl -fsSL https://cyoren.github.io/apt/key.asc | sudo gpg --dearmor -o /etc/apt/keyrings/cyoren.gpg
echo "deb [signed-by=/etc/apt/keyrings/cyoren.gpg] https://cyoren.github.io/apt noble main" | sudo tee /etc/apt/sources.list.d/cyoren.list
sudo apt update && sudo apt install speedready
```

The repository signing key is `key.asc` (ed25519, fingerprint
`2E8B5D35C3D9774B1CCEF0D84E5D34C9AC97B322`).
