# I/Oデータモデル管理

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 2: 設計IPOの抽出 / Step 3: I/Oデータモデルの管理 |
| **鉄道メタファー** | 貨車・データ成熟度（異なる貨車を連結して出発） |
| **役割** | 実業務から不変の Design IPO を抽出し、I/Oデータモデルを管理 |
| **前提知識** | [三層アーキテクチャ](../architecture/three-layer.md) |
| **関連ドキュメント** | [Process Lineage](process-lineage.md), [JSON API境界](../integration/json-api-boundary.md), [データ成熟度とリスク管理](../governance/data-maturity-risk.md) |

## Design IPOとは

Design IPOは、各設計業務を **Input（入力）→ Process（処理）→ Output（出力）** の構造で表現するモデルである。

```mermaid
graph LR
    I["<b>Input（入力）</b><br/>フィードデータ（JSON）"] --> P["<b>Process（処理）</b><br/>プロセス設計（手作業+AI）"]
    P --> O["<b>Output（出力）</b><br/>PFD・P&ID・機器リスト（JSON + ファイル）"]
    
    style I fill:#e8f5e9
    style P fill:#fff3e0
    style O fill:#e3f2fd
```

## I/Oデータモデルの管理方針

### 1. すべての境界はJSON

Design IPOのInput/Outputは、**すべてJSON Schemaで定義**する。

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Process Design Input",
  "type": "object",
  "properties": {
    "feed_data": {
      "type": "object",
      "properties": {
        "feed_rate": {"type": "number"},
        "feed_composition": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "component": {"type": "string"},
              "concentration": {"type": "number"}
            }
          }
        }
      }
    }
  }
}
```

### 2. データの分類と管理方法

| データ種別 | 例 | 管理方法 |
|-----------|-----|---------|
| **構造化データ** | DBテーブル、スプレッドシート | 完全にJSON化 |
| **非構造化データ** | 図面（P&ID, PFD）、文書 | メタデータJSON + ファイル保存先 |

### 3. 図面のHybrid管理

図面のようなデータ化できないものは、**メタデータ（JSON）+ ファイル保存先**で管理する。

```json
{
  "drawing_id": "PID-001",
  "drawing_title": "蒸留塔分離システム P&ID",
  "drawing_type": "P&ID",
  "file_path": "/documents/pid/pid-001.pdf",
  "file_url": "https://documents.company.com/pid-001.pdf",
  "checksum": "sha256:a1b2c3d4...",
  "mime_type": "application/pdf",
  "document_system_id": "DMS-12345",
  "owner": "process-design-team",
  "revision": "Rev.3",
  "status": "approved"
}
```

!!! info "重要な洞察"
    **境界はJSON（メタデータ）で統一。ファイル実体は別途保存。**
    これにより、図面のような非構造化データもJSON + APIの枠組みで管理できる。

## OKF（Open Knowledge Format）による管理

### OKFとは

OKFは、Markdown + YAML frontmatterで知識を表現するフォーマット。
Layer 1のDesign IPOはOKF bundleとしてGitで管理する。

### OKFファイルの構造

```yaml
---
type: Output
title: "P&ID - 蒸留塔分離システム"
description: "蒸留塔分離システムのP&ID図面"
status: stable
tags:
  - output
  - drawing
  - pid
relationships:
  - type: part-of
    target: 蒸留塔分離システム
properties:
  - name: drawing_type
    value: P&ID
file_reference:
  file_path: "/documents/pid/pid-001.pdf"
  file_url: "https://documents.company.com/pid-001.pdf"
  checksum: "sha256:a1b2c3d4..."
  mime_type: "application/pdf"
  document_system_id: "DMS-12345"
  owner: "process-design-team"
ai_generated: true
ai_confidence: 0.88
---

# P&ID - 蒸留塔分離システム

蒸留塔分離システムのP&ID図面。

## ファイル情報
- **ファイルパス**: /documents/pid/pid-001.pdf
- **リビジョン**: Rev.3
```

### OKF生成パイプライン

```mermaid
graph TB
  subgraph Row1[" "]
    direction LR
    A["Source System<br/>生データ（JSON）"] --> B["AI Annotator<br/>アノテーション（JSON）"]
    B --> C["OKF Generator<br/>OKF生成（Markdown）"]
  end
  subgraph Row2[" "]
    direction LR
    D["Git commit<br/>コミット（Git）"] --> E["PR<br/>PR作成（GitHub）"]
    E --> F["Review<br/>レビュー（人間）"]
    F --> G["Merge"]
  end
  Row1 ~~~ Row2
  C-->D
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
    style F fill:#fff9c4
    style G fill:#c8e6c9
```

## データモデルのバージョン管理

### バージョン戦略

- **Git**: Layer 1のOKFファイルはGitでバージョン管理
- **タグ**: `v1.0`, `v1.1` などのタグでリリース
- **ブランチ**: 変更はfeature branch → PR → main

### 変更検出

```bash
# 変更があるかチェック
git diff --quiet
if [ $? -ne 0 ]; then
  echo "変更あり → PR作成"
else
  echo "変更なし → スキップ"
fi
```

## データモデルの参照関係

### Layer 0（オントロジー）との関係

I/Oデータモデルは、Layer 0のオントロジーを参照する。

```yaml
# OKFファイルのfrontmatter
relationships:
  - type: part-of
    target: ontology/concepts/distillation-column.md
    confidence: 0.95
```

!!! warning "パス参照の課題"
    オントロジーのパスが変更されると、参照元も更新が必要。
    安定ID + バンドルバージョンで対処（→ [三層アーキテクチャ](../architecture/three-layer.md)参照）。

## 実装例

### JSON Schemaによる検証

```python
from jsonschema import validate

def validate_io_data(data: dict, schema: dict):
    """I/OデータをJSON Schemaで検証"""
    validate(instance=data, schema=schema)
```

### OKF生成

```python
from okf_generator import OKFGenerator

generator = OKFGenerator(
    concept_type="Output",
    title="P&ID - 蒸留塔分離システム",
    description="蒸留塔分離システムのP&ID図面"
)
generator.add_tags(["output", "drawing", "pid"])
generator.add_source(system="Drawing Management System", path="/documents/pid/pid-001.pdf")
generator.save("design-ipo/stations/outputs/output-pid-001.md")
```