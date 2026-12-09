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

## 已修正（2026-12 第三輪：對照原書 PDF）

原書 PDF 由使用者提供（掃描檔附 OCR 文字層；原書頁碼 = PDF 頁碼 − 12）。檢查方式：
1. **數值比對**：把每章網站內的數字和原書對應頁的 OCR 文字比對，列出原書找不到的數字（`numcheck.py`），逐一判斷是轉錄錯誤或翻譯時補充的內容，再依現行資料核對。
2. **覆蓋率比對**：比較每章網站與原書的中文字數，找出內容缺漏的章節。

修正內容：
- CH90：依原書核對並補齊解毒劑劑量（原書另有 citrate/oxalate、TCA、salicylate、β-blocker、CCB、MetHb、dantrolene、BAL、DMSA、deferoxamine 等），以精簡表格整理；生物毒素與台灣毒蛇血清劑量補上
- CH88：多合一溶液表依原書補 N、Osm、電解質欄；Kabiven/Smofkabiven 為每 1000 mL 數值（先前「與仿單不符」為單位差異）；Harris-Benedict 女性係數 1.8
- CH99 → CH88：CH99 內誤放的 TPN 表格（電解質、微量元素、胺基酸/脂肪製劑、third space loss）移回 CH88，刪除重複段落
- CH08/12/13：「參考劑量」欄確認為翻譯時補充（原書無），欄名加註；修正 meclizine、dinoprostone、carbachol 劑量
- 翻譯時補充的劑量表事實錯誤：CH04 phenylephrine（μg 非 μg/kg）、clonidine 貼片；CH27 tolperisone 適應症；CH53 rituximab、lapatinib；CH98 hemin、cinacalcet；CH100 I-131 甲亢劑量；CH97 chlorhexidine 稀釋倍數；CH83 budesonide 劑量單位、Dulera；CH91 mecobalamin；CH104 clonidine 無 SC 劑型；CH15 pergolide 下市
- 現行對照：CH35 熱痙攣、CH82 MI 給氧、CH85 GOLD 分級分群與急性發作（含 GOLD 2023 ABE）、CH51 HIV PEP（CDC 2025）
- 已確認：CH59 原書 lispro 6–8 h、glulisine 1–2.5 h 確實為原書數值（已依仿單更正並註明）

## 已修正（2026-12 第四輪：逐行審閱）

- CH45 抗生素：probenecid 作用方向、第二代 cephalosporin 欄位錯置（cephamycin 才是抗厭氧）、ceftazidime 對 GNB、oxacephem/NMTT 名單、ceftaroline 範圍、carbapenem 殺不死的菌、vancomycin 輸注速度與 C. difficile 現行治療、fosfomycin 劑量、aztreonam 與 ceftazidime 交叉過敏、streptogramin A/B 對調、linezolid/FQ/daptomycin/nitrofurantoin 副作用
- CH46 經驗抗生素：UTI 中 nitrofurantoin 對 Pseudomonas 無效、S. saprophyticus、APN 天數、C. difficile 與 PID 現行處方、MDR/XDR/PDR 定義、AmpC/NDM-1、Anti-CRAB（原書 Augmentin 應為 Unasyn）、Anti-ESBL（MERINO）
- CH25 全身麻醉：isoflurane MAC、N₂O 與 B12、halothane/thiopental 現況、propofol 添加物與作用時間、midazolam 代謝物、dexmedetomidine 單位（μg/kg/h）、etomidate 不輸注、RSI 表 ketamine/etomidate 的 IICP 標籤對調、Sellick maneuver
- CH52 化療藥：前半 OCR 嚴重亂碼，依藥理重寫為分類精簡表；Mylotarg 年份、CINV 中度致吐分組、olanzapine 現行建議
- CH53 標靶：抗體命名、FIRE-3、ranibizumab、Prostascint 標的 PSMA、TKI 備註錯置（imatinib/dasatinib/nilotinib）、selumetinib、osimertinib、lapatinib HER2+、pembrolizumab 適應症
- CH104 手術前後：α₂ agonist、clonidine 貼片、bevacizumab、SGLT2i 停藥
- CH41 NSAID：Alzheimer、CV risk、ketoprofen、ketorolac 天數、piroxicam 半衰期、acetaminophen 最大劑量與中毒劑量、propacetamol 頻率
- CH31 抗精神病：domperidone（非抗精神病藥，現行 max 30 mg/d）、aripiprazole 機轉、parkinsonism/TD 治療（VMAT2 inhibitor）、NMS 體溫與死亡率、PTSD 用 BZD

## 已修正（2026-12 第五輪）

- CH33 抗憂鬱：治療無效定義、monoamine 假說、TCA 不作用於 DA、maprotiline 拼字、doxepin 低劑量、MAOI washout、SSRI 起效時間、fluoxetine 代謝物、trazodone
- CH35 抗癲癇：carbamazepine 前驗 HLA-B\*1502、lamotrigine 與 valproate、valproate/levetiracetam/gabapentin 機轉、status epilepticus 流程改依 AES 2016/ESETT、懷孕用藥
- CH17 心絞痛/MI：NTG 降低耗氧、β-blocker 不需因放支架停藥、GP IIb/IIIa、statin、DAPT、↓HR 不含 ACEI、variant angina 用長效 CCB、nitrate 無藥期
- CH18 利尿劑：原比較表欄位錯置，依藥理重寫；尿中 Ca/Mg 排泄方向
- CH24 降血脂：statin 強度分級、fibrate 機轉（原書誤寫 PPAR-γ）、gemfibrozil + statin、resin 數值與 TG 上升、fish oil、PCSK9 抗體數值、niacin 現況
- CH47 抗結核：ethambutol 機轉（原書誤寫為 quinolone）、INH 抑制 CYP、AKuriT 劑量、XDR-TB 新定義、RR/MDR-TB 現行 BPaLM
- CH48 抗黴菌：echinocandin 對 Cryptococcus 無效、azole 皆抑制 CYP3A4、ketoconazole 口服限縮

## 已修正（2026-12 第六輪）

- CH50 抗原蟲：clotrimazole 不足以治療滴蟲、滴蟲病 CDC 2021 處方、miltefosine 致畸、pentamidine 副作用、spiramycin 頻率、dapsone + TMP 為治療而非預防
- CH54 免疫抑制劑：tacrolimus 副作用輪廓、mTOR 抑制劑機轉、MMF 抑制 IMP dehydrogenase、lenalidomide 仍致畸、cyclosporine 懷孕
- CH55 免疫抑制抗體：etanercept 為融合蛋白且對 IBD 無效、Rho(D) 給藥時機、OKT3/alefacept/daclizumab 下市、omalizumab/ustekinumab/guselkumab/brodalumab 適應症、tofacitinib 警示、eculizumab 劑量
- CH84 氣喘：GINA 不再單用 SABA、theophylline 目標濃度、aminophylline loading、montelukast 神經精神警示
- CH89 血品與輸血：原空白表格以輸血醫學通則補齊（血品保存與適應症、PLT 閾值、FFP、ABO 相容原則、Hct 公式、TACO/TA-GvHD）；輸血前給藥現行不建議常規使用；hemophilia、vWD、warfarin 處置更新

## 已修正（2026-12 第七輪：腸胃、胸腔）

- CH76 消化性潰瘍：ranitidine 下市、misoprostol 孕婦禁用、H. pylori 現行（Maastricht VI、台灣共識）、潰瘍出血後 aspirin 恢復時機
- CH77 止瀉：octreotide 短效/LAR 劑量、cholestyramine 單位（g 非 mg）
- CH78 促蠕動：cisapride 下市、domperidone 現行上限、neostigmine 用於 Ogilvie
- CH79 其他腸胃：tegaserod 下市史、trimebutine 為 opioid receptor 作用劑、infliximab/adalimumab 劑量錯置、5-ASA prodrug 機轉
- CH80 軟便：alvimopan 適應症、methylnaltrexone 劑量、口服磷酸鈉腎病變警示
- CH81：dornase alfa 拼字；CH82 氧氣：NRM 非高流量系統、HFNC、吸收性肺塌陷機轉、MI 給氧現行

## 已修正（2026-12 第八輪：內分泌、婦產、泌尿）

- CH61 抗甲狀腺：原 OCR 嚴重亂碼，依藥理與 ATA 2016 重寫（thioamide、iodide、放射碘、thyroid storm、myxedema coma）
- CH62：levothyroxine 有 IV 劑型、liothyronine 描述
- CH64：trilostane、metyrapone 機轉與副作用；osilodrostat 等現行藥物
- CH65 性激素：estrogen 凝血作用、flutamide、letrozole 為 PCOS 排卵誘導首選、levonorgestrel 緊急避孕現行用法、megestrol/MPA 錯置
- CH66 肢端肥大：治療目標單位、pegvisomant 劑量
- CH68 骨鬆：denosumab 停藥反彈、risedronate 劑型、zoledronate 與 AF、腎功能限制、odanacatib/strontium 停產、romosozumab
- CH69 避孕：LNG-IUS/植入/陰道環分類、緊急避孕機轉（延後排卵，非干擾著床）、ulipristal、含銅 IUD、漏吃藥現行原則
- CH70 引產：dinoprostone 頻率、oxytocin 上限、misoprostol 現行角色與禁忌
- CH71 墮胎：WHO/ACOG 現行 mifepristone + misoprostol 方案、doxycycline 用於手術流產
- CH72 安胎：nifedipine 為常用第一線、MgSO₄ 主要用於神經保護、PPROM 抗生素、17-OHPC 下市、晚期早產類固醇
- CH73 泌尿：補 β₃ agonist、anti-M 老人認知風險、duloxetine 適應症
- CH74：apomorphine、trazodone 機轉、testosterone 與攝護腺癌

## 已修正（2026-12 第九輪）

- CH56 EPO：KDIGO Hb 目標、鐵補充、HIF-PH 抑制劑
- CH57 G-CSF：pegfilgrastim 成人固定 6 mg
- CH58 TPO：N 端結合 TPO-R（非 EPO-R）、avatrombopag 適應症
- CH60 低血糖/OHA：15 rule 目標 > 70、AC/PC 定義、CIR 公式、HF/CKD 用藥現行
- CH67 減肥藥：lorcaserin 下市、semaglutide/tirzepatide 等現行藥物
- CH75 止吐：ondansetron QT、domperidone/droperidol 警示、olanzapine

## 已修正（2026-12 第十輪）

- CH22 抗血栓：aspirin 術前停藥依 CV risk、apixaban/edoxaban 劑量與減量條件、lepirudin/desirudin 停產、中風取栓與 tenecteplase
- CH23 抗出血：TXA 劑量與 HALT-IT、vitamin K 給藥途徑與起效時間、DDAVP 鼻噴劑量、aprotinin 下市史、PCC 與 DOAC 專一解毒劑、vasopressin、尿毒出血表中 cryoprecipitate 誤標
- CH26 局麻：ropivacaine 脂溶性、etidocaine 停產、LAST 抽搐首選 BZD、sugammadex 劑量
- CH27 肌鬆：tizanidine 與 CYP1A2 交互作用、tolperisone 欄位、carisoprodol
- CH28 中樞興奮劑：amphetamine/MDMA、methylphenidate 機轉、varenicline、5-HT2A 為 Gq、nicotine gum 上限
- CH29 酒精：thiamine 用法

## 已修正（2026-12 第十一輪：神經精神科收尾）

- CH29 酒精：刪除與 CH30 重複的鎮靜安眠段落（改為連結）；lorazepam 非長效 BZD、acamprosate 劑量（666 mg TID）與腎功能禁忌、naltrexone 禁用於 opioid 使用者、fomepizole 洗腎時 Q4H、洗腎適應症依 EXTRIP 2015、乙二醇補 thiamine/pyridoxine
- CH30 鎮靜安眠：標題拼字、amobarbital/phenobarbital 欄位、熱性痙攣不需長期預防、BZD 致畸（唇顎裂）與字母分級、BZD + opioid boxed warning、alprazolam 非恐慌症首選、lorazepam 代謝、diazepam/clonazepam 註解對調、flumazenil 誘發抽搐、zolpidem 女性劑量與 complex sleep behavior 警示；補 DORA、失眠現行對照（CBT-I、AASM 2017、Beers）
- CH32：NMS 體溫 > 38°C、發生時間、死亡率、處置劑量；PTSD BZD 不建議；失智抗精神病藥 boxed warning；akathisia 首選 propranolol；TD 用 VMAT2 inhibitor；area postrema 等拼字
- CH34 躁鬱：lithium 濃度與交互作用、valproate 為一線且生育年齡女性避免、carbamazepine HLA-B\*1502、lamotrigine 滴定（QD 起，併 valproate 才 QOD）且對躁期無效、olanzapine 單用即可治躁期、ziprasidone 劑量與食物；補 lurasidone 等與 antidepressant 原則
- CH36 Parkinson：levodopa 禁忌、amantadine livedo reticularis、entacapone 尿色、tolcapone 肝毒性；早期治療不再以年齡區分（MDS 2018、LEAP）；精神症狀處置順序
- CH37 失智：rivastigmine 貼片劑量、galantamine 為 PAM、donepezil 適用重度、memantine 機轉（glutamate）與劑量；補 lecanemab/donanemab 與 ARIA；BPSD 抗精神病藥 boxed warning、RBD 首選 melatonin
- CH38 止暈：OCR 亂碼「對 E/Estrogen 產生的症狀」→「對已產生的症狀」；dimenhydrinate 誤標 Vena；betahistine 劑量與 BEMED；flunarizine 劑量與 EPS/憂鬱；補 BPPV 不常規用藥
- CH39：Dihydroergotoxine 與 Hydergine 為同一藥合併；EMA 2013 麥角衍生物限制；銀杏出血風險、GEM；piracetam 腎功能與 myoclonus 適應症

## 待辦

> 原書 PDF：`/mnt/user-data/uploads/_臨床藥理精要.pdf`（需重新上傳到新對話）；`numcheck.py` 在對話工作區，需要時重寫（原理見上）。

- [ ] CH101 抗菌範圍表：原書 p.275–276 為 Sanford 表，OCR 無法辨識，目前維持重建簡化版
- [ ] 原書橫向表格頁（如 CH59 OHA 表 p.167–170）OCR 為亂碼，數值比對無效，需看圖核對
- [ ] 覆蓋率偏低、可能有缺漏的章節：CH51（HIV 藥物細節、HCV 治療時機）、CH93、CH33、CH35、CH22、CH19、CH24；CH99 開頭院內飲食處方一覽（p.264）未收錄
- [ ] 文字內容逐行審閱（數值比對抓不到敘述性錯誤）：CH45/46、CH25、CH52/53、CH104、CH41、CH31 已完成；神經精神科（CH30–39）已全部完成；建議接著 CH01–16（機轉總論）、CH40、CH43–44、CH49、CH85–86、CH91–98，再附錄
- [ ] 時效性：CH67 減肥藥缺 semaglutide/tirzepatide；其他章節可比照 CH59、CH20 加「現行對照」
- [x] 數值比對已跑完全部 108 章並處理標記項目
