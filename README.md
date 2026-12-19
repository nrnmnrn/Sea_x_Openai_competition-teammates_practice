
# Sea × OpenAI Hackathon 2026 — AI-assisted Engineering

## 專案簡介

本 repository 記錄 Sea × OpenAI Regional Codex Hackathon 2026 Taiwan 的賽前研究、技術規劃、團隊協作及 AI-assisted Software Engineering 開發流程設計。

我們由四位成員組隊參賽，並成功晉級 2026 年 9 月 12 日舉辦的台灣站決賽。雖然最終未獲獎，但這次經驗讓我們實際面對多人 AI-assisted Development、技術不確定性、團隊協作與產品交付等工程挑戰。

本 repository 作為此次參賽經驗的工程實踐紀錄（Engineering Case Study），保留當時的研究成果、開發方法、產品規格及協作設計，供未來相關專案參考。

**本 repository 為賽前規劃與準備工作台，並非比賽當天的正式實作 repository。**

## 參賽主題 — Adaptive Scheduler Arena

本團隊探索結合 AI Agent 與 Adaptive Scheduling 的系統設計，研究如何根據 workload 變化與效能指標，自適應地調整排程策略。

主要設計方向包含：

- Scheduling Simulation：模擬不同 workload 與排程策略。
- Policy Evaluation：比較既有策略的效能與適用性。
- Adaptive Decision-making：根據評估結果調整排程策略。
- Candidate Generation：探索新候選策略的生成、評估與驗證。
- Visualization：呈現排程行為、效能指標與策略調整過程。

上述內容為專案規劃的技術方向，不代表所有功能均已完成實作或驗收。

詳細產品規格請參考 [Adaptive Scheduler Arena PRD](build-handoff/PRD.md)。

# 成品範例

https://github.com/user-attachments/assets/9204e6c9-10c1-4104-ad19-4666e634c218


## 我的角色與貢獻

在此次比賽中，我擔任四人團隊的隊長（Team Lead），主要負責整體技術規劃、開發流程設計、任務分配與團隊協調。

賽前準備與參賽期間的主要工作包含：

- 研究其他 AI Hackathon 的得獎案例、開發流程及團隊協作方式。
- 建立適合多人協作的 AI-assisted Development Workflow。
- 規劃 PRD、Sub-PRD、Ticket 與任務依賴關係。
- 建立團隊的 Vibe Coding 操作手冊與開發規範。
- 規劃 Coding Agent 的使用方式、測試流程與 Code Review。
- 根據團隊成員背景與開發進度，協調及調整任務分工。
- 規劃模組整合、介面契約及功能驗收機制。

此專案不僅探索 AI 如何提升個人開發效率，也嘗試將個人的 AI-assisted Development 能力轉化為團隊的協作與交付能力。

## 工程開發流程

賽前所規劃的開發流程如下：

```mermaid
flowchart TD
    A["Research & Problem Alignment"] --> B["Product Requirements"]
    B --> C["Sub-PRD & Interface Contracts"]
    C --> D["Task Decomposition"]
    D --> E["AI-Assisted Implementation"]
    E --> F["Testing & Code Review"]
    F --> G["Integration & Acceptance"]
```

開發流程採用或參考以下工程方法：

- Specification-driven Development
- Test-driven Development（TDD）
- AI-assisted Software Engineering
- Git-based Collaboration
- Modular Development
- Interface Contracts
- Human & AI-assisted Code Review
- Evidence-based Validation

其中部分開發方法參考 [Matt Pocock's Skills](https://github.com/mattpocock/skills)，並依據團隊背景、比賽時限及專案需求進行調整。

詳細流程請參考：

- [Vibe Coding 操作手冊](docs/playbook/README.md)
- [團隊協作與工作分配](docs/operations/team-work-allocation.md)
- [實作交接包](build-handoff/README.md)

## 賽後反思 — Retrospective

### 1. 團隊的共同理解比完善的工作流程更重要

賽前，我投入大量時間研究及建立完整的開發工作流程，希望透過規格、任務拆分及開發規範，讓團隊能夠有效並行開發。

然而，回顧實際參賽過程，我認為自己過度著重於工作流程本身，而低估了團隊成員對研究題目、開發工具及執行流程建立共同理解的重要性。

當實際進展偏離原本的規劃時，僅依照既定流程執行並不足以解決所有問題。

一套完善的工作流程，仍需要建立在團隊成員能夠理解、獨立執行及共同應變的基礎上。

### 2. 不確定性越高的技術，越應該提早驗證

比賽過程中，模型訓練的進展並未完全符合預期。

這類技術問題具有較高的不確定性，部分風險無法單靠事前研究、規格設計或流程規劃辨識，而必須透過實際執行才能發現。

未來面對類似專案，我會在規則與資源允許的情況下，更重視：

- 高風險技術假設的提早驗證。
- 最小可行實驗（Minimum Viable Experiment）。
- 可衡量的實驗檢查點。
- 明確的停止條件與替代方案。
- 根據實驗結果動態調整後續開發規劃。

### 3. 產品展示應與技術開發並行

雖然團隊最終完成了簡報，但在開發過程中，我們將大部分注意力放在技術實作，對產品展示與敘事投入的時間相對較少。

觀察得獎團隊的 Demo、Pitch 與視覺呈現後，我更加體認到，完成產品與有效傳達產品價值是兩項不同的能力。

未來應將 Product Storytelling、Demo 設計及簡報呈現從專案初期就納入規劃，而不是僅作為最後的收尾工作。

## Repository 分工

賽前採用以下 repository 分離方式：

- **規劃 repo（本 repo）**：保存比賽資訊、研究成果、教學文件、會議紀錄、產品規格及協作流程。
- **實作 repo**：規劃於正式開賽後建立，保存當天產生的程式碼、測試及實作紀錄。
- **實作交接包**：作為規劃與正式實作之間的文件介面，包含產品規格、介面契約、開發流程及驗收條件。

此設計旨在區分研究、產品規格與實際開發，避免將不必要的歷史資料帶入正式實作環境。

## 閱讀指南

若想了解此次專案的研究方法與工程實踐，建議依照以下順序閱讀：

1. [得獎團隊研究](docs/research/sea-openai-winning-patterns.md)
2. [Vibe Coding 操作手冊](docs/playbook/README.md)
3. [團隊協作與工作分配](docs/operations/team-work-allocation.md)
4. [Adaptive Scheduler Arena PRD](build-handoff/PRD.md)
5. [實作交接包](build-handoff/README.md)

## 文件地圖

| 路徑 | 用途 |
|---|---|
| [`CONTEXT.md`](CONTEXT.md) | 團隊共用名詞 |
| [`docs/competition/`](docs/competition/README.md) | 比賽規則、時程及資源 |
| [`docs/research/`](docs/research/sea-openai-winning-patterns.md) | 歷屆案例、工具研究及可參考的開發策略 |
| [`docs/playbook/`](docs/playbook/README.md) | Vibe Coding 操作手冊及工程規範 |
| [`docs/operations/`](docs/operations/) | 團隊協作、工作分配及演練規劃 |
| [`docs/product/`](docs/product/README.md) | 產品方向、研究來源及規格歷史 |
| [`build-handoff/`](build-handoff/README.md) | 最終候選實作交接包、產品規格、介面契約及驗收條件 |
| [`docs/adr/`](docs/adr/) | 架構與工程決策紀錄 |
| [`TODO.md`](TODO.md) | 賽前研究與文件維護待辦紀錄 |
| [`discussion_record/`](discussion_record/) | 規劃討論及決策歷史 |

早期交接包可由 Git 歷史查閱。[第一版](https://github.com/nrnmnrn/teammates_practice/tree/232f77a4dd776d5ce221a245d46069ec5f76e3dc/build-handoff) · [第二版](https://github.com/nrnmnrn/teammates_practice/tree/232f77a4dd776d5ce221a245d46069ec5f76e3dc/build-handoff_2)

## 相關專案

[Adaptive Scheduler Arena — Practice Project](https://github.com/nrnmnrn/Sea_x_Openai-Adaptive_Scheduler_Arena)

此 repository 保存相關的賽前練習與技術探索成果，並非正式比賽的最終交付版本。

## 維護原則

- 繁體中文為主，必要的產品與技術名詞保留英文。
- 研究事實應附上來源，並區分已確認資訊、參考先例與研究推論。
- 比賽規則、研究心得、產品需求及實作證據應分開保存。
- 不在 repository 中存放 API key、SSH private key、密碼或其他 secrets。
- 保留原始規劃與決策歷史，避免將賽後反思改寫為當時已完成的事項。

## 專案狀態

- 競賽：已結束
- Repository 定位：賽前規劃紀錄與工程實踐案例

本 repository 主要保存此次參賽的工程經驗與歷史紀錄。
