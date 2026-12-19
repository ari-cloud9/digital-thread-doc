# OKF（Open Knowledge Format）とは

## 位置づけ

| 項目 | 内容 |
|------|------|
| **技術カテゴリ** | 知識表現フォーマット |
| **使用箇所** | Layer 0/1 の知識管理（設計IPO、Process Lineage、技術ドキュメント、Lesson & Learned） |
| **主要な目的** | AIエージェント連携、Gitネイティブな知識管理、プロプライエタリなフォーマットからの脱却 |
| **関連ドキュメント** | [I/Oデータモデル管理](../design-ipo/io-data-model.md), [DataHub vs OKF+Hybrid](../metadata/datahub-vs-okf.md), [ファセットとオントロジー](../ontology/facets-and-ontology.md), [AIアノテーション](../generation/ai-annotation.md) |
| **公式仕様** | [OKF Spec](https://okf.md/) - Google Cloud Markdown specに基づく、MITライセンス |

## 概念：OKFとは何か

**OKF（Open Knowledge Format）** は、知識を**Markdown + YAML frontmatter** で表現する**フォーマット**である。

### 重要な区別：OKF ≠ オントロジー

OKFは**フォーマット（器）**であり、**オントロジー（意味）そのものではない**。

| 項目 | OKF | オントロジー |
|------|-----|------------|
| **役割** | 知識を表現する「器」 | 知識の「意味」を定義 |
| **内容** | フォーマット（Markdown + YAML） | ファセット分類＋意味付け |
| **定義場所** | OKFファイル | オントロジー定義（YAML、JSON Schema） |
| **関係** | オントロジーを**参照**できる | OKFファイルから**参照される** |

#### 例えて言うと

| 比喩 | 説明 |
|------|------|
| **本（OKF）** | 知識を記録する「器」。ページ数、表紙、索引など |
| **辞書（オントロジー）** | 言葉の意味を定義する「参照先」。本の中で使われる言葉の意味を定義 |

OKFは「本」のようなもので、オントロジーは「辞書」のようなもの。
本は辞書を参照できるが、本自体が辞書ではない。

### OKFの3つの保証

OKFの仕様は、以下の3つの保証を提供する：

| 保証 | 内容 |
|------|------|
| **1. One index, one truth** | 各バンドルには`index.md`があり、内容がリストされる。エージェントは構造を推測せず、読む |
| **2. Typed frontmatter** | 各ファイルは型を宣言（concept, howto, reference, decision, metric）。エージェントはヒューリスティックなしで適切なハンドラにルーティング |
| **3. Git-native history** | 知識をコードのようにdiff、branch、review。プロプライエタリなフォーマットはコンテンツを人質に取らない。Semverが投資を保護 |

### バンドル（Bundle）

OKFでは、知識を**バンドル**としてパッケージ化する：

```
my-knowledge-bundle/
├── index.md
├── what-is-okf.md
└── validation-rules.md
```

#### index.mdの例

```yaml
---
title: "My Knowledge Bundle"
version: "0.1.0"
entries:
  - what-is-okf.md
  - validation-rules.md
---

# My Knowledge Bundle

Everything an AI agent needs to know about…
```

### 3つのルール（3 Rules）

OKFの適合性は、3つのルールで定義される：

| ルール | 内容 |
|--------|------|
| **1. Markdown + YAML frontmatter** | 各ファイルはMarkdownで、YAML frontmatterを持つ |
| **2. 型宣言** | 各ファイルは`type`を宣言する（concept, howto, reference, decision, metric） |
| **3. index.md** | 各バンドルは`index.md`を持ち、エントリをリストする |

### 構造

OKFファイルは、以下の2つの部分で構成される：

```yaml
---
type: Concept
title: "蒸留塔"
description: "混合物を沸点の差で分離する装置"
# オントロジーへの参照（OKF自体がオントロジーを定義するわけではない）
ontology_ref:
  facet: equipment
  concept_id: "distillation-column"
---

# 蒸留塔

蒸留塔は、混合物を沸点の差で分離する装置である。

## 概要

蒸留塔は、石油化学プラントで広く使用される分離装置である。
```

| 部分 | 形式 | 役割 |
|------|------|------|
| **YAML frontmatter** | `---` で囲まれた部分 | メタデータ（機械可読） |
| **Markdown本文** | `---` より下の部分 | 人間可読な説明文 |

### 例えて言うと

OKFは、**名刺**のようなものだとイメージできる。

| 名刺 | OKF |
|------|-----|
| 表面：氏名、会社名、連絡先 | YAML frontmatter：type、title、ontology_ref |
| 裏面：備考、補足情報 | Markdown本文：説明文 |
| 誰が見ても分かる | 人間も機械も読める |

## 成り立ち：なぜOKFが必要だったか

### 従来の知識管理の課題

EPC業務では、従来は以下の方法で知識を管理してきた：

| 従来方法 | 課題 |
|---------|------|
| **データベース** | 専用ツールが必要。バージョン管理が困難 |
| **Word/Excel** | 変更履歴の追跡が困難。レビューが面倒 |
| **PDF** | 編集不可。検索困難 |
| **独自フォーマット** | ベンダーロックイン。移行が困難 |

### OKFの登場

OKFは、これらの課題を解決するために登場した：

| 課題 | OKFによる解決 |
|------|-------------|
| **バージョン管理が困難** | Gitで管理。完全な履歴・ブランチ・マージ |
| **レビューが面倒** | PRベースのレビュー。設計部門の既存ワークフローと互換 |
| **編集不可** | Markdownで編集可能。平易な記法 |
| **ベンダーロックイン** | 標準フォーマット。任意のツールで編集可能 |

## 狙い：OKFで何を実現するのか

### 1. AIエージェント連携（主要な目的の1つ）

OKFの**主要な目的の1つ**は、**AIエージェントとの連携**である。

| 項目 | 説明 |
|------|------|
| **構造化データ** | YAML frontmatterで機械可読なメタデータを提供 |
| **オントロジー参照** | `ontology_ref`で意味を定義。AIエージェントが解釈可能 |
| **バージョン管理** | Gitで管理。AIエージェントが変更履歴を追跡可能 |
| **状態管理** | `status`で状態を管理。AIエージェントが処理対象を判断 |
| **AI生成フラグ** | `ai_generated`でAI生成データを識別 |

#### 例えて言うと

| 比喩 | 説明 |
|------|------|
| **AIエージェント** | 知識を使って作業する「作業者」 |
| **OKF** | 作業者が読める「マニュアル」 |
| **オントロジー** | マニュアルの「用語集」。作業者が用語の意味を理解するため |

OKFは、AIエージェントが**自律的に知識を使って作業できる**ように設計されている。

#### AIエージェント連携の具体例

| ユースケース | OKFの役割 |
|------------|---------|
| **設計レビュー** | AIエージェントがOKFを読み、レビュー観点を提案 |
| **データ検索** | AIエージェントがOKFのメタデータを検索 |
| **自動アノテーション** | AIエージェントがOKFを生成・更新 |
| **状態監視** | AIエージェントがOKFの`status`を監視 |
| **Lesson & Learned抽出** | AIエージェントがOKFから Lessons & Learned を抽出 |

#### エコシステム

OKFは、AIエージェントとの連携を容易にするためのエコシステムを提供している：

| ツール | 説明 |
|--------|------|
| **Claude Skill** | ClaudeがOKF仕様に準拠したバンドルを生成 |
| **Codex Skill** | CodexがOKF仕様に準拠したバンドルを生成 |
| **Cursor Skill** | CursorがOKF仕様に準拠したバンドルを生成 |
| **Validator** | バンドルの適合性を検証 |

連携パターン（ファイルアクセス、APIアクセス、MCPサーバー、Skill）やガバナンスの詳細は、[AIエージェント連携](ai-agent-integration.md)を参照。

### 2. Gitネイティブな知識管理（主要な目的の1つ）

OKFは**Gitネイティブ**に設計されている：

| 項目 | 説明 |
|------|------|
| **Diff** | 知識の変更をコードのように比較 |
| **Branch** | 並行作業のサポート |
| **Review** | PRベースのレビュー |
| **Semver** | バージョン管理で投資を保護 |

### 3. プロプライエタリなフォーマットからの脱却（主要な目的の1つ）

OKFは**オープンフォーマット**である：

| 項目 | 説明 |
|------|------|
| **標準フォーマット** | Markdown + YAML。任意のツールで編集可能 |
| **ベンダーロックイン回避** | 特定のツールに依存しない |
| **移行が容易** | 将来のツール移行が容易 |

### 4. 人間と機械の両方が読める

| 対象 | 読み方 |
|------|--------|
| **人間** | Markdown本文を読んで理解 |
| **機械** | YAML frontmatterを解析してデータ処理 |

### 5. 検証（Validation）

OKFでは、バンドルの適合性を検証できる：

| 検証方法 | 説明 |
|---------|------|
| **Shell one-liner** | シンプルなコマンドで検証 |
| **validate.sh** | OKFスキル provides 検証スクリプト |
| **Browser validator** | ゼロバックエンドのブラウザ検証（近日公開予定） |

#### 検証のタイミング

| タイミング | 内容 |
|----------|------|
| **コミット前** | ローカルで検証 |
| **PR前** | CI/CDで検証 |
| **リリース前** | 最終検証 |

## 具体例：OKFファイルの全体像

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
# オントロジーへの参照（OKF自体がオントロジーを定義するわけではない）
ontology_ref:
  facet: document
  concept_id: "pid-drawing"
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

### 構造の解説

| 部分 | 内容 | 役割 |
|------|------|------|
| **type** | `Output` | データの種別 |
| **title** | `P&ID - 蒸留塔分離システム` | タイトル |
| **description** | 説明文 | 概要 |
| **status** | `stable` | 状態 |
| **tags** | タグのリスト | 分類 |
| **ontology_ref** | オントロジーへの参照 | ファセット・概念ID（オントロジー定義は別） |
| **file_reference** | ファイル参照 | 実体ファイルへの参照 |
| **ai_generated** | `true` | AI生成フラグ |
| **ai_confidence** | `0.88` | AI信頼度 |

### オントロジーとの関係

OKFファイル内の `ontology_ref` は、**オントロジー定義への参照**である。

| 項目 | 説明 |
|------|------|
| **ontology_ref.facet** | ファセット分類（例：`document`, `equipment`） |
| **ontology_ref.concept_id** | 概念ID（例：`pid-drawing`, `distillation-column`） |
| **定義場所** | オントロジー定義ファイル（YAML、JSON Schema） |
| **OKFの役割** | 参照のみ。オントロジー自体は定義しない |

## OKF vs 其他方式の比較

| 項目 | OKF | データベース | Word/Excel | PDF |
|------|-----|------------|-----------|-----|
| **人間可読** | ✅ 高 | ❌ 低 | ✅ 高 | ✅ 高 |
| **機械可読** | ✅ 高 | ✅ 高 | ❌ 低 | ❌ 低 |
| **バージョン管理** | ✅ Git | ⚠️ 専用ツール | ❌ 困難 | ❌ 困難 |
| **レビュー** | ✅ PR | ⚠️ 専用UI | ⚠️ 変更履歴 | ❌ 不可 |
| **編集容易性** | ✅ 平易 | ⚠️ 専用ツール | ✅ 平易 | ❌ 不可 |
| **ベンダーロックイン** | ✅ なし | ⚠️ あり | ⚠️ あり | ⚠️ あり |

## OKFとオントロジーの関係

OKFとオントロジーは、**別々のレイヤー**で定義される。

| レイヤー | 内容 | 定義場所 |
|---------|------|---------|
| **フォーマット層（OKF）** | 知識を表現する「器」 | OKFファイル（Markdown + YAML） |
| **オントロジー層** | 知識の「意味」を定義 | オントロジー定義ファイル（YAML、JSON Schema） |

### オントロジーの定義内容

オントロジーは、以下の内容で定義される：

| 内容 | 説明 |
|------|------|
| **ファセット分類** | 知識を分類する軸（例：`equipment`, `document`, `process`） |
| **概念定義** | 各概念の意味（例：`distillation-column` = 蒸留塔） |
| **関係定義** | 概念間の関係（例：`part-of`, `depends-on`） |
| **制約** | 値の制約（例：数値の範囲、必須項目） |

### OKFでの参照

OKFファイルは、オントロジーを**参照**する：

```yaml
# OKFファイル内
ontology_ref:
  facet: equipment
  concept_id: "distillation-column"
```

この参照により、OKFファイルはオントロジーで定義された意味を持つようになる。

### 例えて言うと

| 比喩 | 説明 |
|------|------|
| **辞書（オントロジー）** | 言葉の意味を定義する。`蒸留塔 = 混合物を沸点の差で分離する装置` |
| **本（OKF）** | 辞書を参照して知識を記録する。`ontology_ref: distillation-column` |
| **読み手** | 本を見て、辞書を引いて意味を理解する |

## OKFの用途

OKFは、以下の用途で活用される：

| 用途 | 説明 | 例 |
|------|------|-----|
| **設計IPO** | 設計プロセスのI/Oデータモデルのメタデータ管理 | Process、Input、Outputの定義 |
| **Process Lineage** | Process間の依存関係のメタデータ管理 | 上流・下流のProcess relationship |
| **技術ドキュメント** | 技術文書のメタデータ管理 | P&ID、仕様書、計算書の管理 |
| **Lesson & Learned** | 経験・教訓のメタデータ管理 | 設計レビューでの指摘、改善提案 |

### 技術ドキュメントの例

```yaml
---
type: Document
title: "蒸留塔分離システム 仕様書"
description: "蒸留塔分離システムの技術仕様書"
status: stable
ontology_ref:
  facet: document
  concept_id: "technical-specification"
file_reference:
  file_path: "/documents/specs/distillation-column-spec.pdf"
  mime_type: "application/pdf"
---

# 蒸留塔分離システム 仕様書

蒸留塔分離システムの技術仕様書。
```

### Lesson & Learnedの例

```yaml
---
type: LessonLearned
title: "配管材料の選定ミス"
description: "高温配管で材料選定を誤った事例"
status: stable
ontology_ref:
  facet: lesson-learned
  concept_id: "material-selection-error"
severity: high
category: material
---

# 配管材料の選定ミス

## 事象

高温配管で材料選定を誤り、腐食が発生した。

## 原因

設計段階で温度条件を正確に入力しなかった。

## 教訓

設計チェックリストに温度条件の確認項目を追加する。
```

## まとめ

| 項目 | 内容 |
|------|------|
| **概念** | Markdown + YAML frontmatter で知識を表現する**フォーマット** |
| **OKF ≠ オントロジー** | OKFは「器」、オントロジーは「意味」。OKFはオントロジーを参照する |
| **3つの保証** | One index one truth、Typed frontmatter、Git-native history |
| **主要な目的** | AIエージェント連携、Gitネイティブな知識管理、プロプライエタリなフォーマットからの脱却 |
| **用途** | 設計IPO、Process Lineage、技術ドキュメント、Lesson & Learned |
| **成り立ち** | 従来の知識管理の課題（バージョン管理、レビュー、ベンダーロックイン）を解決 |
| **狙い** | AIエージェント連携、Gitネイティブな知識管理、オープンフォーマット |
| **使用箇所** | Layer 0/1 の知識管理 |
| **公式仕様** | [OKF Spec](https://okf.md/) - Google Cloud Markdown specに基づく、MITライセンス |

## 関連ドキュメント

- [I/Oデータモデル管理](../design-ipo/io-data-model.md) - OKFでのI/Oデータモデル表現
- [DataHub vs OKF+Hybrid](../metadata/datahub-vs-okf.md) - OKFとDataHubの比較
- [ファセットとオントロジー](../ontology/facets-and-ontology.md) - オントロジーの定義
- [MarkdownとYAML](markdown-yaml.md) - MarkdownとYAMLの基礎
- [AIエージェント連携](ai-agent-integration.md) - AIエージェントがOKFと連携する方法