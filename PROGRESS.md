# 臨床藥理精要 網站 — 進度與待辦

新對話接手時先讀這個檔案。

## 網站結構（2026-12 整理後）

- Hugo + hugo-book（主題已 vendor 在 `themes/hugo-book/`，不是 submodule checkout）
- 章節放在 `content/docs/<科別資料夾>/chNN.md`，共 15 個科別資料夾，每個資料夾有 `_index.md`（章節列表）
- 每章 front matter：`title: "CHNN 主題"`、`weight: 科別序*1000+章號`、`aliases: ["/docs/chNN/"]`（舊網址自動轉址）
- 首頁 `content/_index.md`：全書目錄表 + 使用提醒
- 樣式：`assets/_custom.scss`（專案層級，覆蓋主題）；`BookTheme = "dark"`
- `public/`、`resources/_gen/` 不進 git，由 GitHub Actions 建置
- 提醒框語法：`> [!WARNING]`（hugo-book 的 `{{< hint >}}` 已 deprecated）

## 已修正（2026-12 PR）

- 簡體字（殺菌、膿瘍、劑量、接種、輸血後、CH97/98 標題等）、錯字（潰傷→潰瘍）、「腦殘補法」→「簡易補法」
- 表格：表頭欄數少於內容的表格（CH08、12、13、28、53、59、65、88、93）原本最後一欄整欄被吃掉，已補表頭；CH60 sliding scale 與 IVII 兩表拆開；CH63 類固醇換算表重整
- 內容錯誤：
  - CH19：agranulocytosis 誤譯為「粒線體減少」；ACEI 機轉；fetal hypocalvaria 句子錯接
  - CH22：Heparin 與 Enoxaparin 劑量列錯置；clopidogrel 不作用於 P2Y1；ticagrelor 經 CYP3A4 代謝；prasugrel 禁忌；rPA≠rt-PA；fibrinolytics 不是「僅用於管路」
  - CH86：Kalimate 單位 mg→g；MgSO₄ mg→g；低血鈣維持劑量 50-75→0.5-1.5 mg/kg/h 元素鈣；Radi-K 換算方向；補鉀速度段落移到低血鉀；K 每日上限
  - CH106：Nitroprusside 濃度與公式不一致；dopamine ml/min→ml/hr；aminophylline 欄位錯置；r-tPA 補單位與適應症；DKA loading 依 ADA
  - CH60：飲食熱量表表頭（過輕/過重）
  - CH90：Cnidarian 是水母等刺胞動物，不是海膽
  - CH13：Buclizine 誤標 (Sibutramine)

## 待辦（需對照原書 PDF）

- [x] CH101 抗菌範圍表：2026-12 對照原書 p.275–276 逐格重建（30 種抗生素 × 51 菌種），並刪除原本非原書的「常用抗生素參考劑量」表
- [x] CH90 中毒急救藥物：2026-12 對照原書 p.237–242 重建全章；Parkland formula 移回原書位置 CH87
- [ ] CH88 營養製劑數值（如 Kabiven PI）與仿單不符
- [x] CH08/12/13「參考劑量」欄：確認非原書內容，已刪除
- [x] CH59 血糖目標表與 OHA 段落：對照原書 p.165–169 重寫
- [ ] CH63 下方「全身性類固醇 S/E」部分句子 OCR 亂碼
- [ ] 時效性：原書約 2013–2017 年資料，CH67 減肥藥缺 GLP-1 RA/tirzepatide、CH59 缺 SGLT2i/GLP-1 RA 新適應症等，可考慮加「現行對照」
- [ ] 已逐行審閱：CH19、22、60（部分）、63、86、90、106；其餘章節只做過自動檢查（簡體字、表格欄數、標題）

## 原書 PDF

- 頁碼對照：PDF 頁 = 原書頁碼 + 12（例：原書 p.275 = PDF 第 287 頁）
- PDF 不放進 repo（版權），需要時請使用者上傳

## 對照原書時的重要發現（2026-12）

- 網站內容不只是 OCR 錯字：翻譯整理時**另外加了不少原書沒有的內容**（例：CH19 原本的 ACEI 劑量表、ARB 清單；CH08/12/13 的劑量欄；CH101 的劑量表），也有原書內容被漏掉（例：CH19 的 compelling indication 表、NICE/JNC 8 流程）
- 原書本身也有錯（CH86 單位、CH22 clopidogrel/ticagrelor、CH106 nitroprusside），修正時頁首加「勘誤」說明
- 已對照原書重建：CH19、CH59（OHA）、CH90、CH101；已核對並勘誤：CH22、CH86、CH106
- 做法：PDF 頁碼 = 原書頁碼 + 11（前面章節）或 + 12（約 p.40 之後）；pdftoppm -r 100~110 轉圖後逐頁看
