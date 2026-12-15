<p align="center"><img src="https://avatars.githubusercontent.com/folderbunker" width="96" alt="FolderBunker logo"></p>

<h1 align="center">FolderBunker</h1>

<p align="center"><b>Fortified against AI hacking. Post-quantum encrypted vault.</b></p>

FolderBunker makes a private, encrypted folder (a vault) on your device. Everything you put inside is encrypted on your own device before it is stored, and the vault opens only with your password or recovery key. Nothing about the vault is kept outside it: no keys in the cloud, no key escrow, no backdoor.

The encryption core is open source so anyone can check it: [**folderbunker-engine**](https://github.com/folderbunker/folderbunker-engine) (Rust, GPL-3.0). It uses hybrid post-quantum key wrapping (ML-KEM-1024 + X25519), Argon2id for passwords and AES-256-GCM for file contents.

**Website:** [folderbunker.com](https://folderbunker.com)

**Contact:** contact@folderbunker.com

**Security reports:** security@folderbunker.com (please don't open public issues for vulnerabilities; see the engine's [SECURITY.md](https://github.com/folderbunker/folderbunker-engine/blob/main/SECURITY.md))
