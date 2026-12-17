<h1 align="center">Hi, I'm Yang Qile · 杨其乐</h1>

<p align="center">
  <b>Web &amp; Android Developer</b> · Changsha, China<br/>
  Offline-first apps with React · TypeScript · Express · Capacitor
</p>

<p align="center">
  <a href="mailto:yangqiruo@qq.com"><img src="https://img.shields.io/badge/Email-yangqiruo%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Yql4886/jiwei"><img src="https://img.shields.io/badge/Project-积微%20jiwei-0E7C7B?style=flat-square" alt="Featured project"/></a>
  <a href="https://github.com/Yql4886/jiwei/actions/workflows/ci.yml"><img src="https://github.com/Yql4886/jiwei/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
</p>

> 我关注**离线优先**的 Web 与移动端应用：把工程做小、做稳，并用可复现的数字证明它。

## 关于我 · About

- 软件技术专业（大专，2023 届），**3 年社会工作经历**：印刷学徒、酒店包厢服务、安保、手机代工厂 SMT 产线操作工。
- 2026 年上半年在宁乡大地华学习 **AutoCAD 与柜柜拆单**；同年 10 月起独立开发 **积微（jiwei）**，架构、前端、后端、Android 打包与测试全部自己做。
- 两条工作原则：**先量再改**——每个结论都有可复现的数据（[benchmarks](https://github.com/Yql4886/jiwei/blob/main/docs/benchmarks.md)）；**把取舍写下来**——关键设计都留了 ADR（[docs/adr](https://github.com/Yql4886/jiwei/tree/main/docs/adr)）。
- 目前开放 **Web 前端 / 全栈 / 移动端** 全职机会（长沙）。

*Short version (EN): I'm a self-taught developer from Changsha. After three years in printing, hospitality, security and SMT manufacturing, I moved into software in 2026. I now design, build and ship offline-first Web/Android apps — and I document every trade-off with numbers.*

## 精选项目 · Featured project

### 积微 jiwei — 离线优先的个人效率 App

[![Release](https://img.shields.io/github/v/release/Yql4886/jiwei?style=flat-square)](https://github.com/Yql4886/jiwei/releases/latest)
[![CI](https://github.com/Yql4886/jiwei/actions/workflows/ci.yml/badge.svg)](https://github.com/Yql4886/jiwei/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/Yql4886/jiwei?style=flat-square)](https://github.com/Yql4886/jiwei/blob/main/LICENSE)

> 专注计时 · 习惯打卡 · 户外跑步 · 英语备考。Web 与 Android 共用同一套后端；手机端断网可用，数据留在本机。

<p align="center">
  <img src="https://raw.githubusercontent.com/Yql4886/jiwei/main/docs/readme/01-today.png" width="210" alt="今日页"/>
  <img src="https://raw.githubusercontent.com/Yql4886/jiwei/main/docs/readme/02-timer.png" width="210" alt="专注计时"/>
  <img src="https://raw.githubusercontent.com/Yql4886/jiwei/main/docs/readme/04-ielts-score.png" width="210" alt="雅思判分"/>
</p>

| 数字 | 含义 |
| ---: | --- |
| **47** | 个 API handler 在 WebView 内**零改动**复用（自研 Express 兼容层） |
| **102.8 KB** | Web 首屏关键资源（gzip） |
| **140** | 个自动化测试全部通过，纳入 GitHub Actions CI |
| **22** | 项计时状态机断言（不依赖浏览器） |
| **72** | 套雅思真题可判分（18 本） |
| **61 MB** | Android APK（从 123 MB 降下来） |
| **1.30 s** | 真机冷启动首帧（OPPO PDVM00 / Android 11） |

**三条硬骨头**

1. **双形态、一套 API** — 最小 Express 兼容层（Router、`:param`、`req/res`）让 47 个 handler 同时跑在 Node 与 WebView 里；挂载清单只有 `mountApi()` 一处，两端不会漂移。
2. **计时交给时间戳** — `endsAtMs` + `reconcile()` 幂等对账 + 单调时钟 + 精确闹钟：关页面、锁屏、改系统时间，都能按开始时刻正确结算。
3. **1.4 GB 音频不进安装包** — 按册下载、原生解压、staging + rename 原子替换、启动对账；APK 从 123 MB 降到 61 MB。

`React 18` · `TypeScript` · `Vite` · `Express` · `PGlite` · `Capacitor 8` · `Android`

→ **[查看项目仓库](https://github.com/Yql4886/jiwei)** · [实测数据](https://github.com/Yql4886/jiwei/blob/main/docs/benchmarks.md) · [架构决策记录](https://github.com/Yql4886/jiwei/tree/main/docs/adr)

## 技术栈 · Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React%2018-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PGlite-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor%208-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AutoCAD](https://img.shields.io/badge/AutoCAD-E51937?style=flat-square&logo=autodesk&logoColor=white)

## 联系 · Contact

- **Email**：yangqiruo@qq.com
- **GitHub**：[@Yql4886](https://github.com/Yql4886)
- **Featured project**：[积微 jiwei](https://github.com/Yql4886/jiwei)
