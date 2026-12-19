# Git管理とDB管理

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 10: 分散管理と運用（運用編） |
| **鉄道メタファー** | インフラの保守・運用 |
| **役割** | Git（Layer 0/1）とPostgreSQL（Layer 2）の運用方針を定義 |
| **前提知識** | [三層アーキテクチャ](../architecture/three-layer.md) |
| **関連ドキュメント** | [分散管理と協調](../governance/distributed-management.md), [DataHub vs OKF+Hybrid](../metadata/datahub-vs-okf.md) |

## Layer 0/1はGit、Layer 2はPostgreSQL

EPC Digital Threadでは、**変更頻度と所有権**に応じて、
Layer 0/1は**Git**、Layer 2は**PostgreSQL**で管理する。

## Git管理（Layer 0/1）

### 利点

| 利点 | 内容 |
|------|------|
| **バージョン管理** | 完全な履歴、ブランチ、マージ |
| **レビュープロセス** | PRベースのレビュー |
| **分散管理** | 各ディシプリンが独立して管理 |
| **タグ・リリース** | バージョンタグによるリリース管理 |

### ブランチ戦略

```mermaid
gitGraph
    commit id: "main"
    branch feature/process-design
    commit id: "Process定義追加"
    branch feature/piping-design
    commit id: "配管設計追加"
    checkout main
    merge feature/process-design
    merge feature/piping-design
    commit id: "v1.0.0" tag: "v1.0.0"
```

### コミット規約

```
<type>(<scope>): <subject>

<body>

<footer>
```

**例:**
```
feat(process-design): プロセス設計Processを追加

フィードデータからPFD・P&IDを生成するProcessを追加。

Closes #123
```

## PostgreSQL管理（Layer 2）

### 利点

| 利点 | 内容 |
|------|------|
| **柔軟なクエリ** | 複雑な検索・集計が容易 |
| **トランザクション** | ACID特性による整合性保証 |
| **スケーラビリティ** | 大規模データにも対応 |
| **リアルタイム更新** | プロジェクト進捗のリアルタイム反映 |

### スキーマ設計

```sql
-- プロジェクトテーブル
CREATE TABLE projects (
    project_id VARCHAR(50) PRIMARY KEY,
    project_name VARCHAR(255) NOT NULL,
    owner VARCHAR(100) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    status VARCHAR(20) DEFAULT 'active'
);

-- プロジェクトタスクテーブル
CREATE TABLE project_tasks (
    task_id SERIAL PRIMARY KEY,
    project_id VARCHAR(50) NOT NULL REFERENCES projects(project_id),
    process_path VARCHAR(255) NOT NULL,  -- Layer 1のProcess参照
    upstream_task_id INTEGER REFERENCES project_tasks(task_id),
    status VARCHAR(20) DEFAULT 'pending',
    assigned_to VARCHAR(100),
    deadline DATE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- インデックス
CREATE INDEX idx_project_tasks_project_id ON project_tasks(project_id);
CREATE INDEX idx_project_tasks_upstream_task_id ON project_tasks(upstream_task_id);
```

### 二段階永続化（サマリー＋原本）

Layer 2では、プロジェクト横断の検索・比較を高效に行うため、データを**二段階**で永続化する。

| 階層 | 内容 | 永続化 | 用途 |
|------|------|--------|------|
| **サマリー** | 主要パラメータ（機器リスト＋アルファ程度） | PostgreSQL（構造化カラム or JSONB+GIN） | プロジェクト横断の検索・比較・集計 |
| **原本** | 完全なデータ本体 | JSONファイル または JSONB | 詳細が必要になったときのみ参照 |

!!! note "設計の根拠"
    プロジェクト横断の検索・比較が主目的のため、主要パラメータはDBに永続化する。
    JSONファイルのままだと横断検索のために全ファイルスキャンが必要になり非効率。
    これはLayer 1の「Hybrid管理」（メタデータ＋ファイル実体、[I/Oデータモデル管理](../design-ipo/io-data-model.md)）と同じ発想をLayer 2に適用したもの。

#### 具体例：機器サマリーテーブル

```sql
-- 機器サマリー（プロジェクト横断検索用）
CREATE TABLE equipment_summary (
    equipment_id VARCHAR(50) PRIMARY KEY,
    project_id VARCHAR(50) NOT NULL REFERENCES projects(project_id),
    equipment_name VARCHAR(255) NOT NULL,
    -- 主要パラメータ（検索・比較対象）
    equipment_type VARCHAR(100),
    capacity VARCHAR(100),
    material VARCHAR(100),
    -- 原本への参照
    detail_ref VARCHAR(255),  -- JSONファイルパス or JSONB ID
    created_at TIMESTAMP DEFAULT NOW()
);
CREATE INDEX idx_equipment_summary_project_id ON equipment_summary(project_id);
```

!!! tip "サマリーへの成熟度付与"
    サマリーの主要パラメータに**成熟度（確度）メタデータ**（例: `capacity_maturity`）を追加することで、
    横断検索時に「この値は信頼できるか（推定値か確定値か）」を可視化できる。
    詳細は[データ成熟度とリスク管理](../governance/data-maturity-risk.md)を参照。

## ハイブリッド運用

### Layer 1 → Layer 2の参照

Layer 2のタスクは、Layer 1のProcessを**パスではなく安定IDで参照**する。

```sql
-- 悪い例: パス参照
INSERT INTO project_tasks (process_path) VALUES ('design-ipo/processes/process-design.md');

-- 良い例: 安定ID参照
INSERT INTO project_tasks (process_id, bundle_version) VALUES ('process-design-001', 'v1.2.0');
```

### 同期メカニズム

Layer 1の変更がLayer 2に反映される同期メカニズム。

```python
def sync_layer1_to_layer2(bundle_name: str, new_version: str):
    """Layer 1の変更をLayer 2に同期"""
    # Layer 1のOKFファイルを取得
    okf_files = get_okf_files(bundle_name, new_version)
    
    # Layer 2のproject_tasksを更新
    for task in get_affected_tasks(bundle_name):
        task.bundle_version = new_version
        task.updated_at = NOW()
        save_task(task)
    
    # 影響を受けたタスクのオーナーに通知
    notify_affected_owners(okf_files)
```

## バックアップと復旧

### Gitリポジトリのバックアップ

```bash
# 日次バックアップ
git clone --mirror https://github.com/your-org/okf.git /backup/okf-$(date +%Y%m%d).git
```

### PostgreSQLのバックアップ

```bash
# 日次バックアップ
pg_dump -U postgres okf_db > /backup/okf_db-$(date +%Y%m%d).sql
```

!!! warning "バックアップの自動化"
    バックアップは**自動化**し、リストアテストを**定期実施**する。

## 運用のベストプラクティス

### Git運用

1. **PR必須**: mainブランチへの直接コミットは禁止
2. **レビュー必須**: 最低1名のレビュー承認が必要
3. **CI/CD**: 自動テスト・リンティング
4. **タグ付け**: リリースは必ずタグ付け

### PostgreSQL運用

1. **インデックス最適化**: 頻繁に検索される列にインデックス
2. **パフォーマンストレーシング**: 遅いクエリの検出・改善
3. **レプリケーション**: 読み取りレプリカの設置
4. **モニタリング**: Prometheus + Grafana