# ZVX-APEX v7.0 Sovereign (Binary Preview Releases)

> **誠實揭露 / Honest Disclosure**
> - **閉源預覽發行 / Closed-Source Binary Preview**：本頁目前僅提供編譯完成的二進位執行檔與安裝包，尚未公開原始碼。
> - **未經第三方審計 / Unaudited**：此專案為獨立開發作品，**尚未經過獨立第三方專業密碼學審計**；請勿在無異地備份的情況下單獨用於唯一關鍵資料。
> - **未含商業簽章 / Unsigned Binaries**：Windows 與 macOS 執行檔尚未購買商業程式碼簽章憑證，初次啟動時 Windows SmartScreen 或 macOS Gatekeeper 會顯示未知開發者警告。下載前請務必核對下方 SHA-256 與 VirusTotal 掃描報告。

---

## Overview / 簡介

**ZVX-APEX v7.0 Sovereign** is a 100% offline, zero-dependency local file and container encryption suite written in pure Go (standard library only, no third-party packages, no telemetry, no network calls). It provides a native desktop GUI (Obsidian Dark Glass theme with drag-and-drop and screen-capture protection), a full-featured CLI (`zvx`), and a local-only loopback WebUI.

All encrypted containers (`.zvx`), hybrid keypairs (`.zvpub` / `.zvsec`), GF(256) Shamir shares (`.zvs`), and Vernam OTP keyfiles (`.key`) are **100% binary-compatible between Windows and macOS** (`arm64` & `amd64`).

**ZVX-APEX v7.0 Sovereign** 是一款純 Go 標準庫編譯（零第三方依賴、零遙測、完全離線）的跨平台本機檔案加密工具，提供原生桌面圖形介面（Obsidian Dark Glass、拖放加解密、視窗防截圖切換）、完整 CLI（`zvx`）與純本機迴路 WebUI。Windows 與 macOS（Apple Silicon / Intel）雙向 100% 二進位互通。

---

## Implemented & Verifiable Capabilities / 已實作規格（可透過 `zvx selftest` 自檢）

- **Triple-Hybrid Post-Quantum Key Exchange**：`ML-KEM-1024 + X25519 + P-521` (`.zvpub` / `.zvsec`)。
- **Penta-KDF 五重金鑰衍生**：`Argon2id + Balloon-SHAKE256 + RFC 7914 scrypt + PBKDF2-HMAC-SHA512 + PBKDF2-HMAC-SHA3-512`，內建 4 檔可調設定：
  - `Fast` (~20 MiB)
  - `Standard` (~208 MiB)
  - `Paranoid` (~768 MiB)
  - `Ultra` (~1088 MiB)
- **11 家族 200 層非線性棘輪級聯 (200-Pass Cipher Cascade)**：AES-256、Threefish-512、Serpent-256、RC6-256、Twofish-256、Wide-block Feistel、Keccak Duplex、Ascon Duplex、XChaCha40、XSalsa20/32、cSHAKE256，搭配 Key-derived Fisher-Yates 拓撲排序、Per-Chunk Forward-Secret Ratchet 與 272-byte Penta-MAC。
- **零魔術字與雙槽可否認誘餌 (Zero-Magic & Plausible Deniability)**：容器與金鑰檔皆無固定 Magic Bytes（實測容器熵值 `7.99908`），支援雙槽假鑰匙誘餌模式（Decoy Vault）與全領域 Chaff Envelope MAC。
- **GF(256) Shamir M-of-N 金鑰分片 (`.zvs`) 與不重疊 Vernam OTP**：支援門檻分片切割與重組，以及 KDF 保留區與 OTP XOR 區嚴格不重疊之 `.key` 檔（支援 `--burn-otp`）。
- **大檔與增量備份模式**：
  - `--detached` 分離密文倉：採用多核硬體加速 AES-256-GCM 對應大容量檔案。
  - `--base` 增量差分加密：採用 Gear-CDC 內容定義分塊比對舊版基底母檔。
- **作業系統防禦**：`VirtualLock` / `mlock` 記憶體鎖定與退出清零、符號連結 / NTFS Junction 路徑防穿越檢查、`OWNER_RIGHTS` DACL 與反除錯探測。

---

## Downloads & Checksums / 下載與 SHA-256 校驗

Go to the **[Releases](../../releases/latest)** page to download:

| File | Platform | Size | SHA-256 |
| --- | --- | --- | --- |
| `ZVX-Setup.exe` | Windows x64 (Installer: GUI + CLI) | 11,755,520 B | `0DDC07B0F5989F057F161D8267EDAD61A299E1B71B41E32A770F51304B640DBE` |
| `zvx.exe` | Windows x64 (Standalone CLI) | 9,236,992 B | `ACF9AF056B7EA99C0C7FD860805B66D73C0C789FEB5950E782DC55C3DBCF1B92` |
| `ZVX-Mac-AppleSilicon-arm64.zip` | macOS Apple Silicon (`arm64`) | 7,174,217 B | `5CCA18A19C51996D4C9D510268E11708FDAA355240B3EB2AAF4197E455D54CDA` |
| `ZVX-Mac-Intel-x64.zip` | macOS Intel (`amd64`) | 7,757,129 B | `B49C87F1B1A576869A68F0871C98A2C1AF84B1E758D21F16C0B3CFF5C53A56D5` |

### Integrity & VirusTotal Verification / 完整性與 VirusTotal 掃描驗證
- No pre-submitted VirusTotal report is published yet for these binaries. Before running any downloaded binary, verify its local SHA-256 checksum against [`SHA256SUMS.txt`](./SHA256SUMS.txt) (or the table above), and optionally upload the file or download URL to [VirusTotal](https://www.virustotal.com/gui/home/upload) for independent scanning.

---

## Quick Start / 快速上手

### Verify Integrity & Run Built-In Self-Test
Windows (PowerShell):
```powershell
Get-FileHash .\ZVX-Setup.exe -Algorithm SHA256
.\zvx.exe selftest
```

macOS:
```bash
shasum -a 256 ZVX-Mac-AppleSilicon-arm64.zip
# Unzip and clear Gatekeeper quarantine flag on the downloaded bundle:
xattr -cr ZVX-App.app zvx Install-ZVX-Mac.command
./Install-ZVX-Mac.command
zvx selftest
```

### Common CLI Examples
```bash
# Launch native desktop GUI
zvx app

# Generate Triple-Hybrid PQ keypair (.zvpub / .zvsec)
zvx gen-pqkey mykey --prompt-key-pass

# Split secret key into 3-of-5 Shamir shares
zvx split-key mykey.zvsec -k 3 -n 5 -o share

# Encrypt with PQ public key & standard Penta-KDF
zvx encrypt ./docs -o vault.zvx --keyfile mykey.zvpub

# Decrypt with 3 Shamir shares
zvx decrypt vault.zvx -o ./restored --keyfile "share1.zvs;share3.zvs;share5.zvs" --prompt-key-pass
```

---

See [SECURITY.md](./SECURITY.md) for audit status and responsible disclosure details.
