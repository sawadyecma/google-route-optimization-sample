# エビデンス: 降車（delivery）の作業時間は `pickupToDeliveryTimeLimit` に入らない

## 結論

`Shipment.pickupToDeliveryTimeLimit` が縛るのは `start(降車) − start(乗車)` で、**降車の訪問の作業時間（`deliveries[].duration`）は含まない**。

根拠は次の 3 つで、実測は 13 ケース。

- 降車の作業時間を 0 分から 120 分まで変えても、上限の境界は 1800 秒（＝乗車の作業時間 10 分 + 直行の移動 20 分）から 1 秒も動かなかった。
- 降車の作業時間は無視されていたわけではない。車両の帰着時刻と `visitDuration` は、そのぶんきちんと延びていた。
- 比較として乗車の作業時間を変えると、境界はそのぶん動いた。

ただし、**自分の乗車中に起きる「他の乗客の」降車作業は入る**ので、ここは混同しないこと（エビデンス 5）。

| 項目 | 内容 |
|---|---|
| 測定日時 | 2026-12-15 02:29 UTC（JST 11:29） |
| API | Route Optimization API v1 `projects/*:optimizeTours`（同期） |
| 方法 | 移動時間は自前の行列で固定して注入した（`durationDistanceMatrices`）。Google の道路計算は通していない |
| 生データ | [delivery-duration-time-limit.raw.json](./delivery-duration-time-limit.raw.json)（13 ケースのリクエストとレスポンスの全文） |
| 関連 | 仕様の全体像: [../pickup-delivery-ride-time.md](../pickup-delivery-ride-time.md) |

## 測定モデル

車両 1 台・乗客 1 人の最小モデル。車両は時刻 T（`2026-12-15T00:00:00Z`）に車庫を出られる。

| 区間 | 移動時間 |
|---|---|
| 車庫 → 乗車地 | 10 分 |
| 乗車地 → 降車地（直行 `t`） | 20 分 |
| 降車地 → 車庫 | 10 分 |

- 乗車（pickup）の `duration` = 600 秒（10 分）
- 降車（delivery）の `duration` はケースごとに変える
- 時間枠は付けていないので待ちは発生しない
- `penaltyCost` も付けていない（必須の shipment）

この条件だと、乗車は T+10 分に始まり、降車は T+40 分（乗車作業 10 分 + 移動 20 分のあと）に始まる。

- 降車作業を**含まない**定義なら、上限に必要なのは 1800 秒。
- 降車作業を**含む**定義なら、`1800 + dur(D)` 秒が必要になる。

## エビデンス 1: 公式ドキュメントの定義

[ShipmentModel リファレンス](https://developers.google.com/maps/documentation/route-optimization/reference/rest/v1/ShipmentModel) の `pickupToDeliveryTimeLimit` は、次のように定義されている。

> "maximum duration from start of pickup to start of delivery"

終点は降車の「**開始**」。[ShipmentRoute リファレンス](https://developers.google.com/maps/documentation/route-optimization/reference/rest/v1/ShipmentRoute) によると、訪問の開始時刻（`Visit.startTime`）は作業を始める時刻で、そのあとに `duration` ぶんの作業が続く。だから定義上、降車の作業時間は測る区間の外にある。以下の実測で、実際の挙動もこの定義どおりであることを確かめた。

## エビデンス 2: 降車の作業時間を 0〜120 分に変えても、境界は 1800 秒のまま

| ケース | dur(D) | TimeLimit | 結果 | start(P) | start(D) | 乗車時間 | dur(D) を含む定義なら必要な上限 |
|---|---|---|---|---|---|---|---|
| E1-a | 0 秒 | 1800 秒 | **訪問** | 00:10:00 | 00:40:00 | 1800 秒 | 1800 秒 |
| E1-b | 900 秒（15 分） | 1800 秒 | **訪問** | 00:10:00 | 00:40:00 | 1800 秒 | 2700 秒 |
| E1-c | 3600 秒（60 分） | 1800 秒 | **訪問** | 00:10:00 | 00:40:00 | 1800 秒 | 5400 秒 |
| E1-d | 7200 秒（120 分） | 1800 秒 | **訪問** | 00:10:00 | 00:40:00 | 1800 秒 | 9000 秒 |
| E2-a | 0 秒 | 1740 秒 | 未訪問 | — | — | — | — |
| E2-b | 900 秒 | 1740 秒 | 未訪問 | — | — | — | — |
| E2-c | 3600 秒 | 1740 秒 | 未訪問 | — | — | — | — |
| E2-d | 7200 秒 | 1740 秒 | 未訪問 | — | — | — | — |
| E3 | 7200 秒 | **1799 秒** | 未訪問 | — | — | — | — |

- 降車作業が 120 分でも、TimeLimit 1800 秒で訪問される（E1-d）。降車作業を含む定義なら 9000 秒必要なので、これは起こりえない。
- 境界は秒単位で 1800 秒ちょうど。1800 秒なら訪問され（E1-d）、1799 秒なら未訪問になる（E3）。降車作業の長さに関係なく、境界は `乗車作業 600 + 直行 1200 = 1800` 秒で決まっている。
- 未訪問のときのレスポンスは、400 エラーでも制約を破った解でもない。`skippedShipments: [{"label": "乗客A"}]` と `metrics.skippedMandatoryShipmentCount: 1` が返る。`reasons` は付かない。

## エビデンス 3: 降車の作業時間は無視されていない（効いたうえで上限から外れている）

「`duration` がそもそも無視されているのでは」という疑いを消すため、同じ E1 の 4 ケースで車両側の時刻を比べた。

| ケース | dur(D) | vehicleEndTime（車庫への帰着） | routes[].metrics.visitDuration |
|---|---|---|---|
| E1-a | 0 秒 | 00:50:00 | 600 秒 |
| E1-b | 900 秒 | 01:05:00 | 1500 秒 |
| E1-c | 3600 秒 | 01:50:00 | 4200 秒 |
| E1-d | 7200 秒 | 02:50:00 | 7800 秒 |

帰着時刻は `00:40 + dur(D) + 移動 10 分` の位置に来ている。`visitDuration` も `乗車 600 + dur(D)` になっている。つまり降車作業は車両の行程に正しく反映されていて、そのうえで TimeLimit の計算からは外れている。

E1-d のレスポンス（抜粋）:

```json
{
  "vehicleStartTime": "2026-12-15T00:00:00Z",
  "vehicleEndTime": "2026-12-15T02:50:00Z",
  "visits": [
    { "isPickup": true, "startTime": "2026-12-15T00:10:00Z", "detour": "0s", "visitType": "PICKUP_SHIPMENT" },
    { "startTime": "2026-12-15T00:40:00Z", "detour": "0s", "visitType": "DELIVER_SHIPMENT" }
  ],
  "metrics": { "travelDuration": "2400s", "visitDuration": "7800s", "totalDuration": "10200s" }
}
```

## エビデンス 4（対照）: 乗車の作業時間を変えると、境界はそのぶん動く

測り方が「乗車と降車で非対称」であることを示すため、乗車の作業時間だけを 600 秒 → 1200 秒にした（降車は 900 秒）。

| ケース | dur(P) | dur(D) | TimeLimit | 結果 | 乗車時間 |
|---|---|---|---|---|---|
| E1-b | 600 秒 | 900 秒 | 1800 秒 | 訪問 | 1800 秒 |
| E4-a | 1200 秒 | 900 秒 | 2400 秒 | **訪問** | 2400 秒 |
| E4-b | 1200 秒 | 900 秒 | 2340 秒 | **未訪問** | — |

乗車作業を 600 秒増やすと、境界も 1800 → 2400 秒へ 600 秒ずれた。乗車作業は始点 `start(P)` のあとにあるので上限に入り、降車作業は終点 `start(D)` のあとにあるので入らない。

## エビデンス 5（注意）: 他の乗客の降車作業は入る

「降車作業が入らない」のは**その乗客自身の降車**だけ。自分が乗っている間に他の乗客が降りる作業は、自分の `start(降車)` より前に起きるので、乗車時間に入る。

一直線上に 車庫(0)・乗車地1(10)・乗車地2(15)・降車地1(35)・降車地2(40) と並べた（数字は分で、移動時間 = 位置の差）。乗客A の降車作業 `dur(Q1)` だけを変えた。どちらも訪問順は 乗1 → 乗2 → 降1 → 降2（相乗り）で、上限は付けていない。

| ケース | 乗客A の dur(Q1) | 乗客A の乗車時間 | 乗客B の乗車時間 |
|---|---|---|---|
| E5-a | 300 秒 | 2100 秒 | 2100 秒 |
| E5-b | 1200 秒 | **2100 秒（変わらない）** | **3000 秒（+900 秒）** |

乗客A の降車作業を 900 秒延ばしても、A 自身の乗車時間は変わらない。その間も乗っている乗客B の乗車時間は、ちょうど 900 秒延びる。相乗りで乗客B に上限を付けていれば、A の降車作業の長さが B の上限を圧迫する。

## 実務での読み替え

- `pickupToDeliveryTimeLimit` = 「乗車作業の開始」から「降車作業の開始」まで。
- 「乗り始めてから**降り終わる**まで X 分以内」で縛りたい場合は、`L = X − dur(D)` を送る。API 側に降車作業を含めるオプションは無い。
- 迂回系（`pickupToDeliveryAbsoluteDetourLimit` / `RelativeDetourLimit`）も、降車作業は同じく含まない（[../pickup-delivery-ride-time.md](../pickup-delivery-ride-time.md) の A3・B 系）。

## 再現方法

- Route Studio の「エディタ」タブで、Pickup と Delivery に `duration` を、Pickup 行に `pickupToDeliveryTimeLimit` を入れて計算する。結果に出る pickup → delivery の時間は delivery の開始までで測っており、delivery の `duration` は入らない。`make dev-server` と `make dev-web` で起動する。
- 本レポートの 13 ケースは、生データのリクエストをそのまま `POST /optimize` に送れば再現できる。
