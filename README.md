# 好用開源程式收集

本倉庫集中整理可自由檢視原始碼的程式，方便查閱功能、授權、使用說明與下載位置。目前收錄 **9 組、共 12 套程式／Agent 技能／上游參考資源**（其中 THREE Particles Editor 授權待確認，僅保存上游參照）。

## 📚 收錄程式一覽（9 組／12 套）

1. **[上帝之眼（原版）](GIS 地理資訊/上帝之眼/)** — 以 CesiumJS 為核心的 3D 地球與即時地理資訊觀察工具，整合交通、衛星、CCTV 與其他空間資料，供全球場景探索與延伸開發。
2. **[上帝之眼・台灣版](GIS 地理資訊/gods-eye-taiwan-desktop/)** — 在 3D 地球基礎上整合臺灣地形、建物、道路、圖資套疊、AI 空間助理、交通規劃、CCTV 辨識及電影式空拍，適用於空間觀察與 GIS 查核。
3. **[GeoLibre](GIS 地理資訊/GeoLibre/)** — 開源地理資訊分析與資料處理工具，可搭配瀏覽器、桌面及 Jupyter 工作流程，進行地圖呈現、空間分析與地理資料處理。
4. **[去識別化開源工具](文件與隱私工具/去識別化開源工具/)** — 由 Dean Lin 開發的瀏覽器端個資遮罩工具，可處理 PDF、Word、Excel、文字及掃描文件（OCR），支援偵測、人工覆核、遮罩與部分模式下的編碼還原。**[影片介紹](https://youtu.be/Mx7d0nSF61k?si=H4T6W59ZNNS0X08y)**。 [安全檢核](文件與隱私工具/去識別化開源工具/collection-review/README.md)。
5. **[REA－萬物逆向工程](AI Agent 工具/REA-萬物逆向工程/)** — AI Agent／MCP 逆向分析工具，可分析 JavaScript、網站、桌面應用和二進位檔。此處僅為原始碼備份；使用前請閱讀[風險檢核](AI Agent 工具/REA-萬物逆向工程/collection-review/README.md)。
6. **[FreeLLMAPI－免費AI統一管理工具](AI Agent 工具/FreeLLMAPI-免費AI統一管理工具/)** — 統一管理多家免費 LLM 供應商、OpenAI 相容 API 與模型故障轉移；以固定 v0.16.14 Git 子模組方式收錄原始碼指標（非獨立原始碼鏡像），不部署服務。使用前請閱讀[風險評估](AI Agent 工具/FreeLLMAPI-免費AI統一管理工具/collection-review/SECURITY-REVIEW.md)。
7. **[提升 Agent 效率及降低 Token 技能集](AI Agent 工具/提升Agent效率及降低%20token%20技能集/)** — 集中收錄 [andrej-karpathy-skills](AI Agent 工具/提升Agent效率及降低%20token%20技能集/andrej-karpathy-skills/)、[Ponytail](AI Agent 工具/提升Agent效率及降低%20token%20技能集/ponytail/) 與 [MarkItDown](AI Agent 工具/提升Agent效率及降低%20token%20技能集/markitdown/) 三個上游專案，以固定版本 Git 子模組保存；前兩者提升程式 Agent 的精簡與查核品質，後者將文件轉成適合 LLM 處理的 Markdown。

8. **[像素特效與動畫庫（pixelfx）](遊戲特效/像素特效與動畫-pixelfx/)** — 244 種程式化像素視覺特效、12 套完整攻擊招式與 Claude Code Skill；支援網頁、Godot、Unity 與 Sprite Sheet 匯出。**完整原始碼副本**，中文 README；已移除非 MIT 的專有字型、限制本機展示伺服器。詳見[安全與授權檢核](遊戲特效/像素特效與動畫-pixelfx/SECURITY-REVIEW.md)。

9. **[3D 粒子特效引擎與編輯器（THREE Particles + Editor）](遊戲特效/3D粒子特效-THREE-Particles/)** — 3D Mesh 粒子、火球、命中、Ribbon 光軌與粒子視覺化編輯器；主引擎為 MIT，Editor 無獨立 LICENSE，僅以固定 SHA Git 子模組保存上游**來源指標**。**尚不相容現有《幻靈奇旅》的 Three.js r128，不能直接複製使用**。閱讀 [繁體中文 README](遊戲特效/3D粒子特效-THREE-Particles/README.md)、[安全檢核](遊戲特效/3D粒子特效-THREE-Particles/SECURITY-REVIEW.md) 與 [六套方案比較](遊戲特效/3D粒子特效-THREE-Particles/COMPATIBILITY-6-PROJECTS.md)。

> 各專案的授權及使用限制以其資料夾內 LICENSE、README 與原作者公告為準。去識別化工具的 GitHub Pages 公開可用性尚待獨立驗證，請勿直接上傳機敏資料進行未驗證的測試。

## 🎮 遊戲參考資源（未確認開源授權，不計入上列開源程式）

- **[Novice Survivors（RO 風格倖存者）](遊戲參考資源/Novice%20Survivors/README.md)** — 免費同人網頁遊戲；僅收錄官方入口、技術與授權說明，未轉載遊戲程式碼或素材。

## 📁 倉庫結構

```text
good-open-source-collection/
├─ GIS 地理資訊/               # 地理資訊與 3D 地球相關專案
│  ├─ 上帝之眼/               # 3D 地球與即時 GIS 觀察原版
│  ├─ gods-eye-taiwan-desktop/ # 上帝之眼・台灣版
│  └─ GeoLibre/               # 地理空間資料處理工具
├─ AI Agent 工具/              # Agent、LLM 與逆向工程相關工具
│  ├─ REA-萬物逆向工程/        # REA 原始碼與子模組備份
│  ├─ FreeLLMAPI-免費AI統一管理工具/ # 固定版本 FreeLLMAPI 子模組與安全檢核
│  └─ 提升Agent效率及降低 token 技能集/ # 三項 Agent 效率與文件轉換工具（固定版本子模組）
├─ 文件與隱私工具/             # 文件處理與個資保護
│  └─ 去識別化開源工具/        # 文件個資遮罩與去識別化
├─ 遊戲特效/                   # 遊戲／即時視覺特效相關專案
│  ├─ 像素特效與動畫-pixelfx/       # pixelfx 原始碼、繁中說明與安全檢核
│  └─ 3D粒子特效-THREE-Particles/   # 引擎、Editor 固定子模組來源與風險報告
├─ 遊戲參考資源/               # 未確認授權的遊戲上游參考連結
│  └─ Novice Survivors/       # 官方入口與授權說明（非程式包）
├─ .github/workflows/          # 必要的自動化工作流程
└─ README.md                   # 本專案總覽
```

> 註：`.github/workflows/` 內的匯入流程為歷史紀錄，其 `TARGET` 仍指向 2026-11 重新分類前的原始路徑；如需重跑，請先更新該路徑。

**整理紀錄（2026-10-17）**：已刪除「全台灣3D建物基本資訊圖層」及專用批次擷取工作流程；不再列為本倉庫收錄項目。

---

## 各程式詳細介紹

## 1. 上帝之眼原版

資料夾：

```text
GIS 地理資訊/上帝之眼/
```

來源專案：

https://github.com/bilawalsidhu/gods-eye-view

用途：

- CesiumJS 3D 地球
- 即時空間資料與圖層
- CCTV、交通、衛星、地震等資料來源
- 作為「上帝之眼・台灣版」的上游基礎

詳細使用方式與原作者說明，請進入：

```text
GIS 地理資訊/上帝之眼/README.md
```

---

## 2. 上帝之眼・台灣版

[進入程式資料夾與完整安裝說明](GIS 地理資訊/gods-eye-taiwan-desktop/README.md)。以 God’s Eye View 與 Cesium 為核心，提供繁體中文瀏覽器介面及本機 Node 服務。

- 本版本只保留瀏覽器流程；不需 Rust、Tauri 或 WebView2。金鑰由 Windows DPAPI 加密保存。
- Google 擬真 3D 初始底圖、OSM 名稱標籤、NLSC 建物與台灣地形，保留官方座標；同載建物採真實 1 倍高程。
- 內建全臺道路、水系、水域、海岸線與官方鐵路，支援 22 縣市及 368 鄉鎮市區界。
- TomTom 路線與行車示意使用原創彩色汽車／機車 3D 模型，三種車身顏色分別保存，只顯示完整模型，遠距維持可見、摘要視窗可拖曳／縮小，虛線顏色、粗細可調；移除 GPS 導航及 AI 查核行程規劃。
- AI智慧大眾運輸整合TDX真實候選，表單／自然語言共用車種、車廂及混合乘客偏好；獨立官方票價引擎、可調TTL快取、來源與日期驗證、費用／時間比較，結果統一進AI空間助理。七種旅程模型由Blender製作，虛線粗細與顏色可保存，地圖路段可查看票價來源；官方未核實資料保持未知。見 [v27票價引擎與驗收限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v27-fare-engine-20261006.md)。
- v28 修正安全分類被當成AI回答及推理耗盡回答額度；免費文字模型輪替不限前三個。旅程問題在AI空間助理提出三項修正建議，使用者確認才重查，保留混合票種與中繼點。見 [v28實測與資料限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v28-assistant-transit-20261006.md)。
- v29 新增「按 AI 建議執行」與規劃結論、官方票價查核及有依據估算、自動 3D 旅程展示與導航配色區分；加入手繪軌跡刪除，修正航機第三人稱重疊。見 [v29驗收與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v29-transit-execution-20261006.md)。
- v30 修正運輸建議按鈕／文字確認與自動規劃結論；TDX 真實服務狀態、官方重試倒數及官方票價網頁擷取接入既有 AI 空間助理。見 [v30 驗收與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v30-transit-assistant-20261006.md)。
- CCTV 每頁 12 路，一鍵本機 YOLOX／ONNX 辨識，固定截圖與完整結果統一進 AI 空間助理；記錄可匯出 JPEG、Markdown 與 metadata。
- 電影空拍只保留手繪／自由兩模式，檢查目前場景地形與建物安全體積，支援六種可編輯拍攝範例、已驗走廊重用及提前檢查、OpenRouter參數格式驗證與自動免費備援修正、本機 WebM 預覽、手動匯出與記錄，Esc 停止不自動下載，不需要 AI Key。
- AI 空間助理、空拍與 CCTV 採共用可拖曳、縮放、縮小、隱藏與叫回的浮動視窗；保留專案、GIS、飛機視角、語音及資源控管。
- Gemini 語音可辨識明確圖資與區域、接續回答及提出候選，四種回覆角色及風格本機儲存、原生音訊平滑播放；地點使用深色矩形白字標籤，依名稱調整並緩慢閃爍五秒後消失；預設Gemini3.8、可選3.1並顯示雙色字幕；已修正搜尋設定造成的額度中斷，原Key已通過真實語音辨識抽測。最新驗收與限制見 [v25空拍補驗](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v25-aerial-20261005.md)、[v24歷史驗收](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v24-acceptance-20261005.md)、[人工清單](GIS 地理資訊/gods-eye-taiwan-desktop/docs/voice-v22-manual-checklist-20261004.md)。

### 安裝瀏覽器版

先安裝 Git、Node.js 24.14 以上的 24.x 或 26.x及 Google Chrome：

```powershell
git clone https://github.com/ymguan3-boop/good-open-source-collection.git
cd good-open-source-collection\GIS 地理資訊\gods-eye-taiwan-desktop
node .\scripts\install-browser.mjs
```

完成後雙擊「啟動上帝之眼-瀏覽器版.bat」。或下載整個倉庫 ZIP、解壓縮進入台灣版資料夾，交由 Agent 依 README 與 AGENTS.md 安裝。公開原始碼不包含本機金鑰、設定、官方 DTM 原始格網、日誌或安裝暫存。

---

## 3. GeoLibre

資料夾：

```text
GIS 地理資訊/GeoLibre/
```

來源專案：

https://github.com/opengeos/GeoLibre

GeoLibre 是瀏覽器／桌面／Jupyter 可使用的開源 GIS 工具與地理處理平台。

本倉庫現在只保留 **GeoLibre 原始程式本體**；先前額外產生的 `GeoLibre-Web/` 靜態部署輸出、分析案例、暫存成果與根目錄輔助腳本均不再保留，避免與真正的 GeoLibre 程式混在一起。

詳細使用、建置與授權資訊請查看：

```text
GIS 地理資訊/GeoLibre/README.md
```

---

## 4. 去識別化開源工具

[進入「去識別化開源工具」資料夾與使用說明](文件與隱私工具/去識別化開源工具/README.md)

- **原始作者**：Dean Lin
- **原始專案**：[dean9703111/data-deidentification](https://github.com/dean9703111/data-deidentification)
- **原作者線上版**：https://deanlin.net/data-deidentification/
- **影片介紹**：[YouTube 操作影片](https://youtu.be/Mx7d0nSF61k?si=H4T6W59ZNNS0X08y)
- **授權方式**：MIT（應保留原作者授權與版權聲明）
- **主要功能**：於瀏覽器內對 PDF（含 OCR 掃描檔）、Word、Excel 與文字內容偵測和遮蔽個資，提供人工覆核與部分模式的編碼表還原。

**收錄狀態**：本倉庫已收錄前端靜態資產、LICENSE、原始碼完整備份及 `source/` 程式碼；GitHub Pages 是否正式啟用、網站是否可正常使用，仍需另外驗證。處理真實個資前請以虛構測試資料檢驗並人工覆核。

---

## 5. REA－萬物逆向工程

- **原作者**：morluto；[官方 GitHub](https://github.com/morluto/rea)。
- **授權**：REA 主程式為 MIT；第三方元件依原有授權與聲明。
- **收錄內容**：[REA－萬物逆向工程](AI Agent 工具/REA-萬物逆向工程/)。
- **檢核資訊**：[來源與風險檢核](AI Agent 工具/REA-萬物逆向工程/collection-review/README.md)。
- **注意**：這是固定版本的原始碼鏡像，非自動更新、非官方發行，未啟動部署；模型與商業軟體可能另外收費。

---

## 6. FreeLLMAPI－免費AI統一管理工具

- **來源**：[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)
- **固定版本**：`v0.16.14`，commit `5127fee51ba97ad112915ebe227ba13df461a266`（2026-10-30 發布）。
- **授權**：MIT；保留上游 LICENSE 與作者版權。第三方依賴及模型服務各有自己的授權／條款。
- **收錄方式**：固定 Git **submodule**（[原始碼](AI Agent 工具/FreeLLMAPI-免費AI統一管理工具/原始碼)）；為可重現來源指標，**不是**可在上游刪除後獨立存活的完整原始碼副本。使用 `git clone --recurse-submodules` 才會取得實際原始碼。
- **安全狀態**：已做重點原始碼與歷史通報檢視；未完成全檔掃描、依賴弱點及惡意程式動態測試；**不得標示通過完整資安認證**。
- **部署政策**：僅收藏原始碼，不建立 GitHub Pages、不執行伺服器、不啟動自動更新、不公開 API 或本機金鑰。
- **風險檢核**：[SECURITY-REVIEW.md](AI Agent 工具/FreeLLMAPI-免費AI統一管理工具/collection-review/SECURITY-REVIEW.md)；[收錄說明](AI Agent 工具/FreeLLMAPI-免費AI統一管理工具/README.md)。

---


## 7. 提升 Agent 效率及降低 Token 技能集

三套專案同置於 [提升Agent效率及降低 token 技能集/](AI Agent 工具/提升Agent效率及降低%20token%20技能集/)，**收錄方式為固定版本 Git 子模組**，因此是完整上游原始碼的可重現來源指標，**不是獨立的離線程式碼鏡像**。一般 GitHub「Download ZIP」不包含子模組完整檔案；請以 `git clone --recurse-submodules` 下載，或在既有 clone 執行 `git submodule update --init --recursive`。單純收藏不會在本倉庫自動啟用技能。

| 專案 | 功能摘要 | 上游授權 | 主要注意事項 |
| --- | --- | --- | --- |
| [andrej-karpathy-skills](AI Agent 工具/提升Agent效率及降低%20token%20技能集/andrej-karpathy-skills/) | Claude/Codex 等 Agent 的精準修改、簡化設計與驗證導向原則 | 上游自稱 MIT，根目錄未見獨立 LICENSE | 屬指令／技能，需由使用者選擇性套用 |
| [Ponytail](AI Agent 工具/提升Agent效率及降低%20token%20技能集/ponytail/) | 優先重用既有程式、精簡變更、程式審查與 Token/成本觀測 | MIT | 插件可能安裝 Hook，執行本機 Node.js 程式與寫入設定 |
| [MarkItDown](AI Agent 工具/提升Agent效率及降低%20token%20技能集/markitdown/) | PDF、Office、HTML、圖片等轉 Markdown，改善 Agent 文件讀取 | MIT | 需 Python；存取檔案、網址與部分外部雲端服務；付費功能須自行選用 |

完整版本 SHA、安裝方式、風險範圍及實際啟用方式見 [分類 README](AI Agent 工具/提升Agent效率及降低%20token%20技能集/README.md) 與 [安全與授權評估](AI Agent 工具/提升Agent效率及降低%20token%20技能集/SECURITY-REVIEW.md)。Token 效益取決於任務與模型，不能保證固定節省比例。

---

## 8. 像素特效與動畫庫（pixelfx）

- **原作者**：Patch；[官方原始碼](https://github.com/patch-gg/pixelfx)；[官方特效展示館](https://patch-gg.github.io/pixelfx/)。
- **收錄名稱／資料夾**：[像素特效與動畫-pixelfx/](遊戲特效/像素特效與動畫-pixelfx/)。
- **收錄方式**：固定 2026-10-31 上游 commit `a84159688af3ca37a4be05a0d422b94451b2e24e` 的**完整文字原始碼副本**，不是 Git 子模組；GitHub ZIP 可直接下載程式碼。二個示範 GIF 改由官方網址提供。
- **中文化範圍**：繁體中文專案 README、功能及使用說明；保留原始英文 README 供比對；程式匯入名稱 pixelfx 及效果 ID 維持原樣。
- **授權**：MIT（保留 LICENSE／NOTICE），原作者專有 Patch Pixel 字型未收錄，改用系統字型。
- **安全措施**：修正本機展示伺服器監聽範圍及目錄白名單；不自動啟用 Agent 技能、不部署服務、不自動更新。**僅完成靜態檢核，未經動態惡意程式掃描。**
- **詳細說明**：[繁中 README](遊戲特效/像素特效與動畫-pixelfx/README.md) 與 [SECURITY-REVIEW](遊戲特效/像素特效與動畫-pixelfx/SECURITY-REVIEW.md)。

---

## 9. 3D 粒子特效引擎與編輯器（THREE Particles + Editor）

- **主引擎**：[NewKrok/three-particles](https://github.com/NewKrok/three-particles)，固定 `f54737cabfec5668ac654c712aff0593162ca4ef`，MIT。
- **Editor**：[NewKrok/three-particles-editor](https://github.com/NewKrok/three-particles-editor)，固定 `b6b03b757559236b47eafaf8465176564011a5b6`；原始倉庫未見 LICENSE，本收藏僅保存上游來源參照，不能宣稱已取得修改／再散布授權。
- **使用限制**：遊戲現有 Three.js r128 與引擎 v3.0.0 的 r182 要求不符，先做隔離 PoC，禁止整包複製直接上線。
- **下載子模組**：GitHub ZIP 不含子模組完整內容；使用 `git submodule update --init -- "遊戲特效/3D粒子特效-THREE-Particles/引擎原始碼"`。Editor 同理可用對應路徑下載上游來源參照。
- **檢核**：[繁體中文 README](遊戲特效/3D粒子特效-THREE-Particles/README.md)、[資安授權評估](遊戲特效/3D粒子特效-THREE-Particles/SECURITY-REVIEW.md) 及 [六套特效方案矩陣](遊戲特效/3D粒子特效-THREE-Particles/COMPATIBILITY-6-PROJECTS.md)。本次未完成獨立瀏覽器動態驗證。

---

## 下載整個倉庫

### Download ZIP

GitHub 首頁：

https://github.com/ymguan3-boop/good-open-source-collection

選擇：

```text
Code → Download ZIP
```

### Git Clone

```powershell
git clone https://github.com/ymguan3-boop/good-open-source-collection.git
```

下載後請依需求進入對應的程式資料夾。

---

## 授權與來源

本倉庫是開源程式整理與延伸用途。

- **上帝之眼原版**：授權依原 God's Eye View 專案。
- **上帝之眼・台灣版**：自有 overlay 依其資料夾內 `LICENSE` 與 `THIRD_PARTY_NOTICES.md`。
- **GeoLibre**：授權依原 GeoLibre 專案。
- **REA－萬物逆向工程**：原作者 morluto，主程式 MIT，第三方元件保留各自授權文件。
- **去識別化開源工具**：原作者 Dean Lin，依 [MIT 授權](https://github.com/dean9703111/data-deidentification/blob/main/LICENSE) 使用，並保留其來源及版權聲明。
- **FreeLLMAPI**：原作者 Tashfeen Ahmed，MIT 授權；固定版本 Git submodule，非完整離線鏡像；請遵守上游及第三方授權，且勿公開部署 API。

- **Agent 技能集**：andrej-karpathy-skills 專案 README/技能資訊標示 MIT（根目錄未見單獨 LICENSE）；Ponytail 與 MarkItDown 為 MIT，原作者保有版權，需遵循其原始授權條款；三者均為固定 Git 子模組，不自動執行。

- **pixelfx 像素特效與動畫庫**：原作者 Patch，程式與特效為 MIT；Patch Pixel 字型不在 MIT 範圍內，本收錄版未重新散布；兩個官方展示 GIF 僅以外部連結提供。

- **THREE Particles**：MIT 主引擎，固定子模組來源參照，並保留原作者 LICENSE；Editor 未見 LICENSE、僅保存上游引用，不等於取得編輯器內容的再散布權。

第三方地圖、影像、API、模型、CCTV、OpenStreetMap、Cesium、Google、Gemini 等服務仍須遵守各自的授權與使用條款。

---

## 歷次更新摘要（上帝之眼・台灣版）

- **2026-10-08｜上帝之眼・台灣版 v37**：缺口分類彙整、依實際成果產生可執行追蹤，首次安裝自動下載官方 DTM；[檢查與補裝說明](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v37-analysis-dtm-20261008.md)。

- **2026-10-08｜上帝之眼・台灣版 v36**：確認建議後直接回報成果，停止建議迴圈，過期方案有限重查與重複確認保護；[檢查與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v36-confirmed-execution-20261008.md)。

- **2026-10-08｜上帝之眼・台灣版 v35**：工具列按鈕改用緊湊行高，紀錄恢復時序垂直MD清單；[改版說明](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v35-compact-toolbar-20261008.md)。

- **2026-10-07｜上帝之眼・台灣版 v34**：空間索引＋批次運算＋一次 AI 解讀，SQLite／FTS5 紀錄摘要檢索，分析中可插話、補充條件與停止；[驗收紀錄與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v34-batch-analysis-20261007.md)。

- 2026-10-07｜上帝之眼・台灣版 v33：四個交通範例驗證、規劃表格、路線／模型點擊關閉、勾選圖資跨工作區分析與紀錄整合審計分析。詳見 [v33 驗收紀錄](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v33-joint-analysis-20261007.md)。

- 2026-10-07｜上帝之眼・台灣版 v32：視窗統一三個圖示、獨立說明視窗、真實額度血條、文字標籤工具入口及空拍 1.5～3 倍加速。詳見 [v32 檢查與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v32-ui-aerial-20261007.md)。

- 2026-10-07｜上帝之眼・台灣版 v31：TDX 無可靠方案改查臺鐵官方公開班表，支援中繼停留與核實道路／鐵路路廊；工作中分階段回報、確認後自動結論與 3D 示意，AI 說明改為垂直雙入口。67/67 測試通過，真實宜蘭縣政府→羅東停留→臺北 12:25 抵達。詳見 [v31 驗收與限制](GIS 地理資訊/gods-eye-taiwan-desktop/docs/browser-v31-official-transit-20261007.md)。
