---
name: SmartSub 妙幕字幕工作站
description: |
  基于 SmartSub (妙幕) 的一站式字幕处理技能：语音识别引擎选型、字幕翻译配置、
  校对润色、视频烧录封装全流程指导。覆盖 whisper.cpp / faster-whisper / FunASR /
  Qwen3-ASR / FireRedASR 六大 ASR 引擎及 17+ 翻译服务商。
---

# SmartSub 妙幕 — 桌面字幕工作站技能

> 来源仓库: https://github.com/buxuku/SmartSub
> 发现渠道: https://www.v2ex.com/t/1043476

## 定位

SmartSub（妙幕）是一个本地优先的桌面字幕工具，内置 6 种 ASR 引擎与 17+ 翻译
服务商，覆盖音视频转写、翻译、校对、字幕烧录封装全流程。本技能将 SmartSub
的完整工作流封装为可对话的指导流程，帮助用户完成从素材准备到成品输出的每一步。

## 用户任务

用户通常带着以下任务找到本技能：

- 批量视频/音频转字幕（选哪个 ASR 引擎、怎么配 GPU 加速）
- 字幕翻译（选翻译服务、配双语字幕、处理术语）
- 字幕校对润色（逐句对齐视频、AI 润色、繁简转换）
- 视频烧录/封装（硬字幕烧录 vs 软字幕封装、样式调整）
- 安装部署（平台选择、GPU 驱动、模型下载）

## ASR 引擎选型指南

| 引擎 | 适用场景 | 关键特点 |
|------|---------|---------|
| whisper.cpp | 通用多语种，默认首选 | GGML 量化模型，GPU 加速 |
| faster-whisper | 追求速度的批量任务 | CTranslate2 加速，HuggingFace 模型 |
| FunASR | 中文为主（含粤语日韩） | SenseVoice/Paraformer，sherpa-onnx |
| Qwen3-ASR | 阿里系语音识别 | qwen3-asr-0.6b 模型 |
| FireRedASR | 中英文高精度 | 专项优化 |
| 本地 Whisper CLI | 已有 whisper 环境 | 调用系统已安装的兼容命令 |

## 翻译服务配置

支持 17+ 翻译服务商：百度、火山引擎、阿里云、腾讯、讯飞、小牛、Google、
DeepLX、Ollama（本地模型）、DeepSeek、Gemini、通义千问、硅基流动、
Azure OpenAI、DeerAPI，及兼容 OpenAI 风格的自定义 API。

- 可输出双语字幕（原文 + 译文）
- 每个翻译服务可独立配置参数，无需改代码

## GPU 加速配置

- NVIDIA CUDA: 11.8.0 ~ 13.0.2
- AMD/Intel Vulkan: Windows/Linux
- Apple Core ML/Metal: Apple Silicon
- 加速失败自动降级 CPU

## 字幕烧录与封装

- 硬字幕烧录：永久叠加到视频画面
- 软字幕封装：流拷贝方式添加可切换字幕轨
- 样式控制：字体、大小、颜色、描边、阴影、九宫格定位、预设样式
- 实时所见即所得预览

## 工作流程

1. 根据操作系统和芯片架构下载对应安装包
2. 首次启动完成语音模型下载
3. 配置翻译服务（可选）
4. 导入音视频或字幕文件，配置参数（源语言/目标语言、引擎、模型）
5. 批量处理任务（可调并发数）
6. 校对润色（逐句视频对齐、AI 润色）
7. 烧录/封装输出成品

## 输出

根据用户的具体任务，给出 SmartSub 的操作指导，包括：
- 引擎/模型/翻译服务的选型建议
- 具体配置步骤和参数推荐
- 常见问题排查（GPU 加速、模型下载、格式兼容）
- 批量处理和质量优化技巧
