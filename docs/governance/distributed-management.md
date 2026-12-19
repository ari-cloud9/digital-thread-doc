# 分散管理と協調

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 10: 分散管理と運用 |
| **鉄道メタファー** | 複数の鉄道会社の協調 |
| **役割** | 複数ディシプリンの分散管理と協調メカニズムを定義 |
| **前提知識** | [三層アーキテクチャ](../architecture/three-layer.md) |
| **関連ドキュメント** | [承認プロセス](approval-workflow.md), [コレオグラフィー](choreography.md), [Git管理とDB管理](../operations/git-and-db.md) |

## 複数ディシプリンの分散管理

EPC基本設計では、複数のディシプリン（プロセス、配管、計装、構造、電気）が並行して作業する。
各ディシプリンは**分散管理**しつつ、**協調**する必要がある。

## 分散管理の原則

### 1. 所有権の明確化

各Layerの所有権を明確にし、**責任の所在を明確化**する。

| Layer | 所有権 | 管理対象 |
|-------|--------|----------|
| **Layer 0** | ドメイン専門家 | オントロジー（概念・関係・プロパティ） |
| **Layer 1** | 設計部門 | Design IPO（Process定義、I/Oモデル） |
| **Layer 2** | PM | プロジェクト実行（タスク、データ） |

### 2. 分散リポジトリ

各ディシプリンは**独立したGitリポジトリ**を管理する。

```mermaid
graph TB
    subgraph Process["プロセス設計"]
        P1["Git Repository<br/>process-design/"]
    end
    subgraph Piping["配管設計"]
        P2["Git Repository<br/>piping-design/"]
    end
    subgraph Instrumentation["計装設計"]
        P3["Git Repository<br/>instrumentation/"]
    end
    
    P1 -->|"依存関係"| P2
    P2 -->|"依存関係"| P3
    
    style Process fill:#e8f5e9
    style Piping fill:#fff3e0
    style Instrumentation fill:#e3f2fd
```

### 3. 協調メカニズム

分散したリポジトリ間で**協調**するためのメカニズム。

#### 依存関係の明示

各Processは、**上流・下流のProcessを明示**する。

```yaml
---
type: Process
title: "配管設計"
upstream_processes:
  - process_id: "process-design-001"
    output: "P&ID"
  - process_id: "equipment-selection-001"
    output: "機器リスト"
---
```

#### バンドルバージョンのピン留め

上流の変更が下流に影響しないよう、**バンドルバージョンをピン留め**する。

```yaml
---
type: Process
title: "配管設計"
dependencies:
  - bundle: "process-design"
    version: "v1.2.0"  # ピン留め
  - bundle: "equipment-selection"
    version: "v2.0.1"
---
```

## 競合の解決

### 1. 楽観的ロック

同時編集を防ぐため、**楽観的ロック**を採用。

```python
def update_process(process_id: str, new_data: dict, expected_version: str):
    """Processを更新（楽観的ロック）"""
    current = get_process(process_id)
    if current.version != expected_version:
        raise ConflictError("他のユーザーが先に変更しました")
    
    current.update(new_data)
    current.version += 1
    save_process(current)
```

### 2. マージコンフリクトの解決

Gitの標準的なマージコンフリクト解決フローを採用。

```bash
# マージコンフリクト発生時
git merge feature/piping-design
# コンフリクト解決
vim docs/processes/piping-design.md
git add docs/processes/piping-design.md
git commit -m "コンフリクト解決: 配管設計の更新"
```

## 調整プロセス

### 月次調整会議

各ディシプリンのリーダーが参加し、以下を調整：

1. **依存関係の確認**: 上流・下流の進捗確認
2. **変更の通知**: 上流の変更が下流に与える影響の共有
3. **スケジュール調整**: クリティカルパスの特定と調整

### 変更通知システム

上流の変更があった場合、下流に**自動通知**を送る。

```python
def notify_downstream(process_id: str, change_type: str):
    """下流のProcessに変更を通知"""
    downstream = find_downstream_processes(process_id)
    for task in downstream:
        send_notification(
            recipient=task.owner,
            subject=f"上流の変更: {process_id}",
            body=f"{change_type}が発生しました。影響を確認してください。"
        )
```

!!! tip "分散管理のベストプラクティス"
    - **明確な所有権**: 各Layerの所有権を明確化
    - **依存関係の明示**: 上流・下流の関係を明示
    - **バージョンピン留め**: 上流の変更が下流に影響しないようピン留め
    - **定期的な調整**: 月次調整会議で進捗確認