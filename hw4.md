# 作業 4：UML 類別圖、循序圖與活動圖

> 專題：企業資訊問答系統（模擬企業：ABC鋼鐵貿易公司）｜[回專案首頁](README.md)｜使用案例見 [hw3.md](hw3.md)

---

## 一、UML 類別圖

```mermaid
classDiagram
    direction LR
    class User {
        +name: str
        +role: str
    }
    class Questioner
    class DataManager
    class Tester
    class QuestionService {
        +ask(question: str) Answer
    }
    class QueryPlanner {
        +planQuery(question, dataset) Query
    }
    class SafetyChecker {
        +checkQuery(query) bool
        +checkResult(result) CheckReport
    }
    class QueryExecutor {
        +execute(query) ResultSet
    }
    class AnswerWriter {
        +writeAnswer(question, result) Answer
    }
    class AIModel {
        +modelName: str
        +generate(prompt: str) str
        +switchModel(name: str) void
    }
    class Answer {
        +text: str
        +query: str
        +table: ResultSet
        +warnings: List~str~
    }
    class DataImporter {
        +upload(file) Dataset
    }
    class Dataset {
        +name: str
        +getDescription() str
    }
    class Table {
        +name: str
    }
    class Column {
        +name: str
        +description: str
    }
    class Evaluator {
        +runTest(questions, model) EvalReport
    }
    class TestQuestion {
        +question: str
        +expectedAnswer: str
    }
    class EvalReport {
        +accuracy: float
        +export() void
    }

    User <|-- Questioner
    User <|-- DataManager
    User <|-- Tester
    Questioner --> QuestionService : 提問
    DataManager --> DataImporter : 上傳
    Tester --> Evaluator : 執行測試
    QuestionService --> QueryPlanner
    QuestionService --> SafetyChecker
    QuestionService --> QueryExecutor
    QuestionService --> AnswerWriter
    QuestionService ..> Answer : 產生
    QueryPlanner --> AIModel
    AnswerWriter --> AIModel
    QueryPlanner ..> Dataset : 讀取
    DataImporter ..> Dataset : 建立
    Dataset *-- "1..*" Table
    Table *-- "1..*" Column
    Evaluator --> QuestionService
    Evaluator o-- "1..*" TestQuestion
    Evaluator ..> EvalReport : 產生
```

| 類別 | 職責 |
|---|---|
| `User`（`Questioner`／`DataManager`／`Tester`） | 系統使用者：提問者、資料管理者、測試人員 |
| `QuestionService` | 處理使用者的提問 |
| `QueryPlanner` | 透過 AI 模型理解問題並產生查詢 |
| `SafetyChecker` | 檢查查詢與結果 |
| `QueryExecutor` | 執行查詢 |
| `AnswerWriter` | 透過 AI 模型寫出結論 |
| `AIModel` | 本機 AI 模型，可切換 |
| `Answer` | 回覆內容：結論、依據、提醒 |
| `DataImporter` | 上傳資料並建立資料集 |
| `Dataset`／`Table`／`Column` | 資料集、資料表、欄位 |
| `Evaluator`／`TestQuestion`／`EvalReport` | 評估測試、測試題目、測試報告 |

---

## 二、循序圖與活動圖

以下針對 hw3 的三個使用案例，各畫一張循序圖和一張活動圖。

### UC-01 自然語言提問查詢

**循序圖**

```mermaid
sequenceDiagram
    autonumber
    actor U as 提問者
    participant UI as 網頁介面
    participant QS as QuestionService
    participant QP as QueryPlanner
    participant AI as AIModel（本機）
    participant SC as SafetyChecker
    participant EX as QueryExecutor
    participant AW as AnswerWriter

    U->>UI: 輸入中文問題
    UI->>QS: ask(question)
    QS->>QP: planQuery(question, dataset)
    QP->>AI: generate(提示)
    AI-->>QP: 查詢內容
    alt 問題不明確或找不到資料
        QP-->>QS: 需要反問
        QS-->>UI: 反問或說明找不到資料
        UI-->>U: 顯示訊息
    else 產生查詢
        QP-->>QS: Query
        QS->>SC: checkQuery(query)
        alt 未通過檢查
            SC-->>QS: 拒絕
            QS-->>UI: 說明無法回答
        else 通過
            SC-->>QS: OK
            QS->>EX: execute(query)
            EX-->>QS: 查詢結果
            QS->>SC: checkResult(result)
            SC-->>QS: 檢查報告
            QS->>AW: writeAnswer(question, result)
            AW->>AI: generate(提示)
            AI-->>AW: 結論
            AW-->>QS: Answer
            QS-->>UI: Answer
            UI-->>U: 顯示答案與依據
        end
    end
```

**活動圖**

```mermaid
flowchart TD
    S((開始)) --> A[提問者輸入中文問題]
    A --> B[AI 模型理解問題並產生查詢]
    B --> C{問題明確且找得到資料？}
    C -- 問題不明確 --> C1[反問提問者] --> A
    C -- 找不到資料 --> C2[回覆找不到相關資料] --> E1
    C -- 是 --> D{通過安全檢查？}
    D -- 否 --> D1[說明無法回答] --> E1
    D -- 是 --> F[執行查詢]
    F --> G{結果檢查合格？}
    G -- 否 --> G1[修正查詢或加上提醒] --> H
    G -- 是 --> H[AI 模型寫出結論]
    H --> I[顯示答案與依據]
    I --> E1((結束))
```

---

### UC-02 上傳資料建立資料表

**循序圖**

```mermaid
sequenceDiagram
    autonumber
    actor M as 資料管理者
    participant UI as 網頁介面
    participant DI as DataImporter
    participant DS as Dataset

    M->>UI: 選擇檔案並上傳
    UI->>DI: upload(file)
    DI->>DI: 檢查格式
    alt 格式錯誤
        DI-->>UI: 錯誤訊息
        UI-->>M: 提示重新上傳
    else 格式正確
        DI->>DS: 建立資料表
        DI->>DS: 產生資料說明
        DI-->>UI: 匯入結果
        UI-->>M: 顯示匯入摘要
        opt 確認資料說明（UC-05）
            M->>UI: 修改資料說明
            UI->>DS: 更新資料說明
        end
    end
```

**活動圖**

```mermaid
flowchart TD
    S((開始)) --> A[資料管理者選擇檔案]
    A --> B{格式正確？}
    B -- 否 --> B1[顯示錯誤訊息] --> A
    B -- 是 --> C[整理資料並建立資料表]
    C --> D[產生資料說明]
    D --> E[顯示匯入摘要]
    E --> F{需要修改資料說明？}
    F -- 是 --> F1[資料管理者修改並確認] --> G
    F -- 否 --> G[資料可供提問使用]
    G --> E1((結束))
```

---

### UC-03 執行評估測試

**循序圖**

```mermaid
sequenceDiagram
    autonumber
    actor T as 測試人員
    participant EV as Evaluator
    participant AI as AIModel（本機）
    participant QS as QuestionService
    participant RP as EvalReport

    T->>EV: 選擇題目集與模型
    EV->>AI: switchModel(模型名稱)
    AI-->>EV: 模型就緒
    loop 每一題測試題目
        EV->>QS: ask(question)
        QS-->>EV: Answer
        EV->>EV: 與標準答案比對並記錄
    end
    EV->>RP: 彙整測試結果
    RP-->>EV: EvalReport
    EV-->>T: 匯出測試報告
```

**活動圖**

```mermaid
flowchart TD
    S((開始)) --> A[測試人員選擇題目集與模型]
    A --> B{模型可用？}
    B -- 否 --> B1[顯示錯誤訊息] --> E1
    B -- 是 --> D[取出下一題]
    D --> E[系統回答問題]
    E --> F{與標準答案一致？}
    F -- 是 --> F1[記錄為正確] --> H
    F -- 否 --> F2[記錄為錯誤] --> H
    H{還有題目？}
    H -- 是 --> D
    H -- 否 --> I[計算正確率並匯出報告]
    I --> E1((結束))
```
