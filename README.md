# Why Did I Reboot

A small Windows app by [Bashful Buck](https://bashfulbuck.dev/why-did-i-reboot/) that answers one question: **why did this PC restart?**

It reads the Windows event log and shows one plain-English card per restart: Windows Update, a person or an app asking for it, a blue screen (with the STOP code, the driver the crash dump points to, and the dump file), a power cut, a forced power-off, or a sleep/wake cycle.

![screenshot](docs/screenshot.png)

## Download

From the [latest release](https://github.com/WelFedTed/why-did-i-reboot-releases/releases/latest), get either:

- **why-did-i-reboot-setup.exe** to install it: it adds the app to the Start menu and to Settings → Apps → Installed apps, where you can uninstall it. It installs for your account only, so no admin rights are needed.
- **why-did-i-reboot.exe** to run it without installing: a single file that runs from anywhere, such as Downloads or a USB stick.

Both run on any 64-bit Windows 10 or 11 PC with nothing else installed. (Releases also list *WhyDidIReboot.exe*: the same file as why-did-i-reboot.exe under its old name, for copies of 0.15.0 to update from.) Some crash dumps can only be read as administrator, and the shield button in the app restarts it that way when you need it.

The app checks this page for new versions when it starts (you can turn that off in Settings), and **Update now** in Settings downloads the new version, verifies it and restarts. That works the same for an installed copy.

**Coming from a version older than 0.15.0?** Those look for updates in a location that no longer exists. Download the latest release here once; it updates itself from then on.

## What it does

- One card per restart, newest first, colour-coded: Windows Update, User, App or service, Blue screen, Power loss / freeze, Clean (no reason), Unknown, Kernel error (no reboot), Sleep / wake.
- Blue screens decoded: STOP code and name, a one-line hint, the driver the crash dump points to, and links to Microsoft's reference page.
- Crash tools: open the dump in WinDbg, search the web for the crash, or ask an AI chat service (ChatGPT, Copilot, Perplexity or Claude) with WinDbg's analysis attached.
- Updates installed before a restart, with descriptions and links to Microsoft's KB articles.
- Filters, search, light and dark themes.
- Export as a .zip that carries the crash dumps (the default), so the report can be opened and analysed on another PC, or as an HTML, text or CSV report.
- Reads another Windows installation's logs (a second drive or a copied Windows folder).

An expanded blue screen card, with the driver the crash dump points to, the log records behind it, and the crash tools:

![expanded blue screen card](docs/blue-screen.png)

A Windows Update restart with the updates installed before it:

![installed updates on a Windows Update card](docs/windows-update.png)

## Privacy

Everything is read and analysed on your PC; there is no telemetry and no account. The app connects to the internet only to check this page for updates, and when you click something that opens a web page (Microsoft's reference pages, a web search, a chat service) or installs WinDbg.

## Feedback

Found a wrong explanation or a bug? [Open an issue](https://github.com/WelFedTed/why-did-i-reboot-releases/issues), ideally with the card's "Copy this entry" text.

---

Why Did I Reboot is not open source; the source code is not published. © 2026 Bashful Buck. All rights reserved.

It is built on Microsoft .NET 8 and WPF, which come inside the exe under the MIT License. Their notices and license texts are in the app under Settings → *Third-party software and licenses*.
