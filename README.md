# 赛博粒子交互 · 创意项目集

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00C7B7?logo=three.js&logoColor=white)](https://yid83136-design.github.io/particle-interactions/)

基于 **Three.js + MediaPipe** 的粒子特效与互动创意网页合集。

## 包含项目

| 文件 | 说明 |
|------|------|
| `粒子幻境-v2.html` | 3D 粒子手势交互系统 v3.0（赛博朋克战术终端） |
| `粒子幻境.html` | 3D 粒子手势交互系统 v2.1（双指旋钮操控版） |
| `粒子幻境1.html` | 3D 粒子手势交互系统 v2.1（Cyber HUD 版） |
| `圣诞树.html` | 粒子节日幻境（视觉柔和汉化版） |
| `圣诞树+新春（支持修改文字）.html` | 节日祝福粒子树（文字可定制） |
| `大通灵阵.html` | 圣金粒子法阵（终极复合加粗版） |
| `ai-tarot/` | AI 塔罗星阵（3D 塔罗 + DeepSeek AI 解读，基于开源模板改造） |

## 运行方式

大部分页面为**纯前端单文件**，直接用浏览器打开 HTML 即可（支持摄像头手势交互的版本需授予摄像头权限，建议通过本地服务器访问）。

AI 塔罗需要后端代理：

```bash
cd ai-tarot/ai-tarot-oracle-master
export DEEPSEEK_API_KEY=你的key
npm install && npm start   # 或 node server.js
```

## 安全说明

- DeepSeek API Key 通过环境变量 `DEEPSEEK_API_KEY` 读取，仓库不包含任何密钥文件（`.env` 已被 `.gitignore` 排除）

---

## 🌐 English Summary

**`particle-interactions`** is an interactive WebGL creative coding showcase built with **Three.js** and **MediaPipe Hand Tracking**:
- **3D Gesture Particle Realms (`v2.1` – `v3.0`)**: Real-time webcam hand-gesture particle manipulation with Cyberpunk HUD & dual-finger rotary controls.
- **Customizable Festive Particle Trees & Sacred Geometry Arrays**: Single-file zero-build HTML experiences ready to run in any modern browser.
- **AI Tarot Star Array (`ai-tarot/`)**: 3D interactive Tarot card spread paired with DeepSeek AI interpretation via an environment-variable configured proxy.
- **Live Gallery**: https://yid83136-design.github.io/particle-interactions/
