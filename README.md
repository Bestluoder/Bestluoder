# 羅得 · Te Lo (`Bestluoder`)

**C# / .NET 軟體工程師** · 新竹 / 台北  
*C# / .NET Software Engineer — Desktop Engineering (WPF / MVVM), System Integration, Performance Optimization & Verifiable AI-Agent Workflows.*

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![.NET / .NET Framework](https://img.shields.io/badge/.NET-.NET_Framework-512BD4?style=flat-square) ![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-0078D4?style=flat-square) ![C++ Interop](https://img.shields.io/badge/C%2B%2B-Native_DLL_Interop-00599C?style=flat-square) ![SQL Server](https://img.shields.io/badge/SQL_Server-Query_Optimization-CC2927?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![MSTest](https://img.shields.io/badge/MSTest-932_Passing-16A34A?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### 工程專注領域

- **桌面應用與內部工具工程**：WPF / MVVM 分層設計、UI 無相依核心層（UI-free `Core`）與狀態隔離。
- **跨語言系統整合與記憶體管理**：C# / C++ Native DLL 封裝與跨邊界記憶體生命週期排查。
- **資料、影像與空間索引效能優化**：SQL 檢索優化、超大型影像存取評估（MMF）、k-d tree / Scapegoat Tree 空間查詢。
- **可驗證的 AI-Agent 協作工程**：明確規格護欄、RED/GREEN TDD、自動化建置測試、唯讀 Diff 審查與事件追蹤。

---

## 作品集總覽：三個專案，一條工程主線

從**做得出來**（規則與互動操作）、**驗證得了**（確定性回放與策略決策依據），到**追蹤得回去**（AI-Agent 執行歷程與 Git 可追溯性），累計 **932 項 MSTest 自動化測試通過、0 warnings**。

```mermaid
flowchart LR
    A["01 TradingPractice<br/>做得出來｜委託規則與互動教學"] --> B["02 MarketReplayLab<br/>驗證得了｜確定性回放與策略依據"] --> C["03 AgentSessionTracker<br/>追蹤得回去｜Hook 紀錄與執行脈絡"]
```

> 注：實作架構上，[TradingPractice](https://github.com/Bestluoder/TradingPractice) 亦直接重用 [MarketReplayLab](https://github.com/Bestluoder/MarketReplayLab) 的離線回放與撮合核心作為交易模擬環境；三個專案皆採 `.NET Framework 4.8`（貼合企業與工業桌面環境限制，同時將純領域邏輯完全解耦於 UI-free `Core` 層）。

| 專案 | 核心工程問題 | 關鍵架構與不變量 | 自動化驗證 |
| :--- | :--- | :--- | :---: |
| [**TradingPractice**](https://github.com/Bestluoder/TradingPractice) | 委託規則轉為可檢核的離線互動練習 | 依委託回報推進教學、重啟世代隔離防舊事件污染、執行期中／英／日三語保留狀態 | **206 / 206 PASS** · 0 warnings |
| [**MarketReplayLab**](https://github.com/Bestluoder/MarketReplayLab) | 離線行情與策略回測的可重現與可解釋性 | `10^28` 精確虛擬時鐘、連續／變速／逐步回放結果一致、不可變決策依據、零 NuGet 相依 | **617 / 617 PASS** · 0 warnings |
| [**AgentSessionTracker**](https://github.com/Bestluoder/AgentSessionTracker) | AI-Agent 多輪與子代理開發歷程的可追溯性 | Hooks 自動擷取 5 類事件、O(1) 容錯收據、明確預覽後冪等匯入、唯讀 Git 歷史整合 | **109 / 109 PASS** · 0 warnings |

---

## 實機畫面預覽

| [01 · TradingPractice](https://github.com/Bestluoder/TradingPractice) | [02 · MarketReplayLab](https://github.com/Bestluoder/MarketReplayLab) | [03 · AgentSessionTracker](https://github.com/Bestluoder/AgentSessionTracker) |
| :---: | :---: | :---: |
| [![TradingPractice 互動教學與離線回放](https://raw.githubusercontent.com/Bestluoder/TradingPractice/main/docs/assets/demo-zh-tutorial.png)](https://github.com/Bestluoder/TradingPractice) | [![MarketReplayLab K 線與權益曲線](https://raw.githubusercontent.com/Bestluoder/MarketReplayLab/main/docs/assets/historical-chart-equity.png)](https://github.com/Bestluoder/MarketReplayLab) | [![AgentSessionTracker 主副 Agent 階層追蹤](https://raw.githubusercontent.com/Bestluoder/AgentSessionTracker/main/docs/assets/workspace-sessions.png)](https://github.com/Bestluoder/AgentSessionTracker) |
| 離線委託 10→4→取消 6、三情境教學、中／英／日即時切換 | K 線＋SMA 疊加、買賣標記、決策依據與權益曲線 | 專案／任務／主副 Agent 階層、Hooks 與 Git 紀錄整合 |

---

## AI-Agent 協作工程流程

三個公開專案皆遵循一致的可驗證開發閉環，由人類掌控規格邊界、審查取捨與最終驗收：

```mermaid
flowchart LR
    S1["1. 規格與護欄<br/>需求拆解 · 寫入範圍 · 測試邊界"] --> S2["2. 測試驅動實作<br/>RED 失敗測試 → 最小 GREEN → verify.cmd"] --> S3["3. 審查與驗收<br/>唯讀 Diff 審查 · 實機確認 · 追蹤建檔"]
```
