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