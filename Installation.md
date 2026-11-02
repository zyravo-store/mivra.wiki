# Installation

[English](Installation) · [简体中文](Installation-zh-CN)

Choose your operating system and processor on the [download page](https://mivra.zyravo.store/download). Read the release notes before installing.

| Platform | Published packages |
|---|---|
| macOS | [dmg Universal · Apple Silicon + Intel 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_universal.dmg) · [dmg Apple Silicon 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_arm64.dmg) |
| Windows | [exe x64 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_x64.exe) · [msi x64 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_x64.msi) · [exe ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.exe) · [msi ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.msi) |
| Linux | [AppImage x86_64 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_x64.AppImage) · [deb x86_64 1.0.1 (26203003)](https://github.com/zyravo-store/mivra/releases/download/v1.0.1/Mivra_1.0.1_26203003_x64.deb) · [AppImage ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.AppImage) · [deb ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.deb) |

- **macOS:** choose Apple Silicon for an Apple chip, or Universal for Intel. Universal also supports Apple Silicon and is the fallback when the browser cannot identify the chip. Open the published DMG and drag the app to Applications. Follow the permission prompts for the features you use.
- **Windows:** choose x64 or ARM64 to match the system type shown by Windows, then choose the published EXE or MSI format. Run that installer and follow its prompts. Do not disable system security to install an unrecognized or unverifiable file.
- **Linux:** match x86_64 or ARM64 to your processor, then choose the package listed for your distribution. For AppImage, allow execution in the file properties and launch it. DEB packages use your distribution package manager. Desktop/session requirements are documented in that release.

The download page recommends a package using the system and chip information available to your browser. You can change the platform, architecture and format yourself, including when downloading for another computer. If detection is unavailable, select them manually.

Expand SHA-256 on the download page and compare it with the SHA-256 of the complete local file using your system's checksum tool. The filename, version and Build must also match. If the digest differs, do not install that file.

A platform listed as in preparation has no public installer yet. Package checksums and actual signing status belong to the corresponding Release. Do not treat a checksum as an OS code signature.

Install the published macOS package with Homebrew:

```sh
brew install --cask zyravo-store/mivra/mivra
```

[Getting started](Getting-Started) · [Troubleshooting](Troubleshooting)
