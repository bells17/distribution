# curl で OCI Registry に push する方法

## 概要

`docker push` の内部通信は、OCI Distribution Spec で定義された HTTP API そのもの。
curl で再現することで、レジストリが content-agnostic であることを確認できる。

## 前提: レジストリ起動

```bash
cat > /tmp/registry-config.yml <<'EOF'
version: 0.1
storage:
  inmemory: {}
http:
  addr: :5000
EOF

go run ./cmd/registry serve /tmp/registry-config.yml
```

## Push フロー

### 1. API バージョン確認

```bash
curl -v http://localhost:5000/v2/
# → 200 OK
```

### 2. Blob アップロード（任意のファイル）

```bash
# コンテンツ準備
echo '{"message": "hello from curl"}' > /tmp/mydata.json
BLOB_DATA=$(cat /tmp/mydata.json)
BLOB_DIGEST="sha256:$(echo -n "$BLOB_DATA" | shasum -a 256 | awk '{print $1}')"
BLOB_SIZE=$(echo -n "$BLOB_DATA" | wc -c | tr -d ' ')

# Monolithic upload: POST → PUT
UPLOAD_URL=$(curl -s -X POST \
  "http://localhost:5000/v2/myrepo/blobs/uploads/" \
  -D - -o /dev/null | grep -i Location | tr -d '\r' | awk '{print $2}')

curl -X PUT \
  "${UPLOAD_URL}&digest=${BLOB_DIGEST}" \
  -H "Content-Type: application/octet-stream" \
  -H "Content-Length: ${BLOB_SIZE}" \
  -d "$BLOB_DATA"
# → 201 Created
```

### 3. Config blob アップロード（空 JSON でも可）

```bash
CONFIG='{}'
CONFIG_DIGEST="sha256:$(echo -n "$CONFIG" | shasum -a 256 | awk '{print $1}')"
CONFIG_SIZE=$(echo -n "$CONFIG" | wc -c | tr -d ' ')

UPLOAD_URL=$(curl -s -X POST \
  "http://localhost:5000/v2/myrepo/blobs/uploads/" \
  -D - -o /dev/null | grep -i Location | tr -d '\r' | awk '{print $2}')

curl -X PUT \
  "${UPLOAD_URL}&digest=${CONFIG_DIGEST}" \
  -H "Content-Type: application/octet-stream" \
  -H "Content-Length: ${CONFIG_SIZE}" \
  -d "$CONFIG"
# → 201 Created
```

### 4. Manifest PUT（Blob を参照する JSON）

```bash
MANIFEST=$(cat <<EOFM
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "config": {
    "mediaType": "application/vnd.unknown.config.v1+json",
    "digest": "${CONFIG_DIGEST}",
    "size": ${CONFIG_SIZE}
  },
  "layers": [
    {
      "mediaType": "application/vnd.unknown.data.v1+json",
      "digest": "${BLOB_DIGEST}",
      "size": ${BLOB_SIZE}
    }
  ]
}
EOFM
)

curl -X PUT \
  "http://localhost:5000/v2/myrepo/manifests/v1.0" \
  -H "Content-Type: application/vnd.oci.image.manifest.v1+json" \
  -d "$MANIFEST"
# → 201 Created
```

### 5. Pull して確認

```bash
# Manifest 取得
curl -s http://localhost:5000/v2/myrepo/manifests/v1.0 \
  -H "Accept: application/vnd.oci.image.manifest.v1+json" | jq .

# Blob 取得
curl -s "http://localhost:5000/v2/myrepo/blobs/${BLOB_DIGEST}"
# → {"message": "hello from curl"}
```

## フロー図

```
POST /v2/myrepo/blobs/uploads/     → 202 + Location ヘッダ
PUT  <Location>&digest=sha256:...  → 201 (Blob 保存完了)
  ↑ Blob ごとに繰り返す

PUT /v2/myrepo/manifests/v1.0     → 201 (Manifest 保存完了)
  └─ JSON の中で Blob の digest を参照するだけ
```

## ポイント

- `mediaType` が `application/vnd.unknown.*` という完全にカスタムな値でも動く
- レジストリは Blob の中身を一切検査しない（バイナリとして保存するだけ）
- これが ORAS（OCI Registry As Storage）と同じ原理
- コードでの証拠: `registry/handlers/manifests.go` の `PutManifest` は `Content-Type` からメディアタイプを取得し、構造の整合性と Blob の存在だけを検証する
