# Claude Code指示書：ブログのアフィリエイトリンク配置修正 P1〜P6

- 対象プロジェクト：「3.沖縄海外発信戦略」
- 作業フォルダ：Mac `~/okinawa_media/blog`（Astro、GitHub: koenoteapp-star/just-okinawa-blog、main）
- 根拠資料：リンク配置監査（2026-12-12、全64ページ実測）。要点は本書に転記済みなので、監査ファイルの読み込みは不要。
- モデル：claude-sonnet-4-6 固定。サブスク枠のみ。

## 目的

ブログ48記事中31記事がアフィリエイトリンクゼロで、収益が発生していない。監査で整理した優先修正P1〜P6を実施し、リンクを「記事末尾の汎用ブロック」から「本文の意思決定の瞬間（宿・レンタカー・フェリー・ツアーを決める箇所）」へ置き直す。

## リンクURLのルール（厳守）

- 新しいアフィリエイトURLを発明しない。各プログラムのリンクは、既存ページで実際に使われているものをそのままコピーして使う：
  - Booking.com：既存ページ（例：hidden-beach-okinawa）のCJ経由リンクURLをそのまま使う
  - Discover Cars：ishigaki-island-travel-guide の「Getting Around Ishigaki」節にあるリンクURLをそのまま使う（一般リンク https://www.discovercars.com/?a_aid=justokinawa が元）
  - GetYourGuide／Viator／Klook：既存ページの該当プログラムのリンク形式をそのまま使う
- アンカーテキストは目的地・内容が分かる具体的なものにする（既存の良い例：「Compare rental car prices at Ishigaki Airport」「Book a Kabira Bay glass-bottom boat tour」「Search Ishigaki accommodation」）。汎用の「Booking.com Okinawa」「Viator Okinawa」は新規では使わない。

## 実施内容

### P1. /islands/yaeyama/ にリンク新設
ハブページなのにリンクゼロ。/islands/miyako/ の「Before you go」型を移植し、本文の判断文（フライト・フェリー・拠点宿泊）の直後に、宿泊（Booking.com）・フェリー／ツアー（Viator または Klook）・レンタカー（Discover Cars）を置く。

### P2. ガイド2本に Booking.com 追加
- ishigaki-island-travel-guide：「Accommodation: Books out fast in summer. Reserve early.」の直後
- kerama-islands-beaches-guide：宿泊推奨と「Book early for July–August」の直後
アンカーは「Search Ishigaki accommodation」「Search Kerama accommodation」等、目的地名入り。

### P3. Discover Cars を「車で」と書いた記事の Getting There 節へ横展開
対象：Ep.023（那覇から車で2時間）、Ep.024（"A rental car is the easiest way"）、Ep.031（那覇空港から車で90分）、Ep.025（石垣市街から車で30分）、Ep.034（那覇から車で50分）、久高島 Ep.035（那覇から車で40分）。他にも本文で車移動を明記している記事があれば同じ基準で追加してよい。配置パターンは石垣ガイドと /plan/ の既存配置をコピー。

### P4. フェリー記事にフェリー／ツアーリンク追加
- 西表 Ep.022（iriomote-boat-only-island-ep022）：石垣港からの高速フェリーと港の選択が本文の中心。Getting There 節内にツアー／体験リンク（Viator・Klook・GetYourGuide のうち既存形式があるもの）
- 慶良間ガイド／Ep.015（kerama-blue-okinawa-ep015）：「they sell out. Book in advance」の箇所に対応するリンク
- 久高島 Ep.035：安座真港フェリー節

### P5. 末尾汎用ブロック型エピソードの配置修正
Ep.041・Ep.040・Ep.039・Ep.035 は、終盤の区切り線ブロックに GetYourGuide＋Viator を定型で並べる配置。リンクを本文の該当節へ移し、アンカーを記事内容に合わせる。特に Ep.040 は本文が「予約は取れない、並べ」と言っているのに「Find Naha restaurants on GetYourGuide」を置いており文脈と逆行しているので、そのリンクは外すか、本文の文脈に合う体験リンクへ置き換える。同じ型の末尾汎用ブロックがある新しいエピソード記事（EP043・EP046を含む）があれば、同じ基準で扱う。

### P6. コメント誘導CTAを予約リンクに置換
- water-buffalo-taketomi-ep032：末尾CTA「ferry and tour details が欲しければコメントして」を、水牛車ツアー／フェリーの予約リンクに置換
- zamami-island-kerama-ep033：Ep.008（zamami-island-beach）の配置をそのまま移植

## 制約

- 変更はリンクの追加・移動・置換と、アンカー文言のみ。本文の文章そのものは書き換えない（リンクを付けるために既存文中の語句をアンカー化するのは可）。
- 事実情報（所要時間・料金・運行情報など）は追加・変更しない。
- 作業後に `npm run build` を実行し、成功を確認する。
- コミットは1回にまとめる（メッセージ例：「Add affiliate links at decision points (audit P1-P6)」）。
- push は試みてよいが、SSH経由では認証で失敗する想定。失敗したら無理に解決しようとせず、コミット済みの状態で報告する（push はクマ側で別途行う）。
- 本番デプロイの確認は不要（Netlify側の都合で反映は後日になる）。

## 報告形式（短く）

- 変更したファイルの一覧
- ページごとに、追加・移動したリンクの「プログラム／アンカー／挿入箇所」
- ビルド結果（成功／失敗）
- コミットのハッシュと、push の成否
- 判断に迷って見送った項目があれば、その理由
