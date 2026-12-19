# AIアシスト

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | 横断的関心（Step 9: OKF生成と管理 関連） |
| **鉄道メタファー** | 指令室の運行支援 |
| **役割** | EPC設計業務におけるAIアシスト（生成・分類・チェック・分析・検索） |
| **前提知識** | [AIアノテーション](ai-annotation.md), [Process Lineage](../design-ipo/process-lineage.md) |
| **関連ドキュメント** | [AIエージェント連携](../technical/ai-agent-integration.md), [データ成熟度とリスク管理](../governance/data-maturity-risk.md) |

## 概念

**AIアシスト**とは、EPC設計業務においてAIが**業務を支援**することである。

AIアノテーションとAIエージェント連携は**技術的メカニズム**であり、AIアシストはそれらを活用した**業務ユースケースのレイヤー**である。

```mermaid
graph TB
    subgraph "技術レイヤー"
        A["AIアノテーション<br/>自動アノテーションとOKF生成"]
        B["AIエージェント連携<br/>エージェント接続パターン"]
    end
    subgraph "業務レイヤー"
        C["AIアシスト<br/>EPC設計業務の支援"]
    end
    A --> C
    B --> C

    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#fff3e0
```

| ドキュメント | 位置づけ |
|------------|---------|
| [AIアノテーション](ai-annotation.md) | AIによる自動アノテーションとOKF生成の技術パイプライン |
| [AIエージェント連携](../technical/ai-agent-integration.md) | AIエージェントがOKF知識ベースを使う技術的連携パターン |
| **AIアシスト（本ドキュメント）** | **EPC設計業務におけるAI支援の業務ユースケース** |

統制原則は共通である：**AIは提案し、人間が決定する**。

## AIアシストの役割

AIアシストは、基盤となるデジタルスレッドの能力を以下のようにマッピングする：

| AI能力 | 説明 | 基盤となるデジタルスレッド能力 |
|--------|------|------------------------------|
| **生成** | OKFドラフト、設計文書の生成 | [AIアノテーション](ai-annotation.md)パイプライン |
| **分類** | ファセット分類、文書カテゴリ分類 | [ファセットとオントロジー](../ontology/facets-and-ontology.md) |
| **チェック** | 設計妥当性チェック、整合性チェック | [Process Lineage](../design-ipo/process-lineage.md) |
| **分析** | スケジュール影響分析、リスク分析 | [データ成熟度とリスク管理](../governance/data-maturity-risk.md) |
| **検索** | 過去案件データの検索、知識検索 | [AIエージェント連携](../technical/ai-agent-integration.md) |

## 前提となる役割

AIアシストが機能するには、以下の役割が存在する必要がある：

1. **OKF知識ベース**: Markdown + YAML形式の構造化された知識
2. **Process Lineage**: Process間のつながりのDAG（上流・下流関係）
3. **過去案件データ**: 類似過去案件の主要パラメータのサマリーデータ
4. **人間レビュープロセス**: AI提案の承認ワークフロー

## ユースケース例

### 1. 設計妥当性チェック

AIは、**類似過去案件の主要パラメータ**と比較して設計の妥当性をチェックする。

```mermaid
graph LR
    A["新規設計<br/>主要パラメータ"] --> B["AI比較<br/>過去案件データ"]
    B --> C{"妥当な<br/>範囲内?"}
    C -->|Yes| D["合格<br/>レビューへ進む"]
    C -->|No| E["フラグ<br/>設計者に通知"]
    E --> F["人間判断<br/>受容 or 修正"]

    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#c8e6c9
    style E fill:#ffcdd2
    style F fill:#fff9c4
```

**例**: 蒸留塔設計のチェック

| パラメータ | 過去案件平均 | 新規設計 | AI判定 |
|-----------|------------|---------|--------|
| 直径 | 2.5m | 2.5m | ✅ 妥当 |
| 設計圧力 | 1.0 MPa | 1.0 MPa | ✅ 妥当 |
| トレイ間隔 | 0.6m | 0.3m | ⚠️ 逸脱（50%小さい） |

```python
def check_design_validity(design: dict, past_jobs: list) -> dict:
    """過去案件データに対する設計妥当性チェック"""
    results = []
    for param, value in design["parameters"].items():
        past_values = [
            job["parameters"][param]
            for job in past_jobs
            if param in job["parameters"]
        ]
        if not past_values:
            continue
        mean = sum(past_values) / len(past_values)
        deviation = abs(value - mean) / mean
        if deviation > 0.3:  # 30%以上の逸脱
            results.append({
                "parameter": param,
                "value": value,
                "past_mean": mean,
                "deviation": deviation,
                "status": "flag"
            })
    return {"results": results, "needs_review": len(results) > 0}
```

!!! note "前提: 過去案件のサマリーデータ"
    設計妥当性チェックには、**過去案件の主要パラメータのサマリーデータ**がOKF知識ベースに蓄積されている必要がある。
    このデータは[AIアノテーション](ai-annotation.md)パイプラインによって生成・管理される。

### 2. スケジュール影響分析

スケジュール遅延が発生したとき、AIは**下流Processへの影響**を分析する。

```mermaid
graph LR
    A["スケジュール遅延<br/>上流Process"] --> B["Process Lineage<br/>DAG走査"]
    B --> C["下流Process<br/>影響リスト"]
    C --> D["AI分析<br/>影響度の推定"]
    D --> E["レポート<br/>プロジェクトマネージャへ通知"]

    style A fill:#ffcdd2
    style B fill:#e3f2fd
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#c8e6c9
```

**例**: P&ID作成の2週間遅延

| 下流Process | 影響 | 推定遅延 |
|------------|------|---------|
| 配管配置 | 直接依存 | 2週間 |
| 計器索引 | 直接依存 | 2週間 |
| 設備配置 | 間接依存 | 1週間 |

```python
def analyze_schedule_impact(delayed_process: str, lineage_dag: dict) -> list:
    """Process Lineage DAGを使ったスケジュール影響分析"""
    impacts = []
    for downstream, dependencies in lineage_dag.items():
        if delayed_process in dependencies:
            impacts.append({
                "process": downstream,
                "dependency_type": "direct",
                "estimated_delay_weeks": 2
            })
    return impacts
```

!!! note "前提: Process Lineage DAG"
    スケジュール影響分析には、**Process Lineage DAG**（Process間の上下流関係）が記録されている必要がある。
    詳細は[Process Lineage](../design-ipo/process-lineage.md)を参照。

## ガバナンス

AIアシストは以下のガバナンスの下で運用される：

| 項目 | 仕組み | 関連ドキュメント |
|------|--------|----------------|
| **AIは提案のみ、決定は人間** | 信頼スコアの閾値 | [AIアノテーション](ai-annotation.md) |
| **AI生成コンテンツの識別** | `ai_generated` / `ai_confidence` | [OKFとは](../technical/okf.md) |
| **承認ワークフロー** | PRレビュー、承認プロセス | [承認プロセス](../governance/approval-workflow.md) |
| **リスク管理** | データ成熟度に応じたリスク許容度 | [データ成熟度とリスク管理](../governance/data-maturity-risk.md) |

!!! warning "AIの過信に注意"
    AIは**提案のみ**を行い、**決定は人間**が行う。
    信頼スコアが高くても、重要な変更は人間がレビューする。

## 例えて言うと

AIアシストは、鉄道の**指令室の運行支援**に例えることができる。

| 比喩 | 説明 |
|------|------|
| **指令室** | AIアシストシステム |
| **指令官** | 設計エンジニア |
| **運行情報** | Process Lineage |
| **過去の運行記録** | 過去案件データ |
| **異常検知通知** | 設計妥当性チェックのフラグ |
| **迂回案内** | スケジュール影響分析 |

指令室が指令官の判断を支援するように、AIアシストは設計エンジニアの判断を支援する。**最終的な決定は常に指令官（人間）が行う**。

## まとめ

| 項目 | 内容 |
|------|------|
| **概念** | EPC設計業務におけるAIによる業務支援 |
| **位置づけ** | 技術的メカニズム（AIアノテーション、AIエージェント連携）を活用した業務ユースケースレイヤー |
| **ユースケース** | 設計妥当性チェック、スケジュール影響分析 |
| **前提** | 過去案件サマリーデータ、Process Lineage DAG |
| **ガバナンス** | AIは提案のみ、決定は人間 |

## 関連ドキュメント

- [AIアノテーション](ai-annotation.md) - AIによる自動アノテーションとOKF生成の技術パイプライン
- [AIエージェント連携](../technical/ai-agent-integration.md) - AIエージェントがOKF知識ベースを使う技術的連携パターン
- [Process Lineage](../design-ipo/process-lineage.md) - Process間のつながりのDAG。スケジュール影響分析の前提
- [データ成熟度とリスク管理](../governance/data-maturity-risk.md) - データ成熟度に応じたリスク管理
- [承認プロセス](../governance/approval-workflow.md) - AI提案の承認ワークフロー
- [OKFとは](../technical/okf.md) - OKFフォーマット。AI生成コンテンツの識別