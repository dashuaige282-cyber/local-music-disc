# Local Music Disc

[![Minecraft](https://img.shields.io/badge/Minecraft-26.2-brightgreen.svg)](https://minecraft.net/)
[![Fabric](https://img.shields.io/badge/Fabric-0.19.3-blue.svg)](https://fabricmc.net/)
[![Java](https://img.shields.io/badge/Java-25-orange.svg)](https://openjdk.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 🌐 **Language Quick Links**: [English](#english) | [中文 (Chinese)](#chinese-中文) | [日本語 (Japanese)](#japanese-日本語) | [한국어 (Korean)](#korean-한국어) | [Español (Spanish)](#español-spanish)

---

<a name="english"></a>
## 🇬🇧 English

> ⚠️ **Disclaimer / AI Generation Notice**:  
> This project was developed and created with the assistance of Artificial Intelligence (AI). Automated translation tools were used for multilingual documentation. As a result, there may be translation inaccuracies, terminology nuances, or potential errors. Feel free to submit an issue or pull request if you notice any mistakes!

A powerful Minecraft Fabric mod that allows players to burn any local audio files (`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, etc.) onto in-game custom music discs, enabling real-time 3D spatial audio playback in vanilla Jukeboxes with distance attenuation, colorful note particles, game pause synchronization, and actionbar HUD popups!

### ✨ Key Features
- 🎵 **Burn Any Local Audio**: Supports `.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, and more without needing custom resource packs or restarting the game.
- 🔊 **Realistic 3D Spatial Audio**: Computes Euclidean distance between player and Jukebox block every millisecond (attenuates smoothly up to 64 blocks away).
- 🎛️ **Vanilla Audio Settings Integration**: Fully responds to Minecraft's **Master Volume** and **Jukebox/Note Blocks Volume** sliders.
- ⏸️ **Game Pause & World Disconnect Sync**:
  - Automatically pauses audio when pressing **ESC** to pause the game, and resumes seamlessly when returning.
  - Automatically stops and frees audio lines when exiting the world / returning to Title Screen.
- ✨ **Note Particles Effect**: Spawns colorful `ParticleTypes.NOTE` particles floating above the Jukebox during playback.
- 💬 **Now Playing HUD**: Displays the vanilla yellow `♪ Now Playing: Title - Artist` actionbar overlay upon insertion.
- 📁 **Native File Picker GUI**: Includes a **Browse** button powered by native Win32/LWJGL dialogs to easily pick audio files from your hard drive.
- 🎁 **Dedicated Creative Tab**: Direct access to all mod items from the custom Creative Mode tab.

### 🔨 Crafting Recipes

#### 1. Blank Disc (Yields 3)
```text
┌────────┬────────────┬────────┐
│ Paper  │ Iron Ingot │ Paper  │
├────────┼────────────┼────────┤
│IronIngot│ Black Dye │IronIngot│ ===> 3 × Blank Disc
├────────┼────────────┼────────┤
│ Paper  │ Iron Ingot │ Paper  │
└────────┴────────────┴────────┘
```

#### 2. Music Burner
```text
┌──────────┬──────────┬──────────┐
│Iron Ingot│Iron Ingot│Iron Ingot│
├──────────┼──────────┼──────────┤
│Iron Ingot│ Diamond  │Iron Ingot│ ===> 1 × Music Burner
├──────────┼──────────┼──────────┤
│Iron Ingot│Iron Ingot│Iron Ingot│
└──────────┴──────────┴──────────┘
```

### 📖 How to Use
1. Place and right-click the **Music Burner**;
2. Place a **Blank Disc** into the left slot;
3. Click the **Browse** button to select your local music file (or paste its full path);
4. Verify the metadata preview and click **Burn Disc**;
5. Take the resulting **Custom Music Disc** from the right output slot;
6. Right-click any **Jukebox** to start playing! Right-click with an empty hand to eject.

### 👥 Authors & Credits
- **Googleantigravity**
- **Claude**
- **Gemini**
- **IENBU77**

### 📬 Feedback & Support
If you encounter any bugs, have suggestions, or want to share feedback, please email:  
📧 **`dashuaige282@gmail.com`** (or open an issue on GitHub)

### 🛠️ Building from Source
```bash
# Windows
.\gradlew.bat build

# Linux / macOS
./gradlew build
```
The compiled mod JAR will be located at `build/libs/local-music-disc-1.0.0.jar`.

---

<a name="chinese-中文"></a>
## 🇨🇳 中文 (Chinese)

> ⚠️ **声明 / AI 生成与翻译提示**：  
> 本项目由人工智能（AI）协助设计与生成。多语言文档经过自动化翻译器处理，部分语法或专业名词可能存在误差、瑕疵或翻译不准确之处，敬请谅解。欢迎提交 Issue 或 Pull Request 进行修正！

一个功能强大的 Minecraft Fabric 模组。允许玩家将本地任意格式的音乐（MP3 / WAV / FLAC / OGG / M4A 等）刻录成自定义唱片，放进游戏内的唱片机即可拥有真实 3D 空间立体声、音符粒子与正在播放提示的沉浸式音乐体验！

### ✨ 核心特性
- 🎵 **任意本地音乐即时刻录**：支持 `.mp3`、`.wav`、`.flac`、`.ogg`、`.m4a` 等主流音频格式，无需制作资源包，无需重启游戏。
- 🔊 **真实 3D 空间立体声衰减**：基于玩家与唱片机方块的欧氏几何距离实时计算分贝衰减（靠近变响，远离变小，超出 64 格静音）。
- 🎛️ **游戏音量设置深度联动**：音量不仅受距离影响，还会即时响应游戏设置中的 **【主音量】** 与 **【唱片机/音符盒音量】** 滑块。
- ⏸️ **游戏暂停与退出世界同步**：
  - 按下 **ESC 键暂停游戏** 时，音频**立即毫秒级暂停**，回到游戏无缝恢复；
  - 点击 **保存并返回标题画面** 时，音频通道**彻底静止并释放**。
- ✨ **原版音符粒子特效**：唱片机播放时上方持续漂浮五彩斑斓的 **音符粒子（`ParticleTypes.NOTE`）**。
- 💬 **正在播放 HUD 提示**：放入唱片后，屏幕下方弹出黄色原版 `♪ 正在播放：歌名 - 歌手` 提示。
- 🎨 **专属 GUI 与材质**：带有 **【浏览】** 按钮的原生 Windows 文件选择器，自动过滤音频格式并清理路径；拥有 3D 方块模型的 **【音乐刻录机】** 与专属唱片材质。
- 🎁 **创造模式专属标签页**：创造模式物品栏新增专属模组分类，一键直接获取所有物品。

### 🔨 合成配方

#### 1. 空白唱片 (每次产出 3 张)
```text
┌──────┬──────┬──────┐
│  纸  │ 铁锭 │  纸  │
├──────┼──────┼──────┤
│ 铁锭 │黑染料│ 铁锭 │  ====> 产出 3 × 空白唱片
├──────┼──────┼──────┤
│  纸  │ 铁锭 │  纸  │
└──────┴──────┴──────┘
```

#### 2. 音乐刻录机
```text
┌──────┬──────┬──────┐
│ 铁锭 │ 铁锭 │ 铁锭 │
├──────┼──────┼──────┤
│ 铁锭 │ 钻石 │ 铁锭 │  ====> 产出 1 × 音乐刻录机
├──────┼──────┼──────┤
│ 铁锭 │ 铁锭 │ 铁锭 │
└──────┴──────┴──────┘
```

### 📖 使用指南
1. 放置并右键打开 **【音乐刻录机】**；
2. 在左侧放入一张 **【空白唱片】**；
3. 点击 **【浏览】** 按钮选择你电脑上的音频文件（或直接在输入框粘贴文件路径）；
4. 确认下方显示的歌曲元数据（歌名、歌手、时长）预览无误后，点击 **【开始刻录】**；
5. 从右侧取出刻录好的 **【自定义音乐唱片】**；
6. 手持唱片右键原版 **【唱片机】** 即可开始享受音乐！空手右键可取出唱片。

### 👥 创作者
- **Googleantigravity**
- **Claude**
- **Gemini**
- **IENBU77**

### 📬 反馈与建议
如果您在使用过程中发现任何 Bug、问题或有改进建议，欢迎发送邮件至反馈邮箱：  
📧 **`dashuaige282@gmail.com`**（或在 GitHub 提交 Issue）

---

<a name="japanese-日本語"></a>
## 🇯🇵 日本語 (Japanese)

> ⚠️ **免責事項 / AI生成および翻訳に関するご注意**：  
> 本プロジェクトは人工知能（AI）の支援を受けて作成・開発されました。また、多言語ドキュメントは自動翻訳ツールを使用しているため、一部の表現や用語に不正確な箇所や誤りが含まれている可能性があります。不自然な点や修正がございましたら、IssueやPull Requestにてお知らせください。

Minecraft Fabric向けの多機能カスタムレコードMODです。PC内の任意の音楽ファイル（MP3 / WAV / FLAC / OGG / M4A など）をゲーム内のレコードに書き込み、ジュークボックスで本格的な3D空間オーディオ、音符パーティクル、再生中HUD表示をお楽しみいただけます！

### ✨ 主な機能
- 🎵 **ローカル音源を直接書き込み**：リソースパックの作成やゲームの再起動不要で、PC内の音楽ファイルを即座にレコード化。
- 🔊 **リアルな3D立体音響**：プレイヤーとジュークボックス間の距離に応じて音量をリアルタイム減衰（64ブロック離れると無音になります）。
- 🎛️ **バニラ音量設定と完全連動**：ゲーム内の「主音量」および「ジュークボックス／音符ブロック」の音量スライダーに対応。
- ⏸️ **一時停止・ワールド退出同期**：
  - **ESCキーでゲームを一時停止**すると音楽も瞬時に一時停止し、復帰時にシームレスに再開。
  - **ワールド退出（タイトルへ戻る）**時にオーディオチャンネルを自動停止・解放。
- ✨ **音符パーティクル演出**：再生中、ジュークボックスの上部にカラフルな音符パーティクルが舞い上がります。
- 💬 **再生中HUDメッセージ**：レコード挿入時、画面下部に黄色文字で `♪ 再生中：曲名 - アーティスト` を表示。
- 📁 **ファイル選択ダイアログ**：専用GUIの「参照」ボタンからワンクリックでPC内の音源を選択可能。

### 🔨 クラフトレシピ

#### 1. ブランクディスク (3枚作成)
```text
┌──────┬──────┬──────┐
│  紙  │ 铁インゴット │  紙  │
├──────┼──────┼──────┤
│ 铁インゴット │ 黒色の染料 │ 铁インゴット │ ===> 3 × ブランクディスク
├──────┼──────┼──────┤
│  紙  │ 铁インゴット │  紙  │
└──────┴──────┴──────┘
```

#### 2. レコード書き込み機 (Music Burner)
```text
┌──────┬──────┬──────┐
│ 铁インゴット │ 铁インゴット │ 铁インゴット │
├──────┼──────┼──────┤
│ 铁インゴット │ ダイヤ │ 铁インゴット │ ===> 1 × レコード書き込み機
├──────┼──────┼──────┤
│ 铁インゴット │ 铁インゴット │ 铁インゴット │
└──────┴──────┴──────┘
```

### 👥 開発者クレジット
- **Googleantigravity**
- **Claude**
- **Gemini**
- **IENBU77**

### 📬 フィードバック・お問い合わせ
バグ報告やご意見・ご要望がございましたら、下記メールアドレスまでお気軽にお送りください：  
📧 **`dashuaige282@gmail.com`**（またはGitHubのIssueへ）

---

<a name="korean-한국어"></a>
## 🇰🇷 한국어 (Korean)

> ⚠️ **면책 조항 / AI 생성 및 번역 안내**：  
> 본 프로젝트는 인공지능(AI)의 도움을 받아 개발 및 제작되었습니다. 다국어 문서는 자동 번역기를 사용하여 작성되었으므로 일부 용어 및 문맥에 오역이나 오류가 포함될 수 있습니다. 오류 발견 시 Issue 또는 Pull Request를 통해 제보해 주시면 감사하겠습니다.

Minecraft Fabric용 고기능 커스텀 음반 모드입니다. 컴퓨터에 저장된 로컬 음원 파일(`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a` 등)을 게임 내 빈 음반에 직접 구워내어, 주크박스에서 생생한 3D 공간 입체 음향, 음표 파티클 및 재생 알림과 함께 음악을 즐길 수 있습니다!

### ✨ 주요 기능
- 🎵 **로컬 음악 즉시 굽기**：리소스팩 제작이나 게임 재시작 없이 PC 내 음원을 즉시 음반으로 변환.
- 🔊 **실시간 3D 공간 음향**：플레이어와 주크박스 사이의 거리를 계산하여 자연스럽게 음량 감쇠 (64블록 이상 벗어나면 음소거).
- 🎛️ **바닐라 사운드 설정 연동**：게임 내 **전체 음량** 및 **주크박스/소리 블록 음량** 슬라이더 완벽 지원.
- ⏸️ **일시정지 및 월드 퇴장 동기화**：
  - **ESC 일시정지** 시 음악도 즉시 멈추고 복귀 시 끊김 없이 재생 재개.
  - **타이틀 화면으로 나가기** 시 오디오가 안전하게 즉시 중지 및 리소스 해제.
- ✨ **음표 파티클 효과**：재생 중 주크박스 상단에 다채로운 음표 파티클(`ParticleTypes.NOTE`) 지속 발생.
- 💬 **현재 재생 중 HUD 알림**：음반 삽입 시 화면 하단에 `♪ 현재 재생 중: 제목 - 아티스트` 표시.
- 📁 **파일 탐색기 지원**：GUI의 **찾아보기(Browse)** 버튼으로 PC 내 오디오 파일을 간편하게 선택.

### 🔨 조합법

#### 1. 빈 음반 (3개 제작)
```text
┌──────┬──────┬──────┐
│  종이 │ 철괴 │  종이 │
├──────┼──────┼──────┤
│ 철괴 │검은색 염료│ 철괴 │ ===> 3 × 빈 음반
├──────┼──────┼──────┤
│  종이 │ 철괴 │  종이 │
└──────┴──────┴──────┘
```

#### 2. 음반 레코더 (Music Burner)
```text
┌──────┬──────┬──────┐
│ 철괴 │ 철괴 │ 철괴 │
├──────┼──────┼──────┤
│ 철괴 │다이아몬드│ 철괴 │ ===> 1 × 음반 레코더
├──────┼──────┼──────┤
│ 철괴 │ 철괴 │ 철괴 │
└──────┴──────┴──────┘
```

### 👥 제작자
- **Googleantigravity**
- **Claude**
- **Gemini**
- **IENBU77**

### 📬 피드백 및 문의
버그 제보나 의견 및 건의사항이 있으시면 아래 이메일로 보내주시기 바랍니다：  
📧 **`dashuaige282@gmail.com`** (또는 GitHub Issue)

---

<a name="español-spanish"></a>
## 🇪🇸 Español (Spanish)

> ⚠️ **Descargo de responsabilidad / Aviso de generación por IA**:  
> Este proyecto fue desarrollado y generado con la asistencia de Inteligencia Artificial (IA). La documentación multilingüe se tradujo mediante herramientas automáticas, por lo que puede contener imprecisiones, matices contextuales o errores de traducción. ¡Cualquier corrección mediante Issues o Pull Requests es bienvenida!

¡Un potente mod para Minecraft Fabric que permite grabar cualquier archivo de audio local (`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, etc.) en discos de música personalizados dentro del juego, con audio espacial 3D inmersivo, partículas de notas musicales, sincronización de pausa y avisos en pantalla!

### ✨ Características Principales
- 🎵 **Graba Cualquier Audio Local**: Compatible con `.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a` y más, sin necesidad de resource packs ni reiniciar el juego.
- 🔊 **Audio Espacial 3D Realista**: Calcula la distancia entre el jugador y el tocadiscos en tiempo real (atenuación de volumen hasta 64 bloques).
- 🎛️ **Integración con los Ajustes de Sonido**: Responde directamente a los controles deslizantes de **Volumen principal** y **Tocadiscos/Bloques musicales**.
- ⏸️ **Sincronización con Pausa y Salida del Mundo**:
  - Al presionar **ESC para pausar**, el audio se detiene al instante y se reanuda de forma fluida al volver al juego.
  - Al salir al menú principal, el audio se detiene y libera los recursos del sistema de inmediato.
- ✨ **Partículas de Notas Musicales**: Genera partículas de notas coloridas sobre el tocadiscos mientras se reproduce música.
- 💬 **Aviso HUD "Reproduciendo ahora"**: Muestra el aviso amarillo original `♪ Reproduciendo: Título - Artista` al insertar el disco.
- 📁 **Selector de Archivos Integrado**: Botón **Examinar** para abrir el cuadro de diálogo nativo y seleccionar archivos de música fácilmente.

### 🔨 Recetas de Crafteo

#### 1. Disco en Blanco (Produce 3)
```text
┌────────┬────────────┬────────┐
│ Papel  │Lingote Hierro│ Papel  │
├────────┼────────────┼────────┤
│Ling.Hierro│Tinte Negro│Ling.Hierro│ ===> 3 × Disco en Blanco
├────────┼────────────┼────────┤
│ Papel  │Lingote Hierro│ Papel  │
└────────┴────────────┴────────┘
```

#### 2. Grabadora de Música (Music Burner)
```text
┌────────────┬────────────┬────────────┐
│Lingote Hierro│Lingote Hierro│Lingote Hierro│
├────────────┼────────────┼────────────┤
│Lingote Hierro│  Diamante  │Lingote Hierro│ ===> 1 × Grabadora de Música
├────────────┼────────────┼────────────┤
│Lingote Hierro│Lingote Hierro│Lingote Hierro│
└────────────┴────────────┴────────────┘
```

### 👥 Autores y Créditos
- **Googleantigravity**
- **Claude**
- **Gemini**
- **IENBU77**

### 📬 Comentarios y Soporte
Si encuentras algún error o tienes sugerencias, por favor envía un correo electrónico a:  
📧 **`dashuaige282@gmail.com`** (o abre un Issue en GitHub)

---

## 📄 License (开源协议 / ライセンス / 라이선스 / Licencia)

This project is licensed under the [MIT License](LICENSE).
