# ikatodon-redis
redis with docker-compose &amp; nginx

## 監視（Grafana Cloud）

`docker-compose.yml` の次の3つが、このホストと Redis のメトリクスに加えて、DB・Web サーバーの計測役（koba-lab/ikatodon-db、koba-lab/ikatodon-web）の値もプライベート網から集め、まとめて Grafana Cloud へ送ります。

| サービス | 役割 | メモリ上限 |
| --- | --- | --- |
| `vmagent` | 60 秒ごとに集めて Grafana Cloud へ送る | 64MB |
| `node-exporter` | ホストのメトリクス（`127.0.0.1:9100`） | 32MB |
| `redis-exporter` | Redis のメトリクス（`127.0.0.1:9121`） | 32MB |

収集対象は `conf/vmagent/scrape.yml` に、対象ごとに `host` ラベルを付けて書きます。

### 起動

`docker-compose.yml` と同じディレクトリの `.env` に接続情報を置きます（`.gitignore` 済み）。

```
GRAFANA_CLOUD_PROMETHEUS_URL=https://prometheus-xxx.grafana.net/api/prom/push
GRAFANA_CLOUD_PROMETHEUS_USER=123456
GRAFANA_CLOUD_TOKEN=glc_...
DB_PRIVATE_IP=<DB サーバーのプライベート IP>
WEB1_PRIVATE_IP=<Web サーバー 1 のプライベート IP>
WEB2_PRIVATE_IP=<Web サーバー 2 のプライベート IP>
```

```bash
docker compose pull vmagent node-exporter redis-exporter
docker compose up -d
```

### 止める

```bash
docker compose rm -sf vmagent node-exporter redis-exporter
```
