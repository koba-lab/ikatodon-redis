# ikatodon-redis
redis with docker-compose &amp; nginx

## 監視（Grafana Cloud）

`alloy` サービスがホスト（CPU・メモリ・ディスク）と Redis のメトリクスを Grafana Cloud へ送ります。

`docker-compose.yml` と同じディレクトリの `.env` に接続情報を置きます（`.gitignore` 済み）。

```
GRAFANA_CLOUD_PROMETHEUS_URL=https://prometheus-xxx.grafana.net/api/prom/push
GRAFANA_CLOUD_PROMETHEUS_USER=123456
GRAFANA_CLOUD_TOKEN=glc_...
```

起動は `alloy` だけを対象にし、`--no-deps` で他のサービスには触れません。既存の `redis` / `nginx` は作り直されません。

```bash
docker compose pull alloy
docker compose up -d --no-deps alloy
docker compose logs -f alloy
```

ホストのネットワーク系の値（`netdev` など）はコンテナ内からは取れないため収集していません。
