**繁體中文** | [English](README.en.md)

# Storyboard Simulation 分鏡模擬工作台

把腳本變成分鏡，再到 3D 舞台預覽每一鏡的構圖、走位與運鏡，最後輸出分鏡表 PDF 和動態分鏡影片。

給導演、攝影、美術、製片在開拍或製作之前溝通「畫面要長什麼樣子」用：示意就好、速度優先，所有 AI 產生的內容都能直接在舞台上修改。

![示範：打兩格關鍵影格，攝影機就會動起來](docs/images/demo.webp)

**[⬇ 下載最新版（Windows）](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/releases/latest)**

---

## 能做什麼

### ① 腳本 → 分鏡

貼上或拖進腳本（Word、文字檔），用 AI 拆成分鏡，或自己一鏡一鏡新增。每一鏡都記得對應腳本的哪一段。

![腳本](docs/images/script.png)

分鏡表裡設定每一鏡的景別、角度、運鏡、時長、角色、對白；表格和卡片兩種檢視，也能匯入／匯出 CSV。

![分鏡表](docs/images/shots.png)

### ② 3D 舞台

依照分鏡自動擺好攝影機與角色。「攝影機」視角看到的就是輸出的畫面；「導演」視角從外面看整個場景、攝影機的位置與移動路線。

![攝影機視角](docs/images/stage-camera.png)

![導演視角](docs/images/stage-director.png)

### ③ 關鍵影格與運鏡

在兩個時間各打一格，攝影機、角色姿勢、燈光就會從第一格變到第二格。每個參數（位置、方向、焦距、傾斜）可以分開打格。

![關鍵影格](docs/images/keyframes.png)

### ④ 角色的位置、姿勢與表情

拖曳就能移動角色；姿勢庫一鍵套用站、坐、走、跑、指⋯，也可以拖關節自己擺；表情、手型、視線都能調整。可以匯入自己的角色模型，也支援非人物角色（例如鳥）。

![姿勢與表情](docs/images/pose.png)

### ⑤ 燈光、特效與聲音

燈光預設（白天、黃昏、夜晚、室內⋯）、太陽方向與高度、全景背景；特效佔位（衝擊波、碎片、閃光⋯）讓你預覽時間與位置；配樂、對白、音效三條聲音軌，可以錄音或用 AI 配音。

![燈光](docs/images/lighting.png)

### ⑥ 輸出

- **分鏡表 PDF**：多種版面、每頁幾格，預覽後輸出
- **動態分鏡影片 MP4**：把舞台的攝影機畫面連同聲音輸出
- **版本**：大改之前存一份，之後可以比較或還原；也可以存不同的剪輯版本

![輸出分鏡表](docs/images/sheet-pdf.png)

### ✨ AI 幫忙（選用）

- 把腳本拆成分鏡、補完鏡頭設定
- 🎬 一鍵準備舞台：布景、擺姿勢與表情、設計運鏡
- 用一句話修改分鏡（例如「第 3 鏡改成特寫」）
- 🔁 重做這一鏡：只重新產生不滿意的那一鏡
- 依照場景照片搭出相似的 3D 場景、產生分鏡圖

### 🎓 內建教學

第一次打開軟體就可以上教學：10 堂課、約 20 分鐘，每一步實際動手，做到了就自動往下；每一課也有示範影片。

![教學中心](docs/images/tutorial.png)

---

## 下載與安裝

1. 到 **[最新版本](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/releases/latest)** 下載 `Storyboard-Simulation-Setup-x.y.z.exe`
2. 執行安裝檔，照指示安裝（可以選擇安裝位置）
3. 從桌面或開始選單打開 **Storyboard Simulation**

**系統需求**：Windows 10／11（64 位元）；建議 8 GB 以上記憶體、能跑 3D 的顯示卡（一般內建顯示晶片即可）。

### 出現「Windows 已保護您的電腦」？

安裝檔沒有付費的程式碼簽章，第一次執行時 Windows SmartScreen 可能會擋下。按 **「其他資訊」→「仍要執行」** 就能安裝。

### AI 功能需要另外安裝（選用）

不用 AI 也能使用所有手動功能。要用 AI 時，在電腦上安裝並登入下面其中一個（軟體會自動偵測）：

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（`claude`）
- [Codex CLI](https://github.com/openai/codex)（`codex`，也用來產生分鏡圖）

AI 配音使用 [ElevenLabs](https://elevenlabs.io/)，需要自己的 API 金鑰（在軟體的「設定」裡填入）。

## 自動更新

軟體打開後會在背景檢查這裡有沒有新版本；有的話自動下載，下載好會詢問「重新啟動並更新」，你可以選擇現在或稍後。在「⚙ 設定 → 關於與更新」可以手動檢查，或關閉自動檢查。

更新不會動到你的專案：專案都存在你自己選的資料夾裡。

## 隱私

- 專案（腳本、分鏡、素材）都存在你自己的電腦，不會上傳到任何伺服器
- AI 功能透過你自己安裝的 Claude Code／Codex 執行，內容會傳給你登入的那個服務；AI 配音會把對白傳給 ElevenLabs
- 軟體只會連到這個 GitHub 頁面檢查更新

## 常見問題

**專案存在哪裡？**
新增專案時選一個空資料夾，專案檔（`.sbsproj`）和素材資料夾都放在裡面。整個資料夾複製到別台電腦就能繼續做。

**改壞了怎麼辦？**
所有修改自動儲存，按 Ctrl+Z 一步一步復原；「🕘 版本」可以還原到之前存的版本。

**可以用 Mac 嗎？**
目前只有 Windows 版。

**遇到問題或有建議？**
歡迎在這個頁面的 [Issues](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/issues) 回報。
