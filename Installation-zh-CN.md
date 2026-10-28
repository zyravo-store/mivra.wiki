# 安装

[English](Installation) · [简体中文](Installation-zh-CN)

在[官网下载页](https://mivra.zyravo.store/download)选择操作系统与处理器，安装前阅读该版本发行说明。

| 平台 | 已发布安装包 |
|---|---|
| macOS | [dmg Universal · Apple Silicon + Intel 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_universal.dmg) · [dmg Apple Silicon 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.dmg) |
| Windows | [exe x64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_x64.exe) · [msi x64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_x64.msi) · [exe ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.exe) · [msi ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.msi) |
| Linux | [AppImage x86_64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_x64.AppImage) · [deb x86_64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_x64.deb) · [AppImage ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.AppImage) · [deb ARM64 1.0.0 (26072401)](https://github.com/zyravo-store/mivra/releases/download/v1.0.0/Mivra_1.0.0_26072401_arm64.deb) |

- **macOS：**Apple 芯片可选 Apple Silicon，Intel 选择 Universal。Universal 同时支持 Apple 芯片，也是浏览器无法识别芯片时的通用选择。打开已发布的 DMG，将应用拖入 Applications；根据所用功能授予系统权限。
- **Windows：**按 Windows 显示的系统类型选择 x64 或 ARM64，再选择已发布的 EXE 或 MSI 格式，运行安装器并按提示完成。不要为了安装来源不明或无法核验的文件而关闭系统安全保护。
- **Linux：**先按处理器选择 x86_64 或 ARM64，再选适合发行版的已发布包。AppImage 可在文件属性中允许执行后启动；DEB 使用发行版包管理器。桌面环境与会话要求以该版本发行说明为准。

下载页会根据浏览器能提供的系统与芯片信息推荐安装包；也可手动选择平台、架构和格式，包括为另一台电脑下载。无法识别时请手动选择。

在下载页展开 SHA-256，用系统的文件校验工具计算完整本地文件的 SHA-256 并逐字比较，同时核对文件名、版本和 Build。摘要不同就不要安装该文件。

标为准备中的平台尚无公开安装器。校验和与实际签名状态以该 Release 为准；文件校验和不能代替系统代码签名。

通过 Homebrew 安装已发布的 macOS 包：

```sh
brew install --cask zyravo-store/mivra/mivra
```

[开始使用](Getting-Started-zh-CN) · [故障排查](Troubleshooting-zh-CN)
