# DataHub vs OKF+Hybrid

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | 記録方式の選定（補助ドキュメント） |
| **鉄道メタファー** | 記録方式の選定 |
| **役割** | 静的メタデータ管理の方式を比較検討し、OKF + Hybrid方式を採用 |
| **前提知識** | [メタデータとは](../technical/metadata.md), [I/Oデータモデル管理](../design-ipo/io-data-model.md) |
| **関連ドキュメント** | [JSON API境界](../integration/json-api-boundary.md), [Git管理とDB管理](../operations/git-and-db.md) |

## 静的メタデータ管理の比較

EPC Digital Threadでは、静的メタデータ管理として**OKF + Hybrid方式**を採用したが、
その前に**DataHub**との比較検討を行った。

## 比較表

| 項目 | DataHub | OKF + Hybrid |
|------|---------|--------------|
| **データモデル** | 固定スキーマ（Entity, Aspect） | フレキシブル（Markdown + YAML） |
| **バージョン管理** | 内部DB | Git（完全な履歴・ブランチ・マージ） |
| **レビュープロセス** | UIベース | PRベース（GitHub, GitLab） |
| **学習コスト** | 高（DataHub固有の概念） | 低（Markdown + YAML） |
| **カスタマイズ性** | 限定的 | 高い（Markdownで自由に記述） |
| **統合の容易さ** | 既知のツールとの統合が容易 | カスタムAPIが必要 |
| **運用コスト** | 高（DataHubサーバー運用） | 低（Gitリポジトリのみ） |
| **検索機能** | 高度（GraphQL, 全文検索） | 限定的（Git + 簡易検索） |

## DataHubの課題

### 1. 固定スキーマの制約

DataHubは**Entity-Aspectモデル**で固定スキーマを提供するが、
EPC業務の多様なデータ型（図面、文書、計算書）を表現するには不十分。

```python
# DataHubの制約例
# 固定的なEntity型: Dataset, Dashboard, MLModel, etc.
# EPC業務では: Drawing, Calculation, Specification, etc. が必要
```

### 2. バージョン管理の限界

DataHubのバージョン管理は内部的なDBに依存し、
**Gitのような完全な履歴・ブランチ・マージ**の機能がない。

### 3. レビュープロセスの非互換性

DataHubはUIベースのレビューを提供するが、
設計部門は**PRベースのレビュー**に慣れており、移行コストが高い。

## OKF + Hybrid方式の利点

### 1. フレキシブルなデータモデル

Markdown + YAML frontmatterにより、**任意の構造**でデータを表現できる。

```yaml
---
type: Drawing
title: "蒸留塔分離システム P&ID"
properties:
  - name: drawing_type
    value: P&ID
  - name: revision
    value: Rev.3
file_reference:
  file_path: "/documents/pid/pid-001.pdf"
---

# 蒸留塔分離システム P&ID

この図面は、蒸留塔分離システムの配管図である。
```

### 2. Gitによる完全なバージョン管理

- **履歴**: 全変更の記録
- **ブランチ**: 並行作業のサポート
- **マージ**: レビュー後の統合
- **タグ**: リリース管理

### 3. PRベースのレビュー

設計部門の既存ワークフローと互換性が高く、
**変更の承認プロセス**が明確。

## Hybrid管理の必要性

### データ化できないもの

図面、スキャン文書、写真などは、**完全にJSON化できない**。
これらは**Hybrid管理**（メタデータJSON + ファイル保存先）で対応する。

```mermaid
graph LR
    A["図面ファイル<br/>（PDF, DWG）"] -->|"参照"| B["メタデータJSON"]
    B -->|"管理"| C["OKF Bundle"]
    C -->|"バージョン管理"| D["Git"]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
```

### メタデータJSONの例

```json
{
  "drawing_id": "PID-001",
  "drawing_title": "蒸留塔分離システム P&ID",
  "file_path": "/documents/pid/pid-001.pdf",
  "checksum": "sha256:a1b2c3d4...",
  "revision": "Rev.3",
  "status": "approved"
}
```

## 結論

**OKF + Hybrid方式**は、DataHubと比較して以下の利点がある：

1. **フレキシブルなデータモデル**: 任意の構造でデータを表現
2. **Gitによる完全なバージョン管理**: 履歴・ブランチ・マージ
3. **PRベースのレビュー**: 設計部門の既存ワークフローと互換
4. **低い運用コスト**: Gitリポジトリのみで完結

ただし、**高度な検索機能**はDataHubに劣るため、
将来的には**検索インデックスの追加**を検討する。