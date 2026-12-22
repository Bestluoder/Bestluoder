# Bestluoder

### C# / .NET 軟體工程師

專注桌面應用工程（WPF / MVVM）、系統整合、資料與影像處理流程、效能優化，以及可驗證的 AI-Agent 協作開發。

*Desktop software engineer building testable workflows, deterministic tools, and traceable AI-assisted development.*

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![.NET Framework 4.8](https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square) ![WPF / MVVM](https://img.shields.io/badge/WPF%20%2F%20MVVM-Desktop-0078D4?style=flat-square) ![MSTest](https://img.shields.io/badge/MSTest-Verification-5C2D91?style=flat-square) ![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=flat-square&logo=git&logoColor=white) ![AI-Agent Engineering](https://img.shields.io/badge/AI--Agent-Engineering-374151?style=flat-square)

## 三個專案，一條工程主線

從互動操作與規則實作，走到可重現的策略驗證，再把 AI 協作過程留下可追溯的紀錄。

```mermaid
flowchart LR
    A["TradingPractice<br/>做得出來｜互動操作與規則"] --> B["MarketReplayLab<br/>驗證得了｜確定性回放與策略依據"] --> C["AgentSessionTracker<br/>追蹤得回去｜流程紀錄與可追溯性"]
```

## 精選專案

### 01 · [TradingPractice](https://github.com/Bestluoder/TradingPractice)

C# / WPF / MVVM 離線交易練習應用。實作下單驗證、離線回放整合、部分成交與取消流程；提供三種情境的互動教學，以及繁體中文、英文、日文的執行期切換。**206 項測試通過（0 warnings）**。

[![TradingPractice 互動教學畫面](https://raw.githubusercontent.com/Bestluoder/TradingPractice/main/docs/assets/demo-zh-tutorial.png)](https://github.com/Bestluoder/TradingPractice)

### 02 · [MarketReplayLab](https://github.com/Bestluoder/MarketReplayLab)

確定性的 C# / WPF 市場回放與策略實驗室。以虛擬 UTC 時鐘驅動 CSV 與 bar 聚合，提供 SMA、EMA、RSI 指標，以及 Buy-and-Hold、SMA Crossover 策略；保留不可變的決策依據，並呈現投資組合帳務、K 線與權益曲線。**617 項測試通過（0 warnings），零 NuGet 相依套件**。

[![MarketReplayLab 歷史走勢與權益曲線](https://raw.githubusercontent.com/Bestluoder/MarketReplayLab/main/docs/assets/historical-chart-equity.png)](https://github.com/Bestluoder/MarketReplayLab)

### 03 · [AgentSessionTracker](https://github.com/Bestluoder/AgentSessionTracker)

本機 C# / WPF AI-Agent 開發紀錄工具。記錄開發工作階段、唯讀匯入 Git 歷史，支援 JSON 備份與還原，並以 Agent Trace JSONL v1 追蹤 parent / child run 關係。**109 項測試通過（0 warnings）**。

[![AgentSessionTracker 工作階段畫面](https://raw.githubusercontent.com/Bestluoder/AgentSessionTracker/main/docs/assets/workspace-sessions.png)](https://github.com/Bestluoder/AgentSessionTracker)

## AI-Agent 協作流程

把規格、測試、變更審查與人工驗收串成可檢查的開發流程。

```mermaid
flowchart LR
    A["Spec & Boundary"] --> B["RED Test"] --> C["Minimal GREEN"] --> D["Automated Build / Test Verification"] --> E["Read-Only Diff Review"] --> F["Human Acceptance"]
```
