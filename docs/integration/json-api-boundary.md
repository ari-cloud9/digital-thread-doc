# JSON API境界

## 位置づけ

| 項目 | 内容 |
|------|------|
| **構築ステップ** | Step 8: Excel→API転換 |
| **鉄道メタファー** | 駅と駅をつなぐ線路 |
| **役割** | すべてのシステム境界をJSON + APIで統一し、Excel中心業務をAPI中心へ転換 |
| **前提知識** | [I/Oデータモデル管理](../design-ipo/io-data-model.md) |
| **関連ドキュメント** | [DataHub vs OKF+Hybrid](../metadata/datahub-vs-okf.md), [分散管理と協調](../governance/distributed-management.md) |

## すべての境界はJSON + API

EPC Digital Threadでは、**すべてのシステム境界をJSON + APIで統一**する。
これにより、異なるディシプリンやシステム間のデータをシームレスに連携できる。

### 設計原則

| 原則 | 内容 |
|------|------|
| **API-first** | すべてのデータアクセスはAPI経由。直接DBアクセスは禁止 |
| **JSON-first** | すべてのデータはJSON形式で入出力 |
| **スキーマ駆動** | JSON Schemaでデータ構造を定義・検証 |
| **Hybrid管理** | データ化できないもの（図面等）はメタデータJSON + ファイル保存先 |

## システム境界の例

### 1. Layer 1（Design IPO）の境界

```mermaid
graph LR
    A["外部システム<br/>（プロセスシミュレータ）"] -->|"JSON API"| B["OKF Generator"]
    B -->|"JSON API"| C["Git Repository"]
    C -->|"JSON API"| D["レビューシステム"]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
```

### 2. Layer 2（プロジェクト実行）の境界

```mermaid
graph LR
    A["PMツール<br/>（Primavera, MS Project）"] -->|"JSON API"| B["PostgreSQL"]
    B -->|"JSON API"| C["ダッシュボード"]
    C -->|"JSON API"| D["レポート生成"]
    
    style A fill:#e8f5e9
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#fce4ec
```

## 図面のHybrid管理

図面のような**データ化できない成果物**は、メタデータJSON + ファイル保存先で管理する。

### メタデータJSONの例

```json
{
  "drawing_id": "PID-001",
  "drawing_title": "蒸留塔分離システム P&ID",
  "drawing_type": "P&ID",
  "file_path": "/documents/pid/pid-001.pdf",
  "file_url": "https://documents.company.com/pid-001.pdf",
  "checksum": "sha256:a1b2c3d4...",
  "mime_type": "application/pdf",
  "document_system_id": "DMS-12345",
  "owner": "process-design-team",
  "revision": "Rev.3",
  "status": "approved",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-03-20T14:45:00Z"
}
```

### APIエンドポイントの例

```python
# 図面メタデータの取得
@app.get("/api/drawings/{drawing_id}")
def get_drawing_metadata(drawing_id: str):
    """図面のメタデータを取得"""
    return db.query(Drawing).filter_by(id=drawing_id).first()

# 図面ファイルのダウンロード
@app.get("/api/drawings/{drawing_id}/file")
def download_drawing_file(drawing_id: str):
    """図面ファイルをダウンロード"""
    drawing = db.query(Drawing).filter_by(id=drawing_id).first()
    return send_file(drawing.file_path)
```

## JSON Schemaによる検証

すべてのAPI入出力は、JSON Schemaで検証する。

```python
from jsonschema import validate, ValidationError

# スキーマ定義
drawing_schema = {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "required": ["drawing_id", "drawing_title", "file_path"],
    "properties": {
        "drawing_id": {"type": "string"},
        "drawing_title": {"type": "string"},
        "file_path": {"type": "string"},
        "revision": {"type": "string"},
        "status": {"enum": ["draft", "review", "approved"]}
    }
}

# 検証
def validate_drawing(data: dict):
    try:
        validate(instance=data, schema=drawing_schema)
        return True
    except ValidationError as e:
        raise ValueError(f"スキーマ検証エラー: {e.message}")
```

!!! tip "API設計のベストプラクティス"
    - **RESTful設計**: 標準的なHTTPメソッド（GET, POST, PUT, DELETE）を使用
    - **バージョニング**: `/api/v1/drawings` のようにバージョンを明示
    - **エラーハンドリング**: 統一されたエラーレスポンス形式
    - **認証・認可**: OAuth 2.0 + JWT