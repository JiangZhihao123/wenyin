# 文隐脱敏（Wenyin）

**先脱敏，再交给 AI。** 面向个人与专业团队的本地离线文档脱敏与一键还原桌面工具，支持 macOS（Apple Silicon）与 Windows 10/11（64 位）。

在把合同、协议、报价单、人事材料或客户资料发给外部 AI 前，先用文隐脱敏在本地自动识别敏感人名、公司名、联系方式、证件号及商业信息，替换为统一代号并保留原有排版；AI 改稿完成后，在本地一键还原为真实信息。

- **官网**：https://wenyintuomin.cn
- **官方高速下载**：https://wenyintuomin.cn/download/
- **GitHub Release（备用下载）**：https://github.com/JiangZhihao123/wenyin/releases/tag/v1.0.0

## 主要特点

- **全本地离线运行**：无需联网、无需注册账号，识别、替换、还原与验证均在本机完成，原始文件只读不覆盖。
- **同项目代号统一与一键还原**：同一项目内跨文档保持代号一致，AI 改稿回传后可一键还原为真实信息。
- **导出前隐私清理**：导出时自动清零隐藏元数据与批注，降低外发泄露风险。
- **双平台原生安装包**：支持 macOS Apple Silicon（M1–M4，已签名并通过 Apple 公证）与 Windows 10/11（64 位）。

## 下载与校验（`v1.0.0`，2026-12-24）

国内用户建议优先通过官网高速下载；GitHub Release 作为备用下载入口。

| 平台 | 安装包 | 大小 | 官方高速下载 | GitHub 备用下载 | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| macOS（Apple Silicon M1–M4） | `WenyinTuomin-1.0.0-arm64.dmg` | 655 MB（686,562,640 字节） | [官网下载](https://wenyintuomin.cn/download/) | [GitHub 下载](https://github.com/JiangZhihao123/wenyin/releases/download/v1.0.0/WenyinTuomin-1.0.0-arm64.dmg) | `d89d69ad02cc02fc889d8bb5a2c180b111dc80e0815bf5e7c4a25d1c4c9a71e9` |
| Windows 10/11（64 位） | `WenyinTuomin-1.0.0-x64-zh-CN.msi` | 643 MB（673,783,808 字节） | [官网下载](https://wenyintuomin.cn/download/) | [GitHub 下载](https://github.com/JiangZhihao123/wenyin/releases/download/v1.0.0/WenyinTuomin-1.0.0-x64-zh-CN.msi) | `ca9dde65eb98efcb1b04cd6efc6ddf23861a4fb38b47ebc1fdf41f33a1f3caaf` |

校验清单：[`SHA256SUMS-1.0.0.txt`](https://github.com/JiangZhihao123/wenyin/releases/download/v1.0.0/SHA256SUMS-1.0.0.txt)

下载后可在终端校验文件完整性：

- macOS：`shasum -a 256 WenyinTuomin-1.0.0-arm64.dmg`
- Windows（PowerShell）：`Get-FileHash WenyinTuomin-1.0.0-x64-zh-CN.msi -Algorithm SHA256`

> 提示：本地脱敏有助于降低信息外发风险，但不能替代人工复核。外发前请自行检查脱敏结果。

---

## English Summary

**Wenyin** is an offline desktop document redaction and restoration tool for **macOS (Apple Silicon M1–M4, Developer ID signed and notarized)** and **Windows 10/11 (x64)**. All processing runs locally without accounts or cloud uploads, keeping placeholder codes consistent across a project so AI-edited files can be restored in one click, while stripping hidden metadata and comments on export.

- Official Website: https://wenyintuomin.cn
- Download Page: https://wenyintuomin.cn/download/
- GitHub Releases: https://github.com/JiangZhihao123/wenyin/releases/tag/v1.0.0
