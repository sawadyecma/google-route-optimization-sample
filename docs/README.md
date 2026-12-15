# docs

このプロジェクトのドキュメント置き場です。

- [vercel-deploy.md](./vercel-deploy.md) — Vercel デプロイ手順書（web は Basic 認証付き、server は Vercel Functions）
- [avoid-specific-roads.md](./avoid-specific-roads.md) — 特定の道路・区間を避ける／ペナルティを与える調査メモ（自前行列の試作と不採用の経緯）
- [solver-only-mode.md](./solver-only-mode.md) — Route Optimization API を「ソルバーだけ」使う調査メモ（自前の移動コスト行列を注入する構成）
- [pickup-delivery-ride-time.md](./pickup-delivery-ride-time.md) — 乗車・降車の作業時間（duration）と乗車時間の上限（pickupToDelivery*Limit）の仕様と実測。Route Studio の「エディタ」タブで duration と pickupToDeliveryTimeLimit を設定して試せる
  - [evidence/delivery-duration-time-limit.md](./evidence/delivery-duration-time-limit.md) — エビデンス: 降車の作業時間は `pickupToDeliveryTimeLimit` に入らない（実測 13 ケース・生データ付き）
