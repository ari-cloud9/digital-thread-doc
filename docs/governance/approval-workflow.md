# 承認プロセス

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 6: 承認プロセス設計 |
| **鉄道メタファー** | 列車運行ルール・臨時列車（リサイクルワーク） |
| **役割** | データとメタデータの記録、承認フローを定義 |
| **前提知識** | [分散管理と協調](distributed-management.md) |
| **関連ドキュメント** | [コレオグラフィー](choreography.md), [AIアノテーション](../generation/ai-annotation.md) |

## 承認プロセスの必要性

EPCデジタルスレッドでは、**実データおよびメタデータ**を記録する際に、
**承認プロセス**を通じて品質と整合性を保証する。

承認プロセスは、以下の目的を持つ：

| 目的 | 内容 |
|------|------|
| **品質保証** | データの正確性、完全性を確認 |
| **整合性保証** | 既存のオントロジー、I/Oデータモデルとの整合性を確認 |
| **監査証跡** | 誰が、いつ、何を承認したかを記録 |
| **変更管理** | 変更の影響範囲を評価し、承認後に反映 |

## 承認プロセスのライフサイクル

```mermaid
stateDiagram-v2
    [*] --> Draft: データ作成
    Draft --> Review: レビュー依頼
    Review --> Approve: 承認
    Review --> Reject: 却下
    Reject --> Draft: 修正
    Approve --> Publish: 公開
    Publish --> [*]: OKF再生成・通知
```

### ステートの説明

| ステート | 説明 | 実行者 |
|---------|------|--------|
| **Draft** | データ作成中。編集可能 | データ作成者 |
| **Review** | レビュー依頼中。承認者を指定 | データ作成者 |
| **Approve** | 承認済み。公開準備完了 | 承認者 |
| **Reject** | 却下。修正が必要 | 承認者 |
| **Publish** | 公開済み。OKFとして再生成 | システム |

## 承認者のルーティング

Layer-based の承認者ルーティングを採用する。

| Layer | 承認者 | 承認対象 |
|-------|--------|---------|
| **Layer 0** | ドメイン専門家 | オントロジー（Concept、Relationship、Property） |
| **Layer 1** | 設計部門リーダー | Design IPO（Process、I/Oデータモデル） |
| **Layer 2** | PM | プロジェクト実行データ（タスク、進捗） |

### ルーティングの例

```yaml
# 承認リクエストの例
{
  "request_id": "approval-001",
  "layer": "Layer 1",
  "target": "design-ipo/processes/process-design.md",
  "requested_by": "process-engineer-001",
  "approvers": ["design-lead-001", "design-lead-002"],
  "status": "pending"
}
```

## 標準承認プロセス

### 用語定義

| 用語 | 説明 |
|------|------|
| **標準承認プロセス** | 承認プロセスのテンプレート（定義） |
| **承認プロセスインスタンス** | 特定のデータに対して実行される承認プロセス |
| **承認参加者** | 承認プロセスに参加する人間（承認者、レビューア） |
| **承認サービス** | 承認プロセスを支援するシステムサービス |

### 承認プロセスの定義

```yaml
# 標準承認プロセスの定義例
approval_process:
  id: "standard-approval-v1"
  name: "標準承認プロセス"
  steps:
    - step: 1
      name: "レビュー依頼"
      actor: "データ作成者"
      action: "承認者を指定してレビュー依頼"
    - step: 2
      name: "レビュー"
      actor: "承認者"
      action: "データを確認し、承認/却下を判断"
    - step: 3
      name: "公開"
      actor: "システム"
      action: "承認後にOKFとして再生成・通知"
```

## Gitをシステム・オブ・レコードとする

承認プロセスの記録は、**Git**をシステム・オブ・レコードとして管理する。

| 記録内容 | Gitでの表現 |
|---------|-----------|
| **データ変更** | コミット（変更履歴） |
| **レビュー依頼** | PR（Pull Request） |
| **承認/却下** | PRのレビューコメント、マージ判断 |
| **公開** | タグ（リリース） |

### PRベースの承認フロー

```mermaid
graph LR
    A["Draft<br/>データ作成"] -->|"PR作成"| B["Review<br/>レビュー依頼"]
    B -->|"承認"| C["Approve<br/>承認済み"]
    B -->|"却下"| D["Reject<br/>修正依頼"]
    D -->|"修正・再提出"| B
    C -->|"マージ"| E["Publish<br/>公開"]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#c8e6c9
```

## デジタルスレッド・ポータル

承認プロセスは、**デジタルスレッド・ポータル**（Web UI）を通じて実行する。

### ポータルの機能

| 機能 | 説明 |
|------|------|
| **承認リクエスト一覧** | 自分が承認者として割り当てられたリクエストの一覧 |
| **データプレビュー** | 承認対象のデータ（OKF、JSON）をプレビュー |
| **承認/却下** | ワンクリックで承認/却下 |
| **コメント** | レビューコメントの投稿 |
| **通知** | 承認リクエスト、承認結果の通知 |

## 実装例

### 承認リクエストの作成

```python
def create_approval_request(
    layer: str,
    target: str,
    requested_by: str,
    approvers: list[str]
) -> dict:
    """承認リクエストを作成"""
    request = {
        "request_id": generate_id(),
        "layer": layer,
        "target": target,
        "requested_by": requested_by,
        "approvers": approvers,
        "status": "pending",
        "created_at": datetime.now()
    }
    
    # Gitに記録
    commit_to_git(request)
    
    # PRを作成
    create_pull_request(request)
    
    # 承認者に通知
    notify_approvers(approvers, request)
    
    return request
```

### 承認処理

```python
def process_approval(request_id: str, decision: str, approver: str) -> dict:
    """承認リクエストを処理"""
    request = get_approval_request(request_id)
    
    if decision == "approve":
        request["status"] = "approved"
        request["approved_by"] = approver
        request["approved_at"] = datetime.now()
        
        # 承認済みなら公開
        if all_requests_approved(request_id):
            publish_to_okf(request)
            notify_stakeholders(request)
    
    elif decision == "reject":
        request["status"] = "rejected"
        request["rejected_by"] = approver
        request["rejected_at"] = datetime.now()
        
        # 却下なら作成者に通知
        notify_requester(request)
    
    # Gitに記録
    commit_to_git(request)
    
    return request
```

## ベストプラクティス

### 1. 承認者の明確化

- 各Layerの承認者を明確に定義する
- 承認者の不在時のバックアップ承認者を設定する

### 2. 承認基準の文書化

- 承認基準（何を確認すべきか）を文書化する
- 承認基準に従って一貫した判断を行う

### 3. 監査証跡の保持

- 承認プロセスの記録を完全に保持する
- 監査対応可能な形で記録する

### 4. 通知の自動化

- 承認リクエスト、承認結果を自動的に通知する
- 通知チャネル（メール、Slack、Teams）を設定する