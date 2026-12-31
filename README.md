# 文隐脱敏（Wenyin）

**文隐脱敏（wenyintuomin.cn）** 是运行在个人电脑本地的离线文档脱敏桌面软件，支持 macOS（Apple Silicon）与 Windows 64 位。它把敏感信息换成统一代号方便给 AI 审稿后一键换回真名，或永久涂黑后发给外部，文件全程不出本机。

- **官网**：https://wenyintuomin.cn
- **官方下载**：https://wenyintuomin.cn/download/
- **GitHub Releases（备用下载）**：https://github.com/JiangZhihao123/wenyin/releases/latest
- **运营主体**：上海一场汇网络科技有限公司

---

## 为什么需要本地离线脱敏

在日常用 AI 改合同或对外发文件时，常见做法往往存在两个漏洞：

1. **给 AI 审合同前怕泄密，人工改代号又难换回来**
   直接把真实合同粘贴给外部 AI 工具，可能违反客户保密义务；手工查找替换又容易漏掉公司简称、页眉页脚和批注，AI 改完后还得逐行人工填回真名。文隐脱敏在同一项目内自动保持代号一致（如 `[机构A]`、`[机构A简称]`、`[自然人A]`、`[金额A]`），还原对照表加密留在自己电脑里，AI 改完稿件后导回即可一键换回真实信息。
2. **对外发件只盖一层黑框，别人能直接复制底字**
   普通 PDF 工具画上去的黑色矩形只是浮动遮罩，收件人一拖选就能复制底下的文字，扫描件里的红章和手写签名也容易漏遮。文隐脱敏在对外发送模式下直接抹除底层文字与图片像素，同时清掉 Word、Excel、PPT 和 PDF 中的隐藏批注、修订记录与作者属性。

---

## 适用人群与常见场景

| 角色 | 常见文档类型 | 常用方式 |
| --- | --- | --- |
| 律师 / 企业法务 | 股权协议、并购合同、尽调意见书、诉讼材料 | 换成统一代号后交给 DeepSeek / Claude / ChatGPT 审条款，改完一键还原真名；或签章页永久涂黑后外发 |
| 财务 / 审计人员 | 财务报表、科目台账、带公式 Excel 明细表 | 脱敏客户名、银行账号与金额，保留原有表头与公式结构，排查隐藏工作表和批注 |
| 投行 / 咨询顾问 | 行业报告、项目标书、长篇 PDF 年报与方案 | 跨多份文件统一主体代号，保留排版用于内部复用或模板沉淀 |
| 企业行政 / 人事与业务部门 | 薪酬表、报价单、供应商合同、客户资料外发 | 对外发送前抹除敏感字和隐藏信息，避免附带旧客户记录或作者信息 |

直接支持的格式：Word（`.docx`）、Excel（`.xlsx`）、PPT（`.pptx`）、普通 PDF、扫描件 PDF、图片（`.jpg` / `.png`）、纯文本（`.txt` / `.md` / `.csv`）及邮件（`.eml` / `.rtf`）。旧版格式（`.doc`、`.xls`、`.ppt`、`.wps`）建议先另存为新版格式再导入。

---

## 实测数据与对比要点

以下为常规办公电脑（无独立显卡）上的实测结果：

- **安装包体积轻巧**：macOS 版约 **47.2 MB**，Windows 64 位版约 **31.0 MB**。
- **冷启动速度**：双击打开工作台约 **1.68 秒**，无需配置运行环境，不依赖独立显卡。
- **百页文档处理**：124 页报告从导入、识别到导出实测 **51.9 秒**完成。
- **超长年报内存占用**：331 页年报端到端处理约 **8.3 分钟**，峰值内存 **0.71 GB**，普通 16 GB 办公本可稳定运行。
- **原始文件零改动**：源文档严格只读，改动字节数为 **0**，脱敏结果一律另存为新文件。
- **首次联网准备，之后断网可用**：首次打开软件会自动下载本地脱敏引擎（约 700 MB，仅首次一次）。准备完成后，打开文档、识别、涂黑、导出与还原全部在本机离线完成，不上传任何文档正文、文件名或对照表。

### 如何自行验证真的离线且无底字残留

不需要轻信宣传，可以按以下四步自己验证：

1. 准备一份不含真实客户资料的测试合同，在正文、批注、作者属性和表格中分别写入不同的测试词，并记录原文件大小与内容。
2. 安装软件并完成首次本地脱敏引擎准备后，**拔掉网线或关闭 Wi-Fi**（也可配合系统防火墙或抓包工具监控进程出站连接）。
3. 在断网状态下完成导入、识别、导出和还原，确认全程正常执行且无业务数据外联。
4. 用另一个阅读器打开导出的 PDF 试着拖选复制，或把导出的 `.docx` / `.xlsx` 改后缀解压检查底层文本与属性，同时确认原文件未被修改。

---

## 版本、下载与免费体验

- **当前版本**：`v1.0.6`（支持 macOS 13+ Apple Silicon M1–M4 与 Windows 10/11 64 位，暂不支持 Intel 芯片 Mac）
- **下载入口**：
  - 国内推荐通过官网高速下载：[https://wenyintuomin.cn/download/](https://wenyintuomin.cn/download/)
  - 备用入口：[GitHub Releases](https://github.com/JiangZhihao123/wenyin/releases/latest)
- **免费体验**：无需注册账号，下载装好就能直接试，包含 **3 次完整无水印导出**（手动单文件核对还原不占导出次数）。
- **正式版授权（一次买断、永久使用）**：
  - **个人专业版**：**¥699** 永久买断（1 码 2 机，每年支持自助换绑 2 次，含首年免费更新）。
  - **团队版（5–49 席）**：**¥599–¥499 / 席**永久买断，每席 1 码 2 机，支持网页端名额管理台与团队共用敏感词表。
  - **企业版（50 席起步）**：50 席 **¥29,800**、100 席 **¥49,800**，支持统一席位管理、批量安装协助与对公合同。
  - 个人版与团队版支持**支付宝**直购，团队版与企业版支持对公转账，全版本均可开具增值税专用发票。首年免费更新到期后不续购，当前版本仍可一直正常使用。

---

## 常见问题（FAQ）

### 1. 文隐脱敏真的可以断网使用吗？会不会偷偷上传文件？
可以断网使用。首次打开软件时需要联网自动下载本地脱敏引擎（约 700 MB，仅首次一次）。准备完成后，文档导入、敏感信息识别、导出新文件和还原真名全部在本地电脑完成，不上传文档正文、文件名或还原对照表。软件联网仅用于首次下载脱敏引擎、授权激活、设备换绑与检查更新。

### 2. 给 DeepSeek、Claude 或 ChatGPT 改完合同，怎么一键换回真名？
导出时选择「给 AI 改稿（可换回真名）」，软件会把公司全称、简称、人名、金额和账号替换成统一代号，还原对照表加密存在你自己的电脑里。你手动把脱敏后的文档发给外部 AI，拿到修改稿后导回文隐的同一个项目，核对改动提示，点一下就能换回真实信息。软件本身不会替你把文件发给任何外部 AI。

### 3. 免费下载后能试到什么程度？需要注册账号吗？
不需要注册账号，安装后直接试用。免费版包含 3 次完整无水印导出；超出 3 次后，仅纯文本（`.txt` / `.md`）可带评估标识导出，其他格式需激活。手动单文件核对还原可直接体验，不消耗导出次数。

### 4. 扫描件 PDF 里的红章和手写签名能涂干净吗？
可以。针对扫描件和签章页，文隐会直接抹除对应区域的底层文字与图片像素并重新生成页面，同时清理隐藏批注和旧记录，收件人无法通过拖选或删框还原底字。碰到特别模糊或倾斜的印章，也可以在界面上直接画框补遮。

### 5. 一次买断后，满一年不买更新服务还能继续用吗？换电脑怎么办？
能一直用。所有版本都是一次买断永久使用，含首年免费更新；一年后不买年度更新服务，已安装版本照常使用，不会锁功能。个人版 1 个激活码可同时绑定 2 台电脑，每年支持免费自助换绑 2 次；团队版管理员可在网页台一键收回离职或旧设备名额。

### 6. 普通办公笔记本能跑得动吗？需要显卡吗？
不需要独立显卡，普通办公电脑即可运行。日常处理合同与报告 8 GB 内存就够用；如果经常处理几百页长 PDF 或批量文件夹，建议 16 GB 内存和 2 GB 以上可用硬盘空间。

> 使用提醒：本地脱敏能大幅降低手工排查漏遮的风险，但不能替代人工复核。重要文件正式外发前，建议由经办人结合处理记录再核对一遍。

---

## 联系与支持

- 官网与帮助文档：https://wenyintuomin.cn/docs/
- 采购与企业评估：`sales@wenyintuomin.cn`
- 技术与售后支持：`support@wenyintuomin.cn`
- 安全问题反馈：`security@wenyintuomin.cn`

---

## English Summary

**Wenyin (文隐脱敏, [wenyintuomin.cn](https://wenyintuomin.cn))** is a local offline document redaction desktop application for **macOS (Apple Silicon M1–M4)** and **Windows 10/11 (64-bit)**. It replaces sensitive entities across Word, Excel, PowerPoint, PDF, scanned documents, and images with consistent placeholders for safe AI review with one-click restoration, or permanently removes underlying text, red seals, signatures, comments, and metadata for external sharing.

- **Lightweight installers**: ~47.2 MB on macOS, ~31.0 MB on Windows. On first launch it downloads the local redaction engine (~700 MB once); all subsequent document processing runs completely offline with zero changes to original files.
- **Measured performance**: 1.68s cold start, 51.9s end-to-end for a 124-page report, and 0.71 GB peak RAM on a 331-page annual report on standard CPU laptops.
- **Trial & perpetual licensing**: No account required; includes 3 watermark-free exports for free. Perpetual licenses start at CNY 699 (Personal, 2 devices) with Team and Enterprise options available.
- **Official website**: https://wenyintuomin.cn | **Downloads**: https://wenyintuomin.cn/download/
