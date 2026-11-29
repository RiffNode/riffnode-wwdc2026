<p align="center">
  <img src="icon.png" width="140" height="140" alt="RiffNode App 圖示">
</p>

<h1 align="center">RiffNode</h1>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b></p>

<p align="center">
  <strong>iPad 與 Mac 上「看得見」的吉他效果器。</strong><br>
  組一塊踏板、看見你的聲音、不用手就能控制 —— 全部在裝置上、全部離線。
</p>

<p align="center">
  <a href="#三分鐘上手">上手</a> ·
  <a href="#為什麼做-riffnode">為什麼做</a> ·
  <a href="#riff-notch">Riff Notch</a> ·
  <a href="#功能">功能</a> ·
  <a href="#架構">架構</a> ·
  <a href="#swift-student-challenge-2026">Swift Student Challenge</a>
</p>

<p align="center">
  <a href="#swift-student-challenge-2026"><img src="https://img.shields.io/badge/Swift%20Student%20Challenge-2026%20Winner-F05138?logo=apple&logoColor=white" alt="Swift Student Challenge 2026 得獎者"></a>
  <img src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/SwiftUI-Liquid%20Glass-0A84FF" alt="SwiftUI Liquid Glass">
  <img src="https://img.shields.io/badge/iPadOS%20%7C%20macOS-26-111827" alt="iPadOS 與 macOS 26">
  <img src="https://img.shields.io/badge/Works-Offline-30D158" alt="完全離線">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="MIT 授權"></a>
</p>

<p align="center">
  <img src="screenshots/mac_board.jpg" width="900" alt="Mac 上的 RiffNode：從吉他輸入經過壓縮、綠色 Tube Steamer、藍色 Blue Diver、合唱、類比延遲與殘響，接到金色面板的 Plexus 100 音箱，下方是 Signal Lab">
</p>

吉他效果器通常被一堆術語包圍，而且一顆就要好幾千元。RiffNode 把它變成幾分鐘內就能**看見、摸到、聽到**的東西：把踏板拖進訊號鏈、邊彈邊看波形和頻譜變化、用一句話請裝置上的 AI 調出音色，雙手不離吉他也能點頭切換 preset。

> App 內的文字為英文（Swift Student Challenge 規定作品內容需為英文）。

## 為什麼做 RiffNode

- **沒有吉他也能玩。** Demo 可播放原創的 J-rock 合成分散和弦，或匯入你自己彈的 clean 錄音（可一次匯入多段，在 Input 卡片切換），從踏板前端送入。Demo 不需要麥克風權限；踏板預設關閉，也能整組旁通，比較前後而保留設定。
- **隨時有伴奏。** 內建鼓加貝斯的 groove（C · D · Bm · Em、150 BPM，可換任何小調）同樣即時合成；也可以匯入自己的歌，或讓 Apple Music、Spotify 一起播放。
- **一塊免費、行為像真的效果器盤。** 彩色的實體效果器從吉他輸入一路接到音箱和喇叭箱，順序和真實玩家一樣 —— 排序不尋常時，RiffNode 會解釋它對聲音的影響。連導線都有模擬：線越長，高頻越悶。
- **看見物理作用。** Signal Lab 即時畫出每顆踏板「進去」與「出來」的訊號 —— Distortion 削平峰值、Compressor 壓縮音量、Flanger 的梳狀濾波 —— 並用量測數字說明變化。
- **不用手也能控制。** Vision 臉部追蹤把點頭、歪頭變成切換 preset 與開關踏板，嘴巴則是一顆 wah：張得越開，共振帶通濾波器就從 350 Hz 掃到 2.2 kHz。
- **描述音色，就得到音色。** Foundation Models 聽得懂「surf rock」或「Comfortably Numb solo」，RiffNode 幫你設定好踏板，全程在裝置上，並即時顯示它的思考步驟。
- **邊聽邊學。** 效果器指南裡每一顆都有 **Hear it** 按鈕：demo riff 只經過那一顆踏板，還能和原音 A/B 比較。
- **隱私、離線。** 不需要帳號、不連網、不收集數據。音訊、相機畫面和 AI 提示都不會離開裝置。

## 三分鐘上手

| 步驟 | 怎麼做 | 你會看到 |
| --- | --- | --- |
| 1 | 點 **Try the Demo Riff**，或用 **Connect a Guitar** 接實體吉他 | 引擎啟動；只有實體輸入會要求麥克風權限 |
| 2 | 點 **Take the Tour**（或略過） | 簡短的訊號鏈導覽 |
| 3 | Input 選 Demo：原創分散和弦，或用 **Import Recordings…** 匯入自己的錄音（`⌘D` 播放／停止） | 開一顆踏板，再用 **Bypass pedals to compare** 比較同一段演奏 |
| 4 | 點一顆踏板，或雙擊來開關 | 聲音和頻譜立刻改變，Notch 會顯示變化 |
| 5 | 打開 **Tone Assistant**（`⌘J`），點 *Ambient pad* | 看它一步步挑踏板、設參數，再重建訊號鏈 |
| 6 | 在 Play Along 按 **Groove** 播放 | 任意小調的鼓與貝斯；目前的和弦會亮起 |
| 7 | 打開 **Gesture Control** 並點頭 | 免手切換 preset，Notch 會給回饋 |

> [!TIP]
> 把吉他接上任何 USB 錄音介面，就能即時經過同一條訊號鏈彈奏。快速測試用內建麥克風也可以。

## 畫面

<table>
  <tr>
    <td width="50%"><img src="screenshots/mac_assistant.jpg" alt="Mac 上的 Tone Assistant：Apple Intelligence 回答 surf rock，並開啟 overdrive、reverb、tremolo、chorus、delay"><br><sub><b>Tone Assistant</b> —— 「surf rock」，由裝置上的 Apple Intelligence 回答</sub></td>
    <td width="50%"><img src="screenshots/mac_eq.jpg" alt="Mac 上的 EQ & Tone 分頁：Tone balance 卡片建議 Boost 1 kHz，下方是 parametric EQ 與即時頻譜"><br><sub><b>EQ &amp; Tone</b> —— 聲音落在哪裡，以及一鍵修正的 EQ 調整</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/mac_amp.jpg" alt="Mac 上的音箱與喇叭箱面板：音箱型號、喇叭箱與 IR 選擇、五顆旋鈕，以及在 5 kHz 以上滾降的頻率響應"><br><sub><b>音箱與喇叭箱</b> —— 把破音的沙沙聲濾掉的喇叭</sub></td>
    <td><img src="screenshots/mac_cable.jpg" alt="Mac 上的吉他輸入面板：40 英尺導線、buffer、音量踏板與 noise gate，頻率響應在 2.8 kHz 以上滾降"><br><sub><b>吉他與導線</b> —— 量得到的 tone suck：f = 1/(2π√LC)</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/mac_learn.jpg" alt="Mac 上的 Learn 分頁：踏板圖鑑，二十顆經典踏板排成一面牆，打開 Tube Steamer 顯示電路原理、增益、削波方式與耗電，以及試聽與放到踏板盤的按鈕"><br><sub><b>踏板圖鑑</b> —— 二十顆經典：看電路、聽聲音、放上你的踏板盤</sub></td>
    <td><img src="screenshots/mac_stage.jpg" alt="Mac 上的 Stage Mode：鋁條板面上的擬真踏板盤，第一顆是調音器，九顆經典踏板以跳線和電源線相連，右邊接吉他、左邊接音箱"><br><sub><b>Stage Mode</b> —— 真的踏板盤：調音器在前、跳線、電源，點一下就踩</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="screenshots/mac_board_guide.jpg" alt="Mac 上的 Learn 分頁：組一塊踏板盤，小型踏板盤示意圖在吉他導線、調音器、buffer、踏板、跳線、電源與音箱上標有編號，下方是導線長度的互動說明"><br><sub><b>組一塊踏板盤</b> —— 真實的踏板盤，一次認識一個部分</sub></td>
  </tr>
</table>

## Riff Notch

視窗頂端有一個 Dynamic Island 風格的瀏海，iPad 和 Mac 都有。眼睛看著指板時，它也能給你回饋 —— 對頭部手勢尤其重要，否則手勢完全沒有視覺回應。

| 狀態 | 顯示內容 |
| --- | --- |
| **收合** | 引擎指示燈、即時輸入音量、正在彈的音（音準正確時變綠） |
| **彈出** | preset、踏板、手勢或引擎狀態改變時的短暫提示 |
| **展開** | 調音器、IN/OUT 電平表、開始/停止、上一個/下一個 preset、可點選開關的踏板 |

點一下或按 `⌘K` 展開。形狀、狀態與彈簧動畫參考 [NotchDrop](https://github.com/Lakr233/NotchDrop)，以單一可動畫的 SwiftUI `Shape` 重寫，讓它能在 iPad 與 Mac Catalyst 的 App Playground 中運作。

## 功能

### 即時效果器

11 種效果器，建構在 `AVAudioEngine` 上。每顆踏板都依訊號鏈順序接好，開關只是即時 bypass。Chorus、Flanger、Phaser、Tremolo、類比風格的 Delay，以及 Overdrive（soft clip）、Distortion（hard clip）、Fuzz 這三種削波器，都在自製的 in-process **Audio Unit** 中以真正的 DSP 運作 —— 每一顆旋鈕都會改變訊號。

效果器盤的配置和真的一樣：**吉他 → 輸入級 → 踏板 → 音箱 → 喇叭箱**。

| 階段 | 模擬的內容 |
| --- | --- |
| 吉他與導線 | 拾音器（約 2.5 H）與導線（每英尺約 30 pF）形成共振低通，f = 1/(2π√LC)：3 英尺在 7.3 kHz 以上滾降，60 英尺降到 2.3 kHz。效果器盤前端的 buffer 可以保住高頻；另有音量踏板與 noise gate |
| 踏板 | 可拖曳排序；遇到不尋常的順序（時間類效果放在破音前、fuzz 不在第一顆……）會提示並解釋對聲音的影響，一鍵排回標準順序 |
| 音箱 | 五台經典音箱，加上現代高增益與 Neural Amp Modeler：不對稱的真空管前級、依原電路放在前級之前或之後的 Bass／Mid／Treble 音色控制、後級飽和 |
| 喇叭箱 | 1×12、2×12、4×12 喇叭模型 —— 5 kHz 以上的滾降讓刺耳的破音變成吉他音色 —— 也可以載入自己的 **IR 檔**（.wav），即時卷積 |

| 類別 | 效果器 |
| --- | --- |
| 動態 | Compressor |
| 濾波與音高 | Parametric EQ（10 段、可拖曳曲線、14 種 preset） |
| 增益／破音 | Overdrive · Distortion · Fuzz |
| 調變 | Chorus · Phaser · Flanger · Tremolo |
| 時間與空間 | Delay · Reverb |

**14 組內建 preset**，涵蓋 Clean、Crunch、Heavy、Ambient —— 從 *Slapback Echo* 到 *Djent Machine* 和 *Shoegaze*。**Stage Mode** 是現場演出用的踏板盤，配置照真的來：鋁條板面、吉他從右邊接入、左邊接到音箱、第一顆是調音器（調音時靜音）、直角插頭的跳線、從板子下方電源拉上來的 9V 線 —— 所有踏板一次排滿畫面，點一下就踩。preset 名稱遠遠就看得清楚，下方有 Looper、整組旁通與調音靜音；觸控、鍵盤、MIDI 腳踏或頭部手勢都能控制，演出時螢幕不會變暗。

### 經典效果器與音箱

20 顆經典踏板與 5 台經典音箱，依原版電路的運作方式調出聲音：Tube Screamer 式的中頻隆起、Blues Driver 開闊又不對稱的削波、Big Muff 挖空中頻的厚重 fuzz。點踏板名稱就能換成同類的其他經典款；三個破音位置可以放任何一顆破音，像真的踏板盤一樣疊兩顆 overdrive。

<details>
<summary><b>20 顆踏板與 5 台音箱</b> —— 各自參考哪一款、電路做了什麼</summary>

| RiffNode 踏板 | 參考的原版 | 電路的作用 |
| --- | --- | --- |
| Tube Steamer | Ibanez TS808 Tube Screamer | 約 720 Hz 以上軟削波、低頻乾聲混回：中頻推力 |
| Blue Diver | Boss BD-2 Blues Driver | 不對稱的分離式削波、低頻切得少：開闊、像音箱的破音 |
| Copper Pegasus | Klon Centaur | 乾聲與鍺二極體削波路徑混合：透明的推升，越推越毛 |
| Compulsive Drive | Fulltone OCD | MOSFET 柔和膝點，保留撥弦起音 |
| Sunny Drive | Boss SD-1 | 不對稱二極體：較亮的 Tube Screamer 近親 |
| The Mouse | ProCo RAT | 約 60 dB 運放增益、硬削波、反向的 filter |
| Dirt Station | Boss DS-1 | 硬削波加上挖空中頻的音色控制 |
| Plus Sign | MXR Distortion+ | 鍺二極體、沒有音色旋鈕 |
| Heavy Mettle | Boss HM-2 | 兩級增益與挖空中頻的 EQ：「電鋸」聲 |
| Fuzz Grin | Arbiter Fuzz Face | 兩顆電晶體、不對稱削波，吉他音量轉小就變乾淨 |
| Big Fluff | Electro-Harmonix Big Muff Pi | 兩級削波與挖中頻的音色 |
| Dino Comp | MXR Dyna Comp | 快速起音的壓縮，鄉村 chicken-pickin' |
| Cloud Ensemble | Boss CE-2 | BBD 合唱 |
| Orange Ninety | MXR Phase 90 | 四級 all-pass、一顆速度旋鈕 |
| Uni-Wave | Shin-ei Uni-Vibe | 不一致的相位級與像燈泡般起伏的掃動 |
| Electric Mystery | Electro-Harmonix Electric Mistress | 慢速、短延遲的鑲邊 |
| Tremor Two | Boss TR-2 | 從正弦到方波的音量顫動 |
| Carbon Paper | MXR Carbon Copy | 類比延遲：每次重複更暗更暖 |
| Digital Dee | Boss DD-3 | 乾淨穩定的數位重複 |
| Holy Pail | Electro-Harmonix Holy Grail | 一顆旋鈕的殘響 |

| RiffNode 音箱 | 參考的原版 | 個性 |
| --- | --- | --- |
| Twain '65 | Fender Twin Reverb（blackface） | 音色控制在破音前、中頻凹陷、bright 電容、超大動態空間 |
| Tweedle '59 | Fender Bassman 5F6-A（tweed） | 中頻飽滿、很早開始破 |
| Top Boost 30 | Vox AC30 Top Boost | 清脆的 A 類中高頻 |
| Plexus 100 | Marshall 1959 Super Lead（plexi） | 音色控制在前級之後：中頻穿透破音 |
| Brit 800 | Marshall JCM800 2203 | 串接前級：緊實的 80 年代搖滾 |

</details>

踏板與音箱的名稱、面板與外殼都是 RiffNode 原創，沒有使用任何 Logo 或複製圖案。提到原版型號只是為了說明聲音；所有商標屬於其擁有者，RiffNode 與它們沒有任何關係，也未獲得背書。

### 免手 Vision 控制

| 手勢 | 預設動作 |
| --- | --- |
| 點頭向下／向上 | 下一個／上一個 preset |
| 頭向左／右歪 | 全部關閉／全部開啟 |
| 張嘴 | Wah —— 閉嘴是 heel down（暗），張開是 toe down（亮） |
| 挑眉 | 開關 Compressor（Stage Mode 中為瞬間增益） |

### 裝置上的 AI 與分析

- **Tone Assistant** —— 用一般英文聊天。點名踏板的指令（「more reverb」）在本機即時、精準處理；描述性的請求（「Comfortably Numb solo」）交給 Foundation Models，以 `@Generable` 描繪出聲音的輪廓（風格、gain、空間感、代表性踏板），再由「食譜」設定旋鈕 —— 實測模型很會辨認音樂，但直接給數字並不可靠。輸出採串流，聊天畫面會顯示模型正在做什麼。
- **Learn** —— 四個章節，從大卡片挑選。*組一塊踏板盤* 帶你走過真實踏板盤的每個部分：吉他導線、調音器、buffer、踏板順序、跳線、電源、音箱；可以拖動導線長度看拾音器截止頻率變化、計算你自己踏板的耗電，並看到串接電源造成的接地迴路雜音。*踏板圖鑑* 把二十顆經典做成擬真踏板，可以試聽（與乾聲 A/B）並放上踏板盤；*效果器類型* 與 *聲音科學* 解說各家族與背後的物理。
- **Signal Lab** —— 在選取的踏板前後各裝一個 tap，顯示處理前後的波形、音量包絡和頻譜，並量測 peakiness、音量範圍、亮度和音符間的空隙。
- **Play Along** —— 內建 groove 可選任意小調與速度，會標示目前的和弦和適合 solo 的音階；也可以播自己的歌，或讓 Apple Music（iPad 上可直接控制）與 Spotify 一起播放。
- **誠實的備援** —— RiffNode 會檢查 `SystemLanguageModel.availability`。沒有 Apple Intelligence 時改由離線的音色比對回答，每則回覆都會標示是哪一個引擎回答的。
- **和弦 → 音色建議** —— 穩定按住一個和弦時，RiffNode 會建議相配的音色，一鍵即可套用。
- **調音器與 Tone balance** —— Input 卡片內有精準到 cent 的調音器與和弦偵測；EQ 分頁上方的 Tone balance 卡片會告訴你聲音主要落在哪個頻段（bass、body、mids、bite、air）、用白話解釋，並一鍵套用對應的 EQ 調整。背後是 FFT（Accelerate / vDSP）與自相關音高偵測；同一份即時頻譜也畫在 Parametric EQ 曲線後方。

### 練習、分享與現場控制

- **低延遲** —— 約 5 ms 的 I/O 緩衝區，設定頁顯示實測的「弦到耳朵」延遲；使用藍牙耳機（多 100–200 ms）時會提醒。
- **復原與自動儲存** —— 踏板盤的每次修改（踏板、順序、型號、旋鈕、音箱、EQ，以及前面的導線、buffer 和 noise gate）在停止變動後成為一個復原步驟，拖一次旋鈕只算一步；踏板盤會自動儲存，下次開啟就回來。
- **同款疊兩顆** —— 疊兩顆 overdrive，或一短一長兩顆 delay：同類型的第二顆以後各有自己的音訊單元，Signal Lab 也只擷取你選的那一顆。
- **Looper** —— 一顆踩踏開關：錄音、播放、疊錄、undo。錄的是音箱輸出，所以只會疊上你的吉他。
- **節拍器** —— 第一拍重音，可一鍵對齊 groove 的速度。
- **Neural Amp Modeler** —— 載入真實音箱的 `.nam` 擷取檔。以 Accelerate 移植 NeuralAmpModelerCore 的 WaveNet，同時支援原始的 A1 與新的 A2 擷取檔（可縮放容器 —— 使用完整大小的模型 —— 加上每層不同的 kernel、LeakyReLU 與時間向的 head）。逐樣本與參考實作比對：訊雜比 132–135 dB、即時速度的 13–22 倍。點踏板盤最右邊的音箱，選 **Load a NAM capture…**；實驗性選項（FiLM 調變、層內縮放）會明確提示不支援，不會播放錯誤的聲音。
- **分享音色** —— 把踏板、音箱與 EQ 匯出成小小的 JSON 檔，或匯入別人的。
- **MIDI 踏板** —— USB 或藍牙 MIDI 踏板：Program Change 切換 preset；CC 80/81 下一個／上一個、CC 82 looper、CC 83 靜音。
- **iOS / macOS 27** —— 匯入的歌曲用 Music Understanding framework 在裝置上分析（調性、速度、段落、solo 音階）；Tone Assistant 也能透過 Foundation Models 的圖片輸入，從照片建議音色。

### 無障礙

- 文字跟著系統字級（Dynamic Type）縮放；踏板與音箱的繪圖保持實體硬體的固定大小，固定尺寸的控制項最大放到特大。
- 「減少動態效果」會讓動態背景與指示停住；「降低透明度」會拿掉玻璃後方的彩色光球；「增加對比」讓玻璃卡片有清楚的邊框。
- 旋鈕可以用 VoiceOver 上下滑動調整；踏板、調音器與 Stage Mode 的腳踏開關都有語音標籤與數值。
- **聽得到的圖表** —— EQ 曲線、拾音器與導線的頻率響應，以及 Signal Lab 的前後對照圖，都會把自己描述成圖表（`AXChartDescriptor`）。VoiceOver 會讀出座標軸與摘要（例如「boost 3 dB at 1.0 kHz」），可以逐點查看數值，也能用 Audio Graph 把曲線播成高低起伏的音調。
- EQ 的每個頻段都是一個 VoiceOver 元素：上下滑動調整增益，用「Raise / Lower frequency」動作一次移動三分之一個八度。

### 鍵盤快捷鍵（Mac 與 iPad）

<details>
<summary>顯示全部快捷鍵</summary>

| 快捷鍵 | 動作 |
| --- | --- |
| `⌘↩` | 開始／停止引擎 |
| `⌘D` | 播放／停止 demo riff |
| `⌘←` `⌘→` | 上一個／下一個 preset |
| `⌘K` | 展開／收合 Riff Notch |
| `⌘J` | 開啟／關閉 Tone Assistant |
| `⌘1` – `⌘3` | Pedalboard · EQ & Tone · Learn |
| `⌘Z` · `⇧⌘Z` | 復原 · 重做踏板盤的任何修改 |
| `⌃⌘S` | 顯示或隱藏側欄 |
| `1` – `9` | Stage Mode：踩第 1–9 顆踏板 |
| `←` `→` · `L` · `B` · `T` · `Esc` | Stage Mode：preset · Looper · 整組旁通 · 調音靜音 · 離開 |

</details>

## 技術

| 元件 | 技術 | 用途 |
| --- | --- | --- |
| 語言 | Swift 6 | 嚴格並行檢查、`Sendable` 音訊資料 |
| UI | SwiftUI · Liquid Glass | `glassEffect`、`GlassEffectContainer`、30–60 fps 的 `Canvas` 視覺化 |
| 音訊 | AVFoundation | `AVAudioEngine`、`AVAudioUnit` 效果器、input tap、player node |
| DSP | Accelerate（vDSP） | FFT 頻譜、自相關音高偵測 |
| 視覺 | Vision | `VNDetectFaceLandmarksRequest` 偵測頭部與臉部手勢 |
| AI | Foundation Models | 裝置上的 `LanguageModelSession`，搭配 `@Generable` 音色描述 |
| 狀態 | Observation | `@Observable` 的 view model 與服務 |

## 架構

RiffNode 採用 **MVVM** 與 **Clean Architecture**：Presentation 和 Data 都只依賴只用 Foundation 的 Domain，彼此不互相依賴。

- **小而專一的能力 protocol** —— 每個畫面明確宣告它能用引擎的哪些功能。
- **單一組合根** —— `AppDependencies` 只持有 protocol；它的 `live()` 是唯一寫出具體型別的地方，所以 view model 在測試裡可以用假的實作來跑。
- **即時安全的音訊** —— 自製的 `AUAudioUnit`，音訊執行緒上不配置記憶體、不用鎖；11 個 DSP 階段的踏板盤實測約為即時速度的 59 倍。

架構圖、資料夾結構、SOLID 說明、實作細節與測試都在 **[docs/ARCHITECTURE.zh-TW.md](docs/ARCHITECTURE.zh-TW.md)**。

## 開始使用

### 需求

- iPadOS 26 或 macOS 26（Apple silicon）
- iPad 或 Mac 上的 Swift Playgrounds，或 Xcode 26 以上
- 選用：吉他與 USB 錄音介面；手勢功能需要前鏡頭

### 執行

```bash
git clone https://github.com/RiffNode/riffnode-wwdc2026.git
open riffnode-wwdc2026/RiffNode.swiftpm
```

用 Swift Playgrounds 或 Xcode 開啟 `RiffNode.swiftpm`，在 iPad 或 **My Mac** 上執行。iPad 模擬器可以使用 demo riff；即時吉他輸入與手勢需要實機。

測試與 DSP 效能量測都在 `scripts/` 裡 —— 見[測試](docs/ARCHITECTURE.zh-TW.md#測試)。

## Swift Student Challenge 2026

RiffNode 獲 Apple 選為 **2026 Swift Student Challenge 得獎作品** —— 全球 350 位得主之一，也是今年台灣的 8 位得主之一（亦收錄於 [wwdc/2026](https://github.com/wwdc/2026) 社群名錄）。

<p align="center">
  <img src="screenshots/wwdc26-keynote-winners-wall.jpg" width="860" alt="WWDC26 舞台上的得獎名單牆，標出 Yu-Jia, Taiwan">
  <br><sub>WWDC26 舞台上 —— 名單牆上的 <b>Yu-Jia, Taiwan</b></sub>
</p>

<p align="center">
  <img src="screenshots/wwdc26-apple-park-stage.jpg" width="860" alt="WWDC26 Apple Park 的舞台：上面是 2026 Swift Student Challenge 全體得獎者名單牆">
  <br><sub>Apple Park，加州 Cupertino · WWDC26，2026 年 6 月 8 日 —— 今年全體得獎者的名單牆</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="screenshots/ssc-2026-winner-certificate.jpg" alt="Apple 寄給梁祐嘉（Yu-Jia Liang）的 Swift Student Challenge 2026 得獎信"><br><sub>Apple 的得獎信</sub></td>
    <td width="50%"><img src="screenshots/ssc-2026-winner-card.jpg" alt="印著 SwiftStudentChallenge(classOf: twentytwentysix, achievement: .winner) 的得獎卡片"><br><sub>得獎卡片 —— <code>achievement: .winner</code></sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="screenshots/ssc-2026-winner-notice.jpg" alt="Apple Developer 網頁：恭喜你獲選為 Swift Student Challenge 2026 得獎者"><br><sub>Apple Developer 上的得獎通知</sub></td>
  </tr>
</table>

### 獎品

<img src="screenshots/ssc-2026-prize-airpods-max.jpg" width="320" align="right" alt="開箱的 AirPods Max，得獎獎品">

2026 年的每位得主都獲得：

- Apple 的**個人化得獎證書**
- **一年** Apple Developer Program 個人會員
- **AirPods Max 2**
- 受邀申請參加 6 月 8 日揭開 WWDC26 序幕的 **Apple Park 特別活動**

<br clear="right">

### 比賽規則與 RiffNode 的對應

| 規則 | RiffNode |
| --- | --- |
| 個人作品，**App Playground**（`.swiftpm`）壓縮後 **25 MB 以內** | 原始投稿使用單一 `.swiftpm`，riff、伴奏、鼓聲皆即時合成，沒有模型；目前版本仍不內含音檔，Demo 錄音由使用者自行匯入 |
| **完全離線**（評審時網路關閉） | 沒有網路請求；Apple Intelligence 在裝置上執行，並有離線備援 |
| **三分鐘內**可以體驗完 | 第一個畫面就能使用 demo riff、Signal Lab 與 Tone Assistant |
| 使用 **Swift Playgrounds 4.6+ 或 Xcode 26+** 製作 | Swift 6、SwiftUI、iPadOS / macOS 26 |
| App 內文字與書面回答使用**英文** | App 內所有文字皆為英文 |

它把底層訊號處理、電腦視覺與裝置端 AI 結合起來，讓音樂科技成為可以親手探索的東西，而不只是讀到的知識。當初提交給 Apple 評審的原始壓縮檔保留於 [RiffNode.swiftpm.zip](RiffNode.swiftpm.zip)（同時附於 [GitHub Release](https://github.com/RiffNode/riffnode-wwdc2026/releases/tag/v1.0)）；`RiffNode.swiftpm/` 則是賽後持續精進的版本，陸續加入了 Signal Lab、Play Along、Stage Mode、Neural Amp Modeler 與混合式 Tone Assistant。

### 媒體報導與校方專訪

<table>
  <tr>
    <td width="50%"><img src="screenshots/ntou-homepage-feature.jpg" alt="國立臺灣海洋大學首頁輪播：海大梁祐嘉開發吉他效果器 APP 獲蘋果 WWDC26 學生挑戰賽獎"><br><sub>登上<a href="https://www.ntou.edu.tw">國立臺灣海洋大學</a>首頁焦點</sub></td>
    <td width="50%"><img src="screenshots/ntou-csie-homepage-feature.jpg" alt="國立臺灣海洋大學資訊工程學系首頁輪播：海大梁祐嘉開發吉他效果器 APP 獲蘋果 WWDC26 學生挑戰賽獎"><br><sub>登上<a href="https://cse.ntou.edu.tw">海大資工系</a>首頁焦點</sub></td>
  </tr>
</table>

| 日期 | 媒體／單位 | 報導／影片 |
|---|---|---|
| 2026-07-22 | 國立臺灣海洋大學資工系（YouTube） | [相信自己，海大資工可以幫助你](https://www.youtube.com/watch?v=r2JHqG0WFHk) |
| 2026-05-11 | 1111 人力銀行 | [海大生開發AI吉他效果器APP 獲蘋果 WWDC學生挑戰賽](https://www.1111.com.tw/news/165780/amp/) |
| 2026-05-08 | 國立臺灣海洋大學 NTOU | [海大梁祐嘉開發吉他效果器APP 獲蘋果WWDC26學生挑戰賽獎](https://mprp.ntou.edu.tw/p/404-1017-124963.php?Lang=zh-tw) *（登上[海大首頁](https://www.ntou.edu.tw)與[海大資工系首頁](https://cse.ntou.edu.tw)焦點）* |
| 2026-05-08 | 中央社 CNA | [海大梁祐嘉開發吉他效果器APP 獲蘋果WWDC學生挑戰賽獎](https://www.cna.com.tw/postwrite/chi/432895) |
| 2026-05-08 | 聯合報 | [蘋果WWDC26學生挑戰賽 海大梁祐嘉吉他APP獲獎](https://udn.com/news/story/6928/9489917) |
| 2026-05-08 | 中華日報／LINE TODAY | [海大學生梁祐嘉奪蘋果獎 研發吉他App成台灣之光](https://today.line.me/tw/v3/article/qozD97K) |
| 2026-05-08 | yam 蕃薯藤 | [海大梁祐嘉開發吉他效果器APP 奪蘋果WWDC26學生大獎](https://n.yam.com/Article/20260508583843) |
| 2026-05-08 | 商傳媒 SunMedia | [海大梁祐嘉開發吉他效果器APP 奪蘋果WWDC26學生大獎](https://sunmedia.tw/news/collaborative/18cmhwJUr281cm8jxctonsG8tKdrwHQ1dbg9ths3lkpM5nC41pFB) |
| 2026-05-08 | MarketersGo | [海大梁祐嘉開發吉他效果器APP 奪蘋果WWDC26學生大獎](https://www.marketersgo.com/%E5%AA%92%E9%AB%94%E6%96%B0%E8%81%9E/202605/%E6%B5%B7%E5%A4%A7%E6%A2%81%E7%A5%90%E5%98%89%E9%96%8B%E7%99%BC%E5%90%89%E4%BB%96%E6%95%88%E6%9E%9C%E5%99%A8app%E3%80%80%E5%A5%AA%E8%98%8B%E6%9E%9Cwwdc26%E5%AD%B8%E7%94%9F%E5%A4%A7%E7%8D%8E/) |
| 2026-04-20 | 數位時代 | [蘋果Swift Student Challenge揭曉，台灣8人得獎！](https://www.bnext.com.tw/article/90716/swift-student-challenge) |
| 2026-04-15 | NOWnews 今日新聞 | [蘋果WWDC學生賽8台生獲獎！](https://www.nownews.com/news/6807253) |
| 2026-04-15 | 壹哥的科技生活／LINE TODAY | [從 8 名 Swift Student Challenge 得獎學生看趨勢：AI 正在重構新世代開發者的競爭能力](https://today.line.me/tw/v3/article/kEo3j5L) |
| 2026-04-14 | ETtoday 新聞雲 | [蘋果WWDC學生挑戰賽創紀錄 8組獲獎、「晶片製程模擬」台味十足](https://www.ettoday.net/news/20260414/3148433.htm) |
| 2026-04-14 | T客邦 | [蘋果 WWDC26 學生挑戰賽：台灣 8 位學生獲獎](https://www.techbang.com/posts/128826-apple-wwdc26-taiwan-students-ai-ar-winners) |
| 2026-04-14 | 聯合新聞網 科技 | [蘋果WWDC 2026 Swift學生挑戰賽：台灣8名學子入圍創紀錄](https://tech.udn.com/tech/story/123153/9439619) |
| 2026-04-14 | BigMedia 鉅聞天下 | [台灣學生WWDC大放異彩！8組作品獲獎創紀錄 晶片製程模擬App展現濃厚台灣特色](https://www.bigmedia.com.tw/article/1776154821815) |
| 2026-04-13 | 自由時報 3C科技 | [蘋果2026 WWDC學生挑戰賽！台灣8名學子獲獎 創歷年新高](https://3c.ltn.com.tw/news/65700) |
| 2026-04-13 | 科技新報 | [歷年來最多！2026 WWDC Swift Student Challenge 獲獎學生達 8 位](https://technews.tw/2026/04/13/2026-wwdc-swift-student-challenge-taiwan/) |
| 2026-04-13 | 癮科技 Cool3c | [台灣 8 名學生入圍蘋果 WWDC 2026 Swift 挑戰賽 生成式 AI 時代創意為王](https://www.cool3c.com/article/247715) |
| 2026-04-13 | Mashdigi | [蘋果WWDC 2026 Swift學生挑戰賽：台灣8名學子入圍創紀錄，從生成式AI輔助開發看見「創意為王」](https://mashdigi.com/apples-wwdc-2026-swift-student-challenge-a-record-breaking-8-students-from-taiwan-were-shortlisted-showcasing-creativity-is-king-in-generative-ai-assisted-development/) |

## 致謝

- Lakr Aream 的 [NotchDrop](https://github.com/Lakr233/NotchDrop)（MIT）—— 瀏海形狀、狀態與彈簧動畫的靈感來源。
- Steven Atkinson 的 [NeuralAmpModelerCore](https://github.com/sdatkinson/NeuralAmpModelerCore)（MIT）—— RiffNode 的 WaveNet 移植所依循、並用來比對驗證的參考實作。
- 效果器的歷史與訊號鏈知識取材自常見的吉他器材知識，為本專案重新撰寫。

## 授權

RiffNode 原始碼以 [MIT 授權](LICENSE) 釋出。App 不內含任何第三方音檔。

<p align="center">
  由梁祐嘉（Jesse）用 ❤️ 為音樂而作
</p>
