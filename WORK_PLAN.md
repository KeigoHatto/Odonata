# WORK_PLAN — Odonata Webサイト改修 v1

正典：`C:\Users\javie\OneDrive\ドキュメント\Claude\Projects\起業プロジェクト\Odonata_Web改修指示書_v1.md`
（全文を読まない。各タスクの「参照章」だけを grep / sed で抜き出して読む）

---

## 0｜決定事項（【要判断】タスクの前提）

指示書 §9 未決事項のうち、実装を進めるために先行して確定した扱い。

| # | 項目 | 決定 |
| --- | --- | --- |
| 1 | Heroメインコピー | 暫定案A「サッカーチームのデータを、現場の意思決定につなげる。」で実装。差し替え可能なマークアップにする |
| 2 | カテゴリ語 | アイブロウは「サッカーチーム向け データプラットフォーム」で固定 |
| 3 | 個別記事ページ `/news/{slug}.html` | Phase 2。Phase 1 では TOP のニュース3件は `news.html#アンカー` に張る（リンク切れを作らない） |
| 4 | 実証現場写真 | 許諾未取得のため使用しない（指示書 §2 TOP-05 の「取れない場合は写真なしで進める」に従う） |
| 5 | `guide.html` / `philosophy.html` | 独自CSSの単独ページ。共通ヘッダーの同期対象外とし、表記統一のみ行う |

未記入の【要判断】が出た場合はここに追記されるまで着手しない。

---

## 1｜Phase 1 タスク

上から順に1つずつ。完了したら `[x]` にして同じコミットに含める。

### 共通基盤

- [x] **T01** 共通パーツの単一ソース化（`partials/header.html` / `footer.html` / `icons.html` と `tools/build-partials.mjs`）
  - 参照章：§3 Global Navigation ／ §3 Footer
  - ナビ順＝サービス▾／実績・研究／複雑系アプローチ／料金／会社情報／ニュース
  - 右端＝ログイン（テキスト）／デモを見る（塗り）／資料請求・お問い合わせ（線）
  - Dropdownは2項目・説明文なし。`i-download` はスプライトから削除
- [x] **T02** `assets/site.css` / `assets/site.js` の共通スタイル・Dropdown挙動
  - 参照章：§6-10 可読性 ／ §3「全ページでヘッダーを共通コンポーネント化する」
  - hover / click / キーボードの3経路、Active状態、SPアコーディオン、ダーク時のコントラスト
- [x] **T03** 全ページに `#partial:` マーカーを挿入し、共通パーツを同期
  - 対象：index / approach / service-analysis / service-platform / pricing / research / company / news / contact / privacy
  - 検証：`node tools/build-partials.mjs --check` が通ること

### TOP（`index.html`）

- [x] **T04** 01 Hero（アイブロウ／暫定コピー／サブコピー／CTA2つ／プロダクト画面／ピッチライン）
  - 参照章：§2 01｜Hero ／ §3 TOP｜Hero
  - KPI帯3枚と長文注釈ブロックを削除。3D球体は背景へ後退
- [x] **T05** 02 Odonataでできること（ユースケース3枚・カードごとに主役ビジュアルを変える・注記）
  - 参照章：§2 02 ／ §3 TOP｜Odonataでできること
  - 旧 PROBLEM & SOLUTION と WHAT IS ODONATA を削除
- [x] **T06** 03 2つの提供方法（左右非対称・左=明るい図表／右=暗いUI）
  - 参照章：§2 03 ／ §3 TOP｜2つの提供方法
- [x] **T07** 04 循環図（5ステップ円環・SVG text で文字を保持）
  - 参照章：§2 04 ／ §3 TOP｜循環図
- [x] **T08** 05 実証：筑波大学蹴球部（成果→内容→経緯の順・約5%は大数字にしない）
  - 参照章：§2 05 ／ §3 TOP｜実証
- [x] **T09** 06 なぜOdonataにできるのか（図1枚＋2文／研究・現場・実装／メンバー3名）
  - 参照章：§2 06 ／ §3 TOP｜なぜOdonataにできるのか
  - 学術用語（創発・非線形性・バタフライ効果・More is different）をTOPから全削除
- [x] **T10** 07 導入の流れ（3ステップ）／08 ニュース（3件）／09 CTA
  - 参照章：§2 07・08・09 ／ §3 TOP｜導入の流れ・ニュース・CTA

### 新規ページ

- [x] **T11** `demo.html` を新設（デモ入口／見られる画面3〜5点／資料請求導線）
  - 参照章：§3 お問い合わせ「`/demo.html` を新設する」

### 下層ページ

- [x] **T12** `contact.html`：表記統一・目的の選択肢整理（デモを削除）
  - 参照章：§3 お問い合わせ
- [x] **T13** `company.html`：メンバー3名・統一粒度・チームサマリ1行・法人名表記
  - 参照章：§3 会社情報 ／ §3 法人名表記の推奨
- [x] **T14** `research.html`：成果先出しに順序反転・VOICE削除・タイムラインUI廃止
  - 参照章：§3 実績・研究
- [x] **T15** `pricing.html`：3セクションに簡素化・具体月額と一覧表とFAQを削除・CTA1つ
  - 参照章：§3 料金
- [x] **T16** `service-analysis.html`：6セクションに圧縮・FAQ削除・14倍表記の置換・CTA1つ
  - 参照章：§3 データ分析・伴走支援
- [x] **T17** `service-platform.html`：6セクションに圧縮・画面キャプチャ主役・使い方ガイド内包・CTA2つ
  - 参照章：§3 データプラットフォーム
- [x] **T18** `approach.html`：5セクションに統合・ダーク背景の可読性・Dropdown不動作の修正
  - 参照章：§3 複雑系アプローチ

### 横断

- [x] **T19** `news.html` / `privacy.html` / `philosophy.html` / `guide.html` の表記統一
  - 参照章：§7 表記ルール（CLAUDE.md）
- [x] **T20** 全ページ横断チェック
  - 「株式会社Odonata」「約14倍」「ダウンロード」「澤田」「使い方ガイド（ナビ・Footer）」が0件であること
  - `node tools/build-partials.mjs --check` が通ること
  - 全リンク先ファイルが実在すること

---

## 1.5｜Phase 2（改修指示書 v2：思想ファーストへの転換）

v1 で構築した構造の上に、ブランド表現を「サッカー向けSaaS」から
「スポーツに多様な選択肢を生むための意思決定支援」へ引き上げる。

### 事実確認の結果（v2 §15・§28）

| 項目 | 結果 |
| --- | --- |
| 約70% の意味 | **Precision**（高リスクと判定した選手のうち、実際に傷害が発生した割合）。筑波大学蹴球部 2022–2025年データ、対象は筋肉系・非接触靱帯系・オーバーユース系。指示書v1 §2 TOP-02 で確認済み → **数字は残し、意味が一目で分かる表記にする** |
| 「519ページ」 | 現行サイト・資料ともに該当なし（`grep` 0件）。v1由来の表記は「筑波大学蹴球部で、実証しています。」→ **数字の新規追加はしない** |

### 未解決（人間の対応が必要）

- **生成画像7点がリポジトリに存在しない。** チャット添付のみでディスクに保存されていないため、
  `assets/` に配置されるまで参照しない。スロットと想定ファイル名は §3 に定義する。

### タスク

- [x] **U01** Hero を思想ファーストに再構成（アイブロウ削除／第一メッセージ＝思想／第二メッセージ＝役割／CTA2つ）
  - 参照章：v2 §5・§6・§7
- [x] **U02** Hero ビジュアルを「分析＋プロダクト」構成に作り替え、縦伸びを修正
  - 参照章：v2 §8・§9・§10・§11。`height:auto` / `object-fit:contain` でアスペクト比を維持。ピッチラインは削除
- [x] **U03** 「なぜ複数のデータを横断して見るのか」を Hero 直後へ移動し、重要セクション化
  - 参照章：v2 §12・§13
- [x] **U04** 「Odonataがつなぐもの」を新設（Condition / GPS / Training / Match / Medical / IDP）
  - 参照章：v2 §29-03
- [x] **U05** 「Odonataで読み解けること」を3つに整理（傷害リスク予測／ネットワーク分析／統合分析）
  - 参照章：v2 §14・§15・§16・§17
- [x] **U06** 2つの入口を日本語化しビジュアル差を明確化（分析＝データ主役／プラットフォーム＝プロダクト主役）
  - 参照章：v2 §19〜§23・§27
- [x] **U07** 循環セクションを日本語5ステップに再設計（集める→つなぐ→読み解く→判断する→蓄積する）
  - 参照章：v2 §24・§25・§26
- [x] **U08** 装飾目的の英語見出しを全ページから削除
  - 参照章：v2 §18・§30
- [x] **U09** 冗長コピーの削減とカード偏重レイアウトの整理
  - 参照章：v2 §30・§36
- [x] **U10** レスポンシブ・アクセシビリティ確認（1440/1280/1024/768/390）
  - 参照章：v2 §40・§41

---

## 1.6｜Phase 3（フィードバック反映：画像適用と構成調整）

### 画像アセットの割り当て

`assets/` に格納された生成画像8点＋実画面キャプチャ1点をWeb用の名前にリネームして使用する。

| ファイル名（リネーム後） | 内容 | 用途 |
| --- | --- | --- |
| `photo-hero-tablet.png` | 肩越しにタブレット、奥で練習 | Hero 右側の主役 |
| `photo-dashboard-pitch.png` | ピッチサイドでタブレット（日本語UI） | プラットフォーム側 |
| `photo-devices.png` | Laptop / Tablet / Phone を並べた机上 | プラットフォームから始める |
| `photo-analysis-desk.png` | 立ってラップトップ＋分析画面 | 分析から始める |
| `photo-staff-screens.png` | スタッフが複数の分析画面を操作 | 体制／なぜ横断するのか |
| `app-risk-full.png` | 傷害発生リスク予測の実画面 | 読み解けること・demo |

### タスク

- [x] **V01** 画像をWeb用ファイル名にリネームし、未使用分を整理
- [x] **V02** Heroに「提供するもの」を追加し、右側ビジュアルを写真主役に変更
- [x] **V03** 「なぜ複数のデータを横断して見るのか」を下段へ移動
- [x] **V04** 「Odonataで読み解けること」の見出しをより適切な表現に変更
- [x] **V05** 「Odonataの始め方」の可読性を改善し、プラットフォーム側を作り込む
- [x] **V06** サイクルを円環図に戻す（日本語5ステップは維持）

---

## 1.7｜Phase 4（fvjapan.jp を参考にした構成調整）

### タスク

- [x] **W01** 【バグ】`.sp-platform` の背景が効かず白文字が見えない問題を修正
  - 原因：CSS に文字列 `undefined` が混入し、直後のルールが解釈されていない
- [x] **W02** ノードとエッジ（点と線）の背景モチーフを復活させ、Hero〜セクションに敷く
- [x] **W03** Hero のビジュアルを写真2枚＋ノード背景で再構成
- [x] **W04** Hero直後に「Odonataについて」を新設し、会社情報への導線を置く
- [x] **W05** 「Odonataの始め方」を「事業内容」に変更し、2カテゴリの並列構成にする
  - プラットフォーム／データ分析を「何から始めるか」ではなく「何と何を提供するか」で見せる
  - 分析側の概略図を、実際に分析している写真に差し替える

---

## 2｜Phase 5 以降（今回対象外）

指示書 §8 Phase 2 / Phase 3 を参照。着手しない。

主なもの：`/news/{slug}.html` 個別記事、News と Column の分離、`/research.html` の研究・分析例セクション、
`/service-analysis.html` の分析例③、実証現場写真、デモ環境の本実装、構造化データ、OGP個別設定、英語版 `/en/`。

---

## 1.8｜Phase 35（指示書 v16：「デモを見る」をデモ環境へ直リンク）

指示書：`docs/Odonata_ClaudeCode_指示書_v16_デモ直リンクと残課題.md`。デモURL：`https://odonata-demo.onrender.com/login`

### タスク

- [x] **P35-1** デモURLを1か所（`tools/build-partials.mjs` の `DEMO_URL`）で管理し、パーシャルと本文CTAへ同期できるようにする
- [x] **P35-2** ナビ・フッター（パーシャル）の「デモを見る」をデモURLへ（新しいタブ・`.sr-only` で告知）
- [x] **P35-3** 本文（Hero・ページ末CTA）の「デモを見る」をデモURLへ
- [x] **P35-4** GA4 `demo_click` イベント（`location`：nav / hero / cta_bottom / footer / demo_page）
- [x] **P35-5** `demo.html` を画面紹介ページとして文言更新（上部に「今すぐデモを触る」）
- [x] **P35-6** en版の確認（同等のCTAがあれば同じ変更＋「The demo is in Japanese.」）
  - 結果：en版（ナビ・フッター・本文）にデモ導線は無く、第1CTAは Contact us。変更なし

---

## 1.9｜Phase 36（指示書 v16：料金ページの書き直し）

金額は載せない。「費用の決まり方」はやわらかく。法人登記前は見積書を出さないため「書面でお見積り」を外す。

### タスク

- [x] **P36-1** 【バグ】「費用の考え方」カードの箇条書きで、太字と通常テキストが2列に割れる問題を修正（`.pcard li` の `display:flex`）
- [x] **P36-2** `pricing.html` 本文のコピー差し替え（H1・リード・カード1/2・金額の掲示について・流れ・注記）
- [x] **P36-3** `pricing.html` の meta description / OG description を同じトーンに
- [x] **P36-4** 他ページの「お見積り」「月額制」表記をそろえる（index 最終CTA・contact・service-analysis）
- [x] **P36-5** en版：`en/pricing.html` は無い。同じ文言の英語（"a quote" 等）を同じ方針にそろえる
  - 対象：en/index・en/approach・en/research・en/contact・en/service-analysis

---

## 1.10｜Phase 38〜42（指示書 v17：計測の穴埋めと SEO 自動検査）

指示書：`Odonata_ClaudeCode_指示書_v17_計測と週次自動監査.md`。今回の対象は Phase 38・39・40・42。
Phase 41（デモ環境の計測）は保留（2026-09-26 判断）。Phase 43（週次自動監査）・44 は今回見送り。
Phase 37（v16 の技術的負債）は未着手のまま残っている。

### Phase 38：計測イベントの棚卸しと統一

- [x] **P38-1** 現状のイベント一覧を grep で出す
  - 結果：`demo_click`（デモ環境）/ `click_demo`（demo.html へのリンク。本文からのリンクは0件で実質未発火）/ `click_contact` / `click_login` / `generate_lead`
- [x] **P38-2** `demo_click` を `click_demo` に寄せる（名前の統一）
- [x] **P38-3** 計測を `data-track` / `data-location` 属性で拾う形にし、`partials/analytics.html` に集約する
  - 既存の自動判定（`data-demo` / contact.html / app.getodonata.com）は残し、`data-track` を最優先にした。リンクの無い demo.html 向けの判定は削除
- [x] **P38-3b** `generate_lead` に `purpose`（目的の英字ID：doc / service / onboarding / media / research / other）を付ける。日英フォーム共通
- [x] **P38-4** `docs/analytics.md` を新規作成（イベント一覧・パラメータ・キーイベント）

### Phase 39：UTM のルールと生成ツール

- [x] **P39-1** `docs/utm.md` を新規作成
- [x] **P39-2** `tools/utm.mjs` を新規作成（Node 標準のみ・値のバリデーション付き）
- [x] **P39-3** `package.json` に `utm` スクリプトを追加

### Phase 40：Microsoft Clarity（ID：`yo97743hnq`）

- [x] **P40-1** `partials/analytics.html` に Clarity を追加（ローカルでは読み込まない）
- [x] **P40-2** 全ページへの反映を grep で確認
  - 結果：公開20ページすべてに反映。`kessan.html`（非公開・noindex・GA4も無し）は同期対象外のまま入れない。IDは `yo97743hnq` の1種類のみ
- [x] **P40-3** お問い合わせフォームの入力欄に `data-clarity-mask="true"`
  - 自由記述の5欄（組織名・氏名・メール・役職・本文）。日英とも。選択式（目的・カテゴリ）は個人情報でないため対象外
- [x] **P40-4** プライバシーポリシーに Clarity を追記（GA4 の記載と統合・改定日更新）
  - 英語版のプライバシーポリシーは無い（`en/privacy.html` 無し）。日本語版のみ
- [x] **P40-5** `docs/analytics.md` に Clarity を追記

### Phase 42：SEO・表記の自動検査（`npm run seo`）

- [x] **P42-1** `scripts/banned-words.json` を新規作成
- [x] **P42-2** `scripts/seo-check.mjs` を新規作成（Node 標準のみ・`docs/seo-report.json` に出力）
- [x] **P42-3** `package.json` に `seo` スクリプトを追加し、実行結果を報告（error は直さない）
  - 初回（2026-09-26）：error 12（禁止表現：「一元管理」10・「ダウンロード」2）/ warn 28（title 長さ15・description 長さ12・news 鮮度1）

---

## 1.11｜Phase 50〜56（指示書 v18：株式会社表記と設立のお知らせ／改善ログ WEB-26）

指示書：`Odonata_ClaudeCode_指示書_v18_株式会社表記と設立のお知らせ.md`。2026-10-13 設立（登記完了は 10/22 予定）。
要確認1〜4は「代表取締役」「資本金25万円を載せる」「茨城県つくば市まで」「Odonata Inc.」で実装（2026-10-17 澤田）。
privacy.html の本文は触らない（共通フッターの同期による1行の変更のみ可・2026-10-17 澤田）。

- [x] **P50** `company.html`：会社概要の表・沿革・meta/og description
- [x] **P51** `en/company.html`：会社概要の表・History
- [x] **P52** フッター・コピーライト（partials・guide/philosophy・kessan）
- [x] **P53** 「設立準備中」等の残り・Organization の JSON-LD
- [x] **P54** `news.html`：「株式会社Odonataを設立しました」
- [x] **P55** `npm run seo` の禁止表現リストの更新
- [x] **P56** 検査・sitemap の lastmod・push・本番確認
  - 検査（2026-10-17）：check 通過 / seo error 12（すべて以前からある「一元管理」10・「ダウンロード」2。新ルールは0）・warn 27 / a11y 違反0（作業前と同じ）
  - TOP の「ニュース」欄は news.html から引いておらず固定の3件のため、設立のお知らせは TOP に出ない（未対応・要判断）

---

## 1.12｜Phase 60〜65（指示書 v19：利用規約とプライバシーポリシーの掲載／改善ログ WEB-27）

指示書：`20261206_ClaudeCode_指示書_利用規約とPPの掲載_v19.md`（OneDrive の 20261206_サイト掲載用_利用規約とPP フォルダ）。
正は 2026-11-30 にモンテディオ山形へ提出した版。**本文は一字一句変えない**（見出し・目次・アンカー・リンクだけ足す）。
要確認1〜3は初期値で実装：住所は本文どおり番地まで（company.html は変えない）／英語の社名は Odonata Inc.／英語版は参考訳で日本語版が優先。

- [x] **P60** `privacy.html`：本文を 11/30 版に差し替え（目次 sec-1〜16、title・description）
  - 旧PPの第7条（id="player-data"）が無くなるため、service-platform.html・en/service-platform.html のリンクからアンカーだけ外した
- [x] **P61** `terms.html`（新規）：利用規約（目次 art-1〜29、末尾の右寄せブロック、hreflang）
- [x] **P62** `en/privacy.html`・`en/terms.html`（新規）：参考訳の注記と日本語版へのリンク、hreflang の相互参照
- [x] **P63** フッター（partials・単独ページ）に「利用規約」「Terms of Use」、contact.html の同意文の確認
  - guide・philosophy・kessan のフッターには PP へのリンクが無い（ロゴとコピーライトのみ）ため、手での追加はなし
  - contact.html の同意文は privacy.html を指したまま・文言は変えていない。en/contact.html の同意文は「Privacy Policy (Japanese)」→ /privacy.html のまま（要判断）
- [x] **P64** sitemap（terms・en/terms・en/privacy）、`npm run seo` の privacy.html の一時例外を外す
  - 例外を外したあと privacy・terms（日英）とも error 0。title・description の長さの warn は指示書指定の文言のため残す
- [x] **P65** 本文の一致確認・check / seo / a11y・push・本番確認
  - 本文の一致（2026-12-09）：4ページとも段落ごと・全文とも一致（privacy 89段落／terms 159／en/privacy 90／en/terms 160）
  - 検査：check 通過 / seo error 12（すべて以前からの「一元管理」10・「ダウンロード」2）・warn 35（増えた7件は新ページの title・description の長さ）/ a11y 違反0（作業前と同じ）

---

## 1.13｜指示書 v21：利用規約・PP を 12月3日版に更新（改善ログ WEB-28）

指示書：`20261216_ClaudeCode_指示書_利用規約とPPの12月3日版への更新_v21.md`（v19 と同じ OneDrive フォルダ）。元データの4ファイルは 12/3 版に更新済み。
変更は規約 第9条第3項・第23条第2項、PP 第7条・第12.1項と制定日だけ。本文は一字一句、元データどおり。
改善ログの番号：v21 は Notion で ID 28 を採番（2026-12-16）。※ v19 のコミットは git 履歴から WEB-27 としたが、Notion の ID 27 は別の候補（TOP のニュース欄）だった。

- [x] **R1** `terms.html`・`en/terms.html`：第9条第3項・第23条第2項・制定日（上部と末尾）
- [x] **R2** `privacy.html`・`en/privacy.html`：第7条・第12.1項・制定日（上部と末尾）
- [x] **R3** `sitemap.xml` の4ページの lastmod を実装日に
- [x] **R4** 本文の一致確認・check / seo / a11y・push・本番確認
  - 本文の一致（2026-12-16）：4ページとも12/3版と段落ごと・全文とも一致（privacy 89段落／terms 159／en/privacy 90／en/terms 160）
  - 検査：check 通過 / seo error 12（以前からの「一元管理」10・「ダウンロード」2。規約・PPは0）・warn 35（前回と同じ）/ a11y 違反0（前回と同じ）

---

## 1.14｜正式ドメインを odonata.co.jp に移す（改善ログ WEB-29）

ブランチ `feature/odonata-co-jp` で作業し、プルリクエストで澤田が確認してからマージする（マージ＝本番切り替え）。
前提：odonata.co.jp は 2026-12-15 登録、DNS は Cloudflare（2026-12-16 有効化、レコード0件）。
**決算公告URL `https://getodonata.com/kessan.html` は登記事項のため維持**（転送しない。2026-12-16 澤田判断、変更登記はしない）。
app など getodonata.com のサブドメインは変えない。利用規約・PP の本文（「当社ウェブサイト」の定義に getodonata.com とあり、ドメイン変更後も含む旨の記載あり）は一字一句変えない。

- [x] **D1** `tools/build-sitemap.mjs` の ORIGIN と `sitemap.xml`、`robots.txt` の Sitemap 行
- [x] **D2** 全ページ（ja・en）の canonical・hreflang・og:url・og:image・構造化データを `https://odonata.co.jp` に
- [x] **D3** `npm run seo` に `https://getodonata.com` の残存を error で追加（kessan 関連は例外）、`package.json` の説明
- [x] **D4** `CNAME` を odonata.co.jp に（マージ＝本番切り替え。DNS と Cloudflare の準備ができてから）
  - ブランチ上の検査（2026-12-16）：check 通過 / seo error 12（以前からの「一元管理」10・「ダウンロード」2。旧ドメインの残存は0）・warn 35（前回と同じ）/ a11y 違反0（前回と同じ）
- [x] **D5** 検査（check / seo / a11y）・本番確認（odonata.co.jp・getodonata.com の転送・kessan.html の200・app のログイン）
  - 2026-12-16 マージ（PR #1）後の本番確認：odonata.co.jp 200（HTTPS可）、www.odonata.co.jp → odonata.co.jp 301、getodonata.com / www（パス・クエリ維持）→ odonata.co.jp 301、getodonata.com/kessan.html 200（Cloudflare Worker `getodonata-kessan` が odonata.co.jp/kessan.html を返す）、app・nagoya・yamagata はログイン画面へ（変更なし）
  - Cloudflare（getodonata.com）：@ の A 4件と www を Proxied に変更、Redirect Rule「getodonata.com to odonata.co.jp (keep kessan.html)」、Worker ルート `getodonata.com/kessan.html`
  - 残り：GitHub Pages の Enforce HTTPS（リポジトリ管理者）、GA4・Clarity・Search Console のドメイン変更

## 1.15｜問い合わせ先を共有アドレス contact@odonata.co.jp に揃える

2026-12-21 澤田判断。Google Workspace（横田の1アカウント）と、メンバー全員に届くグループ contact@odonata.co.jp の設定が完了したため。
ブランチ `feature/contact-address` で作業し、プルリクエストで澤田が確認してからマージする。

- [x] **C1** 問い合わせフォームの送付先 `CONTACT_TO`（`contact.html`・`en/contact.html`）を横田の個人Gmailから contact@odonata.co.jp に
- [x] **C2** プライバシーポリシー「お問い合わせ窓口」の E-mail（`privacy.html`・`en/privacy.html`）を odonata913@gmail.com から contact@odonata.co.jp に。本文のほかの文言と制定日は変えない
- [x] **C3** `sitemap.xml` の lastmod 更新、検査（2026-12-21：check 通過 / seo error 0 / a11y 違反0）
- [ ] **C4** マージ後、フォームから試しに送って contact@ のメンバー全員に届くか確認
- 申し送り：アプリ側（app.getodonata.com）にプライバシーポリシーの問い合わせ先が載っていれば、同じく揃える
