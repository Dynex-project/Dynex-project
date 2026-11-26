![Dynex Wallet desktop wallet for DNX](assets/dynex-wallet-desktop-dnx-self-custody-profile-banner.png)

# Dynex Wallet

A free, self-custody desktop wallet for Dynex (DNX), with the guides, SDK and mining tools that go with it.

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/blob/HEAD/LICENSE.md"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.2.3

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dynex-wallet-windows-v2.2.3.exe`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dynex-wallet-macos-v2.2.3.dmg`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dynex-wallet-linux-x64-v2.2.3.zip`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip) |


## What Dynex Wallet does

Dynex Wallet is where DNX lives. You install it, create a wallet, write down a recovery seed and set a password for the wallet file, and from that point the coins are yours to move without asking anyone for permission. The application runs its own node, signs every transaction on your computer, and shows a balance that only your keys can spend. It is free, open source, and runs on Windows, macOS and Linux.

Around the wallet sits everything needed to keep it working. Written guides answer the questions that come up after the first launch: a sync that stops at one block, a balance that shows as locked, a send that fails because the transaction is too large, a payment ID that an exchange deposit needs. The SDK opens the other side of the network, letting Python code run QUBO and circuit problems on Dynex neuromorphic hardware. The mining tools explain how payouts arrive and how to keep them tidy. Every part of it is published from this GitHub account, and every download leads back to the same signed release.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install the wallet on my system | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [Windows install](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/install-dynex-wallet-windows.md) |
| Keep a backup I can trust | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [Wallet file backup](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/backup-dynex-wallet-file.md) |
| Fix a wallet that will not sync | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [Sync stuck at a block](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynex-wallet-sync-stuck-at-block.md) |
| Send DNX to an exchange | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [Exchange payment ID](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynex-exchange-payment-id.md) |
| Collect mining payouts cleanly | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [Pool payout threshold](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynex-pool-payout-threshold.md) |
| Compute on the Dynex platform | [Dynex SDK](https://github.com/Dynex-project/DynexSDK) | [SDK getting started](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynexsdk-getting-started.md) |
| Understand what DNX is | [Dynex Wallet guides](https://github.com/Dynex-project/Dynex-Wallet-Docs) | [What is DNX](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/what-is-dnx-dynex-coin.md) |

## Popular questions

### Is Dynex Wallet free?

Yes. The wallet is free to download and use, and the source is public. There is no account, no subscription and no fee beyond the network fee you choose when you send.

### Where do I download the current release?

The [main repository](https://github.com/Dynex-project/Dynex-Desktop-Wallet) publishes every signed build, and the download table at the top of this page points at the latest one. The [release page](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest) also carries the SHA-256 value for each file.

### What if my wallet will not open or sync?

Start with the [sync guide](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynex-wallet-sync-stuck-at-block.md), which covers the recovery steps that work without touching wallet files. If the app itself fails to start, the [install guides](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/install-dynex-wallet-windows.md) cover the platform warnings that block a first launch.

### Can I mine DNX and keep the coins here?

Yes. Pool payouts arrive at your wallet address like any other transaction, and the wallet shows them after eight confirmations. The [mining income guide](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/track-dnx-mining-income.md) explains how to follow them.

## How the pieces fit

A DNX holder only needs the wallet, and everything else here exists to answer what happens around it. When the app asks for a download, the release files in the main repository are the source. When the app does something unexpected, the guides explain it in plain words. When mining brings coins in, the payout guides keep the wallet tidy. When code needs the network rather than the wallet, the SDK and the Qiskit package are the two ways in, and the Codespace is the shortest path to running either of them.

That layout is deliberate: one repository holds the software, one holds the writing, and the rest are entry points for people who arrive from a different direction. Nothing in the account depends on a service outside GitHub, so a release, a guide and a worked example all point at each other without a detour through anything you have to trust first.

## Repositories

- [Dynex-Desktop-Wallet](https://github.com/Dynex-project/Dynex-Desktop-Wallet) - the wallet application and the signed release files for Windows, macOS and Linux.
- [Dynex-Wallet-Docs](https://github.com/Dynex-project/Dynex-Wallet-Docs) - the written guides that answer install, sync, backup, payout and security questions.
- [DynexSDK](https://github.com/Dynex-project/DynexSDK) - the Python reference SDK for running QUBO, BQM and circuit problems on the Dynex platform.
- [DynexSolve](https://github.com/Dynex-project/DynexSolve) - the reference DynexSolve miner implementation for CUDA hardware.
- [Dynex-Qiskit](https://github.com/Dynex-project/Dynex-Qiskit) - the package that runs IBM Qiskit circuits on Dynex neuromorphic hardware.
- [codespaces-dynex](https://github.com/Dynex-project/codespaces-dynex) - a ready Codespace with notebooks that compute on Dynex without a local install.
- [Dynex-project](https://github.com/Dynex-project) - this profile, which collects the account and its repositories in one place.

Every repository here is maintained from the same place, so a fix in the wallet and the guide that explains it ship together. Downloads, guides and examples all resolve to the same release, which is why the version badge on this page matches the one on the wallet README and on every guide that depends on it. If something in this account looks out of date, the issue tracker in the main repository is the fastest way to say so.

The wallet is published by Dynex Quantum Technologies AG, Baar, Switzerland, and released under the ISC license.
