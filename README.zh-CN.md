<p align="center">
  <img src="assets/logo.png" width=100 />
</p>
<p align="center">
  <a href="README.md">English</a> | <strong>中文</strong>
</p>
<p align="center">
  <a href="https://docotranslate.com"><img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-docotranslate.com-brightgreen?logo=Safari" alt="Website" /></a>
  <a href="https://apps.apple.com/cn/app/id6758205667"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Mac%20App%20Store-blue?logo=Apple" alt="Mac App Store" /></a>
</p>

# Doco Translate

Doco Translate 是一款 macOS 平台的 **PDF翻译** 应用，保留文档排版，保护文件隐私，提供专业的翻译体验。

主要特性：

- **智能排版保留**：智能分析 PDF 文档中的段落、表格、图片和公式，翻译后完美保持原始格式
- **隐私安全保护**：文档解析和分析完全在本地设备上进行，无需上传到第三方服务器，配合本地LLM模型，实现端到端的翻译体验
- **双语对照阅读**：支持原文与译文并排显示，便于对比和理解内容
- **扫描文档翻译**：专业 OCR 引擎，轻松翻译扫描件PDF文档
- **交互式编辑**：在文档翻译视图中直接编辑文本和图片，优化翻译结果
- **灵活导出分享**：支持导出为 PDF、图片、Markdown或纯文本文件，便于分享文档

支持的服务：

- **云端翻译服务**：Google 翻译、Microsoft 翻译、Yandex 翻译
- **AI 模型提供商**：OpenAI、Claude、Gemini、DeepSeek、智谱 AI、Kimi、MiniMax、Xiaomi MiMo、SiliconFlow、OpenRouter
- **本地/自托管**：Ollama、LM Studio
- **自定义服务**：任何兼容 OpenAI / Anthropic API 的 LLM 服务

<p>
  <img src="assets/screenshot.jpg" />
</p>

## 安装

[![Download on the Mac App Store](assets/appstore-mac-download.svg)](https://apps.apple.com/cn/app/id6758205667)

> 需要 macOS 15 或更高版本

## 使用场景

| 场景 | 描述 |
| :---: | :--- |
| **学术研究** | 快速翻译期刊、会议论文和学位论文，保留公式、图表和引用，高效进行文献综述 |
| **双语书籍制作** | 创建原文与译文完美对齐的双语版本，适合语言学习和平行阅读出版物 |
| **商业与法律** | 翻译合同、财务报告和合规文档，保持准确排版，本地处理确保敏感文件安全 |
| **技术文档** | 精确处理 API 参考、用户手册和工程规范，跨语言保留图表和技术术语 |

## 核心功能

### 快速翻译

内置翻译服务，即开即用，快速翻译PDF文档

<p>
  <img src="assets/quick-translate.gif" width=600 />
</p>

### AI大模型翻译

接入云端/本地AI大模型，输出高质量翻译结果

<p>
  <img src="assets/llm-translate.gif" width=600 />
</p>

### 流式重排视图

切换左右对照/流式重排视图，提供高效的阅读体验

<p>
  <img src="assets/reflow-view.gif" width=600 />
</p>

### 服务/AI模型集成

提供多种翻译服务和AI模型选择，满足不同需求

<p>
  <img src="assets/service-integration.gif" width=600 />
</p>

### 实时编辑

在译文中直接编辑文本和图片，优化翻译结果

<p>
  <img src="assets/realtime-edit.gif" width=600 />
</p>

## 服务集成

### 内置翻译服务

| 服务商 | 说明 |
| :---: | :--- |
| Google 翻译 | Google 提供的翻译服务，翻译速度快 |
| Microsoft 翻译 | Microsoft 提供的翻译服务，翻译质量高 |
| Yandex 翻译 | Yandex 提供的翻译服务，适合俄语翻译 |

### AI 模型提供商

| 服务商 | 说明 |
| :---: | :--- |
| OpenAI | GPT 系列模型 |
| Claude | Anthropic 的 Claude 模型 |
| Gemini | Google 的 Gemini 模型 |
| DeepSeek | DeepSeek 系列模型 |
| 智谱 AI | GLM 系列模型 |
| Kimi | Moonshot AI 的 Kimi 模型 |
| MiniMax | MiniMax 系列模型 |
| Xiaomi MiMo | 小米 MiMo 模型 |
| SiliconFlow | 硅基流动平台 |
| OpenRouter | 多模型路由平台 |

### 本地/自托管

| 服务商 | 说明 |
| :---: | :--- |
| Ollama | 本地运行开源 LLM |
| LM Studio | 本地 LLM 桌面客户端 |

### 自定义服务

任何兼容 OpenAI / Anthropic API 的 LLM 服务都可以添加到 Doco Translate 中。

## 为什么选择 Doco Translate？

1. **原生性能体验**：基于 SwiftUI 构建，针对 macOS 深度优化，动画流畅、响应迅速
2. **专业排版保留**：不同于普通翻译工具，Doco Translate 能够完美保留原始文档的排版格式
3. **隐私优先**：所有文档处理都在本地完成，您的文件永远不会离开您的设备
4. **多服务集成**：支持多种 AI 模型和翻译服务，满足不同需求
5. **本地 LLM 支持**：支持 Ollama 和 LM Studio 等本地部署方案，完全离线使用
6. **双语对照**：提供原文与译文并排显示，便于学习和理解

## 系统要求

- macOS 15 或更高版本
- 支持 Apple Silicon 和 Intel 处理器

## 相关链接

- [官方网站](https://docotranslate.com)
- [Mac App Store](https://apps.apple.com/cn/app/id6758205667)
- [联系我们](https://docotranslate.com/contact)

## 许可证

Copyright © 2026 Doco Translate. All Rights Reserved.
