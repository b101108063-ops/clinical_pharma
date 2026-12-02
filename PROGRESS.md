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

## 已修正（2026-12 第二輪 PR）

- CH59：整章 OCR 亂碼（OHA 表欄位錯置）依藥理重寫；修正 lispro/glulisine duration、DPP-4i 機轉（分解減少而非分泌減少）、SGLT2i 標題、miglitol 排除途徑；血糖目標表拆成 ADA 2017 / AACE 2013 / 特殊情況三表；加 NICE-SUGAR 警示與現行對照（semaglutide、tirzepatide、SGLT2i 心腎適應症）
- CH63：全身性類固醇 S/E 亂碼重寫；HPA suppression 判斷條件依 UpToDate 補正
- CH90：補上解毒劑劑量表（標示為非原書內容）；paraquat 改為「避免常規給氧」；ciguatoxin 為 Na channel 活化劑（非阻斷劑）；Parkland 加現行 2-4 ml 註記
- CH101：原抗菌範圍表欄位錯位無法還原，已移除並以「重建簡化版」取代（明確標示非原書逐格內容）；劑量表修 pip-tazo 頻率、azithro、TMP-SMX、daptomycin
- CH21：整章重寫錯誤處（lidocaine「唯一針劑 β-blocker」、esmolol「唯一 IV β-blocker」、Class I QRS「縮短」、adenosine 用於 AF、dronedarone 禁忌、diltiazem/digoxin 劑量、mexiletine 肝病劑量方向）
- CH20：digoxin 機轉、endothelin 方向、LVEDP、ivabradine BID、quinapril/trandolapril/valsartan/spironolactone 劑量；加 GDMT 四大支柱現行對照
- CH42：fentanyl「沒有呼吸抑制」、meperidine「少呼吸抑制」、codeine 代謝物、受體表、naltrexone 作用時間、propoxyphene 下市、dextropropoxyphene 誤為止咳
- CH87：Normosol-R/Plasmalyte 組成；HES 死亡率（6S）與 FDA/EMA 限制
- CH103：cefixime、ceftibuten、azithromycin、metronidazole、Augmentin 腎功能劑量、tetracycline 年齡
- CH105：vancomycin 改 AUC 監測註記、digoxin HF 目標濃度、phenytoin 校正公式括號、theophylline 單位錯誤、重複 digoxin 列
- CH67、CH93：表格錯位（phentermine 列、重複表頭）

## 待辦（需對照原書 PDF）

> 原書 PDF 不在 repo 內（PLANNING.md 記載的路徑在 OpenClaw 機器上），以下項目仍需 PDF 才能逐格核對。

- [ ] CH101 原書抗菌範圍表：目前為重建簡化版，如需原書逐格版需對照 p.275–276
- [ ] CH90 原書解毒劑劑量：目前為補充版，可對照 p.237–242 確認原書是否有其他項目
- [ ] CH88 營養製劑數值（如 Kabiven PI）與仿單不符
- [ ] CH08/12/13 等新露出的「參考劑量」欄，疑為翻譯時補充、非原書內容，需逐一核對
- [ ] CH59、CH63、CH21、CH42 中標註「OCR 不清，依常識重寫」之處，待對照原書
- [ ] 時效性：CH67 減肥藥缺 GLP-1 RA (semaglutide)/tirzepatide；其他章節可比照 CH59、CH20 加「現行對照」
- [ ] 已逐行審閱：CH19、20、21、22、42、59、60（部分）、63、86、87、90、101、103、105、106
- [ ] 尚未逐行審閱（優先順序建議）：CH45/46 抗生素、CH25 麻醉、CH52/53 化療/標靶、CH99/104 附錄、CH41 NSAID、CH31 抗精神病、其餘章節；CH59 的經驗顯示自動檢查抓不到「欄位數正確但內容錯置」與 OCR 亂碼，需人工逐章看
