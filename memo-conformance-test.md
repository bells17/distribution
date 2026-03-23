# OCI Distribution Spec 適合テスト

## 概要

OCI が公式に提供している conformance テストスイートで、レジストリ実装が Distribution Spec に準拠しているかを検証できる。

- リポジトリ: https://github.com/opencontainers/distribution-spec
- テストコード: `conformance/` ディレクトリ内（Go で記述）

## テストカテゴリ

| 環境変数 | カテゴリ | 検証内容 |
|---|---|---|
| `OCI_TEST_PUSH=1` | Push | Blob upload (monolithic/chunked), Manifest PUT |
| `OCI_TEST_PULL=1` | Pull | Manifest GET, Blob GET/HEAD |
| `OCI_TEST_CONTENT_DISCOVERY=1` | Content Discovery | Tags list (`/v2/<name>/tags/list`) |
| `OCI_TEST_CONTENT_MANAGEMENT=1` | Content Management | Manifest DELETE, Blob DELETE |

## ローカルでの実行方法

```bash
# 1. テスト対象のレジストリを起動
docker run --rm -p 5000:5000 -e REGISTRY_STORAGE_DELETE_ENABLED=true registry:2

# 2. conformance テストを実行
git clone https://github.com/opencontainers/distribution-spec.git
cd distribution-spec/conformance

export OCI_ROOT_URL="http://localhost:5000"
export OCI_NAMESPACE="conformance/test"
export OCI_TEST_PULL=1
export OCI_TEST_PUSH=1
export OCI_TEST_CONTENT_DISCOVERY=1
export OCI_TEST_CONTENT_MANAGEMENT=1

go test -v .
```

テスト完了後、`report.html` と `junit.xml` が生成される。

## distribution/distribution の CI 設定

このリポジトリは `.github/workflows/conformance.yml` で適合テストを実行している。

```yaml
# CI のフロー
jobs:
  run-conformance-test:
    steps:
      - name: Build image
        uses: docker/bake-action@v6
        with:
          targets: image-local

      - name: Start distribution server
        run: |
          docker run --rm -p 5000:5000 \
            -e REGISTRY_STORAGE_DELETE_ENABLED=true \
            -idt "registry:local"

      - name: Run OCI Distribution Spec conformance tests
        uses: opencontainers/distribution-spec@v1.0.1
        env:
          OCI_ROOT_URL: http://$IP:5000
          OCI_NAMESPACE: oci-conformance/distribution-test
          OCI_TEST_PULL: 1
          OCI_TEST_PUSH: 1
          OCI_TEST_CONTENT_DISCOVERY: 1
          OCI_TEST_CONTENT_MANAGEMENT: 1
```

- テスト対象: OCI Distribution Spec **v1.0.1**
- 全4カテゴリのテストを実行
- PR / push のたびに自動実行される
- distribution/distribution はこれら全カテゴリをパスしている

## GitHub Actions アクションとして利用

`opencontainers/distribution-spec` は GitHub Actions アクションとしても提供されているため、任意のレジストリ実装の CI に簡単に組み込める:

```yaml
- uses: opencontainers/distribution-spec@v1.0.1
  env:
    OCI_ROOT_URL: http://localhost:5000
    OCI_NAMESPACE: my-test/repo
    OCI_TEST_PUSH: 1
    OCI_TEST_PULL: 1
```

---

## ローカル実行レポート（2026-03-24）

### 実行環境

- テスト対象: distribution/distribution **main ブランチ** (`ab67ffa0`) をソースからビルド
- テストスイート: opencontainers/distribution-spec **最新版**（v1.1 相当の Referrers API テスト含む）
- OS: macOS (Darwin 24.5.0)

### 実行手順

```bash
# 1. distribution/distribution をビルド
cd /Users/daikihayakawa/go/src/github.com/distribution/distribution
go build -o /tmp/registry-bin ./cmd/registry

# 2. 設定ファイル作成（inmemory ストレージ、delete 有効）
cat > /tmp/registry-conformance-config.yml <<'EOF'
version: 0.1
storage:
  inmemory: {}
  delete:
    enabled: true
http:
  addr: :5050
EOF

# 3. レジストリ起動
# 注意: macOS ではポート 5000 が AirPlay (AirTunes) に使われているため 5050 を使用
/tmp/registry-bin serve /tmp/registry-conformance-config.yml &

# 4. 起動確認
curl -s -o /dev/null -w "%{http_code}" http://localhost:5050/v2/
# → 200

# 5. conformance テスト実行
cd /Users/daikihayakawa/go/src/github.com/opencontainers/distribution-spec/conformance

OCI_ROOT_URL="http://localhost:5050" \
OCI_NAMESPACE="conformance/test" \
OCI_TEST_PULL=1 \
OCI_TEST_PUSH=1 \
OCI_TEST_CONTENT_DISCOVERY=1 \
OCI_TEST_CONTENT_MANAGEMENT=1 \
go test -v .
```

### 注意: macOS のポート 5000 問題

macOS Monterey 以降、ポート 5000 は AirPlay Receiver（AirTunes）が使用している。
`curl http://localhost:5000/v2/` が `403 Forbidden`（`Server: AirTunes/860.7.1`）を返す場合はポートを変更すること。

回避策:
- **ポートを変更する**（今回は 5050 を使用）
- または「システム設定 → 一般 → AirDrop と Handoff → AirPlay レシーバー」をオフにする

### テスト結果

```
Ran 74 of 79 Specs in 0.057 seconds
68 Passed | 6 Failed | 0 Pending | 5 Skipped
```

### 成功した主要テスト（抜粋）

#### Push（全パス）

| テスト | 検証内容 |
|---|---|
| PATCH request with blob in body should yield 202 response | Chunked upload の開始（PATCH でボディ送信） |
| PUT request to session URL with digest should yield 201 response | Monolithic upload の完了 |
| POST request with digest and blob should yield a 201 or 202 | 単一リクエストでの Blob アップロード |
| PUT upload of a layer blob should yield a 201 Response | レイヤー Blob のアップロード |
| Out-of-order blob upload should return 416 | 範囲外チャンクの拒否（416 Range Not Satisfiable） |
| PATCH request with first/second chunk should return 202 | チャンクアップロードの各チャンク受理 |
| Cross-mounting of a blob should return 201 or 202 | 他リポジトリからの Blob マウント |
| PUT should accept a manifest upload | Manifest PUT による登録 |
| Registry should accept a manifest upload with no layers | レイヤーなし Manifest の受理 |
| GET request to manifest URL (digest) should yield 200 | Push した Manifest の読み取り確認 |

#### Pull（1件失敗を除き全パス）

| テスト | 検証内容 |
|---|---|
| HEAD request to existing blob should yield 200 | Blob の存在確認（HEAD） |
| GET request to existing blob URL should yield 200 | Blob のダウンロード |
| HEAD request to nonexistent blob should result in 404 | 存在しない Blob の 404 応答 |
| HEAD/GET request to manifest path (digest) should yield 200 | Manifest の digest 指定での取得 |
| HEAD/GET request to manifest path (tag) should yield 200 | Manifest の tag 指定での取得 |
| GET nonexistent manifest should return 404 | 存在しない Manifest の 404 応答 |

#### Content Discovery（Referrers API 以外は全パス）

| テスト | 検証内容 |
|---|---|
| GET request to list tags should yield 200 and be in sorted order | タグ一覧のソート順 |
| GET number of tags should be limitable by `n` query parameter | タグ一覧のページネーション（n パラメータ） |
| GET start of tag is set by `last` query parameter | タグ一覧のページネーション（last パラメータ） |

#### Content Management（全パス）

| テスト | 検証内容 |
|---|---|
| DELETE request to manifest tag should return 202 | タグ削除 |
| DELETE request to manifest (digest) should yield 202 | Manifest の digest 指定での削除 |
| GET request to deleted manifest URL should yield 404 | 削除済み Manifest の 404 確認 |
| GET request to tags list should reflect manifest deletion | 削除後のタグ一覧の反映 |
| DELETE request to blob URL should yield 202 | Blob 削除 |
| GET request to deleted blob URL should yield 404 | 削除済み Blob の 404 確認 |

### 失敗したテスト（6件）

| # | カテゴリ | テスト | 期待値 | 実際の値 | テストファイル |
|---|---|---|---|---|---|
| 1 | Pull | 400 response body should contain OCI-conforming JSON message | 400 or 404 | **500** | `01_pull_test.go:259` |
| 2 | Content Discovery | References setup | digest が設定される | **空文字列** | `03_discovery_test.go:150` |
| 3 | Content Discovery | GET nonexistent blob → empty 200 | 200 | **404** | `03_discovery_test.go:332` |
| 4 | Content Discovery | GET existing blob → 200 | 200 | **404** | `03_discovery_test.go:347` |
| 5 | Content Discovery | GET existing blob with filter → 200 | 200 | **404** | `03_discovery_test.go:368` |
| 6 | Content Discovery | GET missing manifest → 200 | 200 | **404** | `03_discovery_test.go:399` |

### 失敗の原因分析

#### 1. Pull の 500 エラー（1件）

不正な digest でマニフェストを GET した際、distribution は 400（Bad Request）を返すべきところ 500（Internal Server Error）を返している。エラーハンドリングの不備。

#### 2. Referrers API 未実装（5件）

Content Discovery の失敗 5件はすべて **Referrers API** (`GET /v2/<name>/referrers/<digest>`) に関連。
これは OCI Distribution Spec **v1.1** で追加された新しいエンドポイントで、distribution/distribution の main ブランチにはまだ実装されていない。

リクエストパスが登録されていないため、すべて **404** が返る。

### CI との差異

| | CI (conformance.yml) | ローカル実行（今回） |
|---|---|---|
| テストスイートのバージョン | `@v1.0.1` | 最新（v1.1 相当） |
| Referrers API テスト | 含まれない | 含まれる |
| 結果 | 全パス | 6件失敗 |

CI では `opencontainers/distribution-spec@v1.0.1` を指定しているため Referrers API のテストが含まれず、全テストをパスしている。
