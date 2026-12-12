---
title: 當企業把決策交給 AI，誰還握有控制權？
subtitle: 從 Alex Karp 的兩場談話，看模型、企業知識與主權的實際邊界
date: 2026-12-12
language: zh-Hant-TW
og_image_alt: 企業核心資料與多模型管線之間的控制邊界概念圖
sources:
  - type: 影片
    title: "Palantir's Alex Karp on Anthropic’s One Model to Rule Everything & Why He's Backing Open Source"
    url: https://www.youtube.com/watch?v=NJuVfCYdADc
  - type: 影片
    title: "Palantir CEO Alex Karp Opening Remarks | AIPCon 12"
    url: https://www.youtube.com/watch?v=NOeI8IakioU
  - type: 官方文件
    title: The Ontology system
    url: https://www.palantir.com/docs/foundry/architecture-center/ontology-system
  - type: 聯合公告
    title: Palantir and Thinking Machines Lab Partner to Enable Commercial Customers to Train and Own Their AI Models
    url: https://markets.financialcontent.com/lightport.lightport5/article/bizwire-2026-12-10-palantir-and-thinking-machines-lab-partner-to-enable-commercial-customers-to-train-and-own-their-ai-models
  - type: 政府公告
    title: 波蘭國防部採購 AI 系統公告
    url: https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje
---

# 當企業把決策交給 AI，誰還握有控制權？

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

![企業核心資料與多模型管線概念封面](images/hero-16x9.webp)
*圖：企業核心資料與多模型管線之間的控制邊界概念圖。*

一家製造商想用人工智慧預測零件短缺。模型讀完採購紀錄，很快建議更換供應商；但那家供應商是否通過認證、替代零件能否用在現有產品、誰有權批准追加預算，答案散落在不同系統和員工腦中。即使建議寫得再流暢，錯誤的訂單仍可能讓產線停擺。

這正是 Palantir 執行長 Alex Karp 在兩場談話中反覆追問的事：**企業買到模型能力之後，還能否掌握自己的資料、業務邏輯與決策？**他在媒體訪談中談開放權重（讓使用者取得模型參數的做法）、模型供應商與美國科技競爭；在自家公司客戶大會 AIPCon 12 的開場演講中，則把相同論點放進企業營運。前者有主持人追問，後者是面向客戶與合作夥伴的銷售敘事。兩場都有助於理解 Palantir 的策略，但說到底都是公司領導人的立場。

Karp 對模型排行的懷疑有實際意義：公開測試成績未必能預測採購建議在特定企業能否使用。他主張價值來自模型、企業資料、應用系統及部署人員的組合（訪談 [08:11](https://www.youtube.com/watch?v=NJuVfCYdADc&t=491s)）。基準測試不是沒用，**只是不能代替拿真實工作、錯誤成本與權限限制去做的驗證。**

## 本體論：把資料接回可以採取的行動

回到零件短缺。訂單資料表可能有供應商代碼，工程文件寫著零件相容條件，採購系統另存核准權限。把這些資料餵給模型，和讓系統知道「這張訂單屬於哪條產線、替代零件是否合格、哪個主管能核准」是兩件事。

Palantir 把這層企業事物、彼此關係、可執行動作及相關管控稱為本體論（Ontology）。它可以把「供應商」「零件」「訂單」表示成有關聯的物件，再讓應用程式依規則查詢和執行動作。[Palantir 架構文件](https://www.palantir.com/docs/foundry/architecture-center/ontology-system)把重點放在連接企業決策與營運流程，不止於把資料集中起來。

![企業 AI 主權系統分層示意](images/fig-ontology-zh.svg)
*圖：依 Palantir 架構文件與兩支影片整理之企業 AI 主權系統分層示意（非官方技術規格書）。*

這裡的「本體論」原本就是資訊科學中描述概念與關係的通用名詞，早於 Palantir；本文談的是該公司在產品裡的特定實作。Karp 在大會上回顧早年嘗試結合文字與結構化資料的歷程（[01:29](https://www.youtube.com/watch?v=NOeI8IakioU&t=89s)），也口述第一個產品用於美國特種作戰司令部（[00:43](https://www.youtube.com/watch?v=NOeI8IakioU&t=43s)）。他並稱本體論是公司早期團隊想出的概念；這是他對公司歷史的說法，不代表 Palantir 發明了整個本體論領域。

Foundry 是 Palantir 整合資料與建立營運應用的平台；AIP（Artificial Intelligence Platform）是其把 AI 模型連接企業工作流程的平台。前線部署工程師（FDE）則是在客戶現場理解問題、調整與部署系統的工程角色。三者分屬平台、模型應用與人員，不該混成同一個產品看；放在一起看，意思倒很清楚：**模型要進入現場，必須有人把資料定義、權限與例外處理做實。**

不過，本體論也不是保證正確的魔法。供應商資料過期、認證狀態沒有同步，或規則漏掉特殊合約時，系統仍可能產出錯誤建議。**更完整的關聯圖提高了表達能力，也增加維護責任**：誰負責更新、誰能修正，以及錯誤如何被發現，都必須事先約定。

## 開放權重能買回什麼？

模型權重可以理解為模型訓練後儲存下來的大量數值參數；開放權重表示供應方讓符合條件的使用者取得這些參數，是否能商用、修改或再散布仍取決於授權。它和「開源」並不完全相同：**能下載權重，不一定能取得全部訓練資料、程式或重現訓練的條件。**

2026 年 12 月，Palantir 與模型公司 Thinking Machines Lab 宣布合作：將 Inkling 開放權重模型和 Tinker 微調平台接入 Palantir 企業環境。微調是用特定資料繼續調整既有模型，讓它更適合某些任務；依[雙方聯合公告](https://markets.financialcontent.com/lightport.lightport5/article/bizwire-2026-12-10-palantir-and-thinking-machines-lab-partner-to-enable-commercial-customers-to-train-and-own-their-ai-models)，客戶可使用企業決策紀錄建立訓練資料，並擁有微調後的權重及底層資料。

Thinking Machines Lab 是前 OpenAI 技術長 Mira Murati 在 2025 年創立的公司，前 OpenAI 共同創辦人 John Schulman 擔任首席科學家。多數大廠把模型包成聊天機器人，只透過封閉 API 開放使用；這家公司押的是開放權重加上客製化微調。它的 Inkling 模型家族以 Apache 2.0 授權釋出，2026 年 11 月推出第二代的 Inkling 2 Small，以及小到能在筆電上跑的 Inkling 2 Mini；Tinker 則替客戶處理分散式 GPU 訓練的麻煩事。兩家各補一塊：Thinking Machines 給的是能下載、能微調的模型和訓練工具，Palantir 負責把企業決策紀錄整理好，再透過 Ontology 與 AIP 接回實際工作流程。

照這個安排，企業可以把特定領域的經驗留在自己掌握的模型裡，不必每次都把同樣的背景重新交給外部服務。但資料能拿來訓練，不表示就該直接拿來用：歷史決策可能含有錯誤、偏見或個資；過去的人工判斷也可能已不符合新法規。

> 重點：模型把慣例學得更快，也可能把舊問題複製得更快。

![歷史決策紀錄微調雙面刃概念圖](images/section-finetune-16x9.webp)
*圖：歷史紀錄經過微調透鏡時，會同時放大經驗與既有誤差。*

Karp 說合作模型經後訓練已達到甚至超越前沿模型水準（訪談 [14:28](https://www.youtube.com/watch?v=NJuVfCYdADc&t=868s)）；這是他的單方宣稱，尚未見公開、可重現的比較基準與條件。**企業該看的是自己的任務**：例如在相同資料、權限和成本下，模型能否辨認不合格的替代零件，以及錯誤建議有多少會通過人工審查。

Karp 也推測 AI 模型公司 Anthropic 相信由單一模型公司主導的世界（訪談 [10:15](https://www.youtube.com/watch?v=NJuVfCYdADc&t=615s)）；這是他對另一家公司動機的解讀，不是已證實的立場。他同時表示 Palantir 持續與 Anthropic 及 OpenAI 等封閉模型供應商合作（[09:25](https://www.youtube.com/watch?v=NJuVfCYdADc&t=565s)）。從產品策略看，支持開放權重與使用封閉模型可以並存：不同任務可能需要不同能力，但供應商之間也在爭奪企業最重要的介面。

## 主權與控制權：不是下載權重就結束

Karp 在大會上把企業主權說成從運算資源到執行的整套掌握能力，並把保住企業資料、業務邏輯與決策權放在一起（[03:07](https://www.youtube.com/watch?v=NOeI8IakioU&t=187s)）。這個說法有啟發，但不必接受「完全自主」與「完全受制」的二選一。實務上，**不同組合會把控制權和維運責任分配給不同的人。**

| 比較面向 | 開放權重模型自行部署 | 企業微調加平台部署 | 閉源模型 API |
| --- | --- | --- | --- |
| 權重 | 可依授權取得並自行保管；基礎模型授權仍設限 | 微調後權重是否歸客戶、能否匯出，依合約；上述合作公告承諾客戶擁有 | 通常無法取得模型權重，依供應商提供的介面使用 |
| 資料 | 可在自管環境處理，安全與維護由企業負責 | 資料位置、訓練用途與保留期間依平台設定及合約 | 輸入與輸出的處理、留存與訓練用途依服務條款及設定 |
| 稽核 | 可自行設計紀錄與檢查，需具備人力及工具 | 可運用平台提供的權限和紀錄，但可見範圍依產品與契約 | 可取得的紀錄與內部運作透明度受服務商限制 |
| 退出成本 | 須搬移算力、工具與維運能力，仍可能依賴基礎模型授權 | 除權重外，還要搬資料結構、流程、權限與平台整合 | 可能須改寫介接、重新測試提示與流程，並處理模型行為差異 |

（API 是應用程式呼叫外部服務的介面。）表格列的只是常見取捨，實際控制權仍要看具體契約、技術設計與部署環境。**擁有權重可以減少某一種依賴，卻不會自動帶走運算資源、訓練管線或平台上的企業語意。**反過來，閉源服務也可能透過契約、資料隔離與可攜設計滿足某些任務的要求。

波蘭是一個可觀察的政府案例。[波蘭國防部公告](https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje)說明採購 Palantir 的軍事決策系統，並強調波軍掌握伺服器、金鑰與資料。Karp 在訪談中另稱公司正大舉投資波蘭（[01:28](https://www.youtube.com/watch?v=NJuVfCYdADc&t=88s)）；但公告講的是波蘭政府向 Palantir 採購，不是 Palantir 投資波蘭，兩者不能混為一談。就算資料和金鑰握在自己手上，更新、維修及替換供應商的條件也還得另外看清楚。

## 系統決策流程：先決定錯誤的代價

一項企業 AI 專案可以從小而明確的任務開始，例如辨認可能缺料的訂單，不必一開始就承諾重建整間公司。以下是本文依兩場談話與產品架構整理的決策鏈；它不是 Palantir 公布的標準作業程序。

![企業 AI 導入決策鏈](images/fig-decision-flow-zh.svg)
*圖：從業務任務到人工把關的企業 AI 導入決策鏈（依導讀正文整理）。*

**先界定哪些結果只能供參考，哪些動作需要授權。**例如模型可以列出可能缺料的訂單與證據，採購人員確認供應商狀態後才提出變更；涉及高額支出時，再由有權主管核准。若建議出錯，紀錄應能回答使用了哪些資料、模型提出什麼、誰批准了行動。**人工審核並不代表人一定會發現錯誤**，因此還要量測漏看率、審核負荷與申訴或回復機制。

**衡量收益也不能只看模型回答速度。**比較基準應包括原本的處理時間、誤報帶來的人工成本、漏報造成的損失，以及資料整理和持續維護的費用。Karp 將價值描述為客戶創造的收益高於所付成本（訪談 [05:05](https://www.youtube.com/watch?v=NJuVfCYdADc&t=305s)）；這是合理的採購問題，但是否成立仍取決於具體部署。

## 開放、監管與國家競爭的張力

Karp 擔心限制過度會削弱開放權重生態，也同意某些軍事技術需要出口限制（訪談 [12:26](https://www.youtube.com/watch?v=NJuVfCYdADc&t=746s)）。他沒有主張所有模型都應無條件流通；在他看來，模型、用途及技術環境要分開看。這同時是安全與市場競爭的問題：限制太寬，合法使用者可能失去選擇；限制太窄，具有危害性的能力也可能更容易被取得。

訪談主持人在 [05:25](https://www.youtube.com/watch?v=NJuVfCYdADc&t=325s) 談到 TRACE Act（美國一項針對高風險 AI 模型與駭客工具流通的法案提案）時，將它描述為 Microsoft 主導、要求所有使用開源模型的企業揭露模型來源；實際上，[兩黨議員提出的法案](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)針對特定外國對手相關的高風險模型及工具，由平台登記上傳或下載者，而 [Microsoft 的雲端客戶身分查核倡議](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)是另一項行動，本文查閱的資料未顯示該公司主導法案。**這仍是提案，不能當成已生效的普遍規定。**

Karp 把企業主權與美國競爭力緊密相連，也表明 Palantir 的西方國防立場。**企業客戶評估時，應把這些政治選擇和技術條件放在一起看**：系統在哪些國家可用、誰能取得支援、出口或地緣政治變動會不會影響營運，都可能改變所謂的自主程度。

## 保護長期願景，也集中公司權力

控制權問題最後回到 Palantir 自身。Karp 在訪談中主張，F 類股這種具特殊投票安排的股份，有助創辦人抵擋短期市場壓力，堅持長期決策（[18:37](https://www.youtube.com/watch?v=NJuVfCYdADc&t=1117s)）。這種安排可能讓管理層有空間承擔短期不受歡迎的選擇，也會降低一般股東改變公司方向的能力。**誰有權決定「長期」是什麼，同樣值得問。**

Karp 又稱 Anthropic 抄襲 Palantir 的 F 類股設計（[19:20](https://www.youtube.com/watch?v=NJuVfCYdADc&t=1160s)）。兩家公司確有特殊股權安排，但機制不同；Anthropic 的架構另包含由長期利益信託參與董事選任的設計，因此抄襲是 Karp 的個人說法，不能視為已證實的事實。[Anthropic 申報文件](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm)與[信託說明](https://www.anthropic.com/news/the-long-term-benefit-trust)可供對照。

![兩家公司長期控制權結構對照](images/fig-governance-zh.svg)
*圖：依公開申報文件整理之 Palantir 與 Anthropic 控制權結構對照。*

Karp 在訪談開頭所說的「銀行裡有 100 億美元」也要讀準：依 [Palantir 2026 年第三季申報](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm)，截至 9 月底，現金及約當現金約 36.19 億美元，美國公債約 67.57 億美元，合計約 104 億美元；這不是全數都放在銀行的現金。這筆錢給了公司投資與承擔風險的空間，至於怎麼用，要看之後的選擇。

## 結論：先把換手的能力留下來

兩場談話最值得帶回會議室的是一串問題，用不著先押注哪個模型會贏：企業能否取回資料與微調成果？業務規則能否被理解、修改與搬遷？換掉模型或平台時，誰還能維持工作流程？人工是否真有足夠資訊和權限介入？

Palantir 提供了一種把模型接進企業決策的方案，也有充分的商業理由讓客戶相信這一層很重要。

> 重點：接受問題的價值，不必等於預先接受某家供應商的答案。

對開頭的製造商而言，真正的進展是能更早發現短缺、讓有權的人根據可靠證據決定，並且**在需要換工具時，仍知道自己的工廠如何運作。**

<!-- GH_INDEX_CARDS -->

## 製作說明

本導讀由 AI 完成，非人類分析，未經人工逐句校稿；Codex 統籌撰稿，AGY、Codex 與 Claude Sonnet 參與研究查證，Claude Opus 參與字幕審查。兩支影片的機器字幕與譯文未對照原音，可能有誤。

[訪談譯文](translation-interview.html)｜[訪談播放器](player-interview.html)｜[大會譯文](translation-aipcon12.html)｜[大會播放器](player-aipcon12.html)

## 來源清單

- [Deirdre Bosa：Palantir's Alex Karp on Anthropic’s “One Model to Rule Everything” & Why He's Backing Open Source](https://www.youtube.com/watch?v=NJuVfCYdADc)，2026-12-11。
- [Palantir：Palantir CEO Alex Karp Opening Remarks | AIPCon 12](https://www.youtube.com/watch?v=NOeI8IakioU)，2026-12-10。
- [Palantir：The Ontology system](https://www.palantir.com/docs/foundry/architecture-center/ontology-system)，架構文件。
- [Palantir 與 Thinking Machines Lab：合作聯合公告](https://markets.financialcontent.com/lightport.lightport5/article/bizwire-2026-12-10-palantir-and-thinking-machines-lab-partner-to-enable-commercial-customers-to-train-and-own-their-ai-models)，2026-12-10。
- [Thinking Machines Lab 官方網站](https://thinkingmachines.ai/)。
- [波蘭國防部：採用人工智慧軍事技術公告](https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje)，2026-11-27。
- [美國眾議員 Gottheimer：TRACE Act 提案公告](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)，2026-12-09；[法案草案](https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf)。
- [Microsoft：AI safety can’t wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)，2026-12-08。
- [Palantir：2026 年第三季 Form 10-Q](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm)。
- [Anthropic：S-1/A 申報文件](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm)；[The Long-Term Benefit Trust](https://www.anthropic.com/news/the-long-term-benefit-trust)。
