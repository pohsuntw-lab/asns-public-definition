# Architecture / 架構圖

> Supplement 1.0 — diagrams are public logical specifications, not deployment acceptance evidence. / 本圖為公開邏輯規格，非實機驗收證據。

色彩搭配文字：青色 Evidence / 證據；藍色 Agent / 任務；綠色 Reviewed knowledge / 經審知識；黃褐 Human review / 人工覆核；紅色 Denial or deviation / 拒絕或偏差。

## 技術演進 / Technical evolution
![技術演進 / Technical evolution](figures/01-evolution.svg)
[Vector PDF](figures/01-evolution.pdf) · [SVG](figures/01-evolution.svg) · [Mermaid source](figures/01-evolution.mmd) · [DOT source](figures/01-evolution.dot)

```mermaid
flowchart TB
    A["ASNS v1.4｜證據架構<br/>Physical evidence governance"]
    style A fill:#E4F5F5,stroke:#147C87,color:#162B3D
    B["歷史 EDC｜EdgeAI Data Core<br/>邊緣記憶 / Edge evidence memory"]
    style B fill:#E4F5F5,stroke:#147C87,color:#162B3D
    C["2026-12｜現行 EDC<br/>Expert Digital Counterpart"]
    style C fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    D["專家知識、Agent 與協作<br/>Knowledge, agents, collaboration"]
    style D fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    E["具象數位達人｜專家成果<br/>Embodied Digital Craftsman (outcome)"]
    style E fill:#FFF4D9,stroke:#B17911,color:#162B3D
    A -->|"早期實作 / Historical implementation"| B
    B -->|"能力延續 / Retained capability"| C
    C -->|"整合 / Integrates"| D
    D -->|"專家運用 / Expert uses"| E
```

## 公開邏輯架構 / Public logical architecture
![公開邏輯架構 / Public logical architecture](figures/02-architecture.svg)
[Vector PDF](figures/02-architecture.pdf) · [SVG](figures/02-architecture.svg) · [Mermaid source](figures/02-architecture.mmd) · [DOT source](figures/02-architecture.dot)

```mermaid
flowchart TB
    A["感測器與既有設備<br/>Sensors and existing equipment"]
    style A fill:#E4F5F5,stroke:#147C87,color:#162B3D
    B["vCAN / 核准唯讀來源<br/>Approved read-only sources"]
    style B fill:#E4F5F5,stroke:#147C87,color:#162B3D
    C["具象 Tag + 來源准入<br/>Embodied Tag + source admission"]
    style C fill:#E4F5F5,stroke:#147C87,color:#162B3D
    D["L1｜原始證據／唯讀回放<br/>Original evidence / read-only replay"]
    style D fill:#E4F5F5,stroke:#147C87,color:#162B3D
    E["L2｜可重算特徵與基線<br/>Recalculable features and baselines"]
    style E fill:#E4F5F5,stroke:#147C87,color:#162B3D
    F["Tagger｜人工標記與回放<br/>Human annotation and replay"]
    style F fill:#FFF4D9,stroke:#B17911,color:#162B3D
    G["專家文件與經驗<br/>Expert documents and experience"]
    style G fill:#FFF4D9,stroke:#B17911,color:#162B3D
    H{"審核 / Review"}
    style H fill:#FFF4D9,stroke:#B17911,color:#162B3D
    I["L3｜已發布知識 / MCP<br/>Released knowledge / MCP"]
    style I fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    J["Hermes + LLM + 工具<br/>Hermes + LLM + tools"]
    style J fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    K["Mattermost｜專家、員工、BOT<br/>Experts, staff, BOT collaboration"]
    style K fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    L["任務、建議、報告＋紀錄<br/>Tasks, recommendations, reports + logs"]
    style L fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    A -->|"物理信號 / Signals"| B
    B -->|"保留血統 / Preserve lineage"| C
    C -->|"僅合格來源 / Eligible only"| D
    D -->|"可重算 / Recalculate"| E
    D -->|"唯讀 / Read only"| F
    E -->|"特徵 / Features"| F
    F -->|"候選 / Candidate"| H
    G -->|"候選 / Candidate"| H
    H -->|"僅核准 / Approved only"| I
    E -->|"例行分析 / Routine analysis"| J
    D -->|"按需查證 / Verify on demand"| J
    I -->|"受治理查詢 / Governed query"| J
    J -->|"任務 / Tasks"| K
    K -->|"委派 / Delegate"| J
    J -->|"成果與狀態 / Result and state"| L
```

## AI Mapper 與具象 Tag / AI Mapper and Embodied Tag
![AI Mapper 與具象 Tag / AI Mapper and Embodied Tag](figures/03-mapper.svg)
[Vector PDF](figures/03-mapper.pdf) · [SVG](figures/03-mapper.svg) · [Mermaid source](figures/03-mapper.mmd) · [DOT source](figures/03-mapper.dot)

```mermaid
flowchart TB
    A["設備協議說明書<br/>Equipment protocol manual"]
    style A fill:#FFF4D9,stroke:#B17911,color:#162B3D
    B["AI Mapper｜解析候選映射<br/>Candidate mapping"]
    style B fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    C["唯讀試讀｜狀態、時間、來源<br/>Read-only trial: state, time, source"]
    style C fill:#E4F5F5,stroke:#147C87,color:#162B3D
    D{"映射驗證與人工核准？<br/>Verified and approved?"}
    style D fill:#FFF4D9,stroke:#B17911,color:#162B3D
    E["退回修訂／不註冊<br/>Revise / do not register"]
    style E fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    F["具象 Tag｜版本、UID + CID<br/>Versioned semantic mapping"]
    style F fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    G{"獨立證據准入驗證？<br/>Separate L1 admission verified?"}
    style G fill:#FFF4D9,stroke:#B17911,color:#162B3D
    H["L1-V / L1-S｜保留血統<br/>Eligible evidence with lineage"]
    style H fill:#E4F5F5,stroke:#147C87,color:#162B3D
    I["不取得 L1 資格<br/>Retain original standing"]
    style I fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    A -->|"提交 / Submit"| B
    B -->|"候選 / Candidate"| C
    C -->|"試讀證據 / Trial evidence"| D
    D -->|"否 / No"| E
    E -->|"修訂 / Revise"| B
    D -->|"是 / Yes"| F
    F -->|"評審 / Evaluate"| G
    G -->|"是 / Yes"| H
    G -->|"否 / No"| I
```

## 黃金基線與行為偏差 / Golden Baseline and deviation
![黃金基線與行為偏差 / Golden Baseline and deviation](figures/04-baseline.svg)
[Vector PDF](figures/04-baseline.pdf) · [SVG](figures/04-baseline.svg) · [Mermaid source](figures/04-baseline.mmd) · [DOT source](figures/04-baseline.dot)

```mermaid
flowchart TB
    A["L1｜可回放區間 / Replayable evidence"]
    style A fill:#E4F5F5,stroke:#147C87,color:#162B3D
    B["點＝事件；區段＝行為<br/>Point = event; interval = behavior"]
    style B fill:#FFF4D9,stroke:#B17911,color:#162B3D
    C["專家核准工況與特徵<br/>Expert confirms regime and features"]
    style C fill:#FFF4D9,stroke:#B17911,color:#162B3D
    D["L2｜穩定編號、版本化基線<br/>Stable ID and versioned baseline"]
    style D fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    E["即時特徵：幅值、斜率、時間、順序、關聯<br/>Live features: amplitude, slope, duration, sequence, relation"]
    style E fill:#E4F5F5,stroke:#147C87,color:#162B3D
    F{"可比對？／狀態與工況合格？<br/>Comparable? Valid state and regime?"}
    style F fill:#FFF4D9,stroke:#B17911,color:#162B3D
    G["確定性比對 / Deterministic comparison"]
    style G fill:#E4F5F5,stroke:#147C87,color:#162B3D
    H["正常範圍 / In range"]
    style H fill:#E4F5F5,stroke:#147C87,color:#162B3D
    I["偏差通知｜不等於故障<br/>Deviation alert ≠ diagnosis"]
    style I fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    J["不可充分比對 / Insufficient evidence"]
    style J fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    K["人工查證／處置與驗證<br/>Human investigation, action and verification"]
    style K fill:#FFF4D9,stroke:#B17911,color:#162B3D
    L["L3｜經審判斷方法與條件<br/>Reviewed method and conditions"]
    style L fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    A -->|"回放 / Replay"| B
    B -->|"標記 / Annotate"| C
    C -->|"分類 / Classify"| D
    A -->|"取得新區間 / New interval"| E
    D -->|"基線版本 / Version"| F
    E -->|"L2 特徵 / Features"| F
    F -->|"否 / No"| J
    F -->|"是 / Yes"| G
    G -->|"符合 / In range"| H
    G -->|"偏離 / Outside"| I
    I -->|"任務 / Task"| K
    K -->|"核准 / Approve"| L
```

## MCP 知識鍛造 / Governed MCP knowledge forging
![MCP 知識鍛造 / Governed MCP knowledge forging](figures/05-knowledge.svg)
[Vector PDF](figures/05-knowledge.pdf) · [SVG](figures/05-knowledge.svg) · [Mermaid source](figures/05-knowledge.mmd) · [DOT source](figures/05-knowledge.dot)

```mermaid
flowchart TB
    A["原始文件 + 專家經驗<br/>Documents + expert experience"]
    style A fill:#FFF4D9,stroke:#B17911,color:#162B3D
    B["AI 結構化鍛造 / AI structuring"]
    style B fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    C["JSON 候選知識 / Candidate knowledge"]
    style C fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    D{"資料契約驗證？ / Contract valid?"}
    style D fill:#FFF4D9,stroke:#B17911,color:#162B3D
    E{"人工內容審核？ / Human approved?"}
    style E fill:#FFF4D9,stroke:#B17911,color:#162B3D
    F["退回或保持候選<br/>Return or remain candidate"]
    style F fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    G["正式知識｜來源、版本、適用條件、權限<br/>Released knowledge: source, version, conditions, permissions"]
    style G fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    H["MCP 專業服務｜受權查詢／工具<br/>MCP service: authorized retrieval / tools"]
    style H fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    A -->|"輸入 / Input"| B
    B -->|"產生 / Generate"| C
    C -->|"檢查 / Validate"| D
    D -->|"否 / No"| F
    D -->|"是 / Yes"| E
    E -->|"否 / No"| F
    F -->|"修訂 / Revise"| B
    E -->|"是 / Yes"| G
    G -->|"發布 / Publish"| H
```

## 分散式 MCP 與多 BOT / Distributed MCP and multi-BOT collaboration
![分散式 MCP 與多 BOT / Distributed MCP and multi-BOT collaboration](figures/06-collaboration.svg)
[Vector PDF](figures/06-collaboration.pdf) · [SVG](figures/06-collaboration.svg) · [Mermaid source](figures/06-collaboration.mmd) · [DOT source](figures/06-collaboration.dot)

```mermaid
flowchart TB
    A["人類專家與員工<br/>Human experts and staff"]
    style A fill:#FFF4D9,stroke:#B17911,color:#162B3D
    B["Mattermost｜聊天、任務、成果<br/>Chat, tasks and deliverables"]
    style B fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    C["電力 BOT｜Hermes<br/>Power BOT"]
    style C fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    D["品質 BOT｜Hermes<br/>Quality BOT"]
    style D fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    E["採購 BOT｜Hermes<br/>Procurement BOT"]
    style E fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    F["電力 MCP＋授權工具<br/>Power MCP + restricted tools"]
    style F fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    G["品質 MCP＋授權工具<br/>Quality MCP + restricted tools"]
    style G fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    H["採購 MCP＋授權工具<br/>Procurement MCP + restricted tools"]
    style H fill:#E7F4E9,stroke:#3A7951,color:#162B3D
    I["身分、父子任務、結果、狀態紀錄<br/>Identity, parent/child tasks, results, states"]
    style I fill:#E4F5F5,stroke:#147C87,color:#162B3D
    A -->|"分派／覆核 / Assign/review"| B
    B -->|"角色授權 / Role scope"| C
    B -->|"角色授權 / Role scope"| D
    B -->|"角色授權 / Role scope"| E
    C -->|"受權 / Authorized"| F
    D -->|"受權 / Authorized"| G
    E -->|"受權 / Authorized"| H
    C -->|"委派 / Delegate"| D
    D -->|"委派 / Delegate"| E
    C -->|"追蹤 / Trace"| I
    D -->|"追蹤 / Trace"| I
    E -->|"追蹤 / Trace"| I
    I -->|"成果回報 / Report"| B
```

## 責任邊界 / Independent safety-control boundary
![責任邊界 / Independent safety-control boundary](figures/07-safety.svg)
[Vector PDF](figures/07-safety.pdf) · [SVG](figures/07-safety.svg) · [Mermaid source](figures/07-safety.mmd) · [DOT source](figures/07-safety.dot)

```mermaid
flowchart TB
    A["物理現場 / Physical site"]
    style A fill:#E4F5F5,stroke:#147C87,color:#162B3D
    B["ASNS｜唯讀證據 / Read-only evidence"]
    style B fill:#E4F5F5,stroke:#147C87,color:#162B3D
    C["EDC BOT｜分析、建議、任務<br/>Analysis, recommendation, tasks"]
    style C fill:#E9F0FB,stroke:#305CA7,color:#162B3D
    D{"人員審核與有效授權？<br/>Human review and valid authorization?"}
    style D fill:#FFF4D9,stroke:#B17911,color:#162B3D
    E["拒絕物理輸出／記錄<br/>Reject physical output / log"]
    style E fill:#FCE7E6,stroke:#B34D49,color:#162B3D
    F["經獨立工程治理的操作決策<br/>Independently governed operating decision"]
    style F fill:#FFF4D9,stroke:#B17911,color:#162B3D
    G["PLC / SCADA / SIS / 安全聯鎖<br/>Independent deterministic control / interlocks"]
    style G fill:#E4F5F5,stroke:#147C87,color:#162B3D
    A -->|"旁路採集 / Parallel acquisition"| B
    B -->|"可追溯證據 / Traceable evidence"| C
    C -->|"建議，非控制 / Recommendation, not control"| D
    D -->|"否 / No"| E
    D -->|"是／不等於直接輸出 / Yes, no direct output"| F
    F -->|"依獨立程序 / Independent procedure"| G
    G -->|"高速閉環 / High-speed loop"| A
```


## 黃金基線示意曲線 / Schematic Golden Baseline profile

![示意曲線 / Schematic profiles, not measured data](figures/04b-baseline-profile.svg)

[Vector PDF](figures/04b-baseline-profile.pdf) · [SVG](figures/04b-baseline-profile.svg)
