# Welcome to the bnb Documentation Hub

`bnb` is a high-performance, developer-first shell written in Rust. It combines modern terminal ergonomics, native TUI overlays, zero-leak secret management, and a lightweight plugin ecosystem into a single binary.

---

## 🧭 Navigation & Guides

* **[Quick Start & Installation](#quick-start)**
* **[Secret Management (Vault)](#-secret-vault-system)**
* **[Background Job Control](#-job-control)**
* **[Plugin Architecture & Registry](#-plugin-manager)**
* **[Configuration & Aliases (~/.bnbrc)](#-configuration--aliases)**
* **[Diagnostics & Health (doctor)](#-system-diagnostics)**
* **[Keybindings & TUI Shortcuts](#-keybindings--interactive-tuis)**

---

## ⚡ Quick Start

### Installation via Cargo
```bash
cargo install bnb-shell
```

### Launching the Shell
```bash
bnb
```

### Initial Health Diagnostics
```bash
doctor
```

---

## 🔐 Secret Vault System

`bnb` features an encrypted local secret vault (`~/.bnb/vault.json`) with strict permission enforcement (`0600`) to prevent credential leakage into shell history.

### Managing Secrets
* **Store a secret:**
  ```bash
  vault set GITHUB_TOKEN ghp_xxxxxxxxxxxxxxxxxxxx
  ```
* **Retrieve a secret (decrypted stdout):**
  ```bash
  vault get GITHUB_TOKEN
  ```
* **List tracked secret keys (masked values):**
  ```bash
  vault list
  ```
* **Interactive TUI Manager:**
  ```bash
  vault tui
  # or press Ctrl+V anywhere in the shell
  ```

### Inline Vault Expansion
Secrets can be injected directly into any command without exposing the raw value in shell history:
```bash
curl -H "Authorization: Bearer $vault:GITHUB_TOKEN" [https://api.github.com/user](https://api.github.com/user)
```

---

## 🧵 Job Control

`bnb` supports standard background process delegation and non-blocking process polling.

* **Spawn in background:** Append `&` to any single command or pipeline:
  ```bash
  cargo test &
  # [1] 64201
  ```
* **Inspect active jobs:**
  ```bash
  jobs
  # [1] + Running                 cargo test (pid: 64201)
  ```
* **Bring job to foreground:**
  ```bash
  fg %1
  ```
* **Automatic notification:** Whenever a background job terminates, exit statuses (`[1]+ Done` or `[1]+ Exit <code>`) print right before your next prompt.

---

## 🧩 Plugin Manager

`bnb` ships with an integrated plugin engine supporting Git-based plugins and an official central registry.

| Command | Action |
| :--- | :--- |
| `plugin store` | Browse the central registry catalog |
| `plugin install <name>` | Install plugin from catalog or user/repo |
| `plugin list` | Show all active plugins |
| `plugin update [--all]` | Pull updates for installed plugins |
| `plugin remove <name>` | Uninstall an existing plugin |

Installed plugins live in `~/.bnb/plugins/`.

---

## ⚙️ Configuration & Aliases

Your runtime configuration is loaded automatically from `~/.bnbrc`.

### Visual Alias Editor
Instead of manually editing files, invoke the terminal UI alias manager:
```bash
alias-config
```
Use `↑`/`↓` to navigate, `e` to edit, `d` to delete, and `s` to save directly to `~/.bnbrc`.

### Smart Directory Jumping (`z`)
`bnb` tracks your most frequented directories based on frecency:
```bash
z my-project
```
Or open the interactive popup jumper:
```bash
z -i
```

---

## 🩺 System Diagnostics

Verify toolchains, environment safety, and terminal capabilities with:
```bash
doctor
# (alias: bnb-doctor)
```

Checks performed:
1. **Security:** Validates existence of `~/.bnb/` and `0600` read/write permissions on `vault.json`.
2. **Toolchain:** Verifies installation and versions of `git`, `cargo`, `rustc`, `docker`, `make`, `node`, and `python3`.
3. **Terminal Display:** Detects 24-bit TrueColor (`$COLORTERM`) and 256-color support.
4. **$PATH Hygiene:** Scans for stale, missing, or duplicate directory paths.

---

## ⌨️ Keybindings & Interactive TUIs

| Shortcut | Action |
| :--- | :--- |
| **`Ctrl + V`** | Open Secret Vault TUI overlay |
| **`Ctrl + K`** | Quick Workspace Action Launcher |
| **`Tab`** | Autocomplete builtins, aliases, binaries, and `$vault:` keys |
| **`Ctrl + C`** | Cancel current input line |
| **`Ctrl + D`** | Exit shell |