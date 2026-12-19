# ファセットとオントロジー

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 5: オントロジー構築 |
| **鉄道メタファー** | 駅の案内・貨車のタイプ・荷札（意味の付与） |
| **役割** | 簡易オントロジーとファセット分類により、データに意味を付与 |
| **前提知識** | [三層アーキテクチャ](../architecture/three-layer.md) |
| **関連ドキュメント** | [Process Lineage](../design-ipo/process-lineage.md), [AIアノテーション](../generation/ai-annotation.md) |

## ファセット分類とは

ファセット分類は、データを**複数の側面（ファセット）から分類**する手法。
EPC Digital Threadでは、オントロジーとファセット分類を組み合わせる。

## オントロジーとの関係

### Layer 0（オントロジー）の役割

オントロジーは、業務ドメインの**「意味」を定義**する。

- **Concept（概念）**: 「蒸留塔」「ポンプ」「配管」
- **Relationship（関係）**: 「〜の一部である（part-of）」「〜に供給される（feeds）」
- **Property（プロパティ）**: 「直径」「設計圧力」「流量」

### ファセット分類の役割

ファセット分類は、Conceptを**複数の側面から整理**する。

| ファセット | 値の例 |
|-----------|--------|
| **種別** | 蒸留塔、吸収塔、ポンプ、圧縮機 |
| **機能** | 分離、移送、圧縮 |
| **材質** | 炭素鋼、ステンレス鋼、チタン |
| **設計条件** | 高温、低温、高圧、腐食性 |

## なぜ辞書がオントロジー構築に必須か

### EPC業界の語彙の実態

日本のEPC企業では、社内で**日英の語句が飛び交う**。
英語の書類であっても、**顧客によって語彙が変わる**。

| 課題 | 具体例 | 影響 |
|------|--------|------|
| **日英の混在** | 「Distillation Column」と「蒸留塔」が併用される | AIが同一概念と認識できない |
| **顧客依存の語彙** | 「P&ID」vs「P&ID (Piping and Instrumentation Diagram)」vs「配管計装図」 | 検索結果がばらつく |
| **文脈依存の意味** | 「Line」が配管意味と列意味で切り替わる | AI検索の精度が低下する |

### AI検索が困難になる理由

似たような語彙がドキュメントの中にちりばめられており、**文脈により意味が変わる**。
辞書がなければ、AIは以下の区別がつかない。

- **同義語**: 同じ概念の異なる呼称（「Distillation Column」＝「精留塔」＝「分留塔」）
- **同音異義語**: 同じ語だが異なる概念（「Line」＝配管 vs 列）
- **文脈依存語**: 状況によって意味が変化（「Header」＝管のヘッダ vs 文書のヘッダ）

### 必要な作業：語彙の正規化と同義語辞書

| 作業 | 内容 | 例 |
|------|------|------|
| **語彙の正規化** | 同じ意味の語句を統一 | 「SUS304」＝「ステンレス鋼304」＝「ステンレス（SUS304）」 |
| **同義語辞書** | 同義語と関係を登録 | 「Distillation Column」↔「精留塔」↔「分留塔」 |
| **文脈の定義** | どの文脈でどの意味かを定義 | 「Line」：配管文脈 vs スケジューリング文脈 |

!!! note "辞書作成は地道だが必須"
    語彙の正規化や同義語辞書の作成は**地道な作業**である。
    しかし、業務特化の簡易オントロジー構築には**必須の前提条件**となる。
    辞書がなければオントロジーは成り立たず、AI検索も機能しない。

## ファセットとオントロジーの統合

### 統合モデル

```mermaid
graph TB
    subgraph Ontology["Layer 0: オントロジー"]
        C["Concept: 蒸留塔"]
        R1["Relationship: part-of"]
        R2["Relationship: feeds"]
        P1["Property: 直径"]
        P2["Property: 設計圧力"]
    end
    
    subgraph Facets["ファセット分類"]
        F1["種別: 蒸留塔"]
        F2["機能: 分離"]
        F3["材質: ステンレス鋼"]
    end
    
    C --> F1
    C --> F2
    C --> F3
    C --> R1
    C --> R2
    C --> P1
    C --> P2
    
    style Ontology fill:#f3e5f5
    style Facets fill:#e8f5e9
```

### OKFでの表現

```yaml
---
type: Concept
title: "蒸留塔"
facets:
  category: "分離装置"
  function: "混合物の分離"
  material: "ステンレス鋼"
  design_condition: "高温・高圧"
relationships:
  - type: part-of
    target: "蒸留ユニット"
  - type: feeds
    target: "コンデンサー"
properties:
  - name: diameter
    value: "2.5m"
  - name: design_pressure
    value: "1.0 MPa"
---

# 蒸留塔

蒸留塔は、混合物を沸点の差で分離する装置である。
```

## ファセット分類の利点

### 1. 多次元検索

複数のファセットから**多次元で検索**できる。

```python
# 例: 「ステンレス鋼製で高温設計の蒸留塔」を検索
results = search_concepts(
    category="蒸留塔",
    material="ステンレス鋼",
    design_condition="高温"
)
```

### 2. 分類の柔軟な拡張

新しいファセットを追加しても、**既存のConceptに影響しない**。

```yaml
# 新しいファセット「耐食性」を追加
facets:
  category: "分離装置"
  function: "混合物の分離"
  material: "ステンレス鋼"
  corrosion_resistance: "高"  # 追加
```

### 3. 自動分類への対応

AIによる自動分類も、ファセット単位で評価できる。

```json
{
  "concept_id": "distillation-column-001",
  "ai_classification": {
    "category": {"value": "蒸留塔", "confidence": 0.95},
    "function": {"value": "分離", "confidence": 0.92},
    "material": {"value": "ステンレス鋼", "confidence": 0.88}
  }
}
```

!!! tip "ファセット設計のベストプラクティス"
    - **ファセットの数を制限**: 多すぎると管理が複雑になる（5〜10個が推奨）
    - **値の正規化**: 同じ意味の値は統一（「SUS304」と「ステンレス鋼304」を区別しない）
    - **必須ファセットの定義**: 重要なファセットは必須とする