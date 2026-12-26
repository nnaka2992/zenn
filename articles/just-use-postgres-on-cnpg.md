---
title: "CloudNativePG で Just Use Postgres する "
emoji: "🌊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["postgres", "cloudnativepg"]
published: true
---

[『Just Use Postgres!』](https://book.mynavi.jp/supportsite/detail/9784839991456.html)は2026-11-20に出版された書籍でPostgreSQLを単純なRDBMSとしての機能にとどまらず、JSONや全文検索、生成AI、時系列など多彩な機能の扱いを紹介しています。
書籍の中ではさまざまな拡張機能をそれぞれ異なるDockerコンテナで起動し試す方法を紹介しています。ではそれらをすべて1つのデータベースクラスタで利用したくなった場合はどうすれ
ばよいでしょうか。
クラウドのマネージドサービスであればほとんどのサービスでpgvectorやPostGISが利用可能です。pgmqもSQLベースのインストールができます。しかしTimescaleDBのようにマネージドサービスでサポートされていない拡張機能も多々あります。
そこでこの記事ではKubernetesでDBaaSを構築するCloudNativePG(CNPG)を使い、1つのDBクラスタですべての機能をホストする方法と実際にそれぞれの機能を使った様子を紹介します。

# クラスタの準備

ここではプレーンなPostgreSQL 18のクラスタを作成し、必要となったときに拡張機能を導入するものとします。
`namespace`や`storageClass`は実際に利用する環境に合わせて変更してください。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: jupg
  namespace: lab-cnpg-blog
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
  bootstrap:
    initdb: {database: app, owner: app}
  storage: {size: 3Gi, storageClass: local-path}
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits: {cpu: "1", memory: 1Gi}
```

```bash
kubectl apply -f 01-cluster.yaml
```

```text
cluster.postgresql.cnpg.io/jupg created
```

```text
11:05:25   |  | 
11:05:27  Setting up primary |  | 
11:05:35  Waiting for the instances to become active |  | 
11:05:39  Waiting for the instances to become active | jupg-1 | 
11:05:47  Creating a new replica | jupg-1 | 1
11:05:55  Waiting for the instances to become active | jupg-1 | 1
11:06:08  Creating a new replica | jupg-1 | 2
11:06:24  Waiting for the instances to become active | jupg-1 | 2
11:06:34  Cluster in healthy state | jupg-1 | 3
```

ログからもクラスタ3台がHealthyになったことが確認できました。

# Just Use Postgres on CNPG する
書籍で紹介されている内容に沿って、各種機能やSQLをCNPGで実行します。
ここでは簡単のためデータはSQLによる生成にとどめ、その機能が利用可能なことの確認にとどめます。

## 3-6 章 モダン SQL,JSON,全文検索
ここではPostgreSQL 18に組み込れた機能を扱います。拡張ではない機能ですべての環境で動くため、いくつかのSQLが動くことのみを確認するのみとします。

### 3 章 モダン SQL
店ごとの売上を集計し、ウィンドウ関数で順位を付けてみます。

```sql
set role app;
create table shops(id int primary key, name text);
create table orders(id int primary key, shop_id int references shops, price int);
insert into shops values (1,'Tokyo'), (2,'Osaka'), (3,'Nagoya');
insert into orders values (1,1,1200), (2,1,800), (3,2,1500), (4,3,600), (5,3,700);
```
```text
SET
CREATE TABLE
CREATE TABLE
INSERT 0 3
INSERT 0 5
```
実行結果です。
```sql
select s.name, count(*) orders, sum(o.price) total, rank() over (order by sum(o.price) desc)
from shops s join orders o on o.shop_id = s.id group by s.name order by total desc;

```
```text
  name  | orders | total | rank 
--------+--------+-------+------
 Tokyo  |      2 |  2000 |    1
 Osaka  |      1 |  1500 |    2
 Nagoya |      2 |  1300 |    3
(3 rows)
```

### 5 章 JSON
ここではJSONの検索をGINインデックスを利用して高速化する方法を紹介します。
```sql
set role app;
create table items(id int primary key, attrs jsonb);
insert into items
create index items_attrs on items using gin (attrs jsonb_path_ops);
analyze items;
```
```text
SET
CREATE TABLE
INSERT 0 10000
CREATE INDEX
ANALYZE
```

```sql
explain (costs off) select id, attrs from items where attrs @> '{"color":"red","size":7}';
```

`explain`で、索引`items_attrs`が使われていることが分かります。

```text

                             QUERY PLAN                              
---------------------------------------------------------------------
 Bitmap Heap Scan on items
   Recheck Cond: (attrs @> '{"size": 7, "color": "red"}'::jsonb)
   ->  Bitmap Index Scan on items_attrs
         Index Cond: (attrs @> '{"size": 7, "color": "red"}'::jsonb)
(4 rows)
```

### 6 章全文検索
PostgreSQLでは標準の機能として文章を語に分けて索引を付け検索結果の順位付けや強調表示を行うことができます。ただしこの機能は英語やフランス語のような文章がスペースで区切られた言語でのみ有効です。日本語や中国語などでは、事前に文章をスペース区切りするか専用のトークナイザを使わなければいけない点は注意が必要です。

```sql
set role app;
create table notes(id int primary key, body text,
  tsv tsvector generated always as (to_tsvector('english', body)) stored);
create index on notes using gin (tsv);
insert into notes(id, body) values
 (1, 'The database restarts replicas first, then the primary.'),
 (2, 'Backups are stored in object storage every night.'),
 (3, 'A replica was restarted after the backup finished.'),
 (4, 'Coffee beans are roasted on Monday.');
 ```
 ```text
 SET
CREATE TABLE
CREATE INDEX
INSERT 0 4
 ```
 ```
select id, ts_rank(tsv, q) rank, ts_headline('english', body, q)
from notes, websearch_to_tsquery('english', 'restarting replica') q
where tsv @@ q order by rank desc, id;
```
```text
 id |    rank     |                              ts_headline                              
----+-------------+-----------------------------------------------------------------------
  1 |  0.09910322 | The database <b>restarts</b> <b>replicas</b> first, then the primary.
  3 | 0.098500855 | A <b>replica</b> was <b>restarted</b> after the backup finished.
(2 rows)
```


このようにPostgreSQLでは拡張機能なしでも、リレーショナル、JSON、全文検索と多様なデータモデルが利用できます。

## 8-10 章 生成 AI,時系列,地理空間,メッセージキュー 

PostgreSQL 18以降では[Image Volume](https://cloudnative-pg.io/docs/1.30/imagevolume_extensions)を利用することで、拡張のみのコンテナイメージをマウントすることで、柔軟な拡張機能が運用可能になります。
ここからはPostgreSQLの拡張機能とCNPGを組み合わせた機能の利用を紹介します。

### 8 章 生成 AI
下記のyamlをKubernetesに適用することで、pgvectorが利用可能になります。
```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: jupg
  namespace: lab-cnpg-blog
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
  bootstrap:
    initdb: {database: app, owner: app}
  storage: {size: 3Gi, storageClass: local-path}
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits: {cpu: "1", memory: 1Gi}
  postgresql:
    extensions:
      - name: pgvector
        image: {reference: "ghcr.io/cloudnative-pg/pgvector:1.0.0-202612221513-18-trixie"}
```

```bash
kubectl apply -f 08-cluster.yaml
```

```text
cluster.postgresql.cnpg.io/jupg configured
```

次に、`Database`リソースで拡張を有効にします。`CREATE EXTENSION`にあたる操作も、宣言で済みます。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata: {name: jupg-app, namespace: lab-cnpg-blog}
spec:
  name: app
  owner: app
  cluster: {name: jupg}
  extensions:
    - {name: vector}
```

```bash
kubectl apply -f 08-database.yaml
```

```text
database.postgresql.cnpg.io/jupg-app created
```
これでCNPGからpgvectorが利用可能になります。

```sql
select extname, extversion from pg_extension order by 1;
```

```text
 extname | extversion 
---------+------------
 plpgsql | 1.0
 vector  | 1.0.0
(2 rows)
```

実際にpgvectorを試します。ベクトルは手動作成した3次元のものを使います。実際の利用ではEmbeddingモデルを利用したものを使うとよいでしょう。

```sql
set role app;
create table animals(name text primary key, embedding vector(3));
insert into animals values
 ('cat', '[0.9,0.8,0.1]'), ('dog', '[0.8,0.9,0.1]'),
 ('car', '[0.1,0.1,0.9]'), ('truck', '[0.2,0.1,0.8]');
create index on animals using hnsw (embedding vector_cosine_ops);
```
```text

```
```sql
select name, round((embedding <=> '[0.9,0.7,0.1]')::numeric, 4) distance
from animals order by embedding <=> '[0.9,0.7,0.1]' limit 3;
```

```text
 name  | distance 
-------+----------
 cat   |   0.0021
 dog   |   0.0166
 truck |   0.6529
(3 rows)
```

### 9 章 時系列
pgvectorと同様の手順でTimescaleDBも利用可能になります。
TimescaleDBはライセンスの関係で、フル機能の利用ができないためImageVolumeを[自前](https://github.com/nnaka2992/my-postgres-extensions-containers/tree/main/timescaledb)しています。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: jupg
  namespace: lab-cnpg-blog
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
  bootstrap:
    initdb: {database: app, owner: app}
  storage: {size: 3Gi, storageClass: local-path}
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits: {cpu: "1", memory: 1Gi}
  postgresql:
    shared_preload_libraries: [timescaledb]
    parameters: {timescaledb.telemetry_level: "off", max_locks_per_transaction: "128"}
    extensions:
      - name: pgvector
        image: {reference: "ghcr.io/cloudnative-pg/pgvector:1.0.0-202612221513-18-trixie"}
      - name: timescaledb
        image: {reference: "ghcr.io/nnaka2992/timescaledb:2.32.3-a6fe33b7d0d9af60-18-trixie"}
```

```bash
kubectl apply -f 09-cluster.yaml
```

```text
cluster.postgresql.cnpg.io/jupg configured
```

書き方は公式のpgvectorと同じです。TimescaleDBでは、これに加えて`shared_preload_libraries`の指定が必要です。

`Database`の`extensions`にも`timescaledb`を足して適用します。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata: {name: jupg-app, namespace: lab-cnpg-blog}
spec:
  name: app
  owner: app
  cluster: {name: jupg}
  extensions:
    - {name: vector}
    - {name: timescaledb}
```

```bash
kubectl apply -f 09-database.yaml
```

```text
database.postgresql.cnpg.io/jupg-app configured
```

```sql
select extname, extversion from pg_extension order by 1;
```

```text
   extname   | extversion 
-------------+------------
 plpgsql     | 1.0
 timescaledb | 2.32.3
 vector      | 1.0.0
(3 rows)
```

実際にTimescaleDBを試します。これまでと同様にデータは手で作成したものを採用します。
ここでは連続集計のみを扱います。ほかの機能については書籍や公式ドキュメントを参照してください。

```sql
set role app;
create table temps(at timestamptz not null, sensor int, value float8);
select create_hypertable('temps', by_range('at', interval '1 day'));
insert into temps
select t, s, 20 + s + extract(hour from t)
from generate_series('2026-12-20 00:00Z'::timestamptz, '2026-12-21 23:59Z', interval '1 minute') t,
     generate_series(1, 2) s
where not (t >= '2026-12-20 02:00Z' and t < '2026-12-20 04:00Z');
```

```text
SET
CREATE TABLE
 create_hypertable 
-------------------
 (1,t)
(1 row)

INSERT 0 5520
```
```sql
set role app;
create materialized view temps_hourly with (timescaledb.continuous) as
select time_bucket('1 hour', at) bucket, sensor, avg(value)
from temps group by 1, 2 with no data;
call refresh_continuous_aggregate('temps_hourly', null, null);
select * from temps_hourly order by bucket, sensor limit 6;
```
```text
SET
CREATE MATERIALIZED VIEW
CALL
         bucket         | sensor | avg 
------------------------+--------+-----
 2026-12-20 00:00:00+00 |      1 |  21
 2026-12-20 00:00:00+00 |      2 |  22
 2026-12-20 01:00:00+00 |      1 |  22
 2026-12-20 01:00:00+00 |      2 |  23
 2026-12-20 04:00:00+00 |      1 |  25
 2026-12-20 04:00:00+00 |      2 |  26
(6 rows)
```

### 10 章 地理空間
これまでの拡張と同様です。PostGISは[CNPG 公式のイメージ](https://github.com/cloudnative-pg/postgres-extensions-containers)があります。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: jupg
  namespace: lab-cnpg-blog
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
  bootstrap:
    initdb: {database: app, owner: app}
  storage: {size: 3Gi, storageClass: local-path}
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits: {cpu: "1", memory: 1Gi}
  postgresql:
    shared_preload_libraries: [timescaledb]
    parameters: {timescaledb.telemetry_level: "off", max_locks_per_transaction: "128"}
    extensions:
      - name: pgvector
        image: {reference: "ghcr.io/cloudnative-pg/pgvector:1.0.0-202612221513-18-trixie"}
      - name: timescaledb
        image: {reference: "ghcr.io/nnaka2992/timescaledb:2.32.3-a6fe33b7d0d9af60-18-trixie"}
      - name: postgis
        image: {reference: "ghcr.io/cloudnative-pg/postgis-extension:3.7.0-202612221513-18-trixie"}
        ld_library_path: [system]
        env:
          - {name: GDAL_DATA, value: "${image_root}/share/gdal"}
          - {name: PROJ_DATA, value: "${image_root}/share/proj"}
```

```bash
kubectl apply -f 10-cluster.yaml
```

```text
cluster.postgresql.cnpg.io/jupg configured
```

PostGISでは、同梱されたライブラリとデータの場所も、`ld_library_path`と`env`で指定します。

`Database`にも`postgis`を足して適用します。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata: {name: jupg-app, namespace: lab-cnpg-blog}
spec:
  name: app
  owner: app
  cluster: {name: jupg}
  extensions:
    - {name: vector}
    - {name: timescaledb}
    - {name: postgis}
```

```bash
kubectl apply -f 10-database.yaml
```

```text
database.postgresql.cnpg.io/jupg-app configured
```

```sql
select extname, extversion from pg_extension order by 1;
```

```text
   extname   | extversion 
-------------+------------
 plpgsql     | 1.0
 postgis     | 3.7.0
 timescaledb | 2.32.3
 vector      | 1.0.0
(4 rows)
```

ここでは東京駅から10 km以内にある駅を探します。座標はおおよその値です。

```sql
set role app;
create table stations(name text primary key, geog geography(point));
insert into stations values
 ('Tokyo',    st_makepoint(139.767, 35.681)),
 ('Shibuya',  st_makepoint(139.702, 35.658)),
 ('Shinjuku', st_makepoint(139.700, 35.690)),
 ('Yokohama', st_makepoint(139.622, 35.466));
create index on stations using gist (geog);
```
```text
SET
CREATE TABLE
INSERT 0 4
CREATE INDEX
```
```sql
select s.name, round(st_distance(s.geog, t.geog)) meters
from stations s, stations t
where t.name = 'Tokyo' and s.name <> 'Tokyo' and st_dwithin(s.geog, t.geog, 10000)
order by meters;
```
```text
   name   | meters 
----------+--------
 Shinjuku |   6147
 Shibuya  |   6414
(2 rows)
```


### 11 章 メッセージキュー
最後がpgmqです。これはSQLのみで実現できますが、ここではせっかくなので拡張機能として動かします。
TimescaleDBと同様に公式CNPGイメージはないため、[自作イメージ]((https://github.com/nnaka2992/my-postgres-extensions-containers/tree/main/pgmq))を使います。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: jupg
  namespace: lab-cnpg-blog
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie
  bootstrap:
    initdb: {database: app, owner: app}
  storage: {size: 3Gi, storageClass: local-path}
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits: {cpu: "1", memory: 1Gi}
  postgresql:
    shared_preload_libraries: [timescaledb]
    parameters: {timescaledb.telemetry_level: "off", max_locks_per_transaction: "128"}
    extensions:
      - name: pgvector
        image: {reference: "ghcr.io/cloudnative-pg/pgvector:1.0.0-202612221513-18-trixie"}
      - name: timescaledb
        image: {reference: "ghcr.io/nnaka2992/timescaledb:2.32.3-a6fe33b7d0d9af60-18-trixie"}
      - name: postgis
        image: {reference: "ghcr.io/cloudnative-pg/postgis-extension:3.7.0-202612221513-18-trixie"}
        ld_library_path: [system]
        env:
          - {name: GDAL_DATA, value: "${image_root}/share/gdal"}
          - {name: PROJ_DATA, value: "${image_root}/share/proj"}
      - name: pgmq
        image: {reference: "ghcr.io/nnaka2992/pgmq:1.13.2-88887c553852d2ee-18-trixie"}
```

```bash
kubectl apply -f 11-cluster.yaml
```

```text
cluster.postgresql.cnpg.io/jupg configured
```

`Database`にも`pgmq`を足して適用します。

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata: {name: jupg-app, namespace: lab-cnpg-blog}
spec:
  name: app
  owner: app
  cluster: {name: jupg}
  extensions:
    - {name: vector}
    - {name: timescaledb}
    - {name: postgis}
    - {name: pgmq}
```

```bash
kubectl apply -f 11-database.yaml
```

```text
database.postgresql.cnpg.io/jupg-app configured
```
入った拡張を確かめます。

```sql
select extname, extversion from pg_extension order by 1;
```

```text
   extname   | extversion 
-------------+------------
 pgmq        | 1.13.2
 plpgsql     | 1.0
 postgis     | 3.7.0
 timescaledb | 2.32.3
 vector      | 1.0.0
(5 rows)
```

実際にキューを使います。詳細は公式ドキュメントや書籍を参照してください。

```sql
grant usage on schema pgmq to app; grant all on all tables in schema pgmq to app; grant all on all sequences in schema pgmq to app; grant execute on all functions in schema pgmq to app; alter default privileges in schema pgmq grant all on tables to app; grant create on schema pgmq to app;
```

```text
GRANT
GRANT
GRANT
GRANT
ALTER DEFAULT PRIVILEGES
GRANT
```

キューを作り、メッセージを2件送り、1件読み取ってアーカイブします。`pgmq.read`の`30`は、読み取ったメッセージをほかの読み手から隠すための秒数です。

```sql
set role app;
select pgmq.create('outbox');
select pgmq.send('outbox', '{"to":"alice"}');
select pgmq.send('outbox', '{"to":"bob"}');
select msg_id, read_ct, message from pgmq.read('outbox', 30, 1);
select pgmq.archive('outbox', 1);
```

```text
SET
 create 
--------
 
(1 row)

 send 
------
    1
(1 row)

 send 
------
    2
(1 row)

 msg_id | read_ct |     message     
--------+---------+-----------------
      1 |       1 | {"to": "alice"}
(1 row)

 archive 
---------
 t
(1 row)
```

# まとめ
この書籍ではCNPGを利用してJust Use Postgresで紹介された機能が使えることを検証しました。
Kubernetes上でホストされるCNPGはセルフホストの自由度をマネージドサービスのような低い運用負荷で実現できます。
この特性はAIが利用するデータストアとしては非常に魅力的です。
