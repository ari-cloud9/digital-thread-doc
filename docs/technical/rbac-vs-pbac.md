# RBAC vs PBAC

## 位置づけ

| 項目 | 内容 |
|------|------|
| **技術カテゴリ** | アクセス制御・認可パターン |
| **使用箇所** | Layer 2/3 のアクセス制御 |
| **関連ドキュメント** | [ガバナンス](../governance/distributed-management.md), [承認プロセス](../governance/approval-workflow.md), [EPC Digital Thread](../index.md) |

![rbac vs pbac](../images/rbac-vs-pbac.jpg)

## 概念：RBACとPBACとは何か

**RBAC（Role-Based Access Control）** と **PBAC（Policy-Based Access Control）** は、**アクセス制御（Access Control）** の2つのパターンである。

### RBAC（Role-Based Access Control）

**RBAC**は、**ロール（役割）**に基づいてアクセスを制御するパターンである。

| 項目 | 内容 |
|------|------|
| **制御の基準** | ロール（役割） |
| **ユーザーの割り当て** | ユーザーにロールを割り当て |
| **権限の定義** | ロールに権限を定義 |
| **例え** | 会社の組織図 - 各職位に特定の権限 |

#### 例えて言うと

RBACは、**会社の組織図**のようなものだとイメージできる。

| 会社の組織図 | RBAC |
|--------------|------|
| 部長、課長、主任、一般社員などのロール | 管理者、編集者、閲覧者などのロール |
| 各職位に特定の権限 | 各ロールに特定の権限 |
| 職位が変われば権限も変わる | ロールが変われば権限も変わる |

### PBAC（Policy-Based Access Control）

**PBAC**は、**ポリシー（規則）**に基づいてアクセスを制御するパターンである。

| 項目 | 内容 |
|------|------|
| **制御の基準** | ポリシー（規則） |
| **ユーザーの割り当て** | ポリシーに条件を定義 |
| **権限の定義** | ポリシーが条件を満たせば権限を付与 |
| **例え** | 一連の規則 - 「Xなら、Yを許可する」 |

#### 例えて言うと

PBACは、**一連の規則**のようなものだとイメージできる。

| 規則 | PBAC |
|------|------|
| 「雨なら、傘を持つ」 | 「時間内なら、編集を許可する」 |
| 「会員なら、割引を受ける」 | 「承認者なら、承認を許可する」 |
| 条件を満たせば実行 | 条件を満たせばアクセスを許可 |

## 成り立ち：なぜこれらのパターンが必要だったか

### アクセス制御の課題

分散システムやマイクロサービスでは、**誰が何にアクセスできるか**を制御する必要がある：

| 課題 | 説明 |
|------|------|
| **アクセス制御** | 誰がどのリソースにアクセスできるか |
| **権限管理** | 権限をどのように管理するか |
| **監査** | アクセス履歴をどのように監査するか |
| **動的な条件** | 時間や場所などの動的な条件でアクセスを制御するか |

### RBACの登場

**RBAC**は、ロールベースでアクセスを制御することで、これらの課題を解決する：

| 課題 | RBACによる解決 |
|------|---------------|
| **アクセス制御** | ロールに基づいてアクセスを制御 |
| **権限管理** | ロールに権限を定義。ユーザーにはロールを割り当て |
| **監査** | ロールの割り当てを監査 |
| **動的な条件** | 対応していない（静的な制御） |

### PBACの登場

**PBAC**は、ポリシーベースでアクセスを制御することで、より柔軟な制御を実現する：

| 課題 | PBACによる解決 |
|------|---------------|
| **アクセス制御** | ポリシーに基づいてアクセスを制御 |
| **権限管理** | ポリシーに条件を定義。条件を満たせば権限を付与 |
| **監査** | ポリシーの評価を監査 |
| **動的な条件** | 時間、場所、状態などの動的な条件で制御 |

## 狙い：それぞれのパターンで何を実現するのか

### RBACの狙い

| 狙い | 説明 |
|------|------|
| **簡単なアクセス制御** | ロールベースで簡単にアクセスを制御 |
| **管理が容易** | ロールの割り当てで権限を管理 |
| **理解が容易** | 組織構造に基づいて理解しやすい |
| **監査が容易** | ロールの割り当てを監査 |

### PBACの狙い

| 狙い | 説明 |
|------|------|
| **柔軟なアクセス制御** | ポリシーで柔軟にアクセスを制御 |
| **動的な条件** | 時間、場所、状態などの動的な条件で制御 |
| **複雑なシナリオ** | 複雑なアクセス制御シナリオに対応 |
| **コンテキスト認識** | リクエストのコンテキストを考慮 |

## 具体例：EPC Digital Threadでの使用

### RBACの例

**ロールベースのアクセス制御**：

| ロール | 権限 |
|--------|------|
| **管理者** | 全リソースの読み書き、ユーザー管理 |
| **編集者** | 設計データの読み書き、レビュー |
| **閲覧者** | 設計データの読み取りのみ |
| **承認者** | 設計データの読み取り、承認 |

#### 例

| ユーザー | ロール | 権限 |
|---------|--------|------|
| 田中 | 管理者 | 全リソースの読み書き |
| 佐藤 | 編集者 | 設計データの読み書き |
| 鈴木 | 閲覧者 | 設計データの読み取りのみ |

### PBACの例

**ポリシーベースのアクセス制御**：

```yaml
# ポリシーの例
policies:
  - name: "勤務時間中の編集許可"
    condition:
      time: "09:00-18:00"
      day: "weekday"
    action: "allow"
    resource: "design-data"
    permission: "write"
  
  - name: "承認者による承認"
    condition:
      role: "approver"
      status: "pending-review"
    action: "allow"
    resource: "design-data"
    permission: "approve"
  
  - name: "プロジェクトメンバーのみアクセス"
    condition:
      project_member: true
    action: "allow"
    resource: "design-data"
    permission: "read"
```

#### 例

| リクエスト | 条件 | 結果 |
|----------|------|------|
| 田中が10時に編集 | 勤務時間中 | 許可 |
| 田中が22時に編集 | 勤務時間外 | 拒否 |
| 佐藤が承認 | 承認者ではない | 拒否 |
| 鈴木が読み取り | プロジェクトメンバー | 許可 |

### 詳細な例：組織役割とプロジェクト役割の組み合わせ制御

#### 要件

EPC Digital Threadでは、**組織役割**と**プロジェクト参加役割**を組み合わせて、細かくアクセスを制御したいという要求がある。

**例：**
- 田中さんは組織では「チェッカー」だが、プロジェクトAでは「プロセスユニット1のみチェッカー権限」
- プロセスユニット2以降の装置は「Read Only」

#### RBACでの限界

RBACでは、この要求を表現するのが困難：

| ロール | 権限 |
|--------|------|
| **チェッカー** | 全リソースの読み取り、承認 |
| **編集者** | 設計データの読み書き |
| **閲覧者** | 設計データの読み取りのみ |

**問題点：**
- 「プロセスユニット1のみチェッカー権限」という条件を表現できない
- 「他の装置はRead Only」という条件を表現できない
- プロジェクトごとに異なる権限を設定できない

#### PBACでの解決

PBACでは、この要求を柔軟に表現できる：

```rego
package epc.access

default allow = false

# プロセスユニット1のチェッカー権限
allow {
    input.user == "tanaka"
    input.project == "project-a"
    input.process_unit == "pu-1"
    input.action == "check"
}

# プロセスユニット1の編集権限
allow {
    input.user == "tanaka"
    input.project == "project-a"
    input.process_unit == "pu-1"
    input.action == "edit"
}

# その他のプロセスユニットはRead Only
allow {
    input.user == "tanaka"
    input.project == "project-a"
    input.process_unit != "pu-1"
    input.action == "read"
}
```

#### ポリシーの定義（YAML）

```yaml
# プロジェクトAのポリシー
project-policies:
  - name: "田中さんのプロセスユニット1チェッカー権限"
    condition:
      user: "tanaka"
      project: "project-a"
      process_unit: "pu-1"
    action: "allow"
    permission: "check"
  
  - name: "田中さんのプロセスユニット1編集権限"
    condition:
      user: "tanaka"
      project: "project-a"
      process_unit: "pu-1"
    action: "allow"
    permission: "edit"
  
  - name: "田中さんのその他のプロセスユニットRead Only"
    condition:
      user: "tanaka"
      project: "project-a"
      process_unit: "pu-2"
    action: "allow"
    permission: "read"
  
  - name: "田中さんのその他のプロセスユニット編集拒否"
    condition:
      user: "tanaka"
      project: "project-a"
      process_unit: "pu-2"
    action: "deny"
    permission: "edit"
```

#### 結果

| ユーザー | プロジェクト | プロセスユニット | 操作 | 結果 |
|---------|------------|----------------|------|------|
| 田中 | project-a | pu-1 | check | 許可 |
| 田中 | project-a | pu-1 | edit | 許可 |
| 田中 | project-a | pu-2 | read | 許可 |
| 田中 | project-a | pu-2 | edit | 拒否 |
| 田中 | project-a | pu-2 | check | 拒否 |
| 佐藤 | project-a | pu-1 | read | 許可 |
| 佐藤 | project-a | pu-1 | edit | 拒否 |

#### この例から分かること

| 項目 | RBAC | PBAC |
|------|------|------|
| **組織役割とプロジェクト役割の組み合わせ** | 困難 | 容易 |
| **プロセスユニット単位の制御** | 困難 | 容易 |
| **プロジェクトごとの異なる権限** | 困難 | 容易 |
| **動的な条件** | 非対応 | 対応 |
| **複雑なシナリオ** | 非対応 | 対応 |

## 比較表

| 項目 | RBAC | PBAC |
|------|------|------|
| **制御の基準** | ロール（役割） | ポリシー（規則） |
| **柔軟性** | 低い | 高い |
| **管理の容易さ** | 容易 | 困難 |
| **理解の容易さ** | 容易 | 困難 |
| **動的な条件** | 非対応 | 対応 |
| **複雑なシナリオ** | 非対応 | 対応 |
| **監査の容易さ** | 容易 | 困難 |
| **学習コスト** | 低い | 高い |
| **適用的なケース** | 簡単なアクセス制御 | 複雑なアクセス制御 |

## どちらを使うべきか

### RBACが適しているケース

| ケース | 理由 |
|--------|------|
| **簡単なアクセス制御** | ロールベースで十分 |
| **管理が重要** | 簡単な管理が必要 |
| **理解が重要** | 簡単な理解が必要 |
| **静的な条件** | 時間や場所などの動的な条件が不要 |
| **チームが小規模** | 学習コストが低い |

### PBACが適しているケース

| ケース | 理由 |
|--------|------|
| **複雑なアクセス制御** | ポリシーで柔軟な制御が必要 |
| **動的な条件** | 時間、場所、状態などの動的な条件が必要 |
| **コンテキスト認識** | リクエストのコンテキストを考慮 |
| **複雑なシナリオ** | 複雑なアクセス制御シナリオ |
| **チームが大規模** | 柔軟な制御が必要 |

## EPC Digital Threadでの推奨

EPC Digital Threadでは、**ハイブリッドアプローチ**を推奨する：

| パターン | 使用箇所 |
|---------|---------|
| **RBAC** | 基本的なロールベースのアクセス制御 |
| **PBAC** | 動的な条件でのアクセス制御（時間、状態、プロジェクトメンバー） |

### 理由

| 理由 | 説明 |
|------|------|
| **簡単なアクセス制御** | 基本的なアクセス制御はRBACで十分 |
| **動的な条件** | 時間や状態などの動的な条件はPBACが必要 |
| **柔軟性** | 両方のパターンを組み合わせることで、柔軟性と管理の容易性の両立 |

## 実装の例

### RBACの実装

```yaml
# ロールの定義
roles:
  - name: "admin"
    permissions:
      - "read:*"
      - "write:*"
      - "delete:*"
  
  - name: "editor"
    permissions:
      - "read:design-data"
      - "write:design-data"
      - "review:design-data"
  
  - name: "viewer"
    permissions:
      - "read:design-data"

# ユーザーへのロール割り当て
users:
  - name: "tanaka"
    roles:
      - "admin"
  
  - name: "sato"
    roles:
      - "editor"
  
  - name: "suzuki"
    roles:
      - "viewer"
```

### PBACの実装

```yaml
# ポリシーの定義
policies:
  - name: "勤務時間中の編集許可"
    effect: "allow"
    condition:
      time:
        after: "09:00"
        before: "18:00"
      day:
        in: ["monday", "tuesday", "wednesday", "thursday", "friday"]
    action:
      - "write:design-data"
  
  - name: "承認者による承認"
    effect: "allow"
    condition:
      role: "approver"
      resource_status: "pending-review"
    action:
      - "approve:design-data"
  
  - name: "プロジェクトメンバーのみアクセス"
    effect: "allow"
    condition:
      project_member: true
    action:
      - "read:design-data"
```

## まとめ

| 項目 | 内容 |
|------|------|
| **RBAC** | ロール（役割）に基づいてアクセスを制御 |
| **PBAC** | ポリシー（規則）に基づいてアクセスを制御 |
| **比較** | 簡単さ vs 柔軟性、管理の容易さ vs 動的な条件 |
| **適用的なケース** | RBAC：簡単なアクセス制御、PBAC：複雑なアクセス制御 |
| **EPC Digital Threadでの推奨** | ハイブリッドアプローチ（両方のパターンを組み合わせる） |

## 関連ドキュメント

- [ガバナンス](../governance/distributed-management.md) - 分散管理と協調
- [承認プロセス](../governance/approval-workflow.md) - 承認プロセス
- [EPC Digital Thread](../index.md) - EPC Digital Threadの全体像