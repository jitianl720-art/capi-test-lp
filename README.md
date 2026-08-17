# X CAPI 検証用テストLP

X広告のコンバージョンAPI（CAPI）計測を検証するためのテストページです。
実在のサービスではなく、査定の申込は受け付けていません。

- `index.html` … 入口ページ（`?twclid=xxx` をthanksへ引き継ぎ）
- `thanks.html` … サンクスページ（CVイベント `form_complete` の発火ポイント）

GTMベースコードは `GTM-PLACEHOLDER` の箇所を実際のコンテナIDに差し替えて使用します。
