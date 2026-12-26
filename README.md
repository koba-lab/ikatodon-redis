# ikatodon-redis
redis with docker-compose &amp; nginx

## 監視（Grafana Cloud）

`monitoring/` に、ホスト（CPU・メモリ・ディスク・ネットワーク）と Redis のメトリクスを Grafana Cloud へ送る構成があります。redis / nginx とは別の compose プロジェクトなので、監視側の起動や停止で redis / nginx が作り直されることはありません。

| サービス | 役割 | メモリ上限 |
| --- | --- | --- |
| `vmagent` | 60 秒ごとに集めて Grafana Cloud へ送る | 64MB |
| `node-exporter` | ホストのメトリクス（`127.0.0.1:9100`） | 32MB |
| `redis-exporter` | Redis のメトリクス（`127.0.0.1:9121`） | 32MB |

収集対象は `monitoring/scrape.yml` に、対象ごとに `host` ラベルを付けて書きます。

### 起動

`monitoring/.env` に接続情報を置きます（`.gitignore` 済み）。

```
GRAFANA_CLOUD_PROMETHEUS_URL=https://prometheus-xxx.grafana.net/api/prom/push
GRAFANA_CLOUD_PROMETHEUS_USER=123456
GRAFANA_CLOUD_TOKEN=glc_...
```

```bash
cd monitoring
docker-compose pull
docker-compose up -d
docker-compose ps
```

`redis-exporter` は redis / nginx の compose が作る `mastodon_internal_network` に参加します。名前が違う場合は `docker network ls` で確かめて `monitoring/docker-compose.yml` を直してください。

### 止める

```bash
cd monitoring
docker-compose down
```

redis / nginx とそのネットワークには影響しません。送信待ちのデータ（`vmagent-data` ボリューム）も消す場合は `docker-compose down -v` にします。
