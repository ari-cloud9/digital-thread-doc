# 三層アーキテクチャ

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 1: 三層アーキテクチャの定義 |
| **鉄道メタファー** | 鉄道網の階層構造 |
| **役割** | デジタルスレッドの基盤となる三層構造（Layer 0/1/2）を定義 |
| **前提知識** | なし（最初に読むべきドキュメント） |
| **関連ドキュメント** | [I/Oデータモデル管理](../design-ipo/io-data-model.md), [Process Lineage](../design-ipo/process-lineage.md) |

## 目的

EPC基本設計業務で生成される知識を、**変更頻度と所有権**に応じて三層に分離することで、
保守性・再利用性・スケーラビリティを両立する。

## 三層の定義

### Layer 0: オントロジー（意味層）

| 項目 | 内容 |
|------|------|
| **役割** | 業務ドメインの「意味」を定義する |
| **所有権** | ドメイン専門家 / ナレッジエンジニア |
| **ストア** | オントロジーエディタ + Git |
| **変更頻度** | 低（概念・関係・プロパティの定義は安定） |
| **内容** | concepts（概念）、relationships（関係）、properties（プロパティ） |

!!! note "オントロジーの具体例"
    - **Concept**: 「蒸留塔」「ポンプ」「配管」「計装instrument」
    - **Relationship**: 「〜の一部である（part-of）」「〜に供給される（feeds）」「〜を制御する（controls）」
    - **Property**: 「直径」「設計圧力」「流量」

### Layer 1: Design IPO（業務構造層）

| 項目 | 内容 |
|------|------|
| **役割** | 設計業務の「構造」を定義する（Input → Process → Output） |
| **所有権** | 設計部門 |
| **ストア** | Git OKF bundle（Markdown + YAML frontmatter） |
| **変更頻度** | 低〜中（業務プロセスとして安定、改善は段階的） |
| **内容** | Process定義、I/Oデータモデル、Process Lineage |

!!! info "Design IPOとは"
    各設計業務を **Input（入力）→ Process（処理）→ Output（出力）** の構造で表現する。
    例えば「プロセス設計」は、フィードデータ（Input）を処理し、PFD・P&ID（Output）を生成する。

### Layer 2: プロジェクト実行（トランザクション層）

| 項目 | 内容 |
|------|------|
| **役割** | 個別プロジェクトの「実行」を管理する |
| **所有権** | PM（プロジェクトマネージャー） |
| **ストア** | PostgreSQL + PMツール |
| **変更頻度** | 高（プロジェクトごとに増減、進捗に応じて変化） |
| **内容** | projects、project_tasks、project_data |

!!! warning "Layer 2の特徴"
    Layer 2はプロジェクトごとに増減する「インスタンス」の層。
    Layer 1の「型（template）」を参照しながら、個別プロジェクトのタスクを管理する。

## 三層の関係

```mermaid
graph LR
    subgraph L0["Layer 0（意味）"]
        A["オントロジー<br/>• concepts<br/>• relationships<br/>• properties"]
    end
    subgraph L1["Layer 1（構造）"]
        B["Design IPO<br/>• Process定義<br/>• I/Oモデル<br/>• Lineage"]
    end
    subgraph L2["Layer 2（実行）"]
        C["プロジェクト実行<br/>• tasks<br/>• data"]
    end
    
    B -->|"参照"| A
    C -->|"参照"| B
    
    style L0 fill:#f3e5f5
    style L1 fill:#fff3e0
    style L2 fill:#e1f5ff
```

**変更頻度と所有権:**
- Layer 0: 低変更頻度 / ドメイン専門家
- Layer 1: 低変更頻度 / 設計部門
- Layer 2: 高変更頻度 / PM

### 参照関係

- **Layer 1 → Layer 0**: Process定義はオントロジーの概念・関係を参照
- **Layer 2 → Layer 1**: プロジェクトタスクはDesign IPOのProcessを参照
- **参照は「パス」ではなく「安定ID + バンドルバージョン」** が望ましい

!!! tip "パス参照の課題"
    Layer 2の `process_path` は文字列としてLayer 1を参照するが、
    Layer 0の変更で1,000+のProcessファイルが影響を受ける可能性がある。
    安定ID + ピン留めバンドルバージョン（OSSIE stage-1パターン）で対処。

## 所有権とガバナンス

| Layer | 所有権 | 変更トリガー | レビュー |
|-------|--------|-------------|---------|
| 0 | ドメイン専門家 | 概念・関係の追加/変更 | ナレッジエンジニア |
| 1 | 設計部門 | 業務プロセスの改善 | 設計リーダー |
| 2 | PM | プロジェクトの開始/進捗 | プロジェクトマネージャー |

## 変更頻度の違いによる利点

1. **Layer 0は安定**: オントロジーはほぼ変わらない → 高頻度で参照される基盤
2. **Layer 1は中速**: 業務改善は段階的 → PRベースでレビュー可能
3. **Layer 2は高速**: プロジェクトごとに増減 → DBで柔軟に管理

この分離により、**「意味」「構造」「実行」を独立して進化させる**ことが可能になる。