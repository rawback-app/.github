<p align="center">
  <a href="https://rawback.app">
    <img src="assets/banner.jpg" alt="Rawback: You shoot. We handle the rest, with AI." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://rawback.app"><b>Website</b></a> ·
  <a href="https://rawback.app/download">Download</a> ·
  <a href="https://rawback.app/pricing">Pricing</a> ·
  <a href="https://rawback.app/ftp">Camera FTP guide</a> ·
  <a href="https://rawback.app/download/mcp">MCP connector</a> ·
  <a href="#中文简介">中文</a>
</p>

## What is Rawback?

**Rawback is a home for every photo you take.** It keeps your RAW originals
safe in the cloud, organizes the library for you with AI, and helps you turn
the pictures into something worth sharing.

You can send photos to Rawback from your **camera** (over FTP, straight from
the card), your **phone**, your **computer** or the **command line**. From
there Rawback reads each frame, works out what is in it and where it was
taken, and puts it where you will find it again.

> In Chinese the product is called **出片**: 最 AI 时代的摄影平台.

## How it works

```mermaid
flowchart LR
    A["📷 Camera<br/>FTP · FTPS · SFTP"] --> U
    B["📱 iPhone · Android"] --> U
    C["💻 Mac · Windows · Web"] --> U
    D["⌨️ CLI · SDK"] --> U
    U(("Upload")) --> P["Preserve<br/>RAW originals kept untouched"]
    P --> N["Understand<br/>AI rating, people, places, gear"]
    N --> M["Create<br/>edit with a sentence, journeys, stories, videos"]
```

| Step | What happens |
| --- | --- |
| **1. Upload** | RAW, JPEG and video from the web, desktop, phone or CLI, or straight from your camera over FTP. Backups keep running in the background. |
| **2. Preserve** | Originals are never changed. On paid plans you can also archive them to your own S3-compatible bucket. |
| **3. Understand** | AI reads light, mood and composition, picks your best frames, and finds the people, places and cameras in every shot. |
| **4. Create** | Edit a photo by describing what you want, revisit a day as a *dream* recap, and turn a trip into a journey with a story or a short video. |

## What you can do with it

- **Back up every RAW.** CR3, CR2, NEF, ARW, RAF, DNG, ORF, RW2, PEF, SRW, X3F
  and more, at full quality, with nothing recompressed.
- **Find any frame.** Search by words, place, date, camera, lens, rating or
  person. Your photos sit on a map of everywhere you have been.
- **Let AI do the busywork.** Each photo gets a rating, a description and
  tags. Faces are grouped into people. Gear is recognised from EXIF.
- **Talk to Rawley**, the built-in assistant. Ask *"show me my photos from
  Singapore"*, *"make this sunset warmer"* or *"put last weekend into a
  journey"*, and Rawley does it.
- **Edit in the browser.** A full RAW developer (exposure, curves, colour
  mixer, crop, masks) runs right in the web app, alongside AI editing.
- **Journeys and stories.** Group photos and videos from a trip, write a
  story around them, and share it with a link or with people you choose.
- **Work your way.** Bring your own storage and your own OpenAI-compatible
  key on paid plans. Your photos stay private until you choose otherwise.

## Get Rawback

| Platform | How |
| --- | --- |
| 🌐 **Web** | [rawback.app](https://rawback.app). Sign up for the free plan. |
| 📱 **iPhone and iPad** | [App Store](https://apps.apple.com/app/rawback-photos/id6770216134) |
| 🤖 **Android** | [Google Play](https://play.google.com/store/apps/details?id=app.rawback) |
| 💻 **Mac and Windows** | [Desktop app](https://rawback.app/download/client) for large background uploads and Canon camera control |
| 📷 **Your camera** | Send straight from the camera over FTP: [three-step guide](https://rawback.app/ftp) |
| ⌨️ **Command line** | [`rawback` CLI](https://github.com/rawback-app/cli), see below |
| 🧩 **AI assistants** | [MCP connector](https://rawback.app/download/mcp) for Claude, ChatGPT and other MCP clients |
| 🛠️ **Developers** | [`@rawback/sdk`](https://www.npmjs.com/package/@rawback/sdk) for Node.js |

### Install the CLI

```bash
# macOS
brew install --cask rawback-app/tap/rawback

# Linux
curl -fsSL https://raw.githubusercontent.com/rawback-app/cli/main/install.sh | sh
```

```powershell
# Windows
irm https://raw.githubusercontent.com/rawback-app/cli/main/install.ps1 | iex
```

### Connect your AI assistant

```bash
claude mcp add --transport http rawback https://api.rawback.app/v3/mcp
```

Then ask Claude about your photos. The connector signs in with OAuth and only
does what you approve on the consent screen.

## A look inside

<p align="center">
  <img src="assets/ios-home.jpg" alt="Home overview on iPhone" width="19%">
  <img src="assets/ios-photos.jpg" alt="Photo library on iPhone" width="19%">
  <img src="assets/ios-journey.jpg" alt="A journey on iPhone" width="19%">
  <img src="assets/ios-rawley.jpg" alt="Chatting with Rawley on iPhone" width="19%">
  <img src="assets/ios-editor.jpg" alt="Photo editor on iPhone" width="19%">
</p>

<p align="center"><sub>Home · Library · Journey · Rawley · Editor, captured from the iOS app.</sub></p>

## Plans

Start on **Free**, then move to **Lite**, **Pro** or **Max** as your library
grows. Plans differ in storage (from 5 GB up to 2 TB, with add-ons on top),
the monthly AI allowance and features such as journey videos and custom
upload workflows. See [rawback.app/pricing](https://rawback.app/pricing).

Rawback is available in English, 中文, 日本語, 한국어 and Español.

## Repositories

Most of Rawback's source is private. These repositories are open:

| Repository | What it is |
| --- | --- |
| [**cli**](https://github.com/rawback-app/cli) | The `rawback` command-line client: upload, search and curate your library from a terminal, with stable output for scripts and AI agents. |
| [**homebrew-tap**](https://github.com/rawback-app/homebrew-tap) | The Homebrew tap that installs the CLI on macOS. |
| [**db**](https://github.com/rawback-app/db) | The database image Rawback runs on: PostgreSQL 18 with PostGIS 3.6 and PGroonga, a drop-in replacement for the PostGIS image. |
| [**ir**](https://github.com/rawback-app/ir) | Investor materials. |

<details>
<summary><b>How Rawback is built</b></summary>

<br>

| Part | Stack |
| --- | --- |
| **Server** | Go, GraphQL and REST, PostgreSQL 18 with PostGIS, Redis job queue, S3-compatible object storage, a separate worker for image processing and AI |
| **Camera gateway** | FTP, FTPS and SFTP server that receives files from cameras and hands them to the server |
| **Web** | Next.js, React, Tailwind CSS, Apollo GraphQL; RAW developed in the browser with WebAssembly |
| **iOS, iPadOS and macOS** | SwiftUI and native AppKit, sharing one Swift package for the API and uploads |
| **Android** | Kotlin, Jetpack Compose, Material 3 |
| **Desktop (Windows)** | Electron, sharing its upload engine and settings with the CLI |
| **AI** | Vision models for rating and descriptions, face recognition, image editing and generation, an agent that turns a journey into a narrated video, and an MCP server for outside assistants |

</details>

## Get in touch

- Questions and help: [support](SUPPORT.md)
- Found a security problem? Please read our [security policy](SECURITY.md) and report it privately.
- News and updates: [rawback.app](https://rawback.app)

---

## 中文简介

**出片（Rawback）是为摄影师打造的 AI 摄影平台。** 你只管拍，剩下的交给 AI。

- **完整保存 RAW 原片。** 支持 CR3、NEF、ARW、RAF、DNG 等主流格式，原片永不改动。
- **多种方式上传。** 相机通过 FTP 直传、手机 App、Mac / Windows 客户端、网页或命令行，都能把照片送进同一个图库。
- **AI 自动整理。** 自动评分、生成描述和标签，识别人物、地点和器材，让每一张照片都能被找到。
- **和 Rawley 对话。** 内置助手 Rawley 能帮你找照片、用一句话修图、把一次旅行整理成旅程、写成故事或做成短视频。
- **你的数据你做主。** 付费方案可以接入自己的 S3 存储和自己的 AI 接口，照片默认私密。

从网页 [rawback.app](https://rawback.app) 免费开始，或在
[App Store](https://apps.apple.com/app/rawback-photos/id6770216134) 和
[Google Play](https://play.google.com/store/apps/details?id=app.rawback) 下载 App。
