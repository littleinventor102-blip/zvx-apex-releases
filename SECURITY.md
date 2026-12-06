# Security & Transparency Notice / 安全與透明聲明

## Current Release Status

1. **Closed-Source Binary Preview**: This repository currently distributes compiled binaries only (`ZVX-Setup.exe`, `zvx.exe`, and macOS `.zip` bundles). Source code is not published here at this stage.
2. **No Third-Party Cryptographic Audit**: ZVX-APEX v7.0 Sovereign is an independent project and **has NOT undergone an independent third-party security or cryptographic audit**. Do not rely on it as your sole storage or backup mechanism for irreplaceable production data.
3. **Unsigned Binaries**: Windows and macOS executables do not carry commercial EV/Developer ID code-signing signatures yet. Windows SmartScreen and macOS Gatekeeper will display an "Unknown Developer" prompt on first launch.
4. **Built-In Self-Test**: Every binary ships with `zvx selftest`, which runs Known-Answer Tests (KAT) across key derivation, block/stream ciphers, Shamir secret sharing, zero-magic header checks, and memory locking at runtime.

## Verification Before Execution

Always verify SHA-256 checksums against `SHA256SUMS.txt` and check the VirusTotal scan links in `README.md` before running any downloaded binary.

## Reporting Bugs or Security Issues

Please open an issue in this repository with steps to reproduce, OS/architecture (`windows/amd64`, `darwin/arm64`, or `darwin/amd64`), and `zvx selftest` output if applicable.