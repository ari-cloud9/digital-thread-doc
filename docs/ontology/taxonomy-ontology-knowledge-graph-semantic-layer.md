# Taxonomy、オントロジー、知識グラフ、セマンティックレイヤー

![taxonomy ontology semantic](../images/taxonomy-ontology-semantic.jpg)

## 位置づけ

| 項目 | 内容 |
|------|------|
| **技術カテゴリ** | データ管理・知識表現・セマンティクス |
| **使用箇所** | Layer 0（意味）の知識表現 |
| **関連ドキュメント** | [ファセットとオントロジー](facets-and-ontology.md), [三層アーキテクチャ](../architecture/three-layer.md), [EPC Digital Thread](../index.md) |

## 概念：4つの知識表現パターン

### 1. Taxonomy（タクソノミー）

**Taxonomy**は、**階層的な分類体系**である。

| 項目 | 内容 |
|------|------|
| **定義** | 物を階層的に分類する体系 |
| **特徴** | 木構造（ツリー）で表現 |
| **関係** | 「〜的一种（is-a）」関係のみ |
| **例え** | 辞書の項目 - 「動物 → 哺乳類 → 犬」 |

#### 例えて言うと

Taxonomyは、**生物の分類**のようなものだとイメージできる。

```
生物
├── 動物
│   ├── 哺乳類
│   │   ├── 犬
│   │   ├── 猫
│   │   └── 象
│   └── 魚
│       ├── 鯛
│       └── 鮭
└── 植物
    ├── 樹木
    └── 草花
```

#### EPC Digital Threadでの例

```
装置
├── 分離装置
│   ├── 蒸留塔
│   ├── 吸収塔
│   └── 抽出塔
├── 移送装置
│   ├── ポンプ
│   └── コンプレッサー
└── 圧縮装置
    ├── ガルコンプレッサー
    └── スチームタービン
```

#### 特徴

| 特徴 | 説明 |
|------|------|
| **単純** | 階層構造のみで理解しやすい |
| **管理が容易** | 分類の追加・変更がしやすい |
| **検索が容易** | 階層をたどって検索できる |
| **制限** | 「is-a」関係のみ表現可能 |

---

### 2. オントロジー（Ontology）

**オントロジー**は、**概念とその関係性を形式化で表現**したもの。

| 項目 | 内容 |
|------|------|
| **定義** | 共有 conceptualization の形式仕様 |
| **特徴** | 概念、関係、プロパティ、制約を表現 |
| **関係** | 多様な関係（is-a, part-of, has-property など） |
| **例え** | 地図 - 「場所」と「場所の関係」を表現 |

#### 例えて言うと

オントロジーは、**都市の地図**のようなものだとイメージできる。

```
蒸留塔
├── 関係: part-of → 蒸留ユニット
├── 関係: feeds → コンデンサー
├── プロパティ: 直径 = 2.5m
├── プロパティ: 設計圧力 = 1.0 MPa
└── 制約: 高温・高圧に耐えること
```

#### EPC Digital Threadでの例

```yaml
# オントロジーの例
concepts:
  - name: "蒸留塔"
    type: "分離装置"
    relationships:
      - type: "part-of"
        target: "蒸留ユニット"
      - type: "feeds"
        target: "コンデンサー"
    properties:
      - name: "直径"
        value: "2.5m"
      - name: "設計圧力"
        value: "1.0 MPa"
    constraints:
      - "高温・高圧に耐えること"
```

#### 特徴

| 特徴 | 説明 |
|------|------|
| **表現力が高い** | 多様な関係を表現できる |
| **推論が可能** | 論理推論で新しい知識を導出 |
| **再利用可能** | 異なるシステム間で知識を共有 |
| **複雑** | 構築・管理が難しい |

#### 純粋なオントロジーの罠

**純粋なオントロジーを目指すと失敗する可能性が高い**。

##### 問題点

| 問題 | 説明 |
|------|------|
| **完成しない** | 完全なオントロジーは存在しない |
| **管理不能** | 概念と関係が増えすぎて管理不能 |
| **変更が困難** | 一度構築すると変更が困難 |
| **再利用不能** | 異なるドメインで再利用できない |
| **時間がかかる** | 構築に数年かかる |

##### 失敗の例

**例1：学術的なオントロジー**

```yaml
# 純粋なオントロジー（失敗する）
ontology:
  concepts:
    - name: "物理的オブジェクト"
      children:
        - name: "人工物"
          children:
            - name: "装置"
              children:
                - name: "分離装置"
                  children:
                    - name: "蒸留塔"
                      # ...（無限に細分化）
```

**問題**：
- 概念が増えすぎて管理不能
- 実際の業務で使われない
- 変更が困難

**例2：業界標準のオントロジー**

```yaml
# 業界標準のオントロジー（失敗する）
ontology:
  concepts:
    - name: "Equipment"
      properties:
        - name: "hasManufacturer"
        - name: "hasModel"
        - name: "hasSerialNumber"
        - name: "hasInstallationDate"
        - name: "hasMaintenanceHistory"
        # ...（プロパティが無限に増える）
```

**問題**：
- プロパティが増えすぎて管理不能
- 実際の業務で使われない
- 変更が困難

---

### 簡易オントロジーの推奨

**業務特化のオントロジーは簡易オントロジーにとどめる**。

##### 簡易オントロジーの特徴

| 特徴 | 説明 |
|------|------|
| **業務特化** | 特定の業務ドメインに特化 |
| **簡潔** | 少数の概念と関係のみ |
| **実用性** | 実際の業務で使える |
| **変更可能** | 必要に応じて変更できる |
| **短期間** | 短期間で構築できる |

##### 簡易オントロジーの例

```yaml
# 簡易オントロジー（成功する）
ontology:
  concepts:
    - name: "装置"
      description: "物理的な装置・機器"
      relationships:
        - type: "part-of"
          target: "ユニット"
        - type: "feeds"
          target: "装置"
      properties:
        - name: "直径"
        - name: "設計圧力"
  
  - name: "プロセス"
    description: "製造・加工のプロセス"
    relationships:
      - type: "uses"
        target: "装置"
      - type: "produces"
        target: "製品"
  
  - name: "材料"
    description: "使用される材料"
    relationships:
      - type: "used-in"
        target: "装置"
```

##### 簡易オントロジーの利点

| 利点 | 説明 |
|------|------|
| **構築が容易** | 短期間で構築できる |
| **管理が容易** | 少数の概念で管理可能 |
| **変更が容易** | 必要に応じて変更できる |
| **実用性が高い** | 実際の業務で使える |
| **再利用可能** | 異なるドメインで再利用できる |

---

### 簡易オントロジーの設計原則

#### 原則1：少数の概念のみ

**概念は10〜20程度に抑える**。

```yaml
# 悪い例（概念が多すぎる）
concepts:
  - "装置"
  - "分離装置"
  - "蒸留塔"
  - "常圧蒸留塔"
  - "減圧蒸留塔"
  - "加圧蒸留塔"
  - ...（概念が多すぎる）

# 良い例（概念が少数）
concepts:
  - "装置"
  - "プロセス"
  - "材料"
  - "条件"
  - "機能"
  - "関係"
  - "プロパティ"
  - "制約"
  - "メトリクス"
  - "ドキュメント"
```

#### 原則2：少数の関係のみ

**関係は5〜10程度に抑える**。

```yaml
# 悪い例（関係が多すぎる）
relationships:
  - "is-a"
  - "part-of"
  - "has-a"
  - "uses"
  - "produces"
  - "feeds"
  - "connects-to"
  - "controlled-by"
  - "monitored-by"
  - "maintained-by"
  - ...（関係が多すぎる）

# 良い例（関係が少数）
relationships:
  - "is-a"        # 〜的一种
  - "part-of"     # 〜の一部
  - "uses"        # 〜を使用する
  - "produces"    # 〜を生成する
  - "feeds"       # 〜に供給する
```

#### 原則3：業務で使うもののみ

**実際の業務で使う概念のみを含める**。

```yaml
# 悪い例（業務で使わない概念）
concepts:
  - "物理的オブジェクト"
  - "抽象的オブジェクト"
  - "時間的オブジェクト"
  - "空間的オブジェクト"
  - ...（業務で使わない概念）

# 良い例（業務で使う概念）
concepts:
  - "装置"
  - "プロセス"
  - "材料"
  - "条件"
  - "機能"
```

#### 原則4：変更可能にする

**必要に応じて変更できる設計にする**。

```yaml
# 変更可能な設計
ontology:
  version: "1.0"
  concepts:
    - name: "装置"
      # 後で追加可能
      extensions:
        - name: "新しいプロパティ"
          value: "追加"
```

---

### 簡易オントロジー vs 純粋なオントロジー

| 項目 | 簡易オントロジー | 純粋なオントロジー |
|------|----------------|------------------|
| **構築期間** | 短期間（数週間〜数ヶ月） | 長期（数年） |
| **概念数** | 10〜20 | 100+ |
| **関係数** | 5〜10 | 50+ |
| **管理** | 容易 | 困難 |
| **変更** | 容易 | 困難 |
| **実用性** | 高い | 低い |
| **再利用性** | 高い | 低い |
| **成功率** | 高い | 低い |

---

### EPC Digital Threadでの簡易オントロジー

EPC Digital Threadでは、**簡易オントロジー**を推奨する：

```yaml
# EPC Digital Threadの簡易オントロジー
ontology:
  version: "1.0"
  
  # 不変のコンセプト（10程度）
  concepts:
    - name: "装置"
      description: "物理的な装置・機器"
      relationships:
        - type: "part-of"
          target: "ユニット"
        - type: "feeds"
          target: "装置"
      properties:
        - name: "直径"
        - name: "設計圧力"
    
    - name: "プロセス"
      description: "製造・加工のプロセス"
      relationships:
        - type: "uses"
          target: "装置"
        - type: "produces"
          target: "製品"
    
    - name: "材料"
      description: "使用される材料"
      relationships:
        - type: "used-in"
          target: "装置"
    
    # ...（10程度まで）
  
  # 関係（5〜10程度）
  relationships:
    - name: "is-a"
      description: "〜的一种"
    - name: "part-of"
      description: "〜の一部"
    - name: "uses"
      description: "〜を使用する"
    - name: "produces"
      description: "〜を生成する"
    - name: "feeds"
      description: "〜に供給する"
```

---

### 簡易オントロジーの構築ステップ

| Step | 内容 |
|------|------|
| **Step 1** | 業務ドメインを特定 |
| **Step 2** | 主要な概念を特定（10〜20程度） |
| **Step 3** | 主要な関係を特定（5〜10程度） |
| **Step 4** | 概念と関係を定義 |
| **Step 5** | 実際の業務で検証 |
| **Step 6** | 必要に応じて修正 |

---

### 簡易オントロジーの注意点

#### 注意点1：過度な抽象化を避ける

```yaml
# 悪い例（過度な抽象化）
concepts:
  - name: "物理的オブジェクト"
    description: "物理的なオブジェクト"

# 良い例（具体的な抽象化）
concepts:
  - name: "装置"
    description: "物理的な装置・機器"
```

#### 注意点2：過度な詳細化を避ける

```yaml
# 悪い例（過度な詳細化）
concepts:
  - name: "蒸留塔"
    properties:
      - name: "直径"
      - name: "高さ"
      - name: "設計圧力"
      - name: "設計温度"
      - name: "材質"
      - name: "耐食性"
      - name: "耐圧性"
      - name: "絶縁性"
      # ...（プロパティが多すぎる）

# 良い例（適切な詳細化）
concepts:
  - name: "装置"
    properties:
      - name: "直径"
      - name: "設計圧力"
      - name: "材質"
```

#### 注意点3：業務で使わない概念を避ける

```yaml
# 悪い例（業務で使わない概念）
concepts:
  - name: "時間的オブジェクト"
  - name: "空間的オブジェクト"
  - name: "抽象的オブジェクト"

# 良い例（業務で使う概念）
concepts:
  - name: "装置"
  - name: "プロセス"
  - name: "材料"
```

---

### 簡易オントロジーの成功例

#### 成功例1：EPC Digital Thread

```yaml
# EPC Digital Threadの簡易オントロジー
ontology:
  concepts:
    - name: "装置"
    - name: "プロセス"
    - name: "材料"
    - name: "条件"
    - name: "機能"
  
  relationships:
    - name: "is-a"
    - name: "part-of"
    - name: "uses"
    - name: "produces"
    - name: "feeds"
```

**成功の理由**：
- 概念が少数（5〜10程度）
- 関係が少数（5〜10程度）
- 実際の業務で使える
- 変更が容易

#### 成功例2：製造業の簡易オントロジー

```yaml
# 製造業の簡易オントロジー
ontology:
  concepts:
    - name: "製品"
    - name: "部品"
    - name: "工程"
    - name: "設備"
  
  relationships:
    - name: "is-a"
    - name: "part-of"
    - name: "uses"
    - name: "produces"
```

**成功の理由**：
- 概念が少数（4〜10程度）
- 関係が少数（4〜10程度）
- 実際の業務で使える
- 変更が容易

---

### 簡易オントロジーの失敗例

#### 失敗例1：学術的なオントロジー

```yaml
# 学術的なオントロジー（失敗）
ontology:
  concepts:
    - name: "物理的オブジェクト"
    - name: "抽象的オブジェクト"
    - name: "時間的オブジェクト"
    - name: "空間的オブジェクト"
    - name: "概念的オブジェクト"
    # ...（概念が多すぎる）
  
  relationships:
    - name: "is-a"
    - name: "part-of"
    - name: "has-a"
    - name: "uses"
    - name: "produces"
    - name: "feeds"
    - name: "connects-to"
    - name: "controlled-by"
    - name: "monitored-by"
    - name: "maintained-by"
    # ...（関係が多すぎる）
```

**失敗の理由**：
- 概念が多すぎる（50+）
- 関係が多すぎる（50+）
- 実際の業務で使われない
- 変更が困難

#### 失敗例2：業界標準のオントロジー

```yaml
# 業界標準のオントロジー（失敗）
ontology:
  concepts:
    - name: "Equipment"
      properties:
        - name: "hasManufacturer"
        - name: "hasModel"
        - name: "hasSerialNumber"
        - name: "hasInstallationDate"
        - name: "hasMaintenanceHistory"
        # ...（プロパティが多すぎる）
  
  relationships:
    - name: "hasManufacturer"
    - name: "hasModel"
    - name: "hasSerialNumber"
    - name: "hasInstallationDate"
    - name: "hasMaintenanceHistory"
    # ...（関係が多すぎる）
```

**失敗の理由**：
- プロパティが多すぎる（100+）
- 関係が多すぎる（100+）
- 実際の業務で使われない
- 変更が困難

---

### 簡易オントロジーの推奨

EPC Digital Threadでは、**簡易オントロジー**を推奨する：

| 項目 | 推奨 |
|------|------|
| **概念数** | 10〜20程度 |
| **関係数** | 5〜10程度 |
| **プロパティ数** | 各概念あたり3〜5程度 |
| **構築期間** | 数週間〜数ヶ月 |
| **変更頻度** | 必要に応じて変更 |
| **検証** | 実際の業務で検証 |

---

### 簡易オントロジーのまとめ

| 項目 | 内容 |
|------|------|
| **純粋なオントロジー** | 失敗する可能性が高い |
| **簡易オントロジー** | 業務特化で簡潔 |
| **概念数** | 10〜20程度 |
| **関係数** | 5〜10程度 |
| **構築期間** | 短期間 |
| **管理** | 容易 |
| **変更** | 容易 |
| **実用性** | 高い |
| **EPC Digital Threadでの推奨** | 簡易オントロジー |

### 3. 知識グラフ（Knowledge Graph）

**知識グラフ**は、**エンティティとその関係をグラフ構造で表現**したもの。

| 項目 | 内容 |
|------|------|
| **定義** | 実世界のエンティティと関係をノードとエッジで表現 |
| **特徴** | グラフ構造（ノードとエッジ） |
| **関係** | 多様な関係、重み付け可能 |
| **例え** | 道路網 - 「場所」と「場所をつなぐ道路」 |

#### 例えて言うと

知識グラフは、**道路網の地図**のようなものだとイメージできる。

```
蒸留塔 ──part-of──→ 蒸留ユニット
   │
   ├──feeds──→ コンデンサー
   │
   ├──has_property──→ 直径: 2.5m
   │
   └──has_property──→ 設計圧力: 1.0 MPa
```

#### EPC Digital Threadでの例

```mermaid
graph LR
    A["蒸留塔"] -->|part-of| B["蒸留ユニット"]
    A -->|feeds| C["コンデンサー"]
    A -->|has_property| D["直径: 2.5m"]
    A -->|has_property| E["設計圧力: 1.0 MPa"]
    
    style A fill:#f3e5f5
    style B fill:#e1f5ff
    style C fill:#e8f5e9
```

#### 特徴

| 特徴 | 説明 |
|------|------|
| **直感的** | グラフ構造で理解しやすい |
| **拡張性が高い** | 新しいノード・エッジを追加しやすい |
| **検索が柔軟** | グラフ探索で柔軟な検索が可能 |
| **大規模対応** | 大規模な知識ベースに対応 |

---

### 4. セマンティックレイヤー（Semantic Layer）

**セマンティックレイヤー**は、**データの意味を抽象化したレイヤー**。

| 項目 | 内容 |
|------|------|
| **定義** | データの意味を抽象化し、ビジネスユーザーが理解できる形で提供 |
| **特徴** | データソースとビジネスユーザーの橋渡し |
| **関係** | データのメタデータ、ビジネスルール、用語集 |
| **例え** | 通訳 - データとビジネスユーザーをつなぐ |

#### 例えて言うと

セマンティックレイヤーは、**通訳**のようなものだとイメージできる。

```
データベース（技術用語）
    ↓
セマンティックレイヤー（ビジネス用語）
    ↓
ビジネスユーザー（ビジネス言語）
```

#### EPC Digital Threadでの例

```yaml
# セマンティックレイヤーの例
semantic_layer:
  concepts:
    - name: "蒸留塔"
      business_definition: "混合物を沸点の差で分離する装置"
      technical_definition: "Distillation Column"
      synonyms: ["精留塔", "分留塔"]
      related_concepts: ["蒸留ユニット", "コンデンサー"]
  
  metrics:
    - name: "分離効率"
      definition: "分離された混合物の純度"
      formula: "純度 = 分離後の成分量 / 分離前の成分量"
      unit: "%"
  
  dimensions:
    - name: "プロジェクト"
      hierarchy: ["全社", "事業部", "プロジェクト", "プロセスユニット"]
```

#### 特徴

| 特徴 | 説明 |
|------|------|
| **ユーザーフレンドリー** | ビジネスユーザーが理解しやすい |
| **一貫性** | 用語と定義を統一 |
| **再利用可能** | 異なるレポート・ダッシュボードで共有 |
| **抽象化** | 技術的な詳細を隠蔽 |

---

## 4つのパターンの比較

| 項目 | Taxonomy | オントロジー | 知識グラフ | セマンティックレイヤー |
|------|----------|-------------|-----------|---------------------|
| **定義** | 階層的な分類体系 | 概念と関係の形式化 | エンティティと関係のグラフ | データの意味の抽象化 |
| **構造** | 木構造 | 論理構造 | グラフ構造 | 抽象化レイヤー |
| **関係** | is-a のみ | 多様な関係 | 多様な関係 | ビジネス関係 |
| **表現力** | 低い | 高い | 高い | 中程度 |
| **複雑さ** | 低い | 高い | 中程度 | 中程度 |
| **管理の容易さ** | 容易 | 困難 | 中程度 | 中程度 |
| **推論** | 不可 | 可能 | 可能 | 不可 |
| **用途** | 分類 | 知識表現 | 知識ベース | ビジネスインテリジェンス |

---

## 4つのパターンの関係

### 包含関係

```
セマンティックレイヤー
    ↓
知識グラフ
    ↓
オントロジー
    ↓
Taxonomy
```

### 説明

| パターン | 関係 |
|---------|------|
| **Taxonomy** | 最も単純な分類。オントロジーの基礎 |
| **オントロジー** | Taxonomyを拡張。概念と関係を形式化 |
| **知識グラフ** | オントロジーを実装したグラフ構造 |
| **セマンティックレイヤー** | 知識グラフをビジネスユーザー向けに抽象化 |

---

## EPC Digital Threadでの活用

### 1. Taxonomyの活用

**装置の分類体系**：

```yaml
# 装置のTaxonomy
equipment_taxonomy:
  - name: "分離装置"
    children:
      - name: "蒸留塔"
      - name: "吸収塔"
      - name: "抽出塔"
  - name: "移送装置"
    children:
      - name: "ポンプ"
      - name: "コンプレッサー"
```

### 2. オントロジーの活用

**概念と関係の定義**：

```yaml
# オントロジーの例
ontology:
  concepts:
    - name: "蒸留塔"
      relationships:
        - type: "part-of"
          target: "蒸留ユニット"
        - type: "feeds"
          target: "コンデンサー"
      properties:
        - name: "直径"
        - name: "設計圧力"
```

### 3. 知識グラフの活用

**知識ベースの構築**：

```mermaid
graph TB
    subgraph KnowledgeGraph["知識グラフ"]
        A["蒸留塔"] -->|part-of| B["蒸留ユニット"]
        A -->|feeds| C["コンデンサー"]
        A -->|has_property| D["直径: 2.5m"]
        A -->|has_property| E["設計圧力: 1.0 MPa"]
        
        F["ポンプ"] -->|part-of| G["移送ユニット"]
        F -->|feeds| H["蒸留塔"]
    end
    
    style KnowledgeGraph fill:#f3e5f5
```

### 4. セマンティックレイヤーの活用

**ビジネスユーザー向けの抽象化**：

```yaml
# セマンティックレイヤーの例
semantic_layer:
  business_concepts:
    - name: "分離効率"
      definition: "混合物を効率的に分離できる度合い"
      related_equipment: ["蒸留塔", "吸収塔"]
      metrics:
        - name: "純度"
          unit: "%"
        - name: "回収率"
          unit: "%"
```

---

## どちらを使うべきか

### Taxonomyが適しているケース

| ケース | 理由 |
|--------|------|
| **単純な分類** | 階層構造で十分 |
| **管理が重要** | 簡単な管理が必要 |
| **理解が重要** | 簡単な理解が必要 |
| **静的な分類** | 動的な関係が不要 |

### オントロジーが適しているケース

| ケース | 理由 |
|--------|------|
| **複雑な関係** | 多様な関係を表現する必要 |
| **推論が必要** | 論理推論で新しい知識を導出 |
| **知識共有** | 異なるシステム間で知識を共有 |
| **標準化** | 業界標準に準拠 |

### 知識グラフが適しているケース

| ケース | 理由 |
|--------|------|
| **大規模な知識ベース** | 大規模なデータを管理 |
| **柔軟な検索** | グラフ探索で柔軟な検索 |
| **拡張性** | 新しいノード・エッジを追加 |
| **可視化** | グラフとして可視化 |

### セマンティックレイヤーが適しているケース

| ケース | 理由 |
|--------|------|
| **ビジネスユーザー** | 技術的な詳細を隠蔽 |
| **一貫性** | 用語と定義を統一 |
| **再利用** | 異なるレポート・ダッシュボードで共有 |
| **抽象化** | データの意味を抽象化 |

---

## EPC Digital Threadでの推奨

EPC Digital Threadでは、**段階的なアプローチ**を推奨する：

| Phase | 内容 |
|-------|------|
| **Phase 1** | Taxonomyで基本的な分類を構築 |
| **Phase 2** | オントロジーで概念と関係を定義 |
| **Phase 3** | 知識グラフで知識ベースを構築 |
| **Phase 4** | セマンティックレイヤーでビジネスユーザー向けに抽象化 |

### 理由

| 理由 | 説明 |
|------|------|
| **段階的な構築** | 単純から複雑へ。理解しやすく管理しやすい |
| **再利用性** | 各パターンが次のパターンの基礎 |
| **柔軟性** | 要件に応じてパターンを選択 |
| **拡張性** | 将来の拡張に対応 |

---

## まとめ

| 項目 | 内容 |
|------|------|
| **Taxonomy** | 階層的な分類体系。is-a関係のみ |
| **オントロジー** | 概念と関係の形式化。多様な関係を表現 |
| **知識グラフ** | エンティティと関係のグラフ構造。大規模対応 |
| **セマンティックレイヤー** | データの意味の抽象化。ビジネスユーザー向け |
| **関係** | Taxonomy → オントロジー → 知識グラフ → セマンティックレイヤー |
| **EPC Digital Threadでの推奨** | 段階的なアプローチ（Taxonomy → オントロジー → 知識グラフ → セマンティックレイヤー） |

---

## 現実世界での課題：爆発問題

### 課題1：分類の爆発

現実世界では、綺麗なツリー構造に分類できない。

**問題の例**：

```
装置
├── 分離装置
│   ├── 蒸留塔
│   │   ├── 常圧蒸留塔
│   │   ├── 減圧蒸留塔
│   │   ├── 加圧蒸留塔
│   │   └── ...（さらに細分化）
│   ├── 吸収塔
│   │   ├── 物理吸収塔
│   │   ├── 化学吸収塔
│   │   └── ...
│   └── ...
├── 移送装置
│   ├── ポンプ
│   │   ├── 遠心ポンプ
│   │   ├── 活塞ポンプ
│   │   ├── ギアポンプ
│   │   └── ...
│   └── ...
└── ...
```

**爆発の例**：

| 分類レベル | 数 |
|-----------|-----|
| 大分類 | 10 |
| 中分類 | 50 |
| 小分類 | 200 |
| 細分類 | 1000+ |

**結果**：分類が爆発し、管理不可能になる。

---

### 課題2：語彙の爆発

合成語まで含めると、語彙が爆発する。

**問題の例**：

```
蒸留塔
├── 常圧蒸留塔
├── 減圧蒸留塔
├── 加圧蒸留塔
├── 多段蒸留塔
├── 連続蒸留塔
├── 連続減圧蒸留塔
├── 連続加圧蒸留塔
└── ...（合成語が無限に増える）
```

**爆発の例**：

| 語彙タイプ | 数 |
|-----------|-----|
| 基本語彙 | 100 |
| 合成語 | 1000+ |
| 専門語彙 | 5000+ |

**結果**：語彙が爆発し、管理不可能になる。

---

### 課題3：コンセプトの爆発

コンセプトも爆発する。

**問題の例**：

```
蒸留塔
├── 直径
├── 高さ
├── 設計圧力
├── 設計温度
├── 材質
├── 耐食性
├── 耐圧性
├── 絶縁性
├── ...（プロパティが無限に増える）
```

**爆発の例**：

| コンセプトタイプ | 数 |
|----------------|-----|
| 基本コンセプト | 50 |
| プロパティ | 500+ |
| 関係 | 1000+ |

**結果**：コンセプトが爆発し、管理不可能になる。

---

## 解決策：不変のコンセプトを定義する

### 基本方針

**まずは、10程度の不変のコンセプトを定義する**。

### 不変のコンセプトの例

EPC Digital Threadでは、以下の不変のコンセプトを定義する：

#### 実務向けの10コンセプト（扱いやすい粒度）

| # | コンセプト | 説明 |
|---|-----------|------|
| 1 | **装置（Equipment）** | 物理的な装置・機器 |
| 2 | **プロセス（Process）** | 製造・加工のプロセス |
| 3 | **材料（Material）** | 使用される材料 |
| 4 | **条件（Condition）** | 設計・運転条件 |
| 5 | **機能（Function）** | 装置の機能 |
| 6 | **関係（Relationship）** | 装置間の関係 |
| 7 | **プロパティ（Property）** | 装置の特性 |
| 8 | **制約（Constraint）** | 設計・運転の制約 |
| 9 | **メトリクス（Metric）** | 計測値・指標 |
| 10 | **ドキュメント（Document）** | 設計書・図面 |

**注意**：この10コンセプトは、実務で扱いやすい粒度で再構成したものです。厳密なオントロジー設計ではありません。

#### 厳密な7大コンセプト（ミニマルコア）

オントロジー工学（BFO/IOF）の観点から、過不足なく不変な最小限のコンセプトは**7つ**です：

| # | 不変コンセプト | BFO / 形式オントロジー上の位置づけ | カバーするEPC領域 |
|---|--------------|--------------------------------|------------------|
| 1 | **実体（Material Entity）** | 独立継続体（物理的存在） | 機器・配管・計装品、サイト設備、材料、組織・担当者 |
| 2 | **情報成果物（Information Artifact）** | 依存継続体（記号・情報） | PFD/P&ID、データシート、設計基準、トラブル事例、承認申請データ |
| 3 | **性質・状態（Quality & State）** | 特定依存継続体（内在する属性） | 温度・圧力・流量、材質、コスト、ステータス（申請中/承認済/IFC） |
| 4 | **役割・機能（Role & Function）** | 実現可能継続体（文脈依存の責務） | 還流ポンプ（Duty）、予備機、一次承認者、主契約者 |
| 5 | **プロセス・事象（Process & Event）** | 生起体（時間軸上の変化・行為） | 基本設計（FEED）、サイジング、調達・工事、承認アクション、異常発生 |
| 6 | **規範・制約（Rule & Specification）** | 規範的情報体（評価・判断の基準） | 国際規格（ISO/ASME）、社内設計基準、認可ポリシー（PBAC） |
| 7 | **時空間・系統（Space-Time & System）** | 空間領域・時間領域・トポロジー | エリア、ユニット、プロセス系統（ライン）、プロジェクトフェーズ、有効期限 |

**注意**：「関係（Relation）」は概念（ノード）ではなく、エッジ（述語）です。オントロジーは「概念（ノード）」と「関係（エッジ）」の2階建てで構成されるため、「関係」をコンセプトのリストに含めるのはカテゴリーエラー（メタレベルの混在）になります。

#### 10コンセプトから7コンセプトへの削減

10コンセプトから7コンセプトへの削減は、以下の重複整理によるものです：

| 削減対象 | 削減理由 |
|---------|---------|
| **関係（Relation）** | 概念（ノード）ではなくエッジ（述語）。カテゴリーエラー |
| **事象・状態変化** | 「プロセス・活動」と「性質・状態」に統合可能 |
| **時間** | 「空間・系統」と合わせて「時空間（Space-Time）」として1つに |

#### 7コンセプトの利点

| 利点 | 説明 |
|------|------|
| **厳密性** | オントロジー工学（BFO/IOF）の観点で過不足ない |
| **純度** | 最も純度の高い上位概念 |
| **管理性** | 7つという数は人間の短期記憶（マジカルナンバー7±2）に収まる |
| **実装性** | DBのコアテーブル群やメタデータのファセット軸として管理しやすい |
| **拡張性** | 「関係（Relation）の定義集」を別枠で用意できる |

#### 10コンセプト vs 7コンセプト

| 項目 | 10コンセプト | 7コンセプト |
|------|-------------|------------|
| **粒度** | 実務で扱いやすい | 厳密なオントロジー設計 |
| **純度** | 中 | 高 |
| **管理性** | 中 | 高 |
| **実装性** | 中 | 高 |
| **用途** | 実務での利用 | システム設計の骨格 |

#### 推奨

| 用途 | 推奨 |
|------|------|
| **実務での利用** | 10コンセプト（扱いやすい粒度） |
| **システム設計の骨格** | 7コンセプト（厳密なオントロジー設計） |
| **関係の定義** | 別枠で「関係（Relation）の定義集」を用意 |

---

### 関係（述語）の基本セット

7つの不変コンセプト同士をつなぐ「関係（述語）」を定義する。

#### 関係の分類

関係は以下の3つのカテゴリに分類される：

| カテゴリ | 説明 | 例 |
|---------|------|-----|
| **構造関係** | 実体・情報成果物の構造的な関係 | partOf, hasComponent |
| **機能関係** | 役割・機能・プロセスの機能的な関係 | hasRole, performs, uses |
| **規範関係** | 規範・制約・時空間の規範的な関係 | specifiedBy, governedBy, locatedIn |

#### 基本セット（10関係）

| # | 関係（述語） | 説明 | 出典コンセプト | 宛先コンセプト |
|---|------------|------|--------------|--------------|
| 1 | **partOf** | 〜の一部である | 実体 | 実体 |
| 2 | **hasComponent** | 〜を含む | 実体 | 実体 |
| 3 | **hasRole** | 〜の役割を持つ | 実体 | 役割・機能 |
| 4 | **performs** | 〜を実行する | プロセス・事象 | 役割・機能 |
| 5 | **uses** | 〜を使用する | プロセス・事象 | 実体 |
| 6 | **produces** | 〜を生成する | プロセス・事象 | 実体 |
| 7 | **specifiedBy** | 〜で仕様指定される | 情報成果物 | 規範・制約 |
| 8 | **governedBy** | 〜で管理される | 実体 | 規範・制約 |
| 9 | **locatedIn** | 〜に位置する | 実体 | 時空間・系統 |
| 10 | **hasState** | 〜の状態を持つ | 実体 | 性質・状態 |

#### 関係の定義（YAML）

```yaml
# 関係（述語）の基本セット
relationships:
  # 構造関係
  - name: "partOf"
    description: "〜の一部である"
    source: "実体"
    target: "実体"
    category: "構造関係"
  
  - name: "hasComponent"
    description: "〜を含む"
    source: "実体"
    target: "実体"
    category: "構造関係"
  
  # 機能関係
  - name: "hasRole"
    description: "〜の役割を持つ"
    source: "実体"
    target: "役割・機能"
    category: "機能関係"
  
  - name: "performs"
    description: "〜を実行する"
    source: "プロセス・事象"
    target: "役割・機能"
    category: "機能関係"
  
  - name: "uses"
    description: "〜を使用する"
    source: "プロセス・事象"
    target: "実体"
    category: "機能関係"
  
  - name: "produces"
    description: "〜を生成する"
    source: "プロセス・事象"
    target: "実体"
    category: "機能関係"
  
  # 規範関係
  - name: "specifiedBy"
    description: "〜で仕様指定される"
    source: "情報成果物"
    target: "規範・制約"
    category: "規範関係"
  
  - name: "governedBy"
    description: "〜で管理される"
    source: "実体"
    target: "規範・制約"
    category: "規範関係"
  
  - name: "locatedIn"
    description: "〜に位置する"
    source: "実体"
    target: "時空間・系統"
    category: "規範関係"
  
  - name: "hasState"
    description: "〜の状態を持つ"
    source: "実体"
    target: "性質・状態"
    category: "規範関係"
```

#### 関係の利点

| 利点 | 説明 |
|------|------|
| **少数** | 10関係のみで7つのコンセプトを接続できる |
| **明確** | 各関係の出典と宛先が明確 |
| **拡張可能** | 必要に応じて関係を追加できる |
| **再利用可能** | 異なるドメインで再利用できる |

---

### オントロジーの管理フォーマット：YAML vs OKF

オントロジーを管理するフォーマットとして、YAMLとOKFのどちらを使用するか検討する。

#### YAML vs OKF の比較

| 項目 | YAML | OKF |
|------|------|-----|
| **可読性** | 高い | 高い |
| **記述の容易さ** | 容易 | やや複雑 |
| **意味の表現力** | 低い | 高い |
| **知識管理** | 限定的 | 最適 |
| **標準化** | 汎用 | 知識管理特化 |
| **ツールサポート** | 广泛 | OKF固有 |
| **拡張性** | 中 | 高 |
| **セマンティックレイヤー** | 不向き | 向き |

#### 推奨：OKFで管理

EPC Digital Threadのオントロジーは、**OKFで管理することを推奨**する。

**理由**：

1. **知識管理に特化**
   - OKFは知識管理のために設計されたフォーマット
   - オントロジーは知識の骨格

2. **意味の表現力**
   - YAMLは構造のみを表現
   - OKFは意味（セマンティクス）も表現

3. **セマンティックレイヤーとの統合**
   - OKFはセマンティックレイヤーと統合しやすい
   - YAMLは別途マッピングが必要

4. **標準化**
   - OKFは知識管理の標準フォーマット
   - YAMLは汎用フォーマット

#### YAMLとOKFの使い分け

| 用途 | 推奨フォーマット |
|------|----------------|
| **オントロジーの定義** | OKF |
| **実際のEPCデータのマッピング** | OKF |
| **一時的なプロトタイピング** | YAML |
| **設定ファイル** | YAML |
| **セマンティックレイヤーとの統合** | OKF |
| **知識グラフとの統合** | OKF |

#### OKFでの表現例

**7つの不変コンセプト（OKF）**：

```yaml
# OKF形式
okf:
  version: "1.0"
  type: "ontology"
  
  concepts:
    - id: "material-entity"
      name: "実体"
      description: "物理的な存在"
      bfo_position: "独立継続体"
      epc_coverage:
        - "機器・配管・計装品"
        - "サイト設備"
        - "材料"
        - "組織・担当者"
    
    - id: "information-artifact"
      name: "情報成果物"
      description: "記号・情報"
      bfo_position: "依存継続体"
      epc_coverage:
        - "PFD/P&ID"
        - "データシート"
        - "設計基準"
        - "トラブル事例"
        - "承認申請データ"
    
    # ...（7つまで）
  
  relationships:
    - id: "part-of"
      name: "partOf"
      description: "〜の一部である"
      source: "material-entity"
      target: "material-entity"
      category: "構造関係"
    
    - id: "has-role"
      name: "hasRole"
      description: "〜の役割を持つ"
      source: "material-entity"
      target: "role-function"
      category: "機能関係"
    
    # ...（10関係まで）
```

**実際のEPCデータのマッピング（OKF）**：

```yaml
# OKF形式
okf:
  version: "1.0"
  type: "data-mapping"
  
  mappings:
    - id: "pump-p-101"
      name: "還流ポンプ P-101"
      type: "equipment"
      
      material_entity:
        type: "ポンプ"
        manufacturer: "株式会社〇〇"
        model: "P-101"
        serial_number: "SN-001"
      
      information_artifact:
        datasheet: "P-101-DS-001.pdf"
        pid: "P-101-PID-001.pdf"
        maintenance_manual: "P-101-MM-001.pdf"
      
      quality_state:
        diameter: "100mm"
        design_pressure: "1.0 MPa"
        material: "SUS316"
        status: "運転中"
      
      role_function:
        role: "還流"
        function: "流体の循環"
        duty: "主ポンプ"
      
      process_event:
        process: "流体循環"
        event: "正常運転"
      
      rule_specification:
        specification: "JIS B 8401"
        standard: "社内設計基準"
      
      space_time_system:
        area: "エリアA"
        unit: "ユニット1"
        system: "還流系統"
```

#### 結論

**EPC Digital Threadのオントロジーは、OKFで管理することを推奨する。**

理由：
1. 知識管理に特化している
2. 意味の表現力が高い
3. セマンティックレイヤーと統合しやすい
4. 標準化されている

YAMLはプロトタイピングや設定ファイルに使用し、OKFは正式なオントロジー管理に使用するのが最適である。

---

### 実際のEPCデータのマッピング例

7つの不変コンセプトに実際のEPCデータをマッピングした具体例を示す。

#### 例1：機器（ポンプ）

```yaml
# 機器（ポンプ）のマッピング例
equipment:
  name: "還流ポンプ P-101"
  
  # 1. 実体（Material Entity）
  material_entity:
    type: "ポンプ"
    manufacturer: "株式会社〇〇"
    model: "P-101"
    serial_number: "SN-001"
  
  # 2. 情報成果物（Information Artifact）
  information_artifact:
    datasheet: "P-101-DS-001.pdf"
    pid: "P-101-PID-001.pdf"
    maintenance_manual: "P-101-MM-001.pdf"
  
  # 3. 性質・状態（Quality & State）
  quality_state:
    diameter: "100mm"
    design_pressure: "1.0 MPa"
    material: "SUS316"
    status: "運転中"
  
  # 4. 役割・機能（Role & Function）
  role_function:
    role: "還流"
    function: "流体の循環"
    duty: "主ポンプ"
  
  # 5. プロセス・事象（Process & Event）
  process_event:
    process: "流体循環"
    event: "正常運転"
  
  # 6. 規範・制約（Rule & Specification）
  rule_specification:
    specification: "JIS B 8401"
    standard: "社内設計基準"
  
  # 7. 時空間・系統（Space-Time & System）
  space_time_system:
    area: "エリアA"
    unit: "ユニット1"
    system: "還流系統"
```

#### 例2：トラブル事例

```yaml
# トラブル事例のマッピング例
troubleshooting:
  name: "ポンプ異常振動"
  
  # 1. 実体（Material Entity）
  material_entity:
    equipment: "還流ポンプ P-101"
    component: "ベアリング"
  
  # 2. 情報成果物（Information Artifact）
  information_artifact:
    report: "TR-2024-001.pdf"
    analysis: "振動解析結果.pdf"
  
  # 3. 性質・状態（Quality & State）
  quality_state:
    vibration: "5.0 mm/s"
    temperature: "80°C"
    status: "異常"
  
  # 4. 役割・機能（Role & Function）
  role_function:
    role: "維持管理"
    function: "点検"
  
  # 5. プロセス・事象（Process & Event）
  process_event:
    process: "点検"
    event: "異常検知"
  
  # 6. 規範・制約（Rule & Specification）
  rule_specification:
    specification: "JIS B 8401"
    standard: "振動規格"
  
  # 7. 時空間・系統（Space-Time & System）
  space_time_system:
    area: "エリアA"
    unit: "ユニット1"
    system: "還流系統"
    time: "2024-01-15 10:00"
```

#### 例3：承認フロー

```yaml
# 承認フローのマッピング例
approval:
  name: "設計承認"
  
  # 1. 実体（Material Entity）
  material_entity:
    approver: "技術部部長"
    reviewer: "設計課長"
  
  # 2. 情報成果物（Information Artifact）
  information_artifact:
    document: "設計書.pdf"
    application: "承認申請書.pdf"
  
  # 3. 性質・状態（Quality & State）
  quality_state:
    status: "承認済"
    date: "2024-01-15"
  
  # 4. 役割・機能（Role & Function）
  role_function:
    role: "承認者"
    function: "設計承認"
  
  # 5. プロセス・事象（Process & Event）
  process_event:
    process: "承認プロセス"
    event: "承認アクション"
  
  # 6. 規範・制約（Rule & Specification）
  rule_specification:
    specification: "社内承認規程"
    standard: "ISO 9001"
  
  # 7. 時空間・系統（Space-Time & System）
  space_time_system:
    area: "技術部"
    unit: "設計課"
    system: "承認システム"
    time: "2024-01-15 14:00"
```

#### マッピングの利点

| 利点 | 説明 |
|------|------|
| **統一性** | 異なる種類のデータも同じ7つのコンセプトで表現できる |
| **比較可能性** | 異なるデータを同じ軸で比較できる |
| **検索性** | 7つのコンセプトで検索できる |
| **拡張性** | 必要に応じて新しいデータを追加できる |

### 不変のコンセプトの特徴

| 特徴 | 説明 |
|------|------|
| **不変** | 時間的に変化しない |
| **抽象的** | 具体的な実例に依存しない |
| **再利用可能** | 異なるドメインで再利用できる |
| **少数** | 10程度に抑える |

---

## 合成語の扱い：ファセット分類

### 基本方針

**合成語は語彙登録しないで、ファセット分類を行う**。

### 問題の例

```
合成語：「連続減圧蒸留塔」
```

**従来のアプローチ（語彙登録）**：

```yaml
# 語彙登録（爆発する）
vocabulary:
  - "蒸留塔"
  - "常圧蒸留塔"
  - "減圧蒸留塔"
  - "加圧蒸留塔"
  - "連続蒸留塔"
  - "連続減圧蒸留塔"
  - "連続加圧蒸留塔"
  - ...（合成語が無限に増える）
```

**新しいアプローチ（ファセット分類）**：

```yaml
# ファセット分類（爆発しない）
concept: "蒸留塔"
facets:
  operation: "連続"  # 運転方法
  pressure: "減圧"   # 圧力条件
  type: "蒸留"       # 分離方法
```

### ファセット分類の利点

| 利点 | 説明 |
|------|------|
| **爆発しない** | ファセットの値の組み合わせで表現 |
| **柔軟** | 新しいファセットを追加しやすい |
| **検索が容易** | ファセットで多次元検索 |
| **管理が容易** | ファセットの値を管理 |

### ファセット分類の例

```yaml
# ファセットの定義
facets:
  operation:
    values: ["連続", "バッチ", "半連続"]
  pressure:
    values: ["常圧", "減圧", "加圧"]
  type:
    values: ["蒸留", "吸収", "抽出"]
  material:
    values: ["炭素鋼", "ステンレス鋼", "チタン"]
  condition:
    values: ["高温", "低温", "高圧", "腐食性"]
```

```yaml
# ファセット分類の例
concept: "連続減圧蒸留塔"
facets:
  operation: "連続"
  pressure: "減圧"
  type: "蒸留"
  material: "ステンレス鋼"
  condition: "高温"
```

---

## 段階的なアプローチの修正

### 修正前の推奨

| Phase | 内容 |
|-------|------|
| **Phase 1** | Taxonomyで基本的な分類を構築 |
| **Phase 2** | オントロジーで概念と関係を定義 |
| **Phase 3** | 知識グラフで知識ベースを構築 |
| **Phase 4** | セマンティックレイヤーでビジネスユーザー向けに抽象化 |

### 修正後の推奨

| Phase | 内容 |
|-------|------|
| **Phase 1** | **不変のコンセプトを定義（10程度）** |
| **Phase 2** | ファセット分類を定義 |
| **Phase 3** | Taxonomyで基本的な分類を構築 |
| **Phase 4** | オントロジーで概念と関係を定義 |
| **Phase 5** | 知識グラフで知識ベースを構築 |
| **Phase 6** | セマンティックレイヤーでビジネスユーザー向けに抽象化 |

### 修正の理由

| 理由 | 説明 |
|------|------|
| **爆発問題の回避** | 不変のコンセプトを先に定義 |
| **スケーラビリティ** | ファセット分類で爆発を回避 |
| **段階的な構築** | 単純から複雑へ |
| **管理の容易さ** | 少数のコンセプトで管理可能 |

---

## 実装のベストプラクティス

### 1. 不変のコンセプトの定義

```yaml
# 不変のコンセプトの定義
invariant_concepts:
  - name: "装置"
    description: "物理的な装置・機器"
    examples: ["蒸留塔", "ポンプ", "コンプレッサー"]
  
  - name: "プロセス"
    description: "製造・加工のプロセス"
    examples: ["蒸留", "吸収", "抽出"]
  
  - name: "材料"
    description: "使用される材料"
    examples: ["炭素鋼", "ステンレス鋼", "チタン"]
  
  # ...（10程度まで）
```

### 2. ファセット分類の定義

```yaml
# ファセット分類の定義
facets:
  operation:
    description: "運転方法"
    values: ["連続", "バッチ", "半連続"]
  
  pressure:
    description: "圧力条件"
    values: ["常圧", "減圧", "加圧"]
  
  type:
    description: "分離方法"
    values: ["蒸留", "吸収", "抽出"]
  
  material:
    description: "材質"
    values: ["炭素鋼", "ステンレス鋼", "チタン"]
  
  condition:
    description: "設計条件"
    values: ["高温", "低温", "高圧", "腐食性"]
```

### 3. 合成語の扱い

```yaml
# 合成語の扱い（ファセット分類）
concept: "連続減圧蒸留塔"
facets:
  operation: "連続"
  pressure: "減圧"
  type: "蒸留"
```

### 4. 検索の実装

```python
# ファセット分類での検索
def search_concepts(operation=None, pressure=None, type=None):
    results = []
    for concept in concepts:
        if operation and concept.facets.operation != operation:
            continue
        if pressure and concept.facets.pressure != pressure:
            continue
        if type and concept.facets.type != type:
            continue
        results.append(concept)
    return results

# 例：「連続減圧蒸留塔」を検索
results = search_concepts(operation="連続", pressure="減圧", type="蒸留")
```

---

## まとめ（修正版）

| 項目 | 内容 |
|------|------|
| **Taxonomy** | 階層的な分類体系。is-a関係のみ |
| **オントロジー** | 概念と関係の形式化。多様な関係を表現 |
| **知識グラフ** | エンティティと関係のグラフ構造。大規模対応 |
| **セマンティックレイヤー** | データの意味の抽象化。ビジネスユーザー向け |
| **関係** | Taxonomy → オントロジー → 知識グラフ → セマンティックレイヤー |
| **現実世界での課題** | 分類の爆発、語彙の爆発、コンセプトの爆発 |
| **解決策** | 不変のコンセプトを定義（10程度）+ ファセット分類 |
| **EPC Digital Threadでの推奨** | 段階的なアプローチ（不変のコンセプト → ファセット分類 → Taxonomy → オントロジー → 知識グラフ → セマンティックレイヤー） |

---

## 関連ドキュメント

- [ファセットとオントロジー](facets-and-ontology.md) - ファセット分類とオントロジーの関係
- [三層アーキテクチャ](../architecture/three-layer.md) - 三層アーキテクチャの基礎
- [EPC Digital Thread](../index.md) - EPC Digital Threadの全体像