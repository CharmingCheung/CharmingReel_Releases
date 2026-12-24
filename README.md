<div align="center">
<a href="https://charmingreel.app" target="_blank">
  <img src="assets/hero-banner.png" alt="CharmingReel — 私享影院，从此无界" width="100%" />
</a>

<br />

# CharmingReel · Android 官方发布仓库

**私享影院，从此无界 · Your Private Cinema, Unbound.**

直连 **Emby / Jellyfin**，满血播放 **4K 蓝光原盘、Dolby Vision 与 ASS 特效字幕**；内置主力级 **Rust IPTV** 与**端侧离线语音字幕**。<br />
一个安装包原生覆盖 **Android 手机、平板与 Android TV**——不锁画质，不逼转码，无广告。

<p>
  <a href="https://charmingreel.app" target="_blank">
    <img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-charmingreel.app-F4B563?style=for-the-badge&logo=googlechrome&logoColor=0B111E" alt="Official Website" />
  </a>
  <a href="https://github.com/CharmingCheung/CharmingReel_Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/CharmingCheung/CharmingReel_Releases?style=for-the-badge&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=22D3EE&logo=android&logoColor=0B111E" alt="Latest Release" />
  </a>
  <a href="https://github.com/CharmingCheung/CharmingReel_Releases/releases">
    <img src="https://img.shields.io/github/downloads/CharmingCheung/CharmingReel_Releases/total?style=for-the-badge&label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=34D399" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-111A2E?style=for-the-badge&logo=android&logoColor=3DDC84" alt="Android 7.0+" />
</p>

<p>
  <b>简体中文</b> · <a href="README.en.md">English</a>
</p>

<p>
  <a href="https://charmingreel.app">🌐 访问官网</a> ·
  <a href="#-下载与安装">📥 下载 APK</a> ·
  <a href="#-核心亮点">🎬 核心亮点</a> ·
  <a href="#-免费版与-pro">💎 免费与 Pro</a> ·
  <a href="https://github.com/CharmingCheung/CharmingReel_Releases/issues">💬 问题反馈</a>
</p>

</div>

---

## 📥 下载与安装

前往 **[Latest Release](https://github.com/CharmingCheung/CharmingReel_Releases/releases/latest)** 下载最新 APK，或访问官网 **[https://charmingreel.app](https://charmingreel.app)** 查看完整介绍与下载入口。

| 安装包 | 适用设备 | 说明 |
| --- | --- | --- |
| `charmingreel-arm64-v8a-v*.apk` | **绝大多数现代手机、平板、电视与盒子** | ⭐️ **首选**，64 位原生构建，不确定先装这个 |
| `charmingreel-armeabi-v7a-v*.apk` | **老旧 32 位电视盒子或旧款设备** | 仅当 `arm64-v8a` 提示不兼容时改下此包 |

- **单包三端**：包名 `app.charmingreel.android`，支持 **Android 7.0+**，手机 / 平板 / Android TV 安装同一个 APK 自动原生适配。
- **直接覆盖升级**：新版可直接覆盖安装，配置、播放进度与 IPTV 订阅均自动保留。

---

## 🎬 核心亮点

<p align="center">
  <a href="https://charmingreel.app" target="_blank">
    <img src="assets/playback-showcase.png" alt="CharmingReel 硬核三核播控与 4K 蓝光原盘直连" width="100%" />
  </a>
</p>

- **三核协作、播中热切**：`Media3`（省电硬解 + HDR Vivid / AV3A）与 `libmpv + libass`（满血 ASS 特效、高码率兜底）随时无缝切核，进度零回退。
- **蓝光 / DVD 原盘直连**：ISO 与目录原盘正片**永久免费**免解包直连；Pro 支持 HDMV / BD-J 完整交互菜单。
- **端侧离线语音字幕**：看无字幕生肉或外语直播时本机实时识别出字幕，音频绝不上传云端。
- **全视听与字幕矩阵**：通吃 Dolby Vision、HDR10 / Vivid、Dolby Atmos 及 `SRT / ASS / PGS / VobSub / DVB`。

<br />

<p align="center">
  <a href="https://charmingreel.app" target="_blank">
    <img src="assets/iptv-multiscreen.png" alt="CharmingReel 主力级独立 Rust IPTV 与单包三端原生体验" width="100%" />
  </a>
</p>

- **主力级独立 Rust IPTV（CCRustPlay）**：与影视库完全解耦、无需后端本地即开即看；起播快、抗断流，支持 `M3U / TXT / XC / SP` 订阅与无限单频道。
- **同名多线合并 + EPG 回看 + 局域网配源**：自动折叠重复频道一键切线，手机/电脑浏览器局域网轻松配源，告别电视遥控器敲网址；支持 Widevine / PlayReady 与外置 CDM。
- **三端原生体验**：TV 遥控返回精准记住焦点位置，手机支持小窗与系统画中画，平板自适应宽屏分栏。
- **隐私与直连底线**：优先直连存储/CDN 不逼 NAS 转码，Keystore 硬件加密凭据，严格多账户隔离，**零广告、零追踪**。

---

## 🌐 支持生态与路线图

- **已正式发布**：Android 全形态客户端 — **Emby**、**Jellyfin**、**本地独立 IPTV** 现已即装即用。
- **内部联调中**：**CharmingReel 自研服务端**（原盘直连索引与跨设备进度同步）。
- **后续规划**：iOS / tvOS / 桌面端与 Web。

---

## 💎 免费版与 Pro

**核心观影体验永久免费**——不锁 4K HDR、不按设备分开收费、无广告，新设备支持全功能免费试用，到期绝不删数据。

| 项目 | 免费版（`CN¥0`） | CharmingReel Pro（`CN¥19.80` 一次性买断） |
| --- | --- | --- |
| 手机 / 平板 / TV 三端、三大引擎、4K DV / ASS / 离线语音字幕 / 原盘正片 | ✅ 永久免费 | ✅ 永久免费（最多 3 台设备） |
| 影视服务器 | 1 台 | **无限台** |
| IPTV 订阅 | 2 份 + 无限单频道 | **无限订阅** + 无限单频道 |
| 进阶极客能力（外置 CDM / WebUI 局域网遥控 / BD-J 原盘菜单） | — | ✅ 全部解锁 |

> 无自动续费，支持 14 天退款。完整说明请访问官网 👉 **[https://charmingreel.app](https://charmingreel.app)**；遇到问题欢迎提交 [GitHub Issue](https://github.com/CharmingCheung/CharmingReel_Releases/issues)。

---

<div align="center">

<a href="https://charmingreel.app" target="_blank">
  <img src="assets/website-cta-banner.png" alt="访问 CharmingReel 官网 charmingreel.app" width="100%" />
</a>

<br />

<sub>© 2026 CharmingReel · <a href="https://charmingreel.app">https://charmingreel.app</a> · <a href="https://github.com/CharmingCheung/CharmingReel_Releases/releases/latest">Latest Releases</a></sub>

</div>
