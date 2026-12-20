# JSONとJSON Schemaとは

## 位置づけ

| 項目 | 内容 |
|------|------|
| **技術カテゴリ** | データ表現・検証フォーマット |
| **使用箇所** | システム間のデータ連携 |
| **関連ドキュメント** | [JSON API境界](../integration/json-api-boundary.md), [I/Oデータモデル管理](../design-ipo/io-data-model.md) |

## 概念：JSONとは何か

**JSON（JavaScript Object Notation）** は、データを表現する**テキストフォーマット**である。

### 構造

JSONは、**キーと値のペア**でデータを表現する：

```json
{
  "name": "蒸留塔",
  "type": "equipment",
  "diameter": 2.5,
  "materials": ["steel", "stainless-steel"]
}
```

| 要素 | 説明 |
|------|------|
| **キー** | 項目の名前（`name`, `type`, `diameter`） |
| **値** | 項目の内容（`"蒸留塔"`, `"equipment"`, `2.5`） |
| **配列** | 値のリスト（`["steel", "stainless-steel"]`） |

### 例えて言うと

JSONは、**表**のようなものだとイメージできる。

| 表 | JSON |
|----|------|
| 列見出し | キー |
| セルの値 | 値 |
| 行 | オブジェクト |

## 概念：JSON Schemaとは何か

**JSON Schema** は、JSONデータの**構造を定義する**フォーマットである。

### 構造

JSON Schemaは、JSONデータが**どのような構造を持つべきか**を定義する：

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "データの名前"
    },
    "type": {
      "type": "string",
      "enum": ["equipment", "process", "document"]
    },
    "diameter": {
      "type": "number",
      "minimum": 0
    }
  },
  "required": ["name", "type"]
}
```

| 要素 | 説明 |
|------|------|
| **type** | データの型（`object`, `string`, `number`） |
| **properties** | 項目の定義 |
| **required** | 必須項目 |
| **enum** | 値の候補 |
| **minimum/maximum** | 数値の範囲 |

### 例えて言うと

JSON Schemaは、**入力フォームのバリデーションルール**のようなものだとイメージできる。

| 入力フォーム | JSON Schema |
|------------|-------------|
| 必須項目（アスタリスク） | `required` |
| 値の候補（ドロップダウン） | `enum` |
| 数値の範囲 | `minimum`, `maximum` |
| 型の制約（テキストのみ） | `type: "string"` |

## 成り立ち：なぜJSONとJSON Schemaが必要だったか

### 従来の課題

| 従来方法 | 課題 |
|----------------|------|
| **XML** | 記法が複雑。人間が読みにくい |
| **CSV** | 構造が単純。ネストされたデータに対応不可 |
| **独自フォーマット** | システム間で互換性がない |

### JSONの登場

JSONは、**シンプルで人間可読**なデータフォーマットとして登場した：

| 課題 | JSONによる解決 |
|------|-------------|
| **記法が複雑** | シンプルなキーと値のペア |
| **人間が読みにくい** | テキスト形式で人間可読 |
| **システム間で互換性がない** | 標準フォーマット。多くの言語でサポート |

### JSON Schemaの登場

JSON Schemaは、JSONデータの**構造を検証**するために登場した：

| 課題 | JSON Schemaによる解決 |
|------|---------------------|
| **データの構造が不定** | 構造を定義して検証 |
| **エラー検出が困難** | 検証ツールで自動検出 |
| **ドキュメント化が不足** | スキーマ自体がドキュメント |

## 狙い：JSONとJSON Schemaで何を実現するのか

### 1. システム間のデータ連携

JSONは**標準フォーマット**なので、異なるシステム間でデータを連携できる：

```
システムA → JSON → システムB
```

### 2. データの検証

JSON Schemaは**データの構造を検証**できる：

```
JSONデータ → JSON Schemaで検証 → エラーがあれば検出
```

### 3. ドキュメント化

JSON Schemaは**データの構造をドキュメント化**できる：

```
JSON Schema → データの構造が明確 → 開発者が理解しやすい
```

## 具体例：I/OデータモデルのJSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "I/O Data Model",
  "type": "object",
  "properties": {
    "process_id": {
      "type": "string",
      "description": "プロセスID"
    },
    "inputs": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "type": { "type": "string" },
          "source": { "type": "string" }
        },
        "required": ["name", "type"]
      }
    },
    "outputs": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "type": { "type": "string" },
          "target": { "type": "string" }
        },
        "required": ["name", "type"]
      }
    }
  },
  "required": ["process_id", "inputs", "outputs"]
}
```

### 検証例

```json
// 有効なデータ
{
  "process_id": "process-001",
  "inputs": [
    { "name": "原料油", "type": "liquid", "source": "storage-tank" }
  ],
  "outputs": [
    { "name": "留分1", "type": "liquid", "target": "distillation-column" }
  ]
}

// 無効なデータ（process_idが欠落）
{
  "inputs": [],
  "outputs": []
}
```

## YAMLでのJSON Schema管理

### なぜYAMLを使うのか

JSON SchemaはJSON形式で定義するのが標準だが、**YAML形式でも管理可能**。
YAMLを使う主な理由は**コメント（アノテーション）対応**である。

| 項目 | JSON | YAML |
|------|------|------|
| **コメント** | ❌ 非対応 | ✅ 対応（`#`） |
| **ドキュメント化** | 別途必要 | スキーマ内可能 |
| **保守性** | 低い | 高い |

### YAMLの利点：コメントをアノテーションとして使用

```yaml
# I/Oデータモデル
# 作成日: 2026-01-15
# 更新日: 2026-04-01
# 作者: 設計部門

$schema: "http://json-schema.org/draft-07/schema#"
title: I/O Data Model
description: "Design IPOのI/Oデータモデル"

properties:
  process_id:
    type: string
    description: "プロセスID（一意の識別子）"
    # 例: "process-001", "process-002"
  
  inputs:
    type: array
    description: "入力データのリスト"
    # 上流ProcessのOutputがここに格納される
    items:
      type: object
      properties:
        name:
          type: string
          description: "入力データの名前"
        source:
          type: string
          description: "数据来源のProcess ID"
          # 例: "upstream-process-001"
```

### コメントの活用例

#### 1. 使用例の埋め込み
```yaml
properties:
  pressure:
    type: number
    description: "設計圧力（kPa）"
    # 使用例:
    # - 常圧: 101.325
    # - 高圧: 1000-5000
    # - 超高圧: 10000以上
```

#### 2. 保守時のヒント
```yaml
properties:
  diameter:
    type: number
    minimum: 0
    maximum: 100
    # 注意: 単位はメートル
    # 2026-03-15: 仕様変更により最大値を50から100に拡張
```

#### 3. TODOやFIXMEの記録
```yaml
properties:
  material:
    type: string
    # TODO: 材料リストをオントロジーから参照するように変更
    # FIXME: 現在ハードコードされている
    enum: ["steel", "stainless-steel", "aluminum"]
```

### JSONへの変換

YAMLで管理したスキーマは、JSONに変換して使用する：

```bash
# yq を使用
yq -o=json schema.yaml > schema.json

# Python を使用
python -c "import yaml, json; print(json.dumps(yaml.safe_load(open('schema.yaml'))))" > schema.json
```

### 推奨ワークフロー

1. **YAMLで編集**（コメント付き）
2. **JSONに変換**（自動生成）
3. **JSONで検証**（ツール互換性）

```
schemas/
├── io-data-model.yaml      # YAMLで管理（コメント付き）
├── io-data-model.json      # 自動生成されたJSON
└── README.md               # ドキュメント
```

### 注意点

- **JSON Schema仕様はJSON形式**：YAMLは補助的な管理形式
- **ツール互換性の確認**：使用する検証ツールがYAMLをサポートしているか確認
- **変換の自動化**：CI/CDパイプラインで自動変換を推奨

## JSON vs XML の比較

| 項目 | JSON | XML |
|------|------|-----|
| **記法** | シンプル | 複雑（タグ） |
| **人間可読** | ✅ 高 | ⚠️ 中 |
| **機械可読** | ✅ 高 | ✅ 高 |
| **サイズ** | 小さい | 大きい（タグ） |
| **パース速度** | 速い | 遅い |
| **スキーマ** | JSON Schema | XSD |

## まとめ

| 項目 | 内容 |
|------|------|
| **概念** | JSONはデータ表現フォーマット、JSON Schemaは構造定義フォーマット |
| **成り立ち** | 従来の課題（複雑さ、互換性不足）を解決 |
| **狙い** | システム間のデータ連携、データの検証、ドキュメント化 |
| **使用箇所** | システム間のデータ連携、I/Oデータモデルの定義 |

## 関連ドキュメント

- [JSON API境界](../integration/json-api-boundary.md) - JSONとAPIの使用方法
- [I/Oデータモデル管理](../design-ipo/io-data-model.md) - JSON SchemaでのI/Oデータモデル定義
- [APIとは](api.md) - APIの基礎