# AIGODLIKE-ComfyUI-Translation

[![RunningHub China](https://img.shields.io/badge/RunningHub-China-2F80ED)](https://www.runninghub.cn/?inviteCode=rh-v1367)
[![RunningHub International](https://img.shields.io/badge/RunningHub-International-7B61FF)](https://www.runninghub.ai/?inviteCode=rh-v1367)
[![English](https://img.shields.io/badge/Language-English-2563EB)](./README.md)
[![简体中文](https://img.shields.io/badge/Language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-EF4444)](./README_CN.md)

![License](https://img.shields.io/badge/License-Apache%202.0-green)

Multilingual translation for [ComfyUI](https://github.com/comfyanonymous/ComfyUI) menus, search, context menus, and node titles. This RunningHub distribution is based on [AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION).

On RunningHub, the workflow editor language button depends on this plugin: it toggles `AGL.Locale` (`zh-CN` / `en-US`) and applies node UI translations.

## ✨ Features

- Translate ComfyUI menus, node categories, and node titles
- One-click switch between English and the current language (`#swlocale-button`)
- Built-in packs for Simplified Chinese, Traditional Chinese, Japanese, Korean, and Russian
- JSON packs for many third-party custom nodes
- Language packs can be extended by adding a locale folder

## 🛠️ Installation

This repository is a ComfyUI custom node. Clone it into `custom_nodes`:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/RH-RunningHub/AIGODLIKE-ComfyUI-Translation.git
```

Restart ComfyUI after installation. No extra Python packages are required beyond a normal ComfyUI environment.

## 📦 Model Download & Installation

This plugin is a translation pack only. It does not download or load model weights.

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

No files need to be placed under `ComfyUI/models/`.

## 🚀 Usage

1. Install the plugin and restart ComfyUI.
2. Open Settings and choose **AGLTranslation language**.
3. Use the locale switch button (legacy menu `#swlocale-button`, or the RunningHub toolbar language icon) to toggle `zh-CN` and `en-US`.
4. Switching language reloads translations. Custom node titles you typed yourself may be replaced by the pack names.

## 📝 Node Reference

This plugin does not register generation nodes. It exposes:

- Frontend translation for menus, categories, and node titles
- HTTP endpoint `/agl/get_translation` used by the frontend to load locale JSON

Supported UI languages:

| Area | zh-CN | zh-TW | en-US | ja-JP | ko-KR | ru-RU |
|------|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| Menu | Yes | Yes | Yes | Yes | Yes | Yes |
| Node category | Yes | Yes | Yes | Yes | Yes | Yes |
| Nodes | Yes | Yes | Yes | Yes | Yes | Yes |

## 📄 License

This RunningHub distribution is released under the Apache License 2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE). The original project did not publish a license file.

## 🔗 Links

[![RunningHub China](https://img.shields.io/badge/RunningHub-China-2F80ED)](https://www.runninghub.cn/?inviteCode=rh-v1367)
[![RunningHub International](https://img.shields.io/badge/RunningHub-International-7B61FF)](https://www.runninghub.ai/?inviteCode=rh-v1367)

- [Original Project](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION)
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [Native ComfyUI i18n](https://blog.comfy.org/p/native-localization-support-i18n)

## 🙏 Acknowledgements

This project is based on [AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION), created by AIGODLIKE and community translators.
