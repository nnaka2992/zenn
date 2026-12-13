---
title: "Cloud SQL for PostgreSQL と自宅の CloudNativePG でクラスタリングする"
emoji: "💬"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["googlecloud","db","postgresql", "cloudnativepg"]
published: true
---

Cloud SQLでは[外部レプリカの作成方法](https://docs.cloud.google.com/sql/docs
/postgres/replication/configure-external-replica)が紹介されていますが、なかなか利用する機会がありません。
ところで私は自宅でKubernetesクラスタを飼っており、そこでCloudNativePG(CPNG)というPostgreSQL DBaaSツールをホストしています。
なのでこの記事ではCloud SQL for PostgreSQLの外部レプリカを自宅のCNPGを宛先にした構成をためします。

# アーキテクチャとデータの流れ

概要としてアーキテクチャとデータの流れの概要を紹介します。
![自宅クラスタの CNPG から自宅 NAT を経て Cloud SQL に接続する構成図](/images/cloud-sql-cnpg-clustering/architecture.png)

## アーキテクチャの概要
今回はCloud SQLをpublisher、自宅のCNPGをsubscriberとしたPostgreSQLネイティブの論理レプリケーションを構成します。

- Google Cloud
  - Cloud SQL for PostgreSQL
    - バージョン
      - PostgreSQL 18.7、Enterpriseエディション
    - インスタンス
      - db-f1-micro
        - 1 vCPU（共有コア）
        - メモリ0.614 GB 
    - リージョン / ゾーン
      - asia-northeast1-b
    - ネットワーク
      - Public IP有り
      - SSL `ENCRYPTED_ONLY`
      - authorized networks
        - 自宅のグローバルIPを `/32` で許可
    - フラグ
      - `cloudsql.logical_decoding=on`
- 自宅Kubernetes
  - Kubernetesクラスタ
    - Talos v1.13.9
    - Kubernetes v1.36.3
    - Cilium 1.20.4
    - CloudNativePG operator 1.30.1
  - CNPG `Cluster` リソース
    - PostgreSQL 18.7 
    - シングルインスタンス構成
    - `externalClusters` に接続先としてCloud SQLを定義
  - CNPG `Subscription` リソース
  - Secret
    - レプリケーション用ユーザーのパスワードを保存

ここでは接続は自宅のCNPGからCloud SQLのPublic IPへのoutboundで接続します。(Google Cloudへのinbound)
そのためCNPGをインターネットへの公開は行わず、Cloud SQLのauthorized networksに登録します。
弊自宅のネットワークのegress IPは必ずしも固定ではないですが、検証での利用なので実害は
ありませんでした。

## データフローの概要
Cloud SQLで発生した変更がCNPGに届くまでの流れは以下です。
ここではCloud SQLとCNPGの個人的な環境に特化し、簡略化して書いています。
より詳細に論理レプリケーションについて知りたい場合は[公式ドキュメント](https://www.postgresql.jp/document/18/html/logical-replication.html)を参照してください。

1. アプリケーションやpsqlクライアントがCloud SQLのテーブルにINSERT / UPDATE / DELETEを行い、その変更がWALに書かれる
2. Cloud SQLのwalsenderが、レプリケーションスロット `lab_sub` を使ってWALを論理デコードする
3. デコードされた変更は、subscriberが張っているTLS接続を通ってCNPGに送られる
4. CNPGのapplyワーカが受け取った変更を、subscriber側のテーブルに適用する
5. subscriberが適用済みの位置をpublisherに返し、スロットはその位置までWALを解放できるようになる

# Cloud SQL と CNPG 間の接続の設定

## 1. Publisher Cloud SQL の作成
1. Cloud SQLに関連するサービスを有効化する
```bash
gcloud services enable sqladmin.googleapis.com --project=home-labo-nnaka2992
```

2. Cloud SQLを論理デコーディング有効化した状態で作成する
```bash
gcloud sql instances create cloudsql-logrepl --project=home-labo-nnaka2992 --database-version=POSTGRES_18 --edition=enterprise --tier=db-f1-micro --region=asia-northeast1 --availability-type=zonal --storage-size=10 --authorized-networks=xxx.xxx.xxx.xxx/32 --ssl-mode=ENCRYPTED_ONLY --database-flags=cloudsql.logical_decoding=on --root-password="$(cat $S/root_pw)"
```

```bash
NAME              DATABASE_VERSION  LOCATION           TIER         PRIMARY_ADDRESS  PRIVATE_ADDRESS  STATUS
cloudsql-logrepl  POSTGRES_18       asia-northeast1-b  db-f1-micro  34.146.194.128   -                RUNNABLE
```
3. PostgreSQLデータベースとレプリケーション用ユーザーを作成する
```bash
gcloud sql databases create app --instance=cloudsql-logrepl --project=home-labo-nnaka2992

```
```bash
Creating Cloud SQL database...
.done.
Created database [app].
instance: cloudsql-logrepl
name: app
project: home-labo-nnaka2992
```

```bash
gcloud sql users create repl_user --instance=cloudsql-logrepl --project=home-labo-nnaka2992 --password="$(cat $S/repl_pw)"
```
```bash
Creating Cloud SQL user...
.done.
Created user [repl_user].
```

4. 検証用のテーブルを作成、レプリケーションを設定しデータを流し込む
```bash
cat labs/cloudsql-logrepl/chart/files/schema.sql labs/cloudsql-logrepl/scripts/publisher-setup.sql | PGPASSWORD=$(cat $S/root_pw) labs/cloudsql-logrepl/scripts/psql-cloudsql.sh 34.146.194.128 app
```
```bash
CREATE TABLE
CREATE TABLE
ALTER ROLE
GRANT
GRANT
CREATE PUBLICATION
INSERT 0 1000
INSERT 0 1
   pubname    | puballtables | pubinsert | pubupdate | pubdelete 
--------------+--------------+-----------+-----------+-----------
 cloudsql_pub | f            | t         | t         | t
(1 row)

   pubname    | schemaname |  tablename  |         attnames         | rowfilter 
--------------+------------+-------------+--------------------------+-----------
 cloudsql_pub | public     | orders      | {id,item,qty,updated_at} | 
 cloudsql_pub | public     | events_nopk | {at,note}                | 
(2 rows)

  rolname  | rolreplication 
-----------+----------------
 repl_user | t
(1 row)
```
実行したSQLファイルは下記のとおり。
```sql labs/cloudsql-logrepl/chart/files/schema.sql
-- Run on both sides: Cloud SQL (psql) and CNPG (postInitApplicationSQL).
CREATE TABLE public.orders (
  id         bigint PRIMARY KEY,
  item       text NOT NULL,
  qty        integer NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now()
);
-- No primary key: shows what happens to UPDATE/DELETE on the publisher.
CREATE TABLE public.events_nopk (
  at   timestamptz NOT NULL DEFAULT now(),
  note text
);
```

```sql labs/cloudsql-logrepl/scripts/publisher-setup.sql
-- Run on Cloud SQL as postgres (cloudsqlsuperuser), in database app, after
-- chart/files/schema.sql. repl_user is made with `gcloud sql users create`.
ALTER USER repl_user WITH REPLICATION;
-- The initial table copy runs as repl_user: it needs SELECT.
GRANT USAGE ON SCHEMA public TO repl_user;
GRANT SELECT ON public.orders, public.events_nopk TO repl_user;

CREATE PUBLICATION cloudsql_pub FOR TABLE public.orders, public.events_nopk;

-- Rows present before the subscription: they arrive by the initial copy.
INSERT INTO public.orders (id, item, qty)
SELECT g, 'item-' || g, g % 7 + 1 FROM generate_series(1, 1000) g;
INSERT INTO public.events_nopk (note) VALUES ('before subscription');

SELECT pubname, puballtables, pubinsert, pubupdate, pubdelete FROM pg_publication;
SELECT * FROM pg_publication_tables;
SELECT rolname, rolreplication FROM pg_roles WHERE rolname = 'repl_user';
```

## 2. Subscription CNPG の作成
helmfileの定義はAppendixに記載。
1. helm経由でCNPGクラスタを作成する 
```bash
helmfile -f labs/cloudsql-logrepl/helmfile.yaml apply 2>&1 | grep -vE '^\s*$' | tail -30
```
```bash
- 
+ # Source: cloudsql-logrepl/templates/subscription.yaml
+ apiVersion: postgresql.cnpg.io/v1
+ kind: Subscription
+ metadata:
+   name: cloudsql-sub
+ spec:
+   cluster:
+     name: subscriber
+   name: cloudsql_sub
+   dbname: app
+   externalClusterName: cloudsql
+   publicationName: cloudsql_pub
+   # DROP SUBSCRIPTION when this object is deleted, so the slot on Cloud SQL
+   # goes too (retain would leave it holding WAL).
+   subscriptionReclaimPolicy: delete
Upgrading release=cloudsql-logrepl, chart=chart, namespace=lab-cloudsql-logrepl
Release "cloudsql-logrepl" has been upgraded. Happy Helming!
NAME: cloudsql-logrepl
LAST DEPLOYED: Tue Dec  8 15:44:04 2026
NAMESPACE: lab-cloudsql-logrepl
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
Listing releases matching ^cloudsql-logrepl$
cloudsql-logrepl	lab-cloudsql-logrepl	2       	2026-12-08 15:44:04.664359872 +0900 JST	deployed	cloudsql-logrepl-0.1.0	           
UPDATED RELEASES:
NAME               NAMESPACE              CHART     VERSION   DURATION
cloudsql-logrepl   lab-cloudsql-logrepl   ./chart   0.1.0           1s
```

2. 状態と初期コピーを確認する
```bash
kubectl -n lab-cloudsql-logrepl get subscription -o wide; kubectl -n lab-cloudsql-logrepl get subscription lab-sub -o yaml | sed -n '/^status:/,$p'; kubectl -n lab-cloudsql-logrepl exec subscriber-1 -c postgres -- psql -X -d app -c 'SELECT subname, subenabled, subslotname FROM pg_subscription' -c 'SELECT srrelid::regclass, srsubstate FROM pg_subscription_rel' -c 'SELECT count(*) FROM orders' -c 'SELECT * FROM events_nopk'
```
```bash
subscription lab-sub -o yaml | sed -n '/^status:/,$p'; kubectl -n lab-cloudsql-logrepl exec subscriber-1 -c postgres -- psql -X -d app -c 'SELECT subname, subenabled, subslotname FROM pg_subscription' -c 'SELECT srrelid::regclass, srsubstate FROM pg_subscription_rel' -c 'SELECT count(*) FROM orders' -c 'SELECT * FROM events_nopk'
NAME      AGE   CLUSTER      PG NAME   APPLIED   MESSAGE
lab-sub   4s    subscriber   lab_sub   true      
status:
  applied: true
  observedGeneration: 1
 subname | subenabled | subslotname 
---------+------------+-------------
 lab_sub | t          | lab_sub
(1 row)

   srrelid   | srsubstate 
-------------+------------
 events_nopk | r
 orders      | r
(2 rows)

 count 
-------
  1000
(1 row)

              at               |        note         
-------------------------------+---------------------
 2026-12-08 06:43:59.334856+00 | before subscription
(1 row)
```

## 3. 動作確認
1. publisherでINSERT / UPDATE / DELETEを実行する
```sql labs/cloudsql-logrepl/scripts/publisher-dml.sql
-- Changes after the initial copy, on Cloud SQL. Run as postgres in app.
INSERT INTO public.orders (id, item, qty) SELECT g, 'new-' || g, 1 FROM generate_series(1001, 1100) g;
UPDATE public.orders SET qty = qty + 100, updated_at = now() WHERE id <= 10;
DELETE FROM public.orders WHERE id BETWEEN 991 AND 1000;
INSERT INTO public.events_nopk (note) VALUES ('after subscription');
SELECT count(*) AS orders, sum(qty) AS qty_sum, max(id) AS max_id FROM public.orders;
```
```bash
PGPASSWORD=$(cat $S/root_pw) labs/cloudsql-logrepl/scripts/psql-cloudsql.sh 34.146.194.128 app < labs/cloudsql-logrepl/scripts/publisher-dml.sql
```
```bash
INSERT 0 100
UPDATE 10
DELETE 10
INSERT 0 1
 orders | qty_sum | max_id 
--------+---------+--------
   1090 |    5057 |   1100
(1 row)
```

2. subscriberで同じ値になっていることを確認する
```bash
kubectl -n lab-cloudsql-logrepl exec subscriber-1 -c postgres -- psql -X -d app -c 'SELECT count(*) AS orders, sum(qty) AS qty_sum, max(id) AS max_id FROM orders' -c 'SELECT id, qty FROM orders WHERE id IN (1,10,11,990,991,1100) ORDER BY id' -c 'SELECT * FROM events_nopk ORDER BY at'
```
```bash
 orders | qty_sum | max_id 
--------+---------+--------
   1090 |    5057 |   1100
(1 row)

  id  | qty 
------+-----
    1 | 102
   10 | 104
   11 |   5
  990 |   4
 1100 |   1
(5 rows)

              at               |        note         
-------------------------------+---------------------
 2026-12-08 06:43:59.334856+00 | before subscription
 2026-12-08 06:44:35.074852+00 | after subscription
(2 rows)
```
件数、合計、最大idがpublisherと一致していて、UPDATEしたid 1と10は +100され、DELETEした991〜1000は消えています。

3. publisher側でレプリケーションスロットとwalsenderの状態を確認する
```bash
PGPASSWORD=$(cat $S/root_pw) labs/cloudsql-logrepl/scripts/psql-cloudsql.sh 34.146.194.128 app -x -c 'SELECT slot_name, plugin, slot_type, database, active, wal_status, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS behind FROM pg_replication_slots' -c 'SELECT usename, application_name, client_addr, state, sent_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication'
```
```bash
-[ RECORD 1 ]--------
slot_name  | lab_sub
plugin     | pgoutput
slot_type  | logical
database   | app
active     | t
wal_status | reserved
behind     | 0 bytes

-[ RECORD 1 ]----+----------------
usename          | repl_user
application_name | lab_sub
client_addr      | xxx.xxx.xxx.xxx
state            | streaming
sent_lsn         | 0/53E7740
replay_lsn       | 0/53E7740
write_lag        | 
flush_lag        | 
replay_lag       |
```
スロット `lab_sub` は `pgoutput` でactive、遅れは0 bytesです。`sent_lsn` と `replay_lsn` も一致しています。

4. subscriber側で受信状況を確認する
```bash
kubectl -n lab-cloudsql-logrepl exec subscriber-1 -c postgres -- psql -X -d app -x -c 'SELECT subname, received_lsn, latest_end_lsn, last_msg_send_time, last_msg_receipt_time, last_msg_receipt_time - last_msg_send_time AS transit FROM pg_stat_subscription' -c 'SELECT subname, apply_error_count, sync_error_count FROM pg_stat_subscription_stats'
```
```bash
-[ RECORD 1 ]---------+------------------------------
subname               | lab_sub
received_lsn          | 0/53E7740
latest_end_lsn        | 0/53E7740
last_msg_send_time    | 2026-12-08 06:44:47.033911+00
last_msg_receipt_time | 2026-12-08 06:44:47.037559+00
transit               | 00:00:00.003648

-[ RECORD 1 ]-----+--------
subname           | lab_sub
apply_error_count | 0
sync_error_count  | 0
```
送信から受信までの `transit` は3.6 msでした。

# まとめ
Cloud SQLからCNPGへのロジカルレプリケーションを検証しました。
正直なかなか使いどころのない外部レプリケーションですが、変わった使い方をするときにはいろいろできる機能です。

# Appendix
## ファイル構成
```
labs/cloudsql-logrepl/
├── README.md
├── helmfile.yaml
├── values.yaml
└── chart/
    ├── Chart.yaml
    ├── files/schema.sql         # 両側で同じテーブル定義
    └── templates/{cluster,subscription}.yaml

```
## helmfiles
```yaml common/defaults.yaml
# Shared by every sub-helmfile via `bases:` (helmDefaults are not inherited
# from the root helmfile).
helmDefaults:
  wait: true
  timeout: 300
  createNamespace: true
```

```yaml labs/cloudsql-logrepl/helmfile.yaml
# Cloud SQL for PostgreSQL (publisher) -> CloudNativePG (subscriber), a
# logical replication experiment. Deployed by hand, not by Argo CD:
#   helmfile -f labs/cloudsql-logrepl/helmfile.yaml apply
# The publisher's password Secret is made by hand first (README.md).
bases:
  - ../../common/defaults.yaml

releases:
  - name: cloudsql-logrepl
    namespace: lab-cloudsql-logrepl
    chart: ./chart
    values:
      - values.yaml
```

```yaml labs/cloudsql-logrepl/values.yaml
imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
storage:
  size: 2Gi
  storageClass: local-path

# The Cloud SQL instance (README.md). host = its public IP.
publisher:
  host: 34.146.194.128   # the public IP from `gcloud sql instances create`
  dbname: app
  user: repl_user
  passwordSecret: cloudsql-repl   # key: password, made by hand
  publication: cloudsql_pub

# Off on the first apply: the subscriber's tables must exist first.
subscription:
  enabled: true
```

```yaml labs/cloudsql-logrepl/chart/Chart.yaml
apiVersion: v2
name: cloudsql-logrepl
description: A CloudNativePG cluster subscribing to a Cloud SQL publication
version: 0.1.0
```

```yaml labs/cloudsql-logrepl/chart/templates/cluster.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: subscriber
spec:
  instances: 1
  imageName: {{ .Values.imageName }}
  bootstrap:
    initdb:
      database: app
      owner: app
      # Logical replication copies no DDL: the subscriber's tables are made
      # here, the same as the publisher's (files/schema.sql).
      postInitApplicationSQL:
        {{- $sql := regexReplaceAll "(?m)^--.*$" (.Files.Get "files/schema.sql") "" }}
        {{- range ($sql | splitList ";") }}
        {{- $s := . | trim }}
        {{- if $s }}
        - {{ $s | quote }}
        {{- end }}
        {{- end }}
  externalClusters:
    - name: cloudsql
      connectionParameters:
        host: {{ .Values.publisher.host | quote }}
        port: "5432"
        dbname: {{ .Values.publisher.dbname }}
        user: {{ .Values.publisher.user }}
        sslmode: require
      password:
        name: {{ .Values.publisher.passwordSecret }}
        key: password
  storage:
    size: {{ .Values.storage.size }}
    storageClass: {{ .Values.storage.storageClass }}
```

```yaml labs/cloudsql-logrepl/chart/templates/subscription.yaml
{{- if .Values.subscription.enabled }}
apiVersion: postgresql.cnpg.io/v1
kind: Subscription
metadata:
  name: lab-sub
spec:
  cluster:
    name: subscriber
  # The slot on the publisher takes this name. Cloud SQL refuses slot names
  # starting with "cloudsql" (reserved for its own replicas).
  name: lab_sub
  dbname: app
  externalClusterName: cloudsql
  publicationName: {{ .Values.publisher.publication }}
  # DROP SUBSCRIPTION when this object is deleted, so the slot on Cloud SQL
  # goes too (retain would leave it holding WAL).
  subscriptionReclaimPolicy: delete
{{- end }}
```
