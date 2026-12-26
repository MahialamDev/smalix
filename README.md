<div align="center">

# ⚡ SmaliX Desktop

**A modern Windows desktop suite to decompile Android APKs, edit Smali, inspect Java, rebuild, align, sign, and analyze projects with AI.**

<p>
  <a href="https://github.com/MahialamDev/smalix/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Release-v1.0.0-2ea44f?style=for-the-badge&logo=github" alt="Release v1.0.0" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20|%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/License-N%2FA-lightgrey?style=for-the-badge" alt="License N/A" />
</p>

<p>
  <a href="https://github.com/MahialamDev/smalix/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/⬇%20Download%20v1.0.0-Windows%20Build-238636?style=for-the-badge" alt="Download v1.0.0" />
  </a>
  <a href="#-installation">
    <img src="https://img.shields.io/badge/🚀%20Get%20Started-Docs-1f6feb?style=for-the-badge" alt="Get Started" />
  </a>
</p>

<img src="./ui-images.png" alt="SmaliX Desktop UI" width="100%" />

</div>

> **Authorization notice:** Only analyze applications you own or applications for which you have explicit permission. Reverse engineering and APK modification may be restricted by local law and application terms.

---

## ✨ Overview

**SmaliX Desktop** is a Windows desktop application built with **Python**, **Tkinter**, **CustomTkinter**, **apktool**, and optionally **JADX**. It streamlines the entire APK reverse-engineering and patching workflow inside one clean interface—from decompiling and editing Smali to syncing Java code, rebuilding, aligning, signing, and collaborating with an approval-gated AI assistant.

---

## 🚀 Key Features

| Category | Capabilities |
|---|---|
| **Decompilation** | Decompile APKs with `apktool`, open existing output folders, choose fast (code-only) or full resource mode |
| **Editing & Analysis** | Browse/edit Smali classes, view Java via JADX (or built-in Smali-to-Java outline), syntax highlighting, clickable line explanations, full-project search |
| **Navigation & Graphs** | Find callers/callees for any method, view method-level call graphs, synchronize Java lines with matching Smali lines |
| **Quick Patches** | Return `true` / `false` / `null` / `void`, invert conditional branches (`if-*`), replace instructions with `nop` |
| **Build & Sign** | Rebuild APKs, align with `zipalign`, sign with `apksigner`, create/reuse debug keystores (or use a temporary random key) |
| **AI Assistant** | Chat with Claude, Gemini, or OpenAI with built-in safety limits and explicit approval before edits or builds |

---

## 🧰 Requirements

### Required for source execution

| Requirement | Purpose |
|---|---|
| Windows 10 or Windows 11 | Primary supported platform |
| Python 3.10 or newer | Runs the desktop application |
| JDK 17 or newer | Provides `java` and `keytool` |
| apktool | Decompiles and rebuilds APK files |
| Android SDK Build Tools | Provides `zipalign` and `apksigner` |
| CustomTkinter | Provides the modern desktop UI |

### Optional

| Requirement | Purpose |
|---|---|
| JADX | Displays real decompiled Java source |
| `keyring` | Stores API keys in Windows Credential Manager |
| AI provider API key | Enables the built-in AI assistant |

### Verified development environment

- Python `3.14.7` *(Python `3.11` or `3.12` recommended for better third-party compatibility)*
- CustomTkinter `6.0.0`
- Microsoft JDK 17
- JADX available through the system `PATH`
- `apktool`, `zipalign`, and `apksigner` configured via the **Tools** dialog

---

## 📦 Installation

<div align="center">

| Method | Description | Quick Link |
|---|---|---|
| **Prebuilt Executable** | Run `dist\main.exe` without installing Python | [Download v1.0.0](https://github.com/MahialamDev/smalix/releases/tag/v1.0.0) |
| **Run from Source** | Run directly using Python and virtual environment | [See steps below](#option-a-run-from-source) |

</div>

### Option A: Run from source

```powershell
# 1. Clone the repository
git clone [https://github.com/MahialamDev/smailx.git](https://github.com/MahialamDev/smailx.git)
cd smailx

# 2. Create and activate a virtual environment
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# 4. (Optional) Store API keys in Windows Credential Manager
pip install keyring

# 5. Start the application
python main.py
```

<details>
<summary><b>If PowerShell blocks virtual-environment activation</b></summary>

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

</details>

### Option B: Run the prebuilt executable

1. Download the release package from [**SmaliX v1.0.0**](https://github.com/MahialamDev/smalix/releases/tag/v1.0.0) (or open the project's `dist` folder).
2. Double-click `main.exe`.
3. Open **Tools** inside the app and configure JDK, `apktool`, Android SDK Build Tools, and optional JADX paths.

```text
dist\main.exe
```

---

## 🔧 External Tools Setup

Open **Tools** in the application to configure executable paths.

<details>
<summary><b>1. JDK (<code>java</code> & <code>keytool</code>)</b></summary>

Verify installation:
```powershell
java -version
keytool -help
```

Example environment variables:
```powershell
setx JAVA_HOME "C:\Program Files\Microsoft\jdk-17.0.20.8-hotspot"
setx PATH "%JAVA_HOME%\bin;%PATH%"
```

</details>

<details>
<summary><b>2. apktool</b></summary>

SmaliX automatically supports:
- an `apktool` executable in `PATH`
- an `apktool` executable selected in **Tools**
- an `apktool` JAR selected in **Tools**
- an `apktool*.jar` file found in the application directory or current working directory

JAR execution command used under the hood:
```powershell
java -jar apktool.jar d -f -o output input.apk
```

</details>

<details>
<summary><b>3. Android SDK Build Tools (<code>zipalign</code> & <code>apksigner</code>)</b></summary>

Typical locations:
```text
<ANDROID_SDK>\build-tools\<latest-version>\zipalign.exe
<ANDROID_SDK>\build-tools\<latest-version>\apksigner.bat
```

Example:
```powershell
setx ANDROID_HOME "C:\Users\<username>\AppData\Local\Android\Sdk"
setx ANDROID_SDK_ROOT "C:\Users\<username>\AppData\Local\Android\Sdk"
```

</details>

<details>
<summary><b>4. JADX (Optional)</b></summary>

If JADX is not in `PATH`, open **Tools** → **Download JADX**. The built-in downloader:
1. Retrieves the latest JADX release metadata from GitHub
2. Downloads and extracts it to `%USERPROFILE%\.smalix_desktop\jadx\current`
3. Saves the executable path to `config.json`

</details>

---

## 🖥️ Usage Guide

### 1. Open a Project

- **Open APK:** Click **Open APK**, select an `.apk`, toggle **Fast (code-only)** if you want to skip resources/manifest, and wait for decompilation. Projects are saved under:
  ```text
  %USERPROFILE%\.smalix_desktop\projects\<apk-name>\
  ```
- **Open Folder:** Click **Open Folder** and select an existing apktool output folder containing `smali/` (or `smali_classes*`) and normally `apktool.yml`.

### 2. Edit Smali & Sync Java

- Select a `.smali` file from the project tree, edit in the right pane, and press `Ctrl+S` (or click **Save**).
- Use `Ctrl+F` to search inside the active editor *(5 MB file-size limit)*.
- Unsaved changes are protected when switching files or closing the app.
- Toggle **Sync** in the toolbar to map clicked Java lines directly to matching Smali blocks (falls back to a generated Smali outline when JADX is unavailable).

### 3. Project Search

Searches `.smali`, `.xml`, `.yml`, `.json`, and `.txt` files across the project with capped results to keep the UI responsive.

### 4. Quick Patches

Place the cursor inside a method in the Smali editor, then use the patch buttons:

| Patch | Required Return Type / Target | Notes |
|---|---|---|
| `true` / `false` | Boolean or integer-like type | Replaces method body with valid return sequence |
| `null` | Object or array | Abstract/native methods cannot be patched |
| `void` | `void` | Replaces method body with `return-void` |
| **Branch flip** | `if-*` instruction | e.g., `if-eqz -> if-nez`, `if-ltz -> if-gez`, `if-ne -> if-eq` |
| **Replace with NOP** | Any instruction | Warns if replacing `invoke-*` may break a following `move-result` |

### 5. Rebuild & Sign

- **Rebuild:** Save your edits and click **Rebuild**. Output path:
  ```text
  <project>\dist\<apk-name>-smalix-rebuilt.apk
  ```
  *(If framework errors occur, open **Tools → Fix framework** and reopen the APK in normal mode.)*

- **Sign:** Runs `zipalign`, creates/reuses the debug keystore (or enable **Random key** for a temporary one), signs with `apksigner`, verifies alignment & certificate, and prints a SHA-256 checksum. Output path:
  ```text
  <project>\dist\<apk-name>-smalix-aligned-debugSigned.apk
  ```

---

## 🤖 AI Assistant

Open the right sidebar via the **Chat** button and configure your provider inside **Settings**.

| Provider | Default Model | Environment Variable Fallback |
|---|---|---|
| Anthropic Claude | `claude-sonnet-5-5` | `$env:ANTHROPIC_API_KEY` |
| Google Gemini | `gemini-2.5-flash` | `$env:GEMINI_API_KEY` |
| OpenAI ChatGPT | `gpt-4o` | `$env:OPENAI_API_KEY` |

### Safety & Action Approval

- **Read-only actions (auto):** `list_dir`, `read_file`, `search`, `open_file`
- **Mutating actions (approval required via preview cards):** `replace_in_file`, `write_file`, `patch_return`, `rebuild`, `sign`, `rebuild_sign`
- **Guardrails:** Paths locked inside project root, 2 MB write cap per file, direct writes to `build/` and `dist/` are blocked, and search/file reads are length-limited.

---

## ⚙️ Configuration & Project Structure

Application data is stored in `%USERPROFILE%\.smalix_desktop\`:

| Path | Purpose |
|---|---|
| `config.json` | Saves external tool paths |
| `ai_settings.json` | Saves provider, model, step limit, and last project folder |
| `ai_keys.json` | Fallback API-key storage when OS keyring is unavailable |
| `projects\` | Decompiled APK projects |
| `smalix_debug.keystore` | Persistent debug signing keystore |
| `jadx\` | Downloaded or extracted JADX installation |

> Never commit API keys or signing keystores to Git.

```text
smailx/
├── main.py             # Application entry point and UI controller
├── config.py           # Constants, tool discovery, settings, and key storage
├── backend_worker.py   # apktool, JADX, rebuild, sign, and subprocess work
├── ai_client.py        # Claude, Gemini, and OpenAI HTTP clients
├── ai_panel.py         # AI chat sidebar and settings interface
├── ai_actions.py       # AI action parsing and safe project executor
├── smali_utils.py      # Smali parsing, highlighting, and explanations
├── sync_mapper.py      # Java-to-Smali line mapping
├── ui_components.py    # Editors, toolbar, tabs, tree, and dialogs
├── requirements.txt    # Python runtime dependencies
├── main.spec           # PyInstaller specification
└── README.md
```

---

## 🛠️ Build a Standalone Windows Executable

```powershell
# Activate virtual environment
.\.venv\Scripts\Activate.ps1

# Install PyInstaller
python -m pip install pyinstaller

# Build using main.spec (Recommended)
python -m PyInstaller main.spec --noconfirm

# Locate and run
Get-Item ".\dist\main.exe"
.\dist\main.exe
```

- **Verified output:** `dist\main.exe` (`14.36 MB`)
- **Clean rebuild:**
  ```powershell
  Remove-Item -Recurse -Force .\build, .\dist -ErrorAction SilentlyContinue
  python -m PyInstaller main.spec --noconfirm
  ```
- **Alternative direct build:** `python -m PyInstaller --noconsole --onefile --name SmaliX main.py` *(creates `dist\SmaliX.exe`)*

*Note: PyInstaller bundles Python and app modules only; users still need JDK, `apktool`, Android SDK Build Tools, and optional JADX.*

---

## 🩺 Troubleshooting

<details>
<summary><b><code>customtkinter</code> is missing</b></summary>

```powershell
python -m pip install --upgrade customtkinter
python -c "import customtkinter; print(customtkinter.__version__)"
```

</details>

<details>
<summary><b><code>apktool</code>, <code>zipalign</code>, or <code>apksigner</code> not found</b></summary>

- Configure paths manually in the **Tools** dialog.
- Add `apktool` to `PATH` or place `apktool*.jar` in the app/project folder (with `java` available).
- Install Android SDK Build Tools and set `ANDROID_HOME` / `ANDROID_SDK_ROOT`.

</details>

<details>
<summary><b>Framework, rebuild, or JADX issues</b></summary>

- Run **Tools → Fix framework** and reopen the APK in normal (non-fast) mode.
- For JADX, ensure it is downloaded/installed, the original APK exists next to the project, and the `sources` directory is valid.

</details>

<details>
<summary><b>AI API errors</b></summary>

- Check your API key, selected provider/model, and network/proxy access.
- Retry after HTTP `429` or provider `529` responses.

</details>

---

## ✅ Development Validation & Security

There is currently no automated test suite or CI workflow. Run basic syntax validation with:

```powershell
python -m compileall -q .
python main.py
```

Manual smoke test checklist: Open APK/folder • Edit & save Smali • Sync Java/Smali • Project search • Find callers • Rebuild • Align & sign • Test AI read actions and edit approval/rejection.

**Privacy & Security:** All decompilation happens locally on disk. AI requests are sent directly to your chosen provider and may include project context. AI actions cannot escape the project root or directly modify `build/` / `dist/`.

---

## 🤝 Contributing

1. Fork the repository and create a feature branch.
2. Compile Python source after changes (`python -m compileall -q .`).
3. Run manual tests for affected external-tool workflows.
4. Open a pull request or issue.

Helpful areas: automated tests, GitHub Actions Windows builds, Linux/macOS validation, screenshots/GIFs, stronger Smali validation & Java-to-Smali mapping, more patch templates, release packaging, and licensing.

---

## 📄 License

This repository does not currently include a license file or license declaration. Do not distribute the project commercially or assume reuse rights until the repository owner adds an explicit license.

Third-party tools and libraries retain their own licenses: `apktool`, `JADX`, `Android SDK Build Tools`, `CustomTkinter`, and `keyring`.