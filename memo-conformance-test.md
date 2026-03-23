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
