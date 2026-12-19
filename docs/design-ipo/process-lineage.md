# Process Lineage（プロセス系譜）

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 4: リネージュの定義 |
| **鉄道メタファー** | 線路（レール）・分岐（運休） |
| **役割** | Process 間のつながり（上流・下流関係）を定義し、鉄道路線を構築 |
| **前提知識** | [I/Oデータモデル管理](io-data-model.md) |
| **関連ドキュメント** | [ファセットとオントロジー](../ontology/facets-and-ontology.md), [Git管理とDB管理](../operations/git-and-db.md) |

## Processのつながりとは

Design IPOでは、各Processが **Input → Process → Output** の構造を持つが、
あるProcessの **Output** が、別のProcessの **Input** になることが多い。
この「Processのつながり」を **Process Lineage（プロセス系譜）** と呼ぶ。

```mermaid
graph LR
    subgraph P1["プロセス設計"]
        direction TB
        I1["Input: フィードデータ"]
        O1["Output: PFD, P&ID"]
    end
    subgraph P2["機器選定"]
        direction TB
        I2["Input: PFD, 機器リスト"]
        O2["Output: 機器仕様書"]
    end
    subgraph P3["配管設計"]
        direction TB
        I3["Input: P&ID, 機器リスト"]
        O3["Output: 配管図, 材料リスト"]
    end
    P1 --> P2 --> P3
    
    style P1 fill:#e8f5e9
    style P2 fill:#fff3e0
    style P3 fill:#e3f2fd
```

## Lineageの表現方法

### 1. OKF frontmatterによる関係定義

各ProcessのOKFファイルで、上流・下流のProcessを定義する。

```yaml
---
type: Process
title: "機器選定"
upstream_processes:
  - process_id: "process-design-001"
    output: "PFD"
downstream_processes:
  - process_id: "piping-design-001"
    input: "機器リスト"
---
```

### 2. データベースによる管理（Layer 2）

Layer 2のPostgreSQLで、プロジェクトごとのLineageを管理する。

```sql
CREATE TABLE project_tasks (
    task_id SERIAL PRIMARY KEY,
    project_id VARCHAR(50) NOT NULL,
    process_path VARCHAR(255) NOT NULL,  -- Layer 1のProcess参照
    upstream_task_id INTEGER REFERENCES project_tasks(task_id),
    status VARCHAR(20) DEFAULT 'pending',
    assigned_to VARCHAR(100),
    deadline DATE
);
```

## Lineageの可視化

### DAG（有向非巡回グラフ）として表現

Process Lineageは **DAG（Directed Acyclic Graph）** として表現する。

```mermaid
graph TD
    A["プロセス設計"] --> B["機器選定"]
    B --> C["配管設計"]
    A --> D["PFD生成"]
    D --> E["P&ID生成"]
    E --> C
    B --> F["機器仕様書"]
    F --> C
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
    style E fill:#f3e5f5
    style F fill:#fff9c4
```

!!! info "DAGの利点"
    - **依存関係の明確化**: どのProcessが上流/下流か一目瞭然
    - **並列実行の特定**: 依存関係のないProcessは並列実行可能
    - **変更影響の追跡**: 上流の変更が下流にどう影響するか追跡可能

## Lineageの活用

### 1. 変更影響解析

上流のProcessが変更された場合、下流のProcessに影響があるかを確認。

```python
def find_downstream_processes(process_id: str, _visited: set = None) -> list:
    """下流のProcessを再帰的に探索（循環参照を防止）
    
    Args:
        process_id: 探索開始するProcessのID
        _visited: 訪問済みProcessIDの集合（内部用）
    
    Returns:
        下流のProcessIDのリスト
    """
    if _visited is None:
        _visited = set()
    if process_id in _visited:
        return []
    _visited.add(process_id)
    
    downstream = []
    # Layer 2のproject_tasksテーブルから下流タスクを取得
    for task in get_downstream_tasks(process_id):
        downstream.append(task.process_id)
        downstream.extend(find_downstream_processes(task.process_id, _visited))
    return downstream
```

!!! note "データソース"
    `get_downstream_tasks()` はLayer 2のPostgreSQL `project_tasks` テーブルを参照する。
    `upstream_task_id` 外部キーにより、タスク間の依存関係をたどれる。

### 2. クリティカルパスの特定

Lineageから最長の経路（クリティカルパス）を特定し、プロジェクトのスケジュールを最適化。

### 3. 並列実行の最適化

依存関係のないProcessを並列実行し、プロジェクト期間を短縮。

## Lineageとオントロジーの関係

Layer 0のオントロジーで「関係」を定義し、Layer 1のProcess Lineageで具体的に適用。

```yaml
# Layer 0: オントロジー
relationships:
  - type: feeds
    description: "〜に供給される"
  - type: part-of
    description: "〜の一部である"

# Layer 1: Process Lineage
processes:
  - type: Process
    title: "機器選定"
    relationships:
      - type: feeds
        target: "配管設計"
```

## 実装例

### Lineageの取得

```python
def get_process_lineage(process_id: str) -> dict:
    """ProcessのLineageを取得"""
    # 上流のProcess
    upstream = get_upstream_processes(process_id)
    # 下流のProcess
    downstream = get_downstream_processes(process_id)
    
    return {
        "process_id": process_id,
        "upstream": upstream,
        "downstream": downstream
    }
```

### Lineageの可視化（Mermaid）

```mermaid
graph LR
    A[プロセス設計] --> B[機器選定]
    B --> C[配管設計]
    A --> D[PFD生成]
    D --> E[P&ID生成]
    E --> C
```