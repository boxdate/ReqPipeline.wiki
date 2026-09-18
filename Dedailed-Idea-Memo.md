# ReqPipeline 次世代構想

**方法論:** Rationale-Driven Knowledge Graph for Requirements Engineering  
**プラットフォーム:** ReqPipeline  
**版:** 2026-09-17 Discussion Snapshot

## 0. 目的

本資料は、これまでの議論を個人開発用AI、GitHub Wiki、Issueへ引き継ぐための統合資料である。ReqPipelineを単なる「USDMレビューツール」としてではなく、要求知識へ検証可能な秩序を与えるOSSプラットフォームとして整理する。

---

## 1. 到達点

> **ReqPipelineは、人間のポカミスとAIの誤判断を前提に、理由・要求・仕様・モデル・証明・テスト・実装を、型付き有向グラフとして追跡可能に接続するOSSプラットフォームである。**

管理対象は要求文単体ではなく、要求を取り巻く知識体系である。

```text
Rationale / Reason
    ↓
Goal / Outcome
    ↓
Requirement
    ↓
Specification
    ↓
Assertion / Formal Property
    ↓
Model / Test Case / Implementation
```

同じ正本データを観点別にスライスする。

- USDMビュー: 理由 → 要求 → 仕様
- グロッサリービュー: 概念 → 定義 → 別名 → 名前空間
- 要求図ビュー: 導出・依存・制約
- FSMビュー: 状態・イベント・遷移・不変条件
- テストビュー: 要求 → 観点 → ケース → 結果
- 実装ビュー: 要求 → モデル → コード → 製品
- 影響分析ビュー: 変更点から到達可能な関連要素

---

## 2. 基本思想

### 2.1 人間とAIの性弱説

人間もAIも真理生成器ではなく、誤りを含み得る知識生成器である。

- 人間: ポカミス、見落とし、思い込み、表記揺れ、暗黙前提
- AI: 誤分類、意味の取り違え、もっともらしい誤判断、過剰生成

> **正しさは生成されるものではなく、異なる原理の検証を重ねて確かめるものである。**

AIは正負の両方向を増幅するため、型、構造、承認ゲート、形式検証によって増幅方向を制御する。

### 2.2 確率論と決定論の責務分離

- AI: 候補生成、分類、意味的矛盾候補、欠落候補、レビュー観点
- 人間: Rationale、価値、現実妥当性、承認、責任
- Linter: AST、型、参照、名前空間、グラフ制約
- 形式検証器: 数学的性質の証明、反例生成
- 既存ジェネレータ: 決定論的なモデル・コード変換

本質的な境界は「高レイヤ対低レイヤ」だけでなく、**承認前対承認後**である。

### 2.3 知識管理へ秩序を入れる

ツェッテルカステン的な自由な接続に、型と規律を加える。

```text
自由な知識形成
+ 型付きノード
+ 許可された関係
+ 不変条件
+ 承認状態
+ 検証証拠
```

- Draft: ブレスト、未承認語彙、AI候補、仮説
- Approved: 正式グロッサリー、要求、仕様、アサーション
- Verified: 静的解析、形式検証、意味論検査の結果が紐づく状態

---

## 3. コア設計

### 3.1 Model-View分離

正本は自然言語文ではなく、言語独立なASTおよび型付き知識グラフとする。日本語、英語、USDM、要求図、FSM、テスト表示はViewとして生成する。

### 3.2 SVOから述語項構造へ

要求に必要なのはSVOだけではない。`SvoClause`へ固定せず、`Clause`と型付きRoleの組合せを基本とする。

候補Role:

- Actor / Agent
- System / Component
- Predicate / Behavior
- Object / Target
- Trigger
- Precondition / Postcondition
- State / Event
- Source / Destination
- Constraint
- Rationale Link
- Acceptance Criterion
- Variant Guard

### 3.3 Bool / Enumに閉じる

要求レベルでは原則、実数と連続時間を扱わない。

- Bool
- Enum
- 有限の離散状態

数値・物理量・連続時間は下流のアクティビティ図、シーケンス図、実行モデル等で具体化する。単位は上流ではグロッサリータグとして保持する。

### 3.4 有限オートマトン

有限状態へ落とすことで次を機械検査する。

- 到達可能性
- 無矛盾性
- 完全性
- 決定性
- 未定義状態
- dead requirement
- vacuity
- 不変条件違反
- 反例生成
- アサーション・テスト候補生成

### 3.5 Rationaleを一級市民にする

```text
Rationale ──justifies──> Requirement
Requirement ──refines──> Specification
Specification ──verified_by──> Assertion / TestCase
```

Rationaleをコメント欄に隔離せず、グラフの起点として追跡可能にする。

---

## 4. 関連技術との関係

- **LangGraph:** AIや処理の実行グラフ。ReqPipelineの検査ワークフロー構成には利用可能だが、ReqPipeline本体は要求知識の形成・検証グラフ。
- **GraphQL:** 要求知識グラフから、利用者別の断面を取得する問い合わせ層。
- **Knowledge Graph:** Graph DBに語彙、オントロジー、関係型、制約、Rationale、検証証拠を加えた正本。
- **USDM:** 正本グラフを理由→要求→仕様として見る主要Viewの一つ。
- **Executable UML:** 検証済み要求を振る舞いモデルへ展開し、動的テストとコード生成へ接続する下流領域。

---

## 5. JEVの位置づけ

JEVは形式検証器ではない。最も有望な投入点は、**情報モデルからグロッサリー候補を作る工程**である。
将来オープンなモデルが出てきたら、ローカル環境に組み入れて使うとより効果が得られそう。

### JEVに期待する判定

- 概念候補抽出
- 概念種別分類
- 同義語・表記揺れ候補
- 似ているが異なる概念の分離候補
- 上位下位・構成・作用等の関係候補
- 多義語・文脈依存語の曖昧度
- 人間レビュー優先度

### JEVに期待しないこと

- 数学的証明
- 形式検証器の代替
- 要求の正しさの最終保証
- Rationaleの自動承認
- 製品責任を伴う決定

JEVは候補と確率を返す。正式な意味と境界は人間が承認する。

---

# 6. Mermaid図集

## 6.1 主パイプライン

```mermaid
flowchart TD
    B0["ブレインストーミング"] --> IM["情報モデル作成<br/>マインドマップ・ツリー・概念関係"]

    subgraph PROB["確率論・人間協調領域"]
        IM --> JC["JEVによるグロッサリー候補生成"]
        JC --> GR["ユーザーレビュー"]
        GR --> AP{"承認?"}
        AP -- "修正" --> JC
        AP -- "承認" --> GL["正式グロッサリー"]
        GL --> RW["要求文作成<br/>EARS・BSDD<br/>受け入れ条件<br/>グロッサリー選択<br/>タグ・名前空間付与"]
        RW --> AST["要求文のAST化"]
        AST --> USDM["USDMによる構造化<br/>理由 → 要求 → 仕様"]
    end

    subgraph DET["決定論・形式検証領域"]
        USDM --> LIN["静的解析<br/>型・参照・スコープ・構文・整合性"]
        LIN --> FV["形式検証<br/>既存のモデル検査器・証明ツール"]
        FV --> FR["形式検証レポート"]
    end

    subgraph SEM["確率的意味検証領域"]
        FV --> LLM["LLMによる意味論検査<br/>理由整合・語義・欠落・暗黙前提"]
        LLM --> HR{"人間による判定"}
        HR -- "要求修正" --> RW
        HR -- "語彙修正" --> GL
        HR -- "妥当" --> RD["要求図生成"]
    end

    subgraph MODEL["モデル駆動開発領域"]
        RD --> XUML["Executable UMLモデリング"]
        XUML --> UML["アクティビティ図<br/>シーケンス図<br/>ユースケース図<br/>状態遷移図"]
        UML --> MDT["UML上での動的テスト"]
        MDT --> CG["決定論的コード生成"]
    end

    subgraph PRODUCT["製品化・システム検証領域"]
        CG --> PROD["プロダクト<br/>本番環境への実装"]
        PROD --> IIT["結合・統合テスト"]
        IIT --> REL["出荷"]
    end
```

## 6.2 JEVによるグロッサリー候補生成

```mermaid
flowchart TD
    IM["情報モデル<br/>概念・関係・階層・注釈"] --> EX["概念候補の抽出"]
    EX --> J1["JEV: 概念種別の判定<br/>主体・対象・状態・事象・操作・制約"]
    EX --> J2["JEV: 同一概念候補の判定<br/>表記揺れ・同義語"]
    EX --> J3["JEV: 異なる概念の判定<br/>類似語だが意味が異なる語"]
    EX --> J4["JEV: 関係候補の判定<br/>上位下位・構成・作用・参照"]
    EX --> J5["JEV: 曖昧性の判定<br/>多義語・文脈依存語・境界不明"]
    J1 --> C["グロッサリー候補セット"]
    J2 --> C
    J3 --> C
    J4 --> C
    J5 --> C
    C --> CONF{"確信度による振り分け"}
    CONF -- "高確信度" --> SIMPLE["簡易レビュー対象"]
    CONF -- "中確信度" --> NORMAL["通常レビュー対象"]
    CONF -- "低確信度・競合" --> FOCUS["要議論対象"]
    SIMPLE --> UR["ユーザーレビュー"]
    NORMAL --> UR
    FOCUS --> UR
    UR --> DEC{"ユーザー判断"}
    DEC -- "承認" --> GL["正式グロッサリー"]
    DEC -- "統合" --> MERGE["代表語・別名・禁止語を設定"]
    DEC -- "分離" --> SPLIT["概念境界と識別条件を追加"]
    DEC -- "保留" --> HOLD["未確定概念として保持"]
    DEC -- "却下" --> DROP["候補から除外"]
    MERGE --> GL
    SPLIT --> GL
    HOLD --> IM
    DROP --> IM
    GL --> NS["不変ID・名前空間を付与"]
    NS --> VOC["要求記述で使用可能な<br/>統制語彙として公開"]
```

## 6.3 要求から結合・統合テストへ

```mermaid
flowchart LR
    RW["構造化された要求文"] --> VP["テスト観点生成"]
    VP --> TC["結合・統合テストケース生成"]
    TC --> TE["対象環境でテスト実行"]
    TE --> VR["要求との適合結果"]
    VR -- "要求欠陥" --> RW
    VR -- "実装欠陥" --> PROD["プロダクト修正"]
```

## 6.4 形式検証レポートからユニットテストへ

```mermaid
flowchart LR
    FV["形式検証"] --> FR["形式検証レポート"]
    FR --> CE["反例トレース"]
    FR --> INV["証明対象の不変条件"]
    FR --> BP["境界状態・未到達状態"]
    CE --> UTG["ユニットテスト生成"]
    INV --> UTG
    BP --> UTG
    UTG --> UTE["ユニットテスト実行"]
    UTE --> RES{"結果判定"}
    RES -- "実装不一致" --> FIX["実装または生成モデルを修正"]
    RES -- "形式化不一致" --> RW["要求・アサーションを再確認"]
    RES -- "適合" --> EVID["検証証拠として記録"]
```

## 6.5 フィードバックループ統合版

```mermaid
flowchart TD
    B["ブレスト"] --> IM["情報モデル"]
    IM --> JEV["JEVによる<br/>グロッサリー候補生成"]
    JEV --> REVIEW["人間によるレビュー・承認"]
    REVIEW --> GL["グロッサリー"]
    GL --> REQ["要求文作成<br/>EARS・BSDD・受け入れ条件<br/>選択入力・タグ・名前空間"]
    REQ --> AST["AST"]
    AST --> USDM["USDM構造<br/>理由 → 要求 → 仕様"]
    USDM --> LINT["静的解析"]
    LINT --> FORMAL["形式検証"]
    FORMAL --> SEM["LLM意味論検査"]
    SEM --> DIAG["要求図"]
    DIAG --> XUML["Executable UML"]
    XUML --> DYN["モデル動的テスト"]
    DYN --> CODE["コード生成"]
    CODE --> PROD["プロダクト"]
    PROD --> SYS["結合・統合テスト"]
    SYS --> SHIPPING["出荷"]
    REQ --> VIEW["テスト観点生成"]
    VIEW --> ITC["結合・統合テストケース"]
    ITC --> SYS
    FORMAL --> FREP["形式検証レポート"]
    FREP --> UTC["ユニットテスト生成"]
    UTC --> UTEST["ユニットテスト実行"]
    UTEST --> CODE
    JEV -. "概念不足・競合" .-> IM
    REVIEW -. "情報モデル修正" .-> IM
    LINT -. "構造・参照エラー" .-> REQ
    FORMAL -. "矛盾・反例" .-> REQ
    SEM -. "意味欠落・理由との不整合" .-> REQ
    SEM -. "語義の問題" .-> GL
    DYN -. "期待アウトカム未達" .-> USDM
    UTEST -. "仕様または実装の不一致" .-> USDM
    SYS -. "要求欠陥" .-> REQ
    SYS -. "情報モデルの欠陥" .-> IM
```

## 6.6 AI指摘から形式検証可能な資産への昇格

```mermaid
flowchart TD
    A["LLMの意味的指摘"] --> B["不変条件・追加要求候補"]
    B --> C{"人間承認"}
    C -- "却下・保留" --> D["検討履歴として保存"]
    C -- "承認" --> E["形式仕様へ変換"]
    E --> F["形式検証器"]
    F --> G{"証明結果"}
    G -- "成立" --> H["アサーションとして資産化"]
    G -- "反例" --> I["要求・前提・語彙を再検討"]
    I --> B
```

## 6.7 同じ正本を異なるViewでスライスする

```mermaid
flowchart LR
    KG["Rationale-Driven<br/>Requirements Knowledge Graph"]
    KG --> V1["USDM View<br/>理由・要求・仕様"]
    KG --> V2["Glossary View<br/>概念・定義・別名"]
    KG --> V3["FSM View<br/>状態・イベント・遷移"]
    KG --> V4["Verification View<br/>不変条件・証明・反例"]
    KG --> V5["Test View<br/>観点・ケース・結果"]
    KG --> V6["Impact View<br/>変更・到達可能性"]
    KG --> V7["UML View<br/>活動・相互作用・ユースケース"]
```

---

## 7. データモデル案

### 7.1 Glossary Candidate

```json
{
  "candidateId": "GC-0012",
  "surfaceForms": ["車速", "車両速度", "自車速"],
  "proposedCanonicalTerm": "自車両速度",
  "conceptType": "StateVariable",
  "namespace": "vehicle.motion",
  "judgments": {
    "sameConcept": {
      "車速|車両速度": 0.91,
      "車速|自車速": 0.63
    },
    "ambiguity": 0.72,
    "needsHumanReview": 0.88
  },
  "status": "proposed"
}
```

### 7.2 Approved Glossary Term

```json
{
  "termId": "TERM-VEH-MOTION-001",
  "canonicalLabel": "自車両速度",
  "aliases": ["自車速"],
  "deprecatedLabels": ["車速", "車両速度"],
  "namespace": "vehicle.motion",
  "conceptType": "StateVariable",
  "logicalType": {
    "kind": "Enum",
    "values": ["Stopped", "Moving"]
  },
  "tags": ["unit:m/s", "numeric-refinement:downstream"],
  "approval": {
    "status": "approved",
    "approvedBy": "human",
    "rationaleId": "RAT-001"
  }
}
```

### 7.3 Requirement Clause

```json
{
  "requirementId": "REQ-001",
  "rationaleRef": "RAT-001",
  "namespace": "vehicle.start_control",
  "pattern": "EARS_EVENT_DRIVEN",
  "roles": {
    "trigger": {"termRef": "EVT-BRAKE-PRESSED"},
    "actor": {"termRef": "ACT-DRIVER"},
    "system": {"termRef": "SYS-START-CONTROL"},
    "behavior": {
      "predicate": "transition",
      "from": "Disabled",
      "to": "Enabled"
    }
  },
  "acceptanceCriteria": ["AC-001"],
  "status": "approved"
}
```

---

## 8. 各工程の責務

1. **ブレスト:** 概念、関係、価値、制約、疑問を自由に外在化する。
2. **情報モデル:** パイプラインの頂点。自然言語要求より先に対象世界を可視化する。
3. **JEV候補生成:** 情報モデルから概念・同義語・曖昧性・関係候補を提示する。
4. **人間承認:** 正式語、定義、別名、禁止語、概念境界、名前空間を決める。
5. **要求文作成:** グロッサリー選択、EARS/BSDD、受け入れ条件、タグ、名前空間、AST。
6. **USDM構造化:** Rationale → Requirement → SpecificationのViewを生成する。
7. **Linter:** 型、参照、スコープ、名前空間、必須Role、孤立ノード、トレース切れ。
8. **形式検証:** Alloy、nuXmv、SAT/SMT、Z3等の既存ツールを利用する。
9. **LLM意味論検査:** 理由整合、語義、暗黙前提、欠落シナリオ等を観点別に検査する。
10. **要求図・Executable UML:** 活動、相互作用、ユースケース、状態遷移へ展開する。
11. **動的テスト:** モデルが期待アウトカムへ繋がるか確認する。
12. **コード生成:** 認定・検証済みの決定論的ジェネレータへ委譲する。
13. **製品テスト:** 要求起点の結合・統合テストと、形式検証起点のユニットテストを行う。

---

## 9. 検証の多層構造

### A. 静的・構造検査

- AST Schema
- 型
- 参照
- 名前空間
- Relation Constraint
- 承認状態

### B. 有限状態・形式検証

- 完全性
- 無矛盾性
- 決定性
- 到達可能性
- vacuity
- dead requirement
- 不変条件
- 反例

### C. 要求ミューテーション

要求を反転、削除、条件変更し、振る舞いや証明結果が変わるかを見る。冗長要求、包含要求、実質的に効いていない要求を検出する。

### D. 意味論検証

- 現実世界との整合
- Rationaleとの整合
- 語義の一貫性
- 暗黙前提
- 欠落状況

AIは仮説を出し、人間が承認し、形式化できるものは決定論的検証へ昇格させる。

### E. 動的検証

Executable UMLや外部モデリングツールで振る舞いを実行し、アウトカムとの接続を確認する。

---

## 10. トレーサビリティとAIコンテキスト

変更点から到達可能な局所グラフだけをLLMへ渡す。

```text
変更されたGlossaryTerm
    ↓
参照するRequirement
    ↓
関連Specification
    ↓
Assertion / TestCase / Model
```

これにより、巨大な全文コンテキストではなく、理由と依存関係を保った必要最小限のコンテキストで意味論検査を行う。

---

## 11. OSSとしての差別化候補

- OSSで試せる
- ローカルLLMとの接続
- Rationale駆動の要求知識グラフ
- JEV型の概念形成支援
- Bool/Enumに閉じた有限状態検証
- 既存形式検証器との交換可能な連携
- グラフによるAIコンテキスト選択
- 教育・訓練装置としての利用
- 特定商用モデリングツールへ依存しないAdapter設計

---

## 12. MVPロードマップ
### Phase 0: ビジョン更新

- READMEから「USDMレビューツール」だけの表現を外す
- 方法論名とプラットフォーム名を分離
- WikiとADRを作る

### Phase 1: グロッサリー

- Candidate / Approved / Deprecated
- 不変IDと可変ラベル
- 別名・禁止語
- 名前空間
- 単位・概念種別タグ

### Phase 2: JEV Adapter

- 同一概念判定
- 概念種別判定
- 曖昧性判定
- レビュー優先度
- 汎用LLM・ローカルモデルへ交換可能なインターフェース

### Phase 3: 構造化要求入力

- EARS/BSDD
- RoleベースClause
- グロッサリー選択式UI
- 受け入れ条件
- AST
- USDM View

### Phase 4: Linter

- 型、参照、名前空間
- Relation Constraint
- 必須Role
- 孤立ノード、トレース切れ

### Phase 5: 形式検証Adapter

- AlloyまたはnuXmvの一方から開始
- Bool/Enum、FSM、Invariant
- 反例取り込み
- 形式検証レポート

### Phase 6: 意味論レビュー

- Rationale整合
- 語義整合
- 欠落シナリオ
- 指摘から追加要求・不変条件候補を作る

### Phase 7: Diagram / Test Export

- Mermaid / PlantUML
- 要求図・状態遷移図
- テスト観点・ケース
- 外部モデルツール連携

---

## 13. GitHub説明案

### English

```text
ReqPipeline is an open-source platform that gives verifiable structure to rationale-driven requirements knowledge.
```

### 日本語

```text
ReqPipelineは、人間とAIがともに誤ることを前提として、理由・要求・仕様・検証・テストの知識に型付きグラフとして秩序を与える、要求工学向けOSSプラットフォームです。
```

### Vision

```text
Preserve why. Structure what. Verify before implementation.
```

```text
なぜを失わず、何を構造化し、実装前に検証する。
```

---

## 14. 重要な境界

```text
AI Proposal ≠ Approved Knowledge
Schema Valid ≠ Semantically Correct
Logically Consistent ≠ Correct for the Real World
Requirement Verification ≠ Product Validation
```

この4つをアーキテクチャ上の原則として明記する。

---

## 15. 未確定事項

- ClauseのRole体系
- EARS/BSDDとASTの対応
- 情報モデル入力形式
- JEVのAPI、ライセンス、ローカル実行可否
- グロッサリー候補のクラスタリング
- 承認履歴と責任記録
- 離散時間の扱い
- AlloyとnuXmvの初期選択
- 反例からユニットテストへの変換
- Executable UML、SysML v2、ReqIF、FMI/FMU連携
- OSSコアとプラグインの境界
- ASDoQワーキングの提案範囲
- 修士研究の実験設計

---

## 16. 最終要約

```text
自由な探索
    ↓
情報モデル
    ↓
JEVによる語彙候補
    ↓
人間承認
    ↓
統制グロッサリー
    ↓
型付き要求AST
    ↓
Rationale-Driven Knowledge Graph
    ↓
静的解析
    ↓
形式検証
    ↓
意味論検証
    ↓
Executable Model
    ↓
Test / Code / Product
```

> **ReqPipelineは、自由な知識を消すのではなく、壊れにくく、検証でき、責任を引き受けやすい知識へ育てるためのパイプラインである。**
