# 🎵 Local Music Disc (本地音乐唱片) v2.0.0

[![Minecraft Version](https://img.shields.io/badge/Minecraft-26.2%20(1.21.4)-green.svg)](https://minecraft.net/)
[![Fabric Loader](https://img.shields.io/badge/Fabric-0.19.3+-blue.svg)](https://fabricmc.net/)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Java: 25+](https://img.shields.io/badge/Java-25+-orange.svg)](https://adoptium.net/)

🌐 **Language Quick Links**:  
[English](#english) | [中文 (Chinese)](#chinese-中文) | [日本語 (Japanese)](#japanese-日本語) | [한국어 (Korean)](#korean-한국어) | [Español (Spanish)](#español-spanish)

> ⚠️ **Disclaimer / AI Generation Notice**:  
> This project was developed and created with the assistance of Artificial Intelligence (AI). Automated translation tools were used for multilingual documentation. As a result, there may be translation inaccuracies, terminology nuances, or potential errors. Feel free to submit an issue or pull request if you notice any mistakes!

---

<a name="english"></a>
## 🇬🇧 English

A powerful and immersive Minecraft Fabric mod designed primarily for **offline and local music playback**. It allows players to burn local audio files (`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, etc.) stored on their devices into custom music discs and multi-track albums. Features real-time 3D spatial audio, a full-featured in-game Jukebox control panel, native album artwork extraction & rendering, dynamic rainbow marquee lighting, and custom multi-key chords!

### ⚖️ Legal Compliance, Safe Gaming & Content Disclaimer

> [!IMPORTANT]
> **1. Offline / Local Audio Focus**: This mod is developed as a tool specifically designed for **offline/local music enjoyment** using audio files stored on the user's local storage.  
> **2. Strict Anti-Abuse Stance**: The developers **firmly oppose, condemn, and prohibit** using this mod to import, upload, broadcast, or transmit any illegal, copyright-infringing, abusive, defamatory, politically extremist, violent, sexually explicit, or otherwise unlawful audio and image content.  
> **3. Safe & Healthy Gaming**: We strongly advocate for a clean, civilized, positive, and lawful gaming environment.  
> **4. Lack of Built-in Moderation & Call for Server Admin Oversight**: This mod is a neutral utility and **does NOT include automated content moderation, censorship, or auditing tools**. Server administrators, realm hosts, and community managers are urged to strengthen supervision, enforce community guidelines, and moderate user-imported audio content on multiplayer servers.  
> **5. User Responsibility**: Users and server owners assume full legal responsibility for any content they choose to burn or play. The mod authors disclaim all liability for any misuse or legal infractions committed by users.

### ✨ Key Features (v2.0.0)

* 🎵 **Burn Offline & Local Audio**: Supports `.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, and more from your hard drive without needing resource packs or restarting the game.
* 💽 **Multi-track Dynamic Albums**: Burn multiple songs into a single album record with an interactive, paginated Album Management GUI (Rename albums, add pages, organize tracks).
* 🎮 **Interactive Jukebox Control Panel**:
  * Seamless playback controls: Play/Pause, Previous, Next, Repeat (`🔁`), Shuffle (`🔀`), and Single-track loop (`🔂`).
  * Draggable Seekbar with real-time progress and negative countdown timer (`-02:45`).
  * **Non-pausing**: Opening the controller does not freeze the game world in singleplayer.
* 🎨 **True-to-Life Album Artwork**:
  * Automatically extracts embedded ID3/FLAC/M4A cover artwork or fetches from URL.
  * Corrected sRGB color pipeline ensures 100% natural, vibrant colors.
  * Slim single-layer 3D disc item rendering in inventory, hand, item frames, and dropped items.
* 🌈 **Rainbow Marquee (跑马灯) Lighting**:
  * Real-time shifting RGB gradient Actionbar subtitles.
  * Jukebox note particles dynamically dance through the full spectrum of rainbow colors.
* ⌨️ **Customizable Multi-Key Chords**:
  * Capture single keys (`R`, `G`, `M`) or multi-key combinations (`Ctrl + V + M`) in ModMenu settings.
  * Press ESC anytime to cancel or save your combination.
* 🔊 **Realistic 3D Spatial Audio & Volume Sliders**: Smooth Euclidean distance attenuation (up to 64 blocks) and deep integration with Minecraft's Master and Jukebox/Note Blocks volume sliders.
* 🧩 **Mod Compatibility**: Fully integrated with **Mod Menu** and **Jade**.

---

### 🔨 Crafting Recipes

#### 1. Blank Disc (Yields 3)
```text
┌──────────┬────────────┬──────────┐
│  Paper   │ Iron Ingot │  Paper   │
├──────────┼────────────┼──────────┤
│Iron Ingot│ Black Dye  │Iron Ingot│  ===>  3 × Blank Disc
├──────────┼────────────┼──────────┤
│  Paper   │ Iron Ingot │  Paper   │
└──────────┴────────────┴──────────┘
```

#### 2. Music Burner
```text
┌──────────┬────────────┬──────────┐
│Iron Ingot│ Iron Ingot │Iron Ingot│
├──────────┼────────────┼──────────┤
│Iron Ingot│  Diamond   │Iron Ingot│  ===>  1 × Music Burner
├──────────┼────────────┼──────────┤
│Iron Ingot│ Iron Ingot │Iron Ingot│
└──────────┴────────────┴──────────┘
```

---

### 📖 How to Use

1. **Burn Music**:
   - Place and right-click the **Music Burner**;
   - Place a **Blank Disc** (or existing Disc/Album) into the input slot;
   - Click **Browse** to choose local music files (or paste the file path / cover URL);
   - Click **Burn Disc** to start the burning process!
2. **Play Music**:
   - Right-click any vanilla **Jukebox** to insert your custom disc/album;
   - Press your configured key (Default: `R` or `Ctrl + R`) to open the **Jukebox Controller**;
   - Click tracks in the playlist to jump, drag the seekbar to fast-forward/rewind, or click **Eject** to pop out the disc!
3. **Customize Settings**:
   - Open Mod Menu -> Local Music Disc -> Config to customize keybinds, subtitle colors (including Marquee mode), and countdown timers.

---

<a name="chinese-中文"></a>
## 🇨🇳 中文 (Chinese)

一个功能强大且高度沉浸的 Minecraft Fabric 模组，**核心面向玩家的本地离线音乐播放**。允许玩家将存放在个人电脑本地的任意格式音频文件（`.mp3`、`.wav`、`.flac`、`.ogg`、`.m4a` 等）刻录为自定义音乐唱片与多曲目组合专辑。拥有真实的 3D 空间环绕立体声、全功能唱片机控制台、原图专辑封面提取与单层卡片渲染、炫彩跑马灯特效与多变量组合快捷键！

### ⚖️ 绿色游戏倡议、合规声明与免责条款

> [!IMPORTANT]
> **1. 面向本地离线音乐定位**：本模组旨在为玩家提供个人**本地离线音频播放**的便利与乐趣，主要面向个人单机及私有好友环境中的合法音频播放体验。  
> **2. 开发者严正反对态度**：开发者**坚决反对并严厉谴责**任何利用本模组上传、刻录、广播或传播违法违规、侵犯版权、淫秽色情、暴力恐怖、政治有害、恶意诽谤或侮辱攻击性内容的恶劣行为。  
> **3. 倡导绿色文明游戏**：我们积极倡导健康、积极、友善、文明且合规的绿色游戏环境，坚决抵制不良信息侵害玩家体验。  
> **4. 本模组不具备内容审核监督功能，呼吁服主/管理员加强监管**：本模组作为基础播放与刻录工具，**不配备任何自动内容审查、关键词过滤或人工监督功能**。强烈呼吁各大服务器服主、管理员及房主建立完善的社区公约，积极加强对联机环境中用户导入音频及广播内容的巡查与监管力度。  
> **5. 用户自主责任与免责声明**：所有使用者及服务器运营方需对其导入、刻录与广播的全部音频及图像内容承担全部法律责任。开发者对任何第三方滥用模组产生的法律纠纷或违规后果不承担任何法律责任。

### ✨ 核心特性 (v2.0.0)

* 🎵 **本地离线音频即时刻录**：支持 `.mp3`、`.wav`、`.flac`、`.ogg`、`.m4a` 等主流音频格式，无需制作材质包，无需重启游戏。
* 💽 **多曲目动态专辑系统**：一张唱片可连续追加刻录数十首曲目，支持专属分页专辑管理界面（重命名专辑、分页浏览、曲目管理）。
* 🎮 **沉浸式唱片机控制台**：
  * 完整播放控制：播放/暂停、上一曲、下一曲、列表循环（`🔁`）、随机播放（`🔀`）、单曲循环（`🔂`）。
  * 可拖动进度条：实时显示已播放时间与右侧负数倒计时（`-02:45`）。
  * **非暂停运行**：单人游戏中呼出控制面板时游戏世界不暂停，音乐与环境实时流动。
* 🎨 **100% 真实原图封面与单层模型**：
  * 自动解析音频内嵌 ID3/FLAC 封面或网络图片，sRGB 标准色彩校正，原色呈现无偏色。
  * 手持、背包物品栏、展示框与地面掉落物采用轻薄单层双面唱片模型。
* 🌈 **跑马灯（彩虹渐变）特效**：
  * 底部 Actionbar 播放状态小字呈现平滑流动的霓虹彩虹色。
  * 唱片机周围伴随音乐实时升腾起 25 阶全光谱渐变音符粒子。
* ⌨️ **多变量组合按键自定义**：
  * 支持在 Mod 列表中捕获单键（如 `R`）或多键组合（如 `Ctrl + V + M`），按 ESC 完成保存。
* 🔊 **真实 3D 空间立体声与原版音量联动**：欧氏几何距离平滑衰减，即时响应原版【主音量】与【唱片机/音符盒音量】滑块。
* 🧩 **模组兼容**：原生兼容 **Mod Menu** 配置屏幕与 **Jade** 方块信息显示。

---

<a name="japanese-日本語"></a>
## 🇯🇵 日本語 (Japanese)

ローカルPC内の**オフライン音楽再生**を主目的として設計されたMinecraft Fabric Modです。ローカル音源（`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`など）をゲーム内のカスタムレコードやアルバムに書き込み、ジュークボックスで再生可能。

### ⚖️ コンプライアンスと免責事項
> [!IMPORTANT]
> **1. オフライン利用向け**: 本Modはローカル環境における個人的な音楽鑑賞のために開発されています。  
> **2. 違法コンテンツへの反対姿勢**: 開発者は、違法行為、著作権侵害、公序良俗に反するコンテンツの共有に**断固として反対**します。  
> **3. 健全なゲーム環境の推進**: クリーンで友好的なプレイ環境を推奨します。  
> **4. 監視機能の非搭載と管理者への呼びかけ**: 本Modには**自動監査・検閲機能は搭載されていません**。サーバー管理者様は利用規約の徹底と音声コンテンツの適切な監視・管理をお願いいたします。  
> **5. 免責事項**: ユーザー自身が使用する音声ファイルに関して全責任を負うものとします。

---

<a name="korean-한국어"></a>
## 🇰🇷 한국어 (Korean)

사용자 PC의 **오프라인 로컬 음악 감상**을 위해 개발된 마인크래프트 Fabric 모드입니다. 로컬 오디오 파일(`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a` 등)을 커스텀 음반 및 앨범으로 제작하여 주크박스에서 재생할 수 있습니다.

### ⚖️ 건전한 게임 환경 조성 및 면책 조항
> [!IMPORTANT]
> **1. 오프라인 음악 전용**: 본 모드는 로컬 저장소의 개인 음원 재생을 위해 제작되었습니다.  
> **2. 불법 행위 반대**: 개발자는 불법 정보, 저작권 침해, 유해 콘텐츠의 배포 및 방송에 **단호히 반대**합니다.  
> **3. 건전한 게임 플레이 지향**: 긍정적이고 깨끗한 게임 문화를 지향합니다.  
> **4. 검열 기능 부재 및 서버 관리자 모니터링 촉구**: 본 모드에는 **자체적인 검열 및 모니터링 기능이 없습니다**. 서버 관리자는 멀티플레이 환경에서 사용자 음원 관리를 철저히 감독해 주시길 당부드립니다.  
> **5. 법적 책임**: 사용자가 가져오는 모든 콘텐츠에 대한 법적 책임은 사용자 본인에게 있습니다.

---

<a name="español-spanish"></a>
## 🇪🇸 Español (Spanish)

Un mod de Minecraft Fabric orientado principalmente a la **reproducción de música local y sin conexión (offline)**. Te permite grabar archivos de audio (`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, etc.) en discos de música personalizados y álbumes de varias pistas.

### ⚖️ Cumplimiento Legal y Descargo de Responsabilidad
> [!IMPORTANT]
> **1. Enfoque Offline**: Diseñado exclusivamente para el disfrute de música local personal.  
> **2. Rechazo de Contenido Ilegal**: Los desarrolladores **se oponen firmemente** a la difusión de contenido ilegal, con derechos de autor no autorizados o inapropiado.  
> **3. Promoción del Juego Limpio**: Abogamos por una comunidad sana y respetuosa.  
> **4. Sin Moderación Integrada**: Este mod **NO incluye herramientas automáticas de censura o moderación**. Se insta a los administradores de servidores a supervisar activamente el contenido de audio transmitido.  
> **5. Responsabilidad del Usuario**: Cada usuario es plenamente responsable del material que reproduce.

---

### 🛠️ Building from Source

```bash
# Windows
.\gradlew.bat build

# Linux / macOS
./gradlew build
```

The compiled mod JAR will be located at `build/libs/local-music-disc-2.0.0.jar`.

---

### 👥 Authors & Credits

* **Googleantigravity**
* **Claude**
* **Gemini**
* **IENBU77**

### 📬 Feedback & Support
If you encounter any bugs or have suggestions, please email: 📧 **dashuaige282@gmail.com** (or open an issue on GitHub).
