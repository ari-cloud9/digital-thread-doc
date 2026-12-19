# OPAとREGOによるPBAC

## 位置づけ

| 項目 | 内容 |
|------|------|
| **技術カテゴリ** | アクセス制御・認可パターン |
| **使用箇所** | Layer 2/3 のアクセス制御 |
| **関連ドキュメント** | [RBAC vs PBAC](rbac-vs-pbac.md), [ガバナンス](../governance/distributed-management.md), [EPC Digital Thread](../index.md) |

## 概念：OPAとREGOとは何か

### Open Policy Agent（OPA）

**OPA**は、**汎用ポリシーエンジン**である。

| 項目 | 内容 |
|------|------|
| **開発元** | CNCF（Cloud Native Computing Foundation） |
| **用途** | 認可、アクセス制御、admission control、ビジネスルール |
| **特徴** | 軽量、分散対応、クラウドネイティブ |
| **統合** | Kubernetes、Envoy、API Gateway、マイクロサービス |

#### 例えて言うと

OPAは、**ポリシーの頭脳**のようなものだとイメージできる。

| 例え | 説明 |
|------|------|
| **裁判所** | 法律（ポリシー）に基づいて判断 |
| **審査官** | 条件を満たせば許可、満たせば拒否 |
| **ルールエンジン** | 規則に従って自動的に判断 |

### REGO（Rego）

**REGO**は、**OPAのポリシー言語**である。

| 項目 | 内容 |
|------|------|
| **言語タイプ** | 宣言的、関数型 |
| **特徴** | 構造化データに対応、読みやすい |
| **用途** | アクセス制御ポリシー、ビジネスルール |
| **実行環境** | OPA |

#### 例えて言うと

REGOは、**法律の条文**のようなものだとイメージできる。

| 例え | 説明 |
|------|------|
| **法律の条文** | 「〜の場合は、〜を許可する」 |
| **規則** | 条件と結果を明確に定義 |
| **宣言的** | 「何をするか」を定義し、「どのようにするか」はOPAが処理 |

## 「PBACは難しい」と言われる理由

### よくある懸念

| 懸念 | 説明 |
|------|------|
| **学習コスト** | REGOの学習曲線が急 |
| **ポリシー管理** | ポリシーが増えると管理が複雑 |
| **デバッグ** | ポリシーのデバッグが難しい |
| **パフォーマンス** | ポリシー評価のパフォーマンス懸念 |
| **既存システムとの統合** | 既存のRBACシステムからの移行 |

### なぜ「難しい」と言われるのか

| 理由 | 説明 |
|------|------|
| **新しいパラダイム** | RBACからPBACへのパラダイムシフト |
| **宣言的プログラミング** | 命令型から宣言型への移行 |
| **ポリシーの複雑さ** | ポリシーが複雑になる可能性がある |
| **ツールチェーン** | OPA/REGOのツールチェーンが未熟 |

## PBACを採用する根拠

### 1. 柔軟性

| 項目 | RBAC | PBAC（OPA） |
|------|------|-------------|
| **動的な条件** | 非対応 | 対応（時間、場所、状態） |
| **コンテキスト認識** | 非対応 | 対応（リクエストのコンテキスト） |
| **複雑なシナリオ** | 非対応 | 対応 |
| **ビジネスルール** | 限定的 | 柔軟に対応 |

### 2. 保守性

| 項目 | RBAC | PBAC（OPA） |
|------|------|-------------|
| **ポリシーの分離** | ロールに埋め込み | ポリシーとして分離 |
| **テスト** | 困難 | 容易（REGOテスト） |
| **バージョン管理** | 困難 | 容易（Git管理） |
| **監査** | 困難 | 容易（ポリシー評価のログ） |

### 3. スケーラビリティ

| 項目 | RBAC | PBAC（OPA） |
|------|------|-------------|
| **分散システム** | 限定的 | 対応（OPAの分散実行） |
| **マイクロサービス** | 限定的 | 対応（OPAの統合） |
| **クラウドネイティブ** | 限定的 | 対応（Kubernetes、Envoy） |

### 4. 将来性

| 項目 | RBAC | PBAC（OPA） |
|------|------|-------------|
| **業界トレンド** | 成熟 | 成長中 |
| **コミュニティ** | 成熟 | 活発（CNCF） |
| **統合** | 限定的 | 豊富（Kubernetes、Envoy、API Gateway） |
| **拡張性** | 限定的 | 高い |

### 5. AIアシストの活用

| 項目 | 内容 |
|------|------|
| **REGOコード生成** | 自然言語からREGOコードを生成 |
| **ポリシーレビュー** | セキュリティリスクの検出 |
| **デバッグ** | エラーの解析と修正提案 |
| **テストケース生成** | ポリシーのテストコード生成 |
| **ドキュメント生成** | ポリシーの説明とドキュメント生成 |

## OPAのアーキテクチャ

### 基本的な構成

```mermaid
graph TB
    subgraph App["Application"]
        A["EPC Digital Thread<br/>マイクロサービス"]
    end
    
    subgraph OPA["OPA (Policy Engine)"]
        subgraph Policies["REGO Policies"]
            P1["access.rego"]
            P2["approval.rego"]
            P3["governance.rego"]
        end
        
        subgraph DataStore["Data Store"]
            D1["Users, Roles, Permissions"]
            D2["Project Members"]
            D3["Resource Status"]
        end
    end
    
    subgraph Decision["Decision"]
        DEC["Allow / Deny"]
    end
    
    A -->|"Policy Query"| OPA
    OPA -->|"Policy Decision"| DEC
    
    style App fill:#e1f5ff
    style OPA fill:#fff3e0
    style Policies fill:#f3e5f5
    style DataStore fill:#e8f5e9
    style Decision fill:#ffebee
```

### 統合パターン

| パターン | 説明 | 使用例 |
|---------|------|--------|
| **Sidecar** | OPAをSidecarとしてデプロイ | Kubernetes |
| **Library** | OPAをライブラリとして組み込み | マイクロサービス |
| **Centralized** | OPAを中央集権的にデプロイ | API Gateway |
| **Envoy Filter** | Envoyのフィルタとして統合 | サービスメッシュ |

## REGOの基本的な構文

### 基本的な構造

```rego
package example.access

# 入力データ
default allow = false

allow {
    input.user == "tanaka"
    input.action == "read"
    input.resource == "design-data"
}

allow {
    input.user == "sato"
    input.action == "write"
    input.resource == "design-data"
}
```

### 条件式

```rego
# 時間の条件
allow {
    time.now_ns() > start_time
    time.now_ns() < end_time
}

# 役割の条件
allow {
    input.role == "admin"
}

# プロジェクトメンバーの条件
allow {
    input.user in data.project_members
}

# 状態の条件
allow {
    input.resource_status == "approved"
}
```

### 関数

```rego
# 関数の定義
is_admin(user) {
    user in data.admins
}

is_project_member(user, project) {
    user in data.project_members[project]
}

# 関数の使用
allow {
    is_admin(input.user)
}
```

## EPC Digital ThreadでのREGOポリシー例

### 1. 基本的なアクセス制御

```rego
package epc.access

default allow = false

# 管理者は全リソースにアクセス可能
allow {
    input.user in data.admins
}

# プロジェクトメンバーはプロジェクトのリソースにアクセス可能
allow {
    is_project_member(input.user, input.project)
}

# プロジェクトメンバーの判定
is_project_member(user, project) {
    user in data.project_members[project]
}
```

### 2. 設計レビューの承認制御

```rego
package epc.approval

default allow = false

# 承認者は承認可能
allow {
    input.user in data.approvers
    input.action == "approve"
    input.resource_status == "pending-review"
}

# 承認者は却下可能
allow {
    input.user in data.approvers
    input.action == "reject"
    input.resource_status == "pending-review"
}

# 作成者は自分のリソースを編集可能
allow {
    input.user == input.resource_owner
    input.action == "edit"
    input.resource_status != "approved"
}
```

### 3. 時間ベースのアクセス制御

```rego
package epc.time_based

default allow = false

# 工作时间中の編集許可
allow {
    input.action == "edit"
    is_working_hours()
}

# 工作时间の判定
is_working_hours() {
    time.clock([hour, minute, second])
    hour >= 9
    hour < 18
    is_weekday()
}

# 平日の判定
is_weekday() {
    time.now_ns() // 平日の判定ロジック
}
```

### 4. ガバナンスルールの実行

```rego
package epc.governance

default allow = false

# 分散管理ルールの実行
allow {
    input.action == "create"
    input.user in data.department_members[input.department]
}

# 部門間の競合解決
allow {
    input.action == "resolve-conflict"
    input.user in data.arbitrators
}

# 変更管理ルールの実行
allow {
    input.action == "change"
    input.change_type in data.allowed_change_types
    input.user in data.change_managers
}
```

## OPAの統合方法

### 1. API Gatewayとの統合

```yaml
# Envoy設定の例
http_filters:
- name: envoy.filters.http.ext_authz
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
    grpc_service:
      envoy_grpc:
        cluster_name: opa
    transport_api_version: V3
```

### 2. Kubernetesとの統合

```yaml
# OPAのSidecarコンテナ
apiVersion: apps/v1
kind: Deployment
metadata:
  name: epc-digital-thread
spec:
  template:
    spec:
      containers:
      - name: app
        image: epc-digital-thread:latest
      - name: opa
        image: openpolicyagent/opa:latest
        args:
        - "run"
        - "--server"
        - "--set=log-level=debug"
        - "/policy/policy.rego"
        volumeMounts:
        - name: policy
          mountPath: /policy
      volumes:
      - name: policy
        configMap:
          name: opa-policy
```

### 3. マイクロサービスとの統合

```python
# Python example
import requests

def check_access(user, action, resource):
    """OPAにアクセス制御の判断を依頼"""
    input_data = {
        "user": user,
        "action": action,
        "resource": resource
    }
    
    response = requests.post(
        "http://opa:8181/v1/data/epc/access/allow",
        json={"input": input_data}
    )
    
    return response.json().get("result", False)

# 使用例
if check_access("tanaka", "read", "design-data"):
    # アクセス許可
    pass
else:
    # アクセス拒否
    pass
```

## ポリシーのテストとデバッグ

### REGOテストの作成

```rego
package epc.access_test

test_admin_access {
    allow with input as {
        "user": "tanaka",
        "action": "read",
        "resource": "design-data"
    }
}

test_project_member_access {
    allow with input as {
        "user": "sato",
        "action": "read",
        "resource": "design-data",
        "project": "project-a"
    }
}

test_non_member_access {
    not allow with input as {
        "user": "suzuki",
        "action": "read",
        "resource": "design-data",
        "project": "project-a"
    }
}
```

### テストの実行

```bash
# OPAのテスト実行
opa test policy/ -v

# 出力例
# data.epc.access_test.test_admin_access: pass
# data.epc.access_test.test_project_member_access: pass
# data.epc.access_test.test_non_member_access: pass
```

### デバッグ

```bash
# OPAのデバッグモード
opa eval --format=pretty 'data.epc.access.allow' --input input.json

# ポリシーの可視化
opa eval --format=pretty 'data.epc.access' --input input.json
```

## AIアシストの活用方法

### 1. REGOコードの生成

```
プロンプト例：
「EPC Digital Threadで、プロジェクトメンバーのみが設計データにアクセスできるREGOポリシーを作成してください」

AIの出力：
package epc.access

default allow = false

allow {
    is_project_member(input.user, input.project)
}

is_project_member(user, project) {
    user in data.project_members[project]
}
```

### 2. ポリシーのレビュー

```
プロンプト例：
「このREGOポリシーのセキュリティリスクをレビューしてください」

AIの出力：
- 入力データの検証が不足しています
- 時間ベースの条件が明示されていません
- エラーハンドリングが不足しています
```

### 3. テストケースの生成

```
プロンプト例：
「このREGOポリシーのテストケースを生成してください」

AIの出力：
test_admin_access { ... }
test_project_member_access { ... }
test_non_member_access { ... }
```

### 4. ドキュメントの生成

```
プロンプト例：
「このREGOポリシーの説明ドキュメントを生成してください」

AIの出力：
# アクセス制御ポリシー

## 概要
このポリシーは、プロジェクトメンバーのみが設計データにアクセスできることを保証します。

## 条件
- プロジェクトメンバーであること
- ...
```

## 移行戦略

### Phase 1: 並行運用

| 項目 | 内容 |
|------|------|
| **既存のRBAC** | 維持 |
| **OPA/PBAC** | 新規導入 |
| **比較** | 両方の結果を比較 |
| **検証** | ポリシーの正確性を検証 |

### Phase 2: 段階的移行

| 項目 | 内容 |
|------|------|
| **重要なリソース** | OPA/PBACに移行 |
| **その他のリソース** | RBACを維持 |
| **監視** | パフォーマンスと正確性を監視 |

### Phase 3: 完全移行

| 項目 | 内容 |
|------|------|
| **全リソース** | OPA/PBACに移行 |
| **RBAC** | 廃止 |
| **最適化** | ポリシーの最適化 |

## 比較表：RBAC vs PBAC（OPA）

| 項目 | RBAC | PBAC（OPA） |
|------|------|-------------|
| **制御の基準** | ロール（役割） | ポリシー（規則） |
| **柔軟性** | 低い | 高い |
| **管理の容易さ** | 容易 | 中程度（ツール次第） |
| **理解の容易さ** | 容易 | 中程度（REGOの学習） |
| **動的な条件** | 非対応 | 対応 |
| **複雑なシナリオ** | 非対応 | 対応 |
| **監査の容易さ** | 容易 | 容易（ログ） |
| **学習コスト** | 低い | 中程度 |
| **統合** | 限定的 | 豊富 |
| **スケーラビリティ** | 限定的 | 高い |
| **将来性** | 成熟 | 成長中 |

## まとめ

| 項目 | 内容 |
|------|------|
| **OPA** | 汎用ポリシーエンジン。軽量、分散対応、クラウドネイティブ |
| **REGO** | OPAのポリシー言語。宣言的、構造化データに対応 |
| **PBACの課題** | 学習コスト、ポリシー管理、デバッグ |
| **PBACの根拠** | 柔軟性、保守性、スケーラビリティ、将来性、AIアシスト |
| **EPC Digital Threadでの推奨** | OPA/PBACを採用。段階的に移行 |
| **AIアシスト** | REGOコード生成、レビュー、テスト、ドキュメント生成に活用 |

## 関連ドキュメント

- [RBAC vs PBAC](rbac-vs-pbac.md) - RBACとPBACの比較
- [ガバナンス](../governance/distributed-management.md) - 分散管理と協調
- [承認プロセス](../governance/approval-workflow.md) - 承認プロセス
- [EPC Digital Thread](../index.md) - EPC Digital Threadの全体像