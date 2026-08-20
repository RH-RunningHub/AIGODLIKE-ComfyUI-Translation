# AIGODLIKE-ComfyUI-Translation

[![RunningHub China](https://img.shields.io/badge/RunningHub-China-2F80ED)](https://www.runninghub.cn/?inviteCode=rh-v1367)
[![RunningHub International](https://img.shields.io/badge/RunningHub-International-7B61FF)](https://www.runninghub.ai/?inviteCode=rh-v1367)
[![English](https://img.shields.io/badge/Language-English-2563EB)](./README.md)
[![简体中文](https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-EF4444)](./README_CN.md)

![License](https://img.shields.io/badge/License-Apache%202.0-green)

为 [ComfyUI](https://github.com/comfyanonymous/ComfyUI) 提供菜单、搜索、右键菜单和节点标题的多语言翻译。本仓库是 RunningHub 发行版，基于 [AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION)。

在 RunningHub 工作流编辑器里，顶栏中英文切换按钮依赖本插件：它会切换 `AGL.Locale`（`zh-CN` / `en-US`）并应用节点界面翻译。

## ✨ 功能特点

- 翻译 ComfyUI 菜单、节点分类和节点标题
- 一键在英文和当前语言之间切换（`#swlocale-button`）
- 内置简体中文、繁体中文、日语、韩语、俄语词条
- 覆盖大量第三方自定义节点的 JSON 翻译
- 可通过新增语言目录扩展词条

## 🛠️ 安装指南

本仓库是 ComfyUI 自定义节点，克隆到 `custom_nodes` 即可：

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/RH-RunningHub/AIGODLIKE-ComfyUI-Translation.git
```

安装后重启 ComfyUI。除 ComfyUI 本身环境外，不需要额外 Python 依赖。

## 📦 模型下载与安装

本插件只提供翻译词条，不下载、不加载任何模型权重。

```
ComfyUI/
└── custom_nodes/
    └── AIGODLIKE-ComfyUI-Translation/
        ├── zh-CN/
        ├── zh-TW/
        ├── ja-JP/
        ├── ko-KR/
        └── ru-RU/
```

不需要把文件放到 `ComfyUI/models/`。

## 🚀 使用方法

1. 安装插件并重启 ComfyUI。
2. 在设置中选择 **AGLTranslation language**。
3. 用语言切换按钮（旧菜单里的 `#swlocale-button`，或 RunningHub 顶栏语言图标）在 `zh-CN` 和 `en-US` 之间切换。
4. 切换语言后会重新加载翻译。你手动改过的节点标题可能被词条覆盖。

## 📝 节点参考

本插件不注册生成类节点，主要提供：

- 前端菜单、分类、节点标题翻译
- `/agl/get_translation` 接口，供前端拉取语言 JSON

界面语言支持：

| 范围 | zh-CN | zh-TW | en-US | ja-JP | ko-KR | ru-RU |
|------|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 菜单 | 是 | 是 | 是 | 是 | 是 | 是 |
| 节点分类 | 是 | 是 | 是 | 是 | 是 | 是 |
| 节点 | 是 | 是 | 是 | 是 | 是 | 是 |

## 📄 许可证

本 RunningHub 发行版使用 Apache License 2.0，详见 [LICENSE](./LICENSE) 和 [NOTICE](./NOTICE)。原项目未发布许可证文件。

## 🔗 相关链接

[![RunningHub China](https://img.shields.io/badge/RunningHub-China-2F80ED)](https://www.runninghub.cn/?inviteCode=rh-v1367)
[![RunningHub International](https://img.shields.io/badge/RunningHub-International-7B61FF)](https://www.runninghub.ai/?inviteCode=rh-v1367)

- [原项目](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION)
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [ComfyUI 官方 i18n 说明](https://blog.comfy.org/p/native-localization-support-i18n)

## 🙏 致谢

本项目基于 [AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION)，由 AIGODLIKE 与社区翻译者开发。
