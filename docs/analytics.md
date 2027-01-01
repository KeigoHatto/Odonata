# アクセス解析（GA4・Microsoft Clarity）

計測コードは `partials/analytics.html` の1か所だけにある（`node tools/build-partials.mjs` で全ページのヘッドへ同期。非公開の `kessan.html` は対象外）。
GA4 の測定ID：`G-X3FK9YCZG5`。ページに直接 `gtag('event', …)` を書かない。Clarity は下の「Microsoft Clarity」。

## イベント

| イベント名 | いつ送るか | パラメータ | 判定のしかた |
|---|---|---|---|
| `click_demo` | 「デモを見る」系のリンク（デモ環境 `DEMO_URL` への直リンク）を押した | `location` | `<a data-demo="位置">`。値がそのまま `location` になる |
| `click_contact` | 「資料請求・お問い合わせ」（`contact.html` へのリンク）を押した | `location` | `href` が `contact.html` を指すリンク（`?purpose=` や `#` 付きも含む） |
| `click_login` | ログイン（`app.getodonata.com`）へのリンクを押した | `location` | `href` が `https://app.getodonata.com` で始まるリンク |
| `generate_lead` | お問い合わせフォームの送信完了 | なし | formrun での送信後に開く `contact-thanks.html` が、`document` に `odonata:lead`（`CustomEvent`）を dispatch する |
| （任意） | `data-track` を付けた要素を押した | `location` | `data-track="イベント名"`。下の「ボタンを増やすとき」 |

- `generate_lead` は、送信が成功して完了ページが開いた時点で1回だけ送る（2027-01 に formrun へ移行。それ以前はメール作成画面を開いた時点の数なので、前後の数は比べられない）。完了ページを直接開いたとき・再読み込みしたときは送らない。
- 英語版はフォームがなくメールで受けるため、`generate_lead` は出ない。
- ページビュー（`page_view`）は GA4 の自動計測に任せる。

### `location` の値

優先順位：`data-demo` の値 → `data-location`（`data-track` のときのみ）→ 祖先の `data-ga-location` → `header` / `footer` 要素の中 → 祖先 `section` の `id` → `<ページ名>_page`。

| 値 | 場所 | 付け方 |
|---|---|---|
| `nav` | ヘッダーの「デモを見る」 | `data-demo`（`partials/header.html`） |
| `hero` | ファーストビューのボタン | `data-demo` / `data-ga-location`（index） |
| `cta_bottom` | ページ末CTAの「デモを見る」 | `data-demo` |
| `footer` | フッター | `data-demo` / `data-ga-location`（`partials/footer*.html`） |
| `demo_page` | demo.html 上部の「今すぐデモを触る」 | `data-demo` |
| `contact` | contact.html 本文の「デモを触る」 | `data-demo` |
| `header` | ヘッダーの「資料請求・お問い合わせ」「ログイン」 | `data-ga-location`（`partials/header*.html`） |
| `service_card` | index のサービスカード | `data-ga-location` |
| `footer_cta` | index のページ末CTAの「資料請求・お問い合わせ」 | `data-ga-location` |

`click_demo` は `data-demo` の値、それ以外は `data-ga-location` などから決まるため、同じページ末CTAでも `click_demo` は `cta_bottom`、`click_contact` は `footer_cta` になる（index のみ）。

### お問い合わせの目的

目的別の内訳は formrun の回答一覧で見る（GA4 へは送らない）。`contact.html?purpose=…` で目的を選んだ状態にできる：`doc`（資料請求）/ `service`（サービスについて）/ `onboarding`（導入・実証について）/ `media`（取材・メディア）/ `research`（共同研究・連携）/ `other`（その他）。

## ボタンを増やすとき

JS は書かない。HTML に属性を足すだけにする。

```html
<a href="…" data-track="click_contact" data-location="pricing_card">資料請求・お問い合わせ</a>
```

- `data-track` は上の自動判定より優先される。イベント名は既存の名前を使い、新しい名前を作る前にこの一覧を更新する
- `data-location` を省くと、祖先の `data-ga-location` などから自動で補う
- デモ環境へのリンクは `data-track` ではなく `data-demo="位置"` を使う（`href` を `DEMO_URL` へ同期するため）
- 値は半角英小文字とアンダースコアのみ

## GA4 側の設定

| 設定 | 対象 | 状態 |
|---|---|---|
| キーイベント | `generate_lead`、`click_demo` | GA4 → 管理 → イベント で「キーイベントとしてマーク」 |
| カスタムディメンション（イベント範囲） | `location`、`purpose` | GA4 → 管理 → カスタム定義。登録しないとレポートでパラメータ別に見られない |
| クロスドメイン | `getodonata.com`、`odonata-demo.onrender.com` | 設定済み（2026-09-26） |

## Microsoft Clarity

クリック・スクロール・マウスの動きの録画とヒートマップで、ページ上のどこで迷ったかを見る。

| 項目 | 内容 |
|---|---|
| プロジェクトID | `yo97743hnq`（`partials/analytics.html` の1か所だけ） |
| 読み込み | 公式スニペットを `async` で読み込む。`localhost` / `127.0.0.1` / `file:` では読み込まない（自分の確認作業と `npm run a11y` の検査が録画に混ざらないように） |
| マスク | Clarity 側の設定（バランス）。お問い合わせフォームは formrun の埋め込み（別ドメイン）なので、入力内容は録画に入らない |
| GA4 連携 | 設定済み（Clarity → Settings）。GA4 のセグメントから録画を開ける |
| プライバシーポリシー | `privacy.html` の「5. Cookie・アクセス解析」に記載 |

- サイト内に自由記述の欄を足すときは、 `data-clarity-mask="true"` を付ける
- 表示速度への影響：スニペットは `async` で HTML の解析を止めない。読み込み後に録画用のスクリプト（`clarity.ms`）が追加で取得される

## 確認のしかた

1. 本番ページを開き、GA4 → レポート → リアルタイム（または DebugView）を表示する
2. 「デモを見る」「資料請求・お問い合わせ」を押し、`click_demo` / `click_contact` と `location` が出るか見る
3. 実装とこの一覧のずれは、`git grep -n "send('" partials/analytics.html` で確かめる
