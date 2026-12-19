---
hide:
- navigation
---
# EPC Digital Thread — 基本設計ナレッジベース

## 概要

本ドキュメントは、石油・ガスEPC（設計・調達・施工）基本設計業務における
**Digital Thread（デジタルスレッド）ナレッジベース**のアーキテクチャ設計をまとめたものである。

設計業務で生成される多数の成果物（Process、データモデル、図面、文書）を、
**三層アーキテクチャ（Layer 0 / 1 / 2）** に整理し、
**JSON + API** をすべてのシステム境界として統一することで、
分散した複数ディシプリンの知識を一元管理かつ協調させる仕組みを定義する。

## なぜデジタルスレッドの実現が最優先か

AI活用は魅力的だが、**本質は実績データの蓄積**である。
[AIアシスト](generation/ai-assist.md)をはじめとするAI活用は、蓄積された実績データの上に成り立つ**応用レイヤー**である。

| 理由 | 説明 |
|------|------|
| **AI改善の効果は未知数** | AI活用による業務改善の効果は不確実であり、保証できない |
| **データがなければAIは成り立たない** | 実績データがなければ、AIは学習・比較・分析ができない |
| **データ散逸の防止** | デジタルスレッドで蓄積しなければ、日々の業務実績は作業者のPCや頭の中に散逸し、失われたのも同然 |
| **ベースライン測定** | 実績データがなければベースラインを測定できず、業務改善の評価もできない |

```mermaid
graph LR
    subgraph "最優先：デジタルスレッドの実現"
        D["実績データの蓄積<br/>日々の業務実績の記録"]
    end
    subgraph "その上に成り立つもの"
        B["ベースライン測定<br/>業務改善の評価"]
        A["AI活用<br/>AIアシスト"]
    end
    D --> B
    D --> A
    
    style D fill:#c8e6c9
    style B fill:#e1f5ff
    style A fill:#fff3e0
```

!!! warning "順序を間違えると"
    実績データを蓄積せずにAIを先に入れても、AIは学習する対象がなく、業務改善の効果は未知数のまま残る。
    **まずデータを蓄積し、その上にAIを活用する**のが正しい順序である。

## 鉄道インフラメタファー

EPCデジタルスレッドの構築は、**鉄道網の運用**に例えることができる。

| 鉄道 | デジタルスレッド | 内容 |
|------|----------------|------|
| **線路（レール）** | Process Lineage | Process 間のつながり。上流・下流の依存関係（リネージュ） |
| **駅** | Process（作業） | 実際の作業が実行される場所。Design IPO（Input → Process → Output）の構造を持つ |
| **貨車** | I/Oデータモデル | Input/Output データの構造定義。JSON Schema によるスキーマ管理 |
| **信号・標識** | プロジェクトマネジメント／エンジニアリングマネジメント | 運行制御。進捗監視、意思決定、品質管理 |
| **運行計画／ダイヤ** | プロジェクトスケジューリング | ロングリードアイテムや建設計画に基づく最適な運航計画。EWP／AWP、クリティカルパス、マイルストーン |
| **列車運行** | 承認プロセス＋コレオグラフィー | 動的な流れ。データとメタデータの記録、連携 |
| **列車の運行実績** | デジタルスレッド | 動的メタデータ＋実績データ。リアルタイム業務分析基盤 |
| **鉄道網全体** | ワークフロー | 統合された業務フロー。複数ディシプリンの協調を含む全体システム |
| **異なる貨車を連結して出発** | データ成熟度（Maturity Level） | データの準備度が混在したまま、仮定に基づく先行作業を行う。成熟度の異なる貨車を連結して出発する |
| **運休** | 分岐 | 存在するが一旦運行が止まっている経路。未使用の分岐（線路自体は残るため DAG は崩れない） |
| **臨時列車** | リサイクルワーク（手戻り） | 手戻りのための追加便。定期ダイヤ以外の追加運行 |

!!! note "状態・例外メタファー"
    上の**異なる貨車を連結して出発**・**運休**・**臨時列車**の3つは、状態・例外のメタファーである。下の図の実線（メインフロー）は変更せず、Process Lineage の DAG（有向非巡回グラフ）前提も崩さない。

```mermaid
graph TB
    subgraph Railway["鉄道インフラメタファー"]
        direction TB
        L["線路<br/>Process Lineage"] --> S["駅<br/>Process（作業）"]
        S --> I["貨車<br/>I/Oデータモデル"]
        I --> O["信号・標識<br/>PM／EM"]
        O --> P["運行計画／ダイヤ<br/>プロジェクトスケジューリング"]
        P --> T["列車運行<br/>承認＋コレオグラフィー"]
        T --> R["列車の運行実績<br/>デジタルスレッド"]
        R --> N["鉄道網全体<br/>ワークフロー"]
        
        %% 状態・例外メタファー（点線＝メインフローには割とめず、DAGは崩れない）
        I -.-> M["異なる貨車を連結して出発<br/>データ成熟度"]
        L -.-> B["運休<br/>分岐"]
        T -.-> E["臨時列車<br/>リサイクルワーク"]
    end
    
    style L fill:#e8f5e9
    style S fill:#e1f5ff
    style I fill:#fff3e0
    style O fill:#f3e5f5
    style P fill:#fff9c4
    style T fill:#fce4ec
    style R fill:#c8e6c9
    style N fill:#d1c4e9
    style M fill:#fffde7,stroke-dasharray: 5 5
    style B fill:#eceff1,stroke-dasharray: 5 5
    style E fill:#ffebee,stroke-dasharray: 5 5
```

### 運行計画／ダイヤの詳細

プロジェクトスケジューリングは、鉄道の運行計画（ダイヤ）に例えることができる。

| 鉄道 | プロジェクトスケジューリング | 内容 |
|------|---------------------------|------|
| **ロングリードアイテム** | 最優先で運行すべき列車 | 納期が長く発注が最も早い。プロジェクトの律速要因 |
| **EWP／AWP** | 列車の運行計画 | Engineering Work Package／Advanced Work Package。実行レベルまで詳細化された作業パッケージ |
| **プロジェクトスケジュール** | ダイヤ（時刻表） | 全体の運行計画。マイルストーン、依存関係、リソース割り当て |
| **マイルストーン** | 主要駅 | プロジェクトの重要な節目。設計承認、調達完了、工事完了など |
| **クリティカルパス** | 最優先ルート | プロジェクトの律速経路。遅延すると全体が遅延する |
| **成果物** | 目的地／駅 | 各ProcessのOutput。次のProcessへの入力 |
| **依存関係** | 運行順序（追突防止） | Process間の制約。上流が完了しないと下流に着手できない |

**運行計画の利点**：
- **直感性**：鉄道ダイヤとして理解しやすい
- **優先度表現**：ロングリードアイテムを最優先に運行できる
- **依存関係表現**：運行順序により追突（競合）を防止
- **クリティカルパスの理解**：最優先ルートを明確にできる

## コア原則

| Principle | 内容 |
|-----------|------|
| **API-first, JSON-first** | すべてのシステム境界はJSON + API。手作業のProcessも例外なし |
| **三層アーキテクチャ** | Layer 0（オントロジー）→ Layer 1（Design IPO）→ Layer 2（プロジェクト実行） |
| **分散管理** | 中央集権ではなく、ディシプリンごとに分散管理しつつ協調 |
| **AI支援生成** | AIは提案のみ。共有ライブラリが決定論的にレンダリング |
| **Hybrid管理** | データ化できないもの（図面等）はメタデータJSON + ファイル保存先 |

## 構築のステップ（方法論）

デジタルスレッドは、以下のステップで段階的に構築する。

| Step | テーマ | 内容 | 該当ドキュメント |
|------|--------|------|----------------|
| **1** | 三層アーキテクチャの定義 | Layer 0/1/2 の分離、所有権、ストア | [三層アーキテクチャ](architecture/three-layer.md) |
| **2** | 設計IPOの抽出 | 実業務から不変の Input → Process → Output を抽出 | [I/Oデータモデル管理](design-ipo/io-data-model.md) |
| **3** | I/Oデータモデルの管理 | JSON Schema による構造化、Hybrid管理 | [I/Oデータモデル管理](design-ipo/io-data-model.md) |
| **4** | リネージュの定義 | Process 間のつながり、上流・下流関係 | [Process Lineage](design-ipo/process-lineage.md) |
| **5** | オントロジー構築 | 簡易オントロジー、ファセット分類 | [ファセットとオントロジー](ontology/facets-and-ontology.md) |
| **6** | 承認プロセス設計 | データとメタデータの記録、承認フロー | [承認プロセス](governance/approval-workflow.md) |
| **7** | コレオグラフィー | 分散した承認プロセスの連携 | [コレオグラフィー](governance/choreography.md) |
| **8** | Excel→API転換 | 手作業からAPI中心への転換 | [JSON API境界](integration/json-api-boundary.md) |
| **9** | OKF生成と管理 | AIアノテーション、OKF自動生成 | [AIアノテーション](generation/ai-annotation.md) |
| **10** | 分散管理と運用 | 複数ディシプリンの協調、Git/DB運用 | [分散管理と協調](governance/distributed-management.md) |

## 三層アーキテクチャの概要

```mermaid
graph LR
    L2["<b>Layer 2: プロジェクト実行（トランザクション）</b><br/>Owner: PM / Store: PostgreSQL + PMツール<br/>変更頻度: 高（プロジェクトごとに増減）"]
    L1["<b>Layer 1: Design IPO（業務構造）</b><br/>Owner: 設計部門 / Store: Git OKF bundle<br/>変更頻度: 低（業務プロセスとして安定）"]
    L0["<b>Layer 0: オントロジー（意味）</b><br/>Owner: ドメイン専門家 / Store: オントロジーエディタ+Git<br/>変更頻度: 低（概念・関係・プロパティの定義）"]
    
    L2 -->|"参照"| L1
    L1 -->|"参照"| L0
    
    style L2 fill:#e1f5ff
    style L1 fill:#fff3e0
    style L0 fill:#f3e5f5
```

## ドキュメントガイド

| トピック | 内容 | 鉄道メタファー |
|----------|------|--------------|
| [三層アーキテクチャ](architecture/three-layer.md) | Layer 0/1/2の定義、所有権、ストア | 鉄道網の階層構造 |
| [I/Oデータモデル管理](design-ipo/io-data-model.md) | Design IPOのInput/Outputデータモデルの管理方法 | 貨車・データ成熟度（異なる貨車を連結して出発） |
| [Process Lineage](design-ipo/process-lineage.md) | Processのつながり、上流・下流関係 | 線路（レール）・分岐（運休） |
| [JSON API境界](integration/json-api-boundary.md) | すべての境界をJSON + APIで統一、図面のHybrid管理 | 駅と駅をつなぐ線路 |
| [DataHub vs OKF+Hybrid](metadata/datahub-vs-okf.md) | 静的メタデータ管理の比較 | 記録方式の選定 |
| [ファセットとオントロジー](ontology/facets-and-ontology.md) | ファセット分類と簡易オントロジーの関係 | 駅の案内・貨車のタイプ・荷札 |
| [AIアノテーション](generation/ai-annotation.md) | AIによる自動アノテーションとOKF生成 | 自動記録装置 |
| [AIアシスト](generation/ai-assist.md) | EPC設計業務におけるAIアシスト | 指令室の運行支援 |
| [分散管理と協調](governance/distributed-management.md) | 複数ディシプリンの分散管理と協調メカニズム | 複数の鉄道会社の協調 |
| [承認プロセス](governance/approval-workflow.md) | データとメタデータの記録、承認フロー | 列車運行ルール・臨時列車（リサイクルワーク） |
| [コレオグラフィー](governance/choreography.md) | 分散した承認プロセスの連携 | 列車運行の調整 |
| [データ成熟度とリスク管理](governance/data-maturity-risk.md) | データ成熟度とリスク許容度に応じたリスク管理 | 異なる貨車を連結して出発・臨時列車（リサイクルワーク） |
| [Git管理とDB管理](operations/git-and-db.md) | Git（Layer 0/1）とPostgreSQL（Layer 2）の運用 | インフラの保守・運用 |

## 技術解説

IT技術に疎い読者向けに、本ドキュメントで使用される**IT技術の概念**を解説する。

| 技術 | 解説 |
|------|------|
| **OKF（Open Knowledge Format）** | [OKFとは](technical/okf.md) |
| **JSON / JSON Schema** | [JSONとJSON Schema](technical/json-schema.md) |
| **API** | [APIとは](technical/api.md) |
| **Git** | [Gitとは](technical/git.md) |
| **Markdown / YAML** | [MarkdownとYAML](technical/markdown-yaml.md) |
| **メタデータ** | [メタデータとは](technical/metadata.md) |
| **イベント駆動アーキテクチャ** | [イベント駆動アーキテクチャ](technical/event-driven.md) |
| **AIエージェント連携** | [AIエージェント連携](technical/ai-agent-integration.md) |

## 想定する読み手

- 設計部門のリーダー、システムアーキテクト
- ドメイン専門家（オントロジー設計者）
- PM（プロジェクト実行管理者）
- IT部門（インフラ・ツール管理者）