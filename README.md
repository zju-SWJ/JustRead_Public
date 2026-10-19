# 轻文献（JustRead）

macOS 本地文献管理与阅读应用。

[下载 DMG](https://github.com/zju-SWJ/JustRead_Public/releases/latest) · [Chrome 导入插件](https://github.com/zju-SWJ/JustRead_Public/raw/refs/heads/main/JustReadChromeExtension.zip) · [更新记录](https://github.com/zju-SWJ/JustRead_Public/releases) · [问题反馈](https://github.com/zju-SWJ/JustRead_Public/issues)

## 功能

- **导入与整理**：本地 PDF、文件夹、arXiv 和网页导入；分类、标签与阅读状态管理。
- **阅读**：PDF 标注、多标签切换、原文与译文对照、术语悬停释义。
- **笔记**：论文笔记与独立 Markdown 笔记，支持公式、表格和图片。
- **检索与关联**：搜索文献信息、笔记和 PDF 正文，以图谱查看论文关系。
- **AI 辅助**：自配模型服务生成论文分析与推荐；通过 MCP 连接外部 AI 客户端。

## 安装

需要 **macOS 14+**。从 [Releases](https://github.com/zju-SWJ/JustRead_Public/releases/latest) 下载 `JustRead.dmg`，将轻文献拖入“应用程序”。首次启动时选择文献库文件夹。

## Chrome 插件

1. 下载并解压插件。
2. 打开 `chrome://extensions`，开启“开发者模式”。
3. 点击“加载已解压的扩展程序”，选择包含 `manifest.json` 的 `JustReadChromeExtension` 文件夹。

在论文页面或 PDF 页面点击“导入到轻文献”，即可发送当前链接到应用。
