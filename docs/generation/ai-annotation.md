# AIアノテーション

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 9: OKF生成と管理 |
| **鉄道メタファー** | 自動記録装置 |
| **役割** | AIによる自動アノテーションとOKF生成 |
| **前提知識** | [ファセットとオントロジー](../ontology/facets-and-ontology.md) |
| **関連ドキュメント** | [I/Oデータモデル管理](../design-ipo/io-data-model.md), [分散管理と協調](../governance/distributed-management.md), [AIエージェント連携](../technical/ai-agent-integration.md), [AIアシスト](ai-assist.md) |

## AIによる自動アノテーション

EPC Digital Threadでは、**AIは提案のみ**を行い、
最終的な決定は**人間がレビュー**する。

## アノテーションのパイプライン

```mermaid
graph LR
    A["Source System<br/>生データ"] --> B["AI Annotator<br/>自動アノテーション"]
    B --> C["OKF Generator<br/>OKF生成"]
    C --> D["Git commit<br/>コミット"]
    D --> E["PR<br/>レビュー依頼"]
    E --> F["Human Review<br/>人間による承認"]
    F --> G["Merge<br/>統合"]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
    style F fill:#fff9c4
    style G fill:#c8e6c9
```

## AIアノテーションの範囲

### 1. ファセット分類

AIは、Conceptのファセット分類を**提案**する。

```json
{
  "concept_id": "distillation-column-001",
  "ai_suggested_facets": {
    "category": {"value": "蒸留塔", "confidence": 0.95},
    "function": {"value": "分離", "confidence": 0.92},
    "material": {"value": "ステンレス鋼", "confidence": 0.88}
  }
}
```

### 2. 関係の推論

AIは、Concept間の関係を**推論**する。

```json
{
  "concept_id": "distillation-column-001",
  "ai_suggested_relationships": [
    {"type": "part-of", "target": "蒸留ユニット", "confidence": 0.90},
    {"type": "feeds", "target": "コンデンサー", "confidence": 0.85}
  ]
}
```

### 3. プロパティの抽出

AIは、文書からプロパティを**抽出**する。

```json
{
  "document_id": "spec-001",
  "ai_extracted_properties": [
    {"name": "直径", "value": "2.5m", "confidence": 0.95},
    {"name": "設計圧力", "value": "1.0 MPa", "confidence": 0.92}
  ]
}
```

## 信頼スコアの活用

AIの提案には**信頼スコア（confidence）**が付与される。

| 信頼スコア | 対応 |
|-----------|------|
| **0.9以上** | 自動承認（人間レビュー不要） |
| **0.7〜0.9** | 人間レビュー推奨 |
| **0.7未満** | 人間レビュー必須 |

```python
def process_ai_annotation(annotation: dict, threshold: float = 0.9):
    """AIアノテーションを処理"""
    if annotation["confidence"] >= threshold:
        # 自動承認
        auto_approve(annotation)
    else:
        # 人間レビューに回す
        create_review_task(annotation)
```

## AIの限界と人間の役割

### AIの限界

1. **文脈の理解**: 複雑な業務文脈の理解は困難
2. **曖昧性の処理**: 曖昧な表現の解釈に限界
3. **新規概念**: 学習データにない概念の分類は困難

### 人間の役割

1. **最終承認**: AIの提案を人間が最終承認
2. **例外処理**: AIが対応できないケースの処理
3. **品質管理**: アノテーションの品質監視

!!! warning "AIの過信に注意"
    AIは**提案のみ**を行い、**決定は人間**が行う。
    信頼スコアが0.9以上でも、重要な変更は人間がレビューする。

## OKF生成への統合

AIアノテーションは、OKF生成パイプラインに統合される。

```python
from okf_generator import OKFGenerator
from ai_annotator import AIAnnotator

# AIアノテーション
annotator = AIAnnotator()
annotations = annotator.annotate(source_data)

# OKF生成
generator = OKFGenerator(
    concept_type="Concept",
    title=annotations["title"],
    description=annotations["description"]
)

# AI提案の反映（信頼スコア0.9以上）
for facet, data in annotations["facets"].items():
    if data["confidence"] >= 0.9:
        generator.add_facet(facet, data["value"])

generator.save("ontology/concepts/distillation-column.md")
```