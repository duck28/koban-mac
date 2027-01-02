<p align="center">
  <h1>Koban for Mac</h1>
  <p>A native macOS minimalist paper-and-ink budgeting and expense app for Home Budgets and Freelancers, backed by an encrypted local SQLite vault.</p>
</p>

<p align="center">
  <a href="https://github.com/duck28/koban-mac/releases/latest"><img src="https://img.shields.io/github/v/release/duck28/koban-mac?style=flat-square" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Platform-macOS%2014%2B-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="Apache-2.0 License"></a>
  <a href="https://koban.rollando.dev"><img src="https://img.shields.io/badge/Website-koban.rollando.dev-b9432f?style=flat-square" alt="Website"></a>
  <a href="https://github.com/duck28/koban-mac/wiki"><img src="https://img.shields.io/badge/Docs-Wiki-3f6e8c?style=flat-square" alt="Wiki Docs"></a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/duck28"><img src="https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
  <a href="https://buymeacoffee.com/rollando"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>
</p>

<p align="center"><img src="assets/demo.gif" alt="Koban for Mac demo" width="840" /></p>

## What is Koban for Mac?

**Koban (小判) for Mac** is a fast, native SwiftUI personal finance and freelancer budgeting app designed around a calm, paper-and-ink aesthetic. Your entire financial ledger stays on your Mac in a single encrypted `koban.db` file — no subscriptions, no cloud lock-in, and no accounts required.

Koban for Mac is 100% file-compatible with **[Koban for Windows](https://github.com/duck28/koban-windows)**. Both apps read and write the exact same encrypted Vault Format v2 database, so you can share a vault seamlessly across Mac and Windows via WebDAV or a synced cloud folder.

## Key Features

- **Home Budget & Freelancer Modes:** Run a household budget, a freelancer/business ledger, or both side by side with instant switching between **Home**, **Freelancer**, and **Combined** views. Includes VAT/sales tax rates, tax-deductible percentages, client/project tracking, and invoice references.
- **2-Column Monthly Worksheet & Yearly Planner:** Edit planned budgets and actuals inline, log itemized transactions, schedule recurring income and expenses, and plan across a full 12-month horizon.
- **Accounts, Net Worth & Savings Goals:** Track bank, cash, investment, and debt accounts with net worth snapshots and dedicated savings goals.
- **Reports & Category Studio:** Explore spending with interactive breakdowns, budget-vs-actual comparisons, 12-month cashflow charts, and customizable category groups.
- **Vault Format v2 Encryption:** Random 256-bit DEK with AES-256-GCM, Argon2id (64 MiB) Master Password, optional KeePassXC-style Composite Key File (`.key`), 160-bit Recovery Key, and optional Touch ID quick unlock.
- **Cloud-Safe Backups & WebDAV Sync:** Automatic rolling local backups, built-in WebDAV sync (Backup or Primary multi-device storage with Keychain-stored credentials and conflict resolution), and native `.xlsx`/`.csv` import and export.
- **30 Languages & Zen Paper-and-Ink Themes:** Light ("Washi") and Dark ("Sumi") themes, customizable palettes, density, and high-contrast options.

## Download & Install

Requires **macOS 14.0 (Sonoma) or later** (universal binary for Apple silicon and Intel Macs).

1. Download `Koban-<version>-macOS.dmg` (or `.zip`) from the [latest GitHub Release](https://github.com/duck28/koban-mac/releases/latest).
2. Open the `.dmg` and drag **Koban** into your **Applications** folder.
3. Verify your download if desired using the included `SHA256SUMS.txt`.

> **First-launch note (Gatekeeper):** Release builds are ad-hoc signed and not notarized with an Apple Developer ID. On first launch, if macOS blocks the app, open **System Settings → Privacy & Security** and click **Open Anyway** for Koban.

## Documentation

Full technical documentation lives in the GitHub Wiki:

- [Wiki Home](https://github.com/duck28/koban-mac/wiki) — Overview and links
- [Architecture](https://github.com/duck28/koban-mac/wiki/Architecture) — Codebase layout, `KobanKit` core, and Windows parity
- [Vault & WebDAV Sync](https://github.com/duck28/koban-mac/wiki/Vault-and-WebDAV-Sync) — Vault Format v2 encryption and WebDAV sync protocol
- [Building from Source](https://github.com/duck28/koban-mac/wiki/Building-from-Source) — Prerequisites, `Makefile` targets, and packaging
- [Development & Testing](https://github.com/duck28/koban-mac/wiki/Development-and-Testing) — Unit tests, CI, and release workflow

## Support

If Koban helps you stay on top of your finances, consider supporting its independent development:

- **GitHub Sponsors:** [github.com/sponsors/duck28](https://github.com/sponsors/duck28)
- **Buy Me a Coffee:** [buymeacoffee.com/rollando](https://buymeacoffee.com/rollando)

## License

Licensed under the [Apache License, Version 2.0](LICENSE). Please report security issues privately as described in [SECURITY.md](SECURITY.md).
