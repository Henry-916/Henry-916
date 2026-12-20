# Henry916

计算机专业在读，围绕日常开发与效率场景折腾桌面工具、浏览器扩展与 AI 实用工具。

<p>
  <img src="https://img.shields.io/badge/HZAU-Computer%20Science-18181b?style=flat-square" alt="HZAU Computer Science" />
  <img src="https://img.shields.io/badge/location-Wuhan-18181b?style=flat-square" alt="Wuhan" />
  <a href="mailto:2470184625@qq.com"><img src="https://img.shields.io/badge/email-2470184625%40qq.com-18181b?style=flat-square" alt="Email" /></a>
</p>

## 开源作品

<table>
<tr>
<td width="88" align="center" valign="middle">
  <a href="https://github.com/Henry-916/T3-like-UsageBoard"><img src="https://raw.githubusercontent.com/Henry-916/T3-like-UsageBoard/main/resources/logo.svg" width="48" height="48" alt="T3-like UsageBoard Logo" /></a>
</td>
<td width="100%" valign="top">

### [T3-like UsageBoard](https://github.com/Henry-916/T3-like-UsageBoard)

<p>
  <a href="https://github.com/Henry-916/T3-like-UsageBoard/releases/latest"><img src="https://img.shields.io/github/v/release/Henry-916/T3-like-UsageBoard?style=flat-square&color=18181b" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-18181b?style=flat-square" alt="Windows x64" />
  <img src="https://img.shields.io/badge/license-MIT-18181b?style=flat-square" alt="MIT License" />
</p>

独立的 Windows 桌面 AI 用量与多账号实时额度看板，支持 Codex、Claude Code、OpenCode 与 Antigravity。

- **托盘常驻与多账号切号**：左键托盘弹出紧凑实时额度小面板，支持多账号加密快照安全切号、匀速消耗刻度与重置倒计时
- **签名插件与渠道计价**：通过 Ed25519 独立签名规则库按需安装第三方余额/代金券插件（DeepSeek、阿里云等），支持 USD / CNY 与峰谷单价

[使用文档](https://github.com/Henry-916/T3-like-UsageBoard#readme) · [下载版本](https://github.com/Henry-916/T3-like-UsageBoard/releases/latest) · `Electron` `React` `TypeScript` `Tailwind CSS`

</td>
</tr>
</table>

<table>
<tr>
<td width="88" align="center" valign="middle">
  <a href="https://github.com/Henry-916/bilib"><img src="https://raw.githubusercontent.com/Henry-916/bilib/main/src/public/icon/128.png" width="48" height="48" alt="Bilib Logo" /></a>
</td>
<td width="100%" valign="top">

### [Bilib](https://github.com/Henry-916/bilib)

<p>
  <img src="https://img.shields.io/badge/platform-Chrome%20MV3-18181b?style=flat-square" alt="Chrome MV3" />
  <img src="https://img.shields.io/badge/sites-Bilibili%20%C2%B7%20YouTube-18181b?style=flat-square" alt="Bilibili and YouTube" />
  <img src="https://img.shields.io/badge/api-OpenAI%20BYOK-18181b?style=flat-square" alt="OpenAI BYOK" />
</p>

面向 Bilibili 与 YouTube 的 Chrome MV3 视频 AI 助手，提供字幕提取、章节拆解与时间轴问答。

- **多源字幕提取**：内置 B 站与 YouTube 字幕解析，支持自定义站点的原生 `<track>` 字幕轨道与网络请求嗅探回退
- **BYOK 协议兼容**：直接对接任意 OpenAI `chat/completions` 接口（OpenAI、DeepSeek、Groq 或自建模型网关）与本地检索问答

[使用文档](https://github.com/Henry-916/bilib#readme) · [源码目录](https://github.com/Henry-916/bilib/tree/main/src) · `Chrome MV3` `WXT` `React` `TypeScript`

</td>
</tr>
</table>

<table>
<tr>
<td width="88" align="center" valign="middle">
  <a href="https://github.com/Henry-916/DeskCal"><img src="https://raw.githubusercontent.com/Henry-916/DeskCal/main/assets/deskcal-icon.png" width="52" height="52" alt="DeskCal Logo" /></a>
</td>
<td width="100%" valign="top">

### [DeskCal](https://github.com/Henry-916/DeskCal)

<p>
  <a href="https://github.com/Henry-916/DeskCal/releases/latest"><img src="https://img.shields.io/github/v/release/Henry-916/DeskCal?style=flat-square&color=18181b" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/platform-Windows-18181b?style=flat-square" alt="Windows" />
  <img src="https://img.shields.io/badge/license-MIT-18181b?style=flat-square" alt="MIT License" />
</p>

本地优先的 Windows 桌面日历，常驻桌面管理日程，专注离线可用与系统级可靠提醒。

- **完整中国日历**：内置农历（含闰月）、传统节日、二十四节气与法定放假调休「休」「班」角标，全部离线可用且支持单项开关
- **周月视图与补提醒**：支持周/月双视图拖拽改期与撤销、灵活重复日程规则，以及电脑休眠唤醒后自动补发错过的系统通知提醒

[使用文档](https://github.com/Henry-916/DeskCal#readme) · [下载版本](https://github.com/Henry-916/DeskCal/releases/latest) · `Electron` `JavaScript` `Windows`

</td>
</tr>
</table>

## 古法编程

> 以下为学 C++ 阶段纯手工逐行手搓、零 AI 含量的早期桌面实战纪念。

- **[TeachingManager](https://github.com/Henry-916/TeachingManager)**：多角色教务与选课管理系统，支持学生、教师、管理员分级权限与 SQL 执行。  
  `C++` `Qt` `MySQL`
- **[NezhaMusic](https://github.com/Henry-916/NezhaMusic)**：第一个 C++ 桌面应用实战项目，用 Qt 手搓的本地音乐播放器。  
  `C++` `Qt`

## 技术栈

- **常用栈**：TypeScript · Python · JavaScript · React · Electron · Tailwind CSS · Vite · Git
- **基础与桌面**：C++ · Qt · MySQL · SQLite · Chrome MV3（WXT）
