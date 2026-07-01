# Nulla Wallet

**Nulla Wallet** is a privacy-first desktop crypto wallet . Every transaction is privately verified by a Rust prover that runs entirely on the user's device — no sensitive data ever leaves the machine.

---

## Key Features

- **Privacy-first** — every transaction is protected by cryptographic proofs generated locally
- **Local Rust prover** — the `nulla-prover` module compiles as a native library (`.node`) and is embedded directly in the app
- **Desktop (Windows / Linux)** — distributed as a standalone Electron app (`.exe` on Windows)


---

## Roadmap & Updates

This repository will receive continuous updates. Each new release will include:

- Prover improvements (performance, new circuits)
- New wallet features
- Security and stability fixes
- Pre-built ready-to-run binaries (`.exe` for Windows)

Watch the **Releases** page on GitHub to get notified whenever a new version drops.

---

## Download & Install on Windows (`.exe` release)

> No technical knowledge required — just download and run.

### Step 1 — Go to the Releases page

1. Open the repository on GitHub
2. Click the **Releases** section in the right-hand sidebar

### Step 2 — Download the `.exe` file

1. In the latest release, find the file ending in `.exe` 
2. Click the filename to start the download

### Step 3 — Install or run directly

- **NSIS installer** (filename contains `Setup`): run the `.exe` and follow the setup wizard — the app will be installed and added to the Start menu
- **Portable** (no `Setup` in the name): move the `.exe` wherever you like (e.g. your Desktop) and launch it directly

> **Windows SmartScreen notice**: on first launch Windows may show an "Unrecognized app" warning. Click **More info** → **Run anyway** to proceed. This happens because the executable is not yet signed with an EV certificate.

---

