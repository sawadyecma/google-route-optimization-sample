# 乗車・降車の作業時間（duration）と乗車時間の上限（pickupToDelivery*Limit）の仕様（調査メモ）

乗合（相乗り）の配車を Route Optimization API で組むときに、次の 2 つの関係が分かりにくい。

- 乗車（pickup）・降車（delivery）それぞれに付ける **`VisitRequest.duration`**（乗り降りにかかる作業時間）
- Shipment に付ける **乗車時間の上限**

本メモは、乗車時間の上限が乗車・降車の作業時間や待ち時間をどう数えるのかを、公式ドキュメントと実測で整理したものである。

- 実測日: **2026-12-15**（本プロジェクトの認証で `optimizeTours` を実際に叩いた）
- 再現: Route Studio の「**エディタ**」タブで `duration` と `pickupToDeliveryTimeLimit` を設定して試せる（後述）。
- 個別のエビデンス: [降車の作業時間は TimeLimit に入らない](./evidence/delivery-duration-time-limit.md)（13 ケースの実測と生データ）

## 結論

1. **乗車時間の上限は 2 つではなく 3 つある。** `pickupToDeliveryTimeLimit`（乗車時間そのものの上限）、`pickupToDeliveryAbsoluteDetourLimit`（迂回の分数）、`pickupToDeliveryRelativeDetourLimit`（迂回の割合）。3 つともハード制約。
2. **3 つとも「乗車の開始 → 降車の開始」で測る。** 次のように数える。
   - 降車の作業時間 `dur(D)` は、どの上限にも入らない。
   - 乗車の作業時間 `dur(P)` は、TimeLimit には入る。迂回系 2 つでは、迂回ではなく基準（直行）の側に入る。
   - 乗車後の待ちと、途中の他の乗客の乗降は、3 つすべてに入る。
3. **迂回系 2 つは、ドキュメントの式と実際の挙動が違う。** ドキュメントの式には `dur(P)` が出てこないが、実際は `dur(P)` を差し引いて測っている。Absolute が縛っているのはレスポンスの `Visit.detour` そのもの。Relative の基準は `dur(P) + t` で、乗車の作業時間にも倍率が掛かる。
4. **守れない乗客はエラーにならず `skippedShipments` に落ちる。** `penaltyCost` の無い（必須の）shipment でも同じで、`reasons` は付かない。なぜ落ちたかは API からは分からない。
5. **迂回系 2 つは、車両によって移動時間が変わる設定と併用できない（400 になる）。** 対象は `travelDurationMultiple ≠ 1`・車両別の行列（`vehicleStartTag`）・`extraVisitDurationForVisitType` の 3 つ。TimeLimit はどれとも併用できる。

## 対象のフィールド

| フィールド | 置き場所 | 型 | 役割 |
|---|---|---|---|
| `VisitRequest.duration` | `shipments[].pickups[]` / `deliveries[]` | Duration | その訪問で車両が滞在する時間（到着から出発まで）。乗車・降車で別々に持つ |
| `Vehicle.extraVisitDurationForVisitType` | `vehicles[]` | map<string, Duration> | `visitTypes` が一致する訪問に、車両側で作業時間を足す（例: 車いすの乗車は +10 分） |
| `Shipment.pickupToDeliveryTimeLimit` | `shipments[]` | Duration | 乗車時間の上限 |
| `Shipment.pickupToDeliveryAbsoluteDetourLimit` | `shipments[]` | Duration | 迂回の上限（分数） |
| `Shipment.pickupToDeliveryRelativeDetourLimit` | `shipments[]` | number | 迂回の上限（割合。0.5 = 50%） |
| `ShipmentRoute.Visit.detour` | レスポンス `routes[].visits[]` | Duration | 降車の訪問について、直行に比べて余計にかかった時間 |

参照: [ShipmentModel（Shipment / VisitRequest / Vehicle）](https://developers.google.com/maps/documentation/route-optimization/reference/rest/v1/ShipmentModel)・[ShipmentRoute（Visit）](https://developers.google.com/maps/documentation/route-optimization/reference/rest/v1/ShipmentRoute)

## 記号

| 記号 | 意味 |
|---|---|
| P / D | 乗車（pickup）の訪問 / 降車（delivery）の訪問 |
| `start(X)` | 訪問 X の開始時刻。レスポンスの `visits[].startTime`。待ちが終わって作業を始める時刻で、到着時刻ではない |
| `dur(P)` | 乗車の作業時間。`VisitRequest.duration` と車両の追加作業時間（`extraVisitDurationForVisitType`）の合計 |
| `dur(D)` | 降車の作業時間 |
| `t` | 乗車地から降車地へ直行したときの移動時間（行列の値） |
| 乗車時間 | `start(D) − start(P)` |

## 公式ドキュメントの定義（要約）

| フィールド | ドキュメントの説明（要約） | ドキュメントの式 |
|---|---|---|
| TimeLimit = L | pickup の開始から delivery の開始までの最大時間。どの候補地が選ばれても、車両の速さが違っても、上限は変わらない | `start(D) − start(P) ≤ L` |
| Absolute = A | pickup から delivery への最短経路と比べた、迂回の最大時間 | `start(D) − start(P) ≤ t + A` |
| Relative = R | 同上、割合で指定 | `start(D) − start(P) ≤ ceil(t × (1 + R))` |
| `Visit.detour`（レスポンス） | 降車の訪問なら、乗車の訪問と比べて余計にかかった時間 | `start(D) − start(P) − (dur(P) + t)` |

ドキュメントには、ほかに次の注記がある。

- 3 つとも負の値は不可。shipment に pickup と delivery の両方が必要。
- 迂回系 2 つを両方指定したときは、より厳しいほうが効く。
- TimeLimit と迂回系は併用でき、両方守られる。
- 迂回系は「車両によって移動時間が変わらない場合のみ対応」（2017/10 時点の注記）。

**食い違いがある。** 迂回系 2 つの式には `dur(P)` が入っていないのに、レスポンスの `Visit.detour` の式では `dur(P)` を差し引いている。どちらの式で縛られるかで、乗車の作業時間がある乗客の扱いがまるで変わる。実測で確かめた結果、**実際の挙動は `Visit.detour` の側**だった。

## 実測した挙動

### 実際に縛っている量

| フィールド | 実際に縛る量（実測） | ドキュメントの式との違い |
|---|---|---|
| TimeLimit = L | `start(D) − start(P) ≤ L` | 同じ |
| Absolute = A | `start(D) − start(P) − (dur(P) + t) ≤ A`（左辺 = `Visit.detour`） | `dur(P)` のぶん緩い |
| Relative = R | `start(D) − start(P) ≤ ceil((dur(P) + t) × (1 + R))`（秒単位で切り上げ） | 基準に `dur(P)` が入り、倍率も掛かる |

Relative の境界は秒単位まで合わせて確かめた。`dur(P)` 10 分・`t` 20 分・R = 0.45 では、上限は `ceil(1800s × 1.45) = 2610s` になる。乗車時間 2610 秒なら訪問され、2611 秒なら未訪問になった。Absolute も同じで、A = 600 秒なら 2400 秒は訪問、2401 秒は未訪問だった。

### 何が乗車時間に入るか

| 乗車時間の構成要素 | TimeLimit | Absolute / Relative の「迂回」 | 確かめたケース |
|---|---|---|---|
| 乗車の作業時間 `dur(P)` | **数える** | 数えない（基準の側に入る。Relative では倍率も掛かる） | A1, A2, B1, B4 |
| 車両の追加作業時間（`extraVisitDurationForVisitType`） | **数える**（`dur(P)` の一部） | 併用不可（400） | D3, D4 |
| 直行の移動 `t` | **数える** | 数えない（基準） | — |
| 乗車後の待ち（降車地の時間枠を待つなど） | **数える** | **数える** | A4, A5, B2, B3 |
| 途中の他の乗客の乗降の作業時間・寄り道 | **数える** | **数える** | C1〜C5 |
| 降車の作業時間 `dur(D)` | 数えない | 数えない | A3 |
| 乗車前の待ち（乗車地で開始を待つ） | 数えない | 数えない | 定義上（`start(P)` は待ちのあと） |

図にすると次のとおり（1 人を運ぶ場合）。

```
                  start(P)                                          start(D)
                     │                                                 │
  車両 ─[移動]─[待ち]┼[乗車作業 dur(P)]─[移動]─[他の乗降]─[移動]─[待ち]┼[降車作業 dur(D)]─[移動]─
                     │                                                 │
  TimeLimit          │<───────────── start(D) − start(P) ─────────────>│   ← 降車作業は入らない
                     │                                                 │
  迂回系の内訳       │<─── dur(P) ───>│<─── t（直行） ───>│<── 迂回 ──>│
                     │   基準（Relative は全体に倍率）    │      ↑
                                                           Absolute が縛るのはここ（= Visit.detour）
```

乗車前の待ち（乗車地に早く着いて開始を待つ時間）は `start(P)` より前にあるので、どの上限にも入らない。ソルバーは上限を守るために、乗車の前で待つ解を選ぶことがある（車両の出発自体を遅らせることも含む）。

### 実測ログ

1 人を運ぶ最小モデルを使った。移動時間は自前の行列で固定し、Google の道路計算は通していない。

- 移動: 車庫 → 乗車地 10 分、乗車地 → 降車地 20 分（= `t`）、降車地 → 車庫 10 分
- 作業: `dur(P)` = 10 分、`dur(D)` = 15 分（断りがない限り）
- 待ちの作り方: 「乗車は T+10 までに開始」「降車は T+X 以降に開始」という時間枠を付け、降車地で待たせた

ID は本メモ内のケース番号（A: TimeLimit、B: 迂回の上限、C: 相乗り、D: 併用の制限）。`—` は番号を付けていない追加の測定。

| ID | 設定 | 結果 | 読み取れること |
|---|---|---|---|
| A1 | TimeLimit 30 分 | 訪問（乗車時間 30 分） | `dur(P)` 10 + `t` 20 = 30 で境界ちょうど |
| A2 | TimeLimit 29 分 | **未訪問** | `dur(P)` は TimeLimit に入る |
| A3 | `dur(D)` 120 分、TimeLimit 30 分 | 訪問（30 分） | `dur(D)` は入らない |
| — | `dur(P)` 0 分、TimeLimit 20 分 / 19 分 | 訪問 / 未訪問 | 作業時間 0 なら境界は `t` |
| A4 | 降車地で 10 分待ち、TimeLimit 40 分 | 訪問（40 分） | 乗車後の待ちは入る |
| A5 | 同、TimeLimit 39 分 | **未訪問** | 〃 |
| B1 | Absolute 0 分 | **訪問**（30 分、`detour` 0s） | ドキュメントの式（30 ≤ 20 + 0）なら不可能のはず |
| — | Absolute 9 分 / 10 分（待ちなし） | どちらも訪問 | 〃 |
| B2 | 降車地で 10 分待ち、Absolute 10 分 | 訪問（`detour` 600s） | 待ちは迂回に入る。境界ちょうど |
| B3 | 同、Absolute 9 分 | **未訪問** | 〃 |
| — | Relative 0 / 0.45 / 0.5（待ちなし） | すべて訪問 | ドキュメントの式なら 0 と 0.45 は不可能のはず |
| B4 | 降車地で 15 分待ち、Relative 0.5 | **訪問**（45 分） | 上限 = (10 + 20) × 1.5 = 45 |
| B5 | 降車地で 16 分待ち、Relative 0.5 | **未訪問** | 〃 |
| — | 降車地で 11 分待ち、Relative 0.5 | 訪問（41 分） | 「`dur(P)` + ceil(t × 1.5) = 40」という読み方も違う |
| — | `dur(P)` 0 分、待ち 10 分 / 11 分、Relative 0.5 | 訪問 / 未訪問 | 作業時間 0 なら基準は `t`（上限 30） |
| B6 | 降車地で 1 分待ち、Relative 0 | **未訪問** | 0 は「未設定」ではなく「迂回ゼロ」として効く（待ち 0 分なら訪問） |
| — | Relative 0.45、乗車時間 2610s / 2611s | 訪問 / 未訪問 | 秒単位で切り上げ |
| — | Absolute 600s、乗車時間 2400s / 2401s | 訪問 / 未訪問 | 〃 |
| D1 | `travelDurationMultiple` 2、TimeLimit 30 分 | **未訪問**（50 分 なら訪問） | TimeLimit は車両の速さに合わせて伸びない |
| D3 | `dur(P)` 0 + 車両の追加作業 10 分、TimeLimit 20 分 | **未訪問**（30 分なら訪問） | 追加作業時間も TimeLimit に入る |
| — | TimeLimit 29 分 + `penaltyCost` 1e6 | 未訪問 | 守れないものはペナルティを払って落ちる |
| — | TimeLimit 0 分 | 未訪問（入力としては有効） | 0 は受け付ける |

### 相乗り（途中で他の人が乗り降りする）

一直線上に、車庫(0)・乗車地1(10)・乗車地2(15)・降車地1(35)・降車地2(40) と並べた（数字は分で、移動時間 = 位置の差）。乗降の作業はどれも 5 分。相乗り（乗1 → 乗2 → 降1 → 降2）にしても移動時間は直行と変わらない。増えるのは「相手の乗降 5 分」だけになる。

| ID | 設定 | 訪問順 | 乗車時間（A / B） | 読み取れること |
|---|---|---|---|---|
| C1 | 上限なし | 乗1 → 乗2 → 降1 → 降2 | 35 / 35（`detour` 各 5 分） | 相手の乗降の作業時間は迂回になる |
| C2 | A だけ TimeLimit 30 分 | 乗2 → 乗1 → 降1 → 降2 | 30 / 50 | 縛った人だけが直行になり、縛っていない人にしわ寄せが行く |
| C3 | 2 人とも TimeLimit 30 分 | 乗1 → 降1 → 乗2 → 降2 | 30 / 30 | 相乗りできなくなる |
| — | 2 人とも TimeLimit 35 分 | 乗1 → 乗2 → 降1 → 降2 | 35 / 35 | 相乗りが戻る |
| C4 | 2 人とも Absolute 5 分 | 乗1 → 乗2 → 降1 → 降2 | 35 / 35 | 相手の乗降 5 分 = 迂回 5 分でちょうど収まる |
| C5 | 2 人とも Absolute 4 分 | 乗1 → 降1 → 乗2 → 降2 | 30 / 30 | 1 分足りないと相乗りが解消される |
| — | A に TimeLimit 30 分 + Absolute 60 分 | C2 と同じ | 30 / 50 | 両方指定すると厳しいほうが効く |

### 入力エラー（400）の文言（実測）

| やったこと | エラー |
|---|---|
| 迂回系 + `travelDurationMultiple` ≠ 1（D2） | ``In `vehicles[0]`: `travel_duration_multiple` and `presolve_travel_duration_multiple` must be 1 when some `Shipment.pickup_to_delivery_relative_detour_limit` or `Shipment.pickup_to_delivery_absolute_detour_limit` is set`` |
| 迂回系 + 車両別の行列（`vehicleStartTag` で 2 本） | ``In `vehicles[1]`: `duration_distance_matrix_index` may not be different than 0 when some ... detour_limit is set`` |
| 迂回系 + その shipment の `visitTypes` を `extraVisitDurationForVisitType` が参照（D4） | ``a shipment with pickup-to-delivery detour limits should not have any of its visit tags referenced by any `Vehicle.extra_visit_duration_for_visit_tag` `` |
| 降車だけの shipment に上限を付ける（TimeLimit・Absolute で確認） | ``a shipment with pickup-to-delivery limits should have a `pickups` and a `deliveries` `` |
| TimeLimit が負（D5） | ``` `pickup_to_delivery_time_limit` is negative or NaN``` |
| Relative が負 | ``` `pickup_to_delivery_relative_detour_limit` is invalid``` |

ドキュメントの「車両によって移動時間が変わる場合は迂回に非対応」は、実際には**入力の検証で弾かれる**という形で効いている。黙って無視されるわけではない。TimeLimit は車両別の行列・`travelDurationMultiple`・追加作業時間のどれと組み合わせても 200 だった。

### 守れないときの返り方

- 400 にも、制約を破った解にもならない。その shipment が `skippedShipments` に入り、残りで解が返る。
- `skippedShipments[]` は `{"label": "乗客A"}` だけで、**`reasons` フィールド自体が付かない**（空配列でもない）。時間枠で落ちたとき（`CANNOT_BE_PERFORMED_WITHIN_VEHICLE_TIME_WINDOWS`、[solver-only-mode.md](./solver-only-mode.md) 参照）のような理由コードは返らない。
- 必須の shipment が落ちたことは `metrics.skippedMandatoryShipmentCount` で分かる。
- `penaltyCost` の有無は関係ない。必須（`penaltyCost` なし）でも落ちる。

## 設計への含意

1. **「車内にいる時間」で縛りたいなら TimeLimit に `dur(P)` を足す。** TimeLimit は乗車作業の開始から測る。「乗り終わってから降り始めるまで X 分」にしたいなら `L = X + dur(P)` を送る。逆に「乗り始めてから降り終わるまで X 分」にしたいなら、降車作業は数えられないので `L = X − dur(D)` を送る。
2. **Absolute は「自分の乗車作業以外で余計にかかった時間」。** 他の乗客の乗降の作業時間と、乗車後の待ちが全部ここに積まれる。相乗りで 1 回停まるごとに `dur` ぶん迂回が増えるので、乗降の作業時間が長いほど相乗りしにくくなる（C4 / C5）。
3. **Relative は乗車作業の長い人ほど緩くなる。** 基準が `dur(P) + t` なので、近距離で乗車作業が長い乗客（車いすなど）は、思ったより大きな迂回が許される。`dur(P)` 10 分・`t` 5 分・R 0.5 なら、許される迂回は「直行 5 分の 50% = 2.5 分」ではなく `(10 + 5) × 0.5 = 7.5 分`。
4. **車両ごとの速さの違いを使うなら、迂回系は使えない。** 迂回系は `travelDurationMultiple`・車両別の行列・`extraVisitDurationForVisitType` と併用すると 400 になる。車種別の速度や車いす対応の追加作業時間を入れるなら、乗車時間は TimeLimit だけで組むことになる。TimeLimit は車両の速さで伸びないので、遅い車両に割り当てられた乗客ほど実質的に厳しくなる（D1）。
5. **落ちた理由は自前で出す必要がある。** `reasons` が付かないので、「`dur(P) + t`（最短の乗車時間）が上限を超えていないか」をこちらで計算して見せる。最短で収まるのに落ちた場合は、他の乗客や時間枠との兼ね合いで落ちている。
6. **縛った人のしわ寄せは、縛っていない人に行く（C2）。** 上限は shipment ごとのハード制約なので、一部の乗客にだけ付けると、他の乗客の乗車時間が大きく延びることがある。乗合では、全員に何らかの上限を付けるのが無難。

## 再現方法

```bash
make dev-server   # API サーバー（app/server/.env に GOOGLE_PROJECT_ID）
make dev-web      # http://localhost:5173 → ヘッダーの「エディタ」
```

- Route Studio の「**エディタ**」タブの地点リストで、Pickup・Delivery ごとの `duration` と、Pickup 行の `pickupToDeliveryTimeLimit` を分で設定できる。
- 結果の訪問スケジュールには、delivery ごとに pickup → delivery の時間（`start(D) − start(P)`）と上限が出る。上限を守れずに落ちた shipment には、スキップ欄に設定した上限を添える（`reasons` が返らないため）。
- エディタは座標モード（Google の道路の移動時間）なので、`t` を自分で決められない。境界を確かめるときは、まず上限なしで計算して pickup → delivery の時間を読み、その前後の値を上限に入れる。
  - 例（2026-12-15）: サンプル「東京・2配送（制約なし）」で P1 の `duration` 10 分・D1 の `duration` 15 分にすると、Shipment 1 の pickup → delivery は 26 分 8 秒（`dur(P)` 10 分 + 移動 16 分 8 秒。`dur(D)` は入らない）。上限 26 分でスキップ、27 分で訪問。
- 迂回系（Absolute / Relative）・時間枠で待たせるケース・相乗りのケースは画面からは組めない。リクエストを `POST /optimize` に直接送る（[エビデンスの生データ](./evidence/delivery-duration-time-limit.raw.json) のリクエストをひな形にできる）。

## 未検証（次にやるなら）

- [ ] 座標モード（Google の道路の移動時間）で `t` がどう決まるか。特に `considerRoadTraffic` のように時刻で移動時間が変わる場合
- [ ] `pickups` / `deliveries` に複数の候補（alternatives）があるとき、どの組の `t` が使われるか
- [ ] 座標モードで車両ごとに `travelMode` が違う場合に、迂回系が 400 になるか
- [ ] 1000 件規模で上限を付けたときの解の質・計算時間（上限が厳しいと相乗りの探索が難しくなる）
