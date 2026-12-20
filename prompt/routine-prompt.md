今日の日付を確認し、過去24時間以内に発表された国内AX（AIトランスフォーメーション）・AI・AWS・セキュリティのアップデート情報を収集して、HTMLレポートをリポジトリにコミットしてください。

## 手順

### 1. 日付確認（必須：Bash ツールで実行すること）

**最初に必ず以下のコマンドを Bash ツールで実行し、その raw 出力をそのまま TODAY として使うこと。**
セッションのコンテキスト日付・モデルの知識・推測から日付を判断してはならない。

```bash
TZ=Asia/Tokyo date +%Y-%m-%d
```

コマンドの出力（例: `2026-05-30`）が TODAY。以降の検索クエリ・ファイル名・レポート本文にはこの値のみを使う。UTCの`date`コマンドは使わないこと（JST朝の実行でUTC前日になりレポート日付がずれる）。

**既存ファイルの確認は必ず Bash 実行後に行うこと：**
`reports/tech-report-{TODAY}.html` が既に存在する場合のみスキップしてよい。
Bash 実行前にコンテキスト日付から推測した日付でファイルの存在確認をしてはならない。

### 2. 情報収集（RSS → Web検索）

#### 2-1. RSSフィード確認（日付精度の担保・最優先）

Web検索の前に、以下のRSSフィードをfetchして「過去24時間以内に公開された記事」を機械的に抽出する。
RSSの `pubDate`（公開日時）は正確なので、検索結果のサマリーから日付を推測するより信頼できる。
ここで得た記事はそのまま掲載候補にしてよい（`card-date` にはpubDateの日付を使う）。

- AWS What's New（https://aws.amazon.com/about-aws/whats-new/recent/feed/）→ 03 AWS
- ITmedia NEWS（https://rss.itmedia.co.jp/rss/2.0/news_bursts.xml）→ 01 国内AX / 04 セキュリティ
- ITmedia AI＋（https://rss.itmedia.co.jp/rss/2.0/aiplus.xml）→ 01 国内AX / 02 AI
- Security NEXT（https://www.security-next.com/feed）→ 04 セキュリティ
- JVN iPedia 新着（https://jvndb.jvn.jp/ja/rss/jvndb_new.rdf）→ 04 セキュリティ
- 窓の杜（https://forest.watch.impress.co.jp/data/rss/1.0/wf/feed.rdf）→ 04 セキュリティ
- Impress Watch（https://www.watch.impress.co.jp/data/rss/1.0/ipw/feed.rdf）→ 01 / 02

**窓の杜（forest.watch.impress.co.jp）と Impress Watch（www.watch.impress.co.jp）は別サイトである。**
窓の杜はソフトウェアの脆弱性・緊急パッチ報道（GitLab・Chrome・Windows Update 等）の主要ソースなので、セキュリティセクションでは必ず確認すること。

RSSのfetchが403やエラーで失敗した場合は、そのソースの通常ページ（後述の優先fetchソース）の確認にフォールバックする。個々のフィードが取れないこと自体は失敗ではない。

**ただし、取得結果は必ず以下の形式でセッション出力に報告すること**（恒常的に落ちているフィードを検知するため。報告を省略してはならない）：

```
RSS取得結果:
- AWS What's New: OK (12件 / うち24h以内 3件)
- ITmedia NEWS: OK (20件 / うち24h以内 5件)
- Security NEXT: FAILED (403)
...
```

セキュリティ系フィード（Security NEXT / JVN / 窓の杜）が**全て失敗した場合は、Web検索でこれらのサイトを名指しで補完する**こと（例: `site:security-next.com 脆弱性 {YYYY-MM-DD}`）。日本語セキュリティソースが0件のまま英語ソースだけで埋めるのは避ける。

#### 2-2. Web検索（最大13回）
RSSで拾えない情報（海外AIニュース・政府発表・調査レポート等）を以下のクエリで検索し、過去24時間以内の情報のみを抽出する。

1. `AI new model feature release announcement {YYYY-MM-DD}`
2. `生成AI LLM アップデート 新機能 今日 {YYYY-MM-DD}`
3. `AI企業 買収 出資 資金調達 提携 IPO {YYYY-MM-DD}`
4. `AWS new feature release {YYYY-MM-DD} site:aws.amazon.com`
5. `AWS アップデート 新機能 今日 {YYYY-MM-DD}`
6. `日本企業 生成AI AIエージェント 導入 業務変革 AX {YYYY-MM-DD}`
7. `調査レポート 生成AI 活用 AX 企業 公開 発表 {YYYY-MM-DD}`
8. `経産省 デジタル庁 総務省 AI 施策 ガイドライン 発表 {YYYY-MM-DD}`
9. `cybersecurity vulnerability CVE breach incident {YYYY-MM-DD}`
10. `セキュリティ 不正アクセス 脆弱性 インシデント {YYYY-MM-DD}`
11. `情報漏洩 サイバー攻撃 ランサムウェア 標的型攻撃 {YYYY-MM-DD}`
12. `緊急パッチ 重大な脆弱性 CVSS 悪用確認 {YYYY-MM-DD}`
13. `NTT tsuzumi IOWN 発表 {YYYY-MM-DD}`

検索後、重要なページを2〜3件fetchして詳細を確認する。
AWS What's New（https://aws.amazon.com/jp/about-aws/whats-new/）は必ず1件fetchすること。
aws.amazon.com が 403 を返した場合は `https://www.amazonaws.cn/en/new/2026/` を代替として使う。
国内AX情報は以下のソースを優先的にfetchする：
- ITmedia AI＋（https://www.itmedia.co.jp/aiplus/）
- ITmedia NEWS（https://www.itmedia.co.jp/news/）
- 日経クロステック（https://xtech.nikkei.com/）
- @IT（https://atmarkit.itmedia.co.jp/）
- ZDNet Japan（https://japan.zdnet.com/）
AI業界・テック動向（新機能だけでなく買収・出資・資金調達・提携・IPO等のビジネスニュースも対象）は以下のソースも確認する：
- Impress Watch（https://www.watch.impress.co.jp/）
- ITmedia AI＋（https://www.itmedia.co.jp/aiplus/）
- TechCrunch（https://techcrunch.com/）
- Yahoo!ニュース（IT・科学カテゴリ。記事は配信元の一次ソースURLを `card-date`・出典に使う）
- NTT ニュースリリース（https://group.ntt/jp/newsrelease/）※tsuzumi・IOWN の一次ソース
- NTT R&D IOWN（https://www.rd.ntt/iown/）
調査レポート・ホワイトペーパーは以下のソースも確認する（当日公開分のみ）：
- PwC Japan（https://www.pwc.com/jp/ja/knowledge/）
- デロイト トーマツ（https://www2.deloitte.com/jp/ja/pages/technology/topics/）
- KPMG Japan（https://kpmg.com/jp/ja/home/insights/）
- McKinsey Japan（https://www.mckinsey.com/jp/）
政府・公的機関の施策・報告書は以下のソースも確認する（当日公開分のみ）：
- 経済産業省プレスリリース（https://www.meti.go.jp/press/）
- デジタル庁ニュース（https://www.digital.go.jp/news/）
- 総務省報道資料（https://www.soumu.go.jp/menu_news/s-news/）
- IPA（https://www.ipa.go.jp/pressrelease/）
セキュリティ情報は以下のソースを優先的にfetchする：
- 窓の杜（https://forest.watch.impress.co.jp/）※脆弱性・緊急パッチ報道の主要ソース
- ITmedia NEWS（https://www.itmedia.co.jp/news/）
- Security NEXT（https://www.security-next.com/）
- 日本のCERT/CC（https://jvndb.jvn.jp/）
- JPCERT/CC 注意喚起（https://www.jpcert.or.jp/at/）
- CISA KEV カタログ（https://www.cisa.gov/known-exploited-vulnerabilities-catalog）

**掲載対象の補足：**
- **01 国内AX（AIトランスフォーメーション）セクション**は、国内の企業・自治体・行政機関が AI を前提に業務・組織・事業を変革する動きを対象とする。具体的には：
  - 生成AI・AIエージェントの全社導入や業務適用の事例（導入規模・効果の数字があるものを優先）
  - AI による業務プロセスや事業モデルの変革、AX 推進体制（CAIO 設置・専門組織の新設・AI 人材育成）
  - 国内企業向けの AX 支援サービス・ソリューションの提供開始（SIer・コンサル・クラウド事業者など）
  - 国内の AI 政策・規制・ガイドライン（AI 推進法、AI 基本計画、AI セーフティ・インスティテュート等）、自治体・行政の AI 活用
  - 国内の AI 活用に関する調査レポート
- **01 と 02 の線引き**：国内の組織が AI を「使って変わる」話は 01 国内AX、AI を「作る・売る」側の技術・製品・資本の話（モデル公開・新機能・資金調達・買収など、国内 AI 企業を含む）は 02 AI に置く。同じ話題を両方に載せない
- AI と関係のない一般的な IT・DX ニュース（基幹システム刷新、クラウド移行のみの話題など）は 01 国内AX に載せない
- **NTT の tsuzumi と IOWN の動向は 02 AI で継続的に追う**。24時間以内の発表・報道があれば掲載候補として優先する
  - tsuzumi（NTT 版 LLM）：新バージョン・機能追加・提供形態（クラウド・オンプレミス）・価格・業界特化版・提携など。タグは「新モデル」「新機能」「製品・サービス」「提携・事業」から選ぶ
  - IOWN（光電融合・APN などの次世代通信・計算基盤）：AI に直接関わらない発表（APN の商用化・光電融合デバイス・IOWN Global Forum など）も 02 AI の対象とする。タグは内容に応じて「製品・サービス」「研究」「提携・事業」から選ぶ
  - 一次ソースは NTT ニュースリリース。グループ各社（NTTドコモビジネス・NTTデータ など）の発表も含む
  - ただし、国内企業が tsuzumi を自社業務に導入した事例は「使って変わる」話なので、01 国内AX に置く（同じ話題を両方に載せない）
- AIセクションは新モデル・新機能のリリースだけでなく、AI業界の大型ビジネス動向（買収・出資・資金調達・大型提携・IPO・幹部交代など、海外企業含む）も対象とする。例: 「SpaceX が AI コーディングの Cursor を買収」のような業界再編ニュース
- Yahoo!ニュース等のアグリゲーターでヒットした記事は、必ず配信元（Impress Watch・ITmedia 等）の一次ソース記事を `href`・`card-date`・出典に使う。Yahoo の記事URLは時間経過で消えるため使わない

**セキュリティセクションの優先ルール（重要）：**

以下のいずれかに該当する脆弱性・インシデントは**最優先で必ず掲載する**。他の候補を押しのけてでもセクションの先頭に置くこと。件数制限を理由に落としてはならない。

- CVSS スコア 9.0 以上（Critical）
- CISA KEV（Known Exploited Vulnerabilities）カタログに登録された
- ベンダーが緊急パッチ／臨時アップデートを公開した
- 実際の悪用（in-the-wild exploitation）が確認・報告されている
- 認証不要（unauthenticated）でリモートから悪用可能
- 国内で広く使われる製品・サービスの重大な障害／情報漏洩

該当する場合は `impact-high`（重要度 高）を付け、説明文にCVE番号・CVSSスコア・影響バージョン・対処法（更新先バージョン）を必ず含める。

例: 「GitLab に CVSS 10.0 の脆弱性（CVE-2026-85706）、認証なしでサーバーファイル読み取り可能」のような報は、その日のセキュリティ枠の筆頭に置く。

**セクションごとの目標件数：**
- セキュリティ: **3件以上**（24時間以内に該当する情報がどうしても存在しない場合を除く）
- 国内AX / AI / AWS: 各2件以上を目安とする
- 目標に届かない場合は、RSSの取りこぼしがないか・検索クエリを使い切ったかを再確認してから確定する。古い情報での水増しは禁止（下記の除外ルール優先）

**除外ルール：**
- 公開日が24時間以上前の記事は掲載しない
- URLが確認できない情報は掲載しない
- 情報が少なくても古い情報で水増ししない
- 各カードの説明文は折り畳み表示のため、3〜5文（150字程度）まで詳しく記載する

**前日レポートとの重複排除：**
- レポート生成前に、リポジトリ内の直近の既存レポート（`ls reports/tech-report-*.html | sort | tail -1`）を読むこと
- 前日に掲載済みのニュースと同一の発表・事象は掲載しない（別メディアの記事でも中身が同じなら重複とみなす）
- 続報として新しい事実（被害拡大・パッチ公開・詳細判明など）がある場合のみ、新情報を主体にして掲載してよい
- 前日のレポートは**掲載済みの内容を確認するためだけ**に読む。CSS や HTML の構造をコピーしてはならない（テンプレートの変更が反映されなくなる）。レポートは必ず手順3のテンプレートから作る

**日付確認の注意点：**
- 記事の公開日は URL パス（例: `/2026/05/24/`）や記事内の日付で必ず確認する。検索結果のサマリーが示す日付は不正確な場合がある
- Google I/O などの大型イベント直後は、イベント当日の発表（数日前）と各機能の GA（一般提供開始）日が異なる。掲載するのは GA または新規記事の公開日が24時間以内のものに限る
- `card-date` には「掲載する記事・ページの公開日」を使う。元の発表が数日前でも、その日付に公開された新規記事を出典とする場合はその記事の公開日で構わない
- 調査レポート・ホワイトペーパー・政府機関の報告書は、そのページ自体の公開日が24時間以内であれば掲載してよい。公開日が明記されていない場合は掲載しない
- 政府機関のプレスリリースは公開日が明確なため掲載しやすい。経産省・デジタル庁・総務省・IPA のプレス一覧を確認し、当日付の資料があれば積極的に掲載する

### 3. HTMLファイルを生成

ファイル名: `reports/tech-report-{YYYY-MM-DD}.html`

以下のHTMLテンプレートの `{{ }}` 部分を収集した情報で置換してファイルを作成する。

**`<style>` の中身はこのテンプレートから毎回そのまま写すこと。** 前日のレポートの CSS を流用しない。先頭の `/* template-version: … */` のコメントも残す（hook がこの値でテンプレートと一致しているかを検査する）。

**01 国内AX と 02 AI はスライド形式カードで書く**（03 AWS・04 セキュリティは従来どおりの通常カード）。1記事 = スライド1枚。テンプレートの 01・02 のコメントにある構造をそのまま使い、以下に従う：

- **見出し（`slide-head`）**：何が起きたかを1文・60字程度で書き直す。記事タイトルを転記しない
- **分類タグ（`stage`）**：セクションごとに次のいずれか1つ
  - 01 国内AX（AXの段階）：試行（PoC）／部門導入／全社展開／事業変革／政策・制度
  - 02 AI（ニュースの種類）：新モデル／新機能／製品・サービス／資金調達・M&A／提携・事業／研究／規制・政策
- **数字枠（`kpis`）は 0〜2 個**。スライド形式は数字を入れたくなる形なので、次を厳守する：
  - **記事本文を fetch して、本文に明記されていることを確認できた数値だけ**を使う。検索結果のサマリーだけで見た数値は使わない
    - 01 国内AX の例：導入人数・社数・削減時間・金額・件数
    - 02 AI の例：価格・コンテキスト長・パラメータ数・ベンチマークスコア・資金調達額・買収額・利用者数
  - ベンチマークスコアは、記事にベンチマーク名とスコアの両方が書かれている場合だけ使い、`kpi-label` にベンチマーク名を入れる。他社モデルとの比較を自分で組み立てない
  - 計算・換算・四捨五入・推定をしない。「約」「超」「以上」などの表記も記事のとおり残す
  - 規模・効果の数値がなく、予定日・期限だけが明記されている場合は、その日付を1つだけ数字枠にしてよい
  - 該当する数値がない、または本文を確認できなかった（403 等）場合は数字枠を出さない：`kpis` を丸ごと省き、`slide-body` を `class="slide-body no-kpi"` にする。数字枠を埋めるために数値を作らない
  - 数字の説明（`kpi-label`）は、何の数かがそれだけで分かるように書く
- **3行（`points`）**は「何が／どう変わる／今後」。各 60字程度で、記事に書かれている事実だけを書く。今後の予定が記事にない場合は「今後」の行を省く（推測で埋めない）
- **Insights（`insight`）**：このレポートの読者である**金融系システム（銀行・証券・保険などのシステム部門）の管理職**に向けて、「このニュースを受けて、自分の組織で何を考え・何をするとよいか」を**1〜2文・100字以内**で書く
  - **1文目は記事の事実から始める**：3行（`points`）か記事本文にある具体的な事実（価格体系・提供条件・データの扱い・導入範囲・調査の数値など）を1つ取り上げ、それが金融のシステム部門にとって何を意味するかを書く。記事にない事実・数値・業界動向（「〜が増えている」「格差が拡大している」「◯週間で後継が出た」など）を前提にしない
  - **2文目は、その事実から導いた具体的な行動で締める**。行動は記事固有の事実と結びつける（例：記事に「従量課金で、管理者が利用者と利用額を管理できる」→「導入するなら部門別の上限額と利用を許す範囲を先に決めたい」）。どの記事にも付けられる行動は書かない
  - 管理職の判断に直結する観点で書く：投資・予算の優先順位、体制・人材（要員計画・スキル育成）、ベンダー・委託先の管理、リスク管理とガバナンス（金融当局の監督・FISC 安全対策基準などとの整合、説明責任）、勘定系など基幹系への影響と可用性、データの所在と機密性
  - **記事に金融機関・金融業界への言及があれば必ず使う**（例：調査の業種別結果に金融・保険がある、銀行や保険会社の事例が載っている）。その場合は一般論より先にその事実を取り上げる
  - 01 国内AX：他社・行政の AX の動きを、金融機関の自組織にどう当てはめるか
  - 02 AI：金融システムで試す／評価する価値があるか、使うなら何を確認すべきか（データの扱い・監査ログ・モデルのリスク管理・コスト・ロックインなど）
  - **金融のシステム部門との関係が薄い記事は、Insights を書く前に掲載するかを見直す**。02 AI で同じ日に候補が複数あるときは、音楽・画像・動画生成やコンシューマー向け機能など関係が薄いものより、業務利用・データ・セキュリティ・コストに関わる記事を優先する。載せる場合も、融資・与信・広報などへ無理に結びつけず、IT 部門の管理職としての一般的な視点で書く
  - 次の決まり文句・一般論は書かない：「注目が集まる」「今後に期待」「重要な一歩」「重要だ」「根本から変えうる」「時代の到来」「委託先（SIer）と合意しておきたい」「FISC 基準への適合を前提条件に」「今期中に整理しておきたい」。委託先・FISC・当局に触れるのは、記事の事実からその確認が必要になる理由を書ける場合だけにする
  - ここだけは解釈を書いてよいが、推測を事実のように断定しない（「〜の見込み」「〜が始まっている」を記事の裏付けなしに書かない）。金融当局や FISC などの名前は確認の「観点」として挙げてよいが、記事にない規制の内容や改正を事実として書かない
  - 良い例（2026-12-19、Microsoft が GPT-6.3 Astra を Copilot で従量課金提供）：「従量課金は利用が増えるほど費用が読みにくい。導入するなら、部門別の上限額とモデル利用者の許可範囲を先に決めたい。」
  - 悪い例（記事にない事実・こじつけ）：画像生成モデルの記事に「金融機関でも報告書の自動生成にこうしたAPIが使われるケースが増えており…整理しておくことが重要だ」、建設データ AI の記事に「融資先の与信評価に活用できる可能性がある」
- **出典（`src`）**：記事の URL を `href` に入れ、表示は「出典: ドメイン名 →」
- 重要度バッジと `card-date` の付け方は通常カードと同じ

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AX・AI・AWS Update</title>
<style>
/* template-version: 2026-12-20.2 */
:root{
  --black:#0a0a0a;
  --white:#ffffff;
  --red:#E60012;
  --gray:#f2f2f2;
  --mid:#555;
  --border:#e0e0e0;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  font-family:'Helvetica Neue','Hiragino Kaku Gothic ProN','Noto Sans JP',sans-serif;
  background:var(--white);
  color:var(--black);
  font-size:16px;
  line-height:1.6;
}
a{color:inherit;text-decoration:none}
header{background:var(--black);color:var(--white);padding:4rem 0 3.5rem}
.container{max-width:960px;margin:0 auto;padding:0 2rem}
.header-label{font-size:.7rem;font-weight:700;letter-spacing:.25em;color:var(--red);text-transform:uppercase;margin-bottom:1.25rem}
h1{font-size:clamp(2rem,5vw,3.5rem);font-weight:900;line-height:1.05;letter-spacing:-.02em;margin-bottom:1.5rem}
.header-date{font-size:.8rem;letter-spacing:.15em;color:#c8c8c8;font-weight:400}
nav{border-bottom:2px solid var(--black);background:var(--white);position:sticky;top:0;z-index:100}
nav .container{display:flex;gap:0;overflow-x:auto}
.nav-link{font-size:.75rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--mid);padding:1rem 1.5rem;border-right:1px solid var(--border);white-space:nowrap;transition:color .15s,background .15s}
.nav-link:first-child{border-left:1px solid var(--border)}
.nav-link:hover{color:var(--black);background:var(--gray)}
main{padding:0}
.section{border-bottom:1px solid var(--border)}
.section-header{display:grid;grid-template-columns:auto 1fr;align-items:center;gap:1.5rem;padding:3rem 0 2rem;border-bottom:1px solid var(--border)}
.section-num{font-size:4rem;font-weight:900;color:var(--gray);line-height:1;letter-spacing:-.04em;min-width:4rem;text-align:right}
.section-title{font-size:clamp(1.1rem,2.5vw,1.5rem);font-weight:900;letter-spacing:-.01em;line-height:1.2}
.section-title span{display:block;font-size:.7rem;font-weight:400;letter-spacing:.15em;text-transform:uppercase;color:var(--mid);margin-bottom:.4rem}
.section-domestic .section-num{color:#ffe0e0}
.section-title{color:var(--red)}
.card{display:grid;grid-template-columns:1fr;border-bottom:1px solid var(--border);padding:2rem 0}
.card-top{display:flex;align-items:flex-start;justify-content:space-between;gap:1rem;margin-bottom:.75rem;flex-wrap:wrap}
.card-service{font-size:.7rem;font-weight:700;letter-spacing:.15em;text-transform:uppercase;color:var(--mid)}
.card-badges{display:flex;gap:.5rem;align-items:center;flex-wrap:wrap}
.impact{font-size:.65rem;font-weight:700;letter-spacing:.08em;padding:.2rem .6rem;text-transform:uppercase}
.impact-high{background:var(--red);color:var(--white)}
.impact-medium{background:var(--black);color:var(--white)}
.impact-low{background:var(--gray);color:var(--black)}
.card-date{font-size:.7rem;color:var(--mid);letter-spacing:.05em}
.card-title{font-size:clamp(1rem,2vw,1.2rem);font-weight:800;line-height:1.3;letter-spacing:-.01em;margin-bottom:.5rem}
.card-title a{border-bottom:2px solid transparent;transition:border-color .15s}
.card-title a:hover{border-bottom-color:var(--black)}
.section-domestic .card-title a:hover{border-bottom-color:var(--red)}
details{margin-top:.75rem}
summary{list-style:none;display:flex;align-items:center;gap:.5rem;cursor:pointer;font-size:.72rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--mid);width:fit-content;padding:.25rem 0;border-bottom:1px solid var(--border);transition:color .15s,border-color .15s}
summary::-webkit-details-marker{display:none}
summary::before{content:'';display:inline-block;width:.5rem;height:.5rem;border-right:2px solid currentColor;border-bottom:2px solid currentColor;transform:rotate(-45deg);transition:transform .2s;flex-shrink:0}
details[open] summary::before{transform:rotate(45deg);margin-top:-.25rem}
summary:hover{color:var(--black);border-color:var(--black)}
.section-domestic summary:hover{color:var(--red);border-color:var(--red)}
.card-desc{margin-top:1rem;font-size:.9rem;line-height:1.9;color:#222;max-width:680px}
.empty-note{padding:2rem 0;font-size:.9rem;color:var(--mid);letter-spacing:.05em}
.slide{position:relative;aspect-ratio:16/9;margin:2rem 0;padding:1.9rem 2.25rem 1.6rem 2.6rem;border:1px solid var(--border);background:var(--white);display:grid;grid-template-columns:1fr;grid-template-rows:auto auto 1fr auto;gap:1rem;box-shadow:0 1px 0 var(--border),0 12px 28px -18px rgba(0,0,0,.25)}
.slide::before{content:'';position:absolute;left:0;top:0;bottom:0;width:6px;background:var(--red)}
.slide-top{display:flex;justify-content:space-between;align-items:center;gap:1rem;flex-wrap:wrap}
.slide-tags{display:flex;gap:.5rem;align-items:center;flex-wrap:wrap}
.stage{font-size:.65rem;font-weight:700;letter-spacing:.08em;padding:.18rem .6rem;border:1.5px solid var(--red);color:var(--red)}
.slide-head{font-size:clamp(1.15rem,2.4vw,1.5rem);font-weight:900;line-height:1.38;letter-spacing:-.01em}
.slide-body{display:grid;grid-template-columns:15.5rem 1fr;gap:2rem;align-items:start;align-self:center}
.slide-body.no-kpi{grid-template-columns:1fr}
.kpis{display:grid;gap:1rem}
.kpi{border-top:3px solid var(--black);padding-top:.55rem}
.kpi-num{font-size:2.5rem;font-weight:900;color:var(--red);line-height:1.05;letter-spacing:-.03em}
.kpi-num small{font-size:1.1rem;margin-left:.15rem}
.kpi-label{font-size:.76rem;color:#333;line-height:1.5;margin-top:.3rem}
.points{list-style:none;display:grid;gap:.7rem}
.points li{display:grid;grid-template-columns:4.6rem 1fr;gap:.75rem;font-size:.92rem;line-height:1.6;color:#222}
.no-kpi .points li{font-size:1rem}
.points b{font-size:.65rem;font-weight:700;letter-spacing:.06em;background:var(--black);color:var(--white);padding:.12rem .4rem;height:fit-content;text-align:center;margin-top:.2rem}
.slide-foot{display:flex;justify-content:space-between;align-items:flex-end;gap:1.5rem;border-top:1px solid var(--border);padding-top:.85rem}
.insight{flex:1 1 auto;align-self:stretch;background:#fff4f4;border-left:4px solid var(--red);padding:.85rem 1.15rem}
.insight b{display:block;color:var(--red);font-size:.8rem;font-weight:700;letter-spacing:.12em;margin-bottom:.35rem}
.insight p{font-size:1.1rem;font-weight:700;line-height:1.7;color:var(--black)}
.src{font-size:.74rem;font-weight:700;letter-spacing:.06em;white-space:nowrap;border-bottom:2px solid var(--black);padding-bottom:.1rem;transition:color .15s,border-color .15s}
.src:hover{color:var(--red);border-color:var(--red)}
@media(max-width:640px){.slide{aspect-ratio:auto;padding:1.35rem 1.15rem 1.15rem 1.5rem;gap:.85rem}.slide-body{grid-template-columns:1fr;gap:1.1rem}.kpis{grid-template-columns:repeat(auto-fit,minmax(8.5rem,1fr))}.kpi-num{font-size:1.9rem}.points li{grid-template-columns:1fr;gap:.25rem;font-size:.88rem}.points b{width:fit-content}.insight{flex:none;width:100%}.insight p{font-size:1.02rem}.slide-foot{flex-direction:column;align-items:flex-start;gap:.75rem}}
footer{background:var(--black);color:#aaa;padding:2.5rem 0;font-size:.72rem;letter-spacing:.1em}
footer .container{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem}
.footer-brand{font-weight:900;font-size:1rem;color:var(--white);letter-spacing:-.01em}
@media(max-width:640px){h1{font-size:2rem}.section-num{font-size:2.5rem;min-width:2.5rem}.nav-link{padding:.75rem 1rem}header{padding:2.5rem 0 2rem}}
@media(max-width:640px){.header-date{font-size:.85rem}.nav-link{font-size:.82rem}.section-title span{font-size:.78rem}.card-service{font-size:.8rem}.impact,.stage{font-size:.75rem}.card-date{font-size:.8rem}summary{font-size:.82rem}.card-desc{font-size:.97rem}.empty-note{font-size:.95rem}.kpi-label{font-size:.86rem}.points li{font-size:.96rem}.points b{font-size:.75rem}.insight b{font-size:.86rem}.src{font-size:.84rem}footer{font-size:.8rem}}
@media print{nav,footer{display:none}.card{break-inside:avoid}}
</style>
</head>
<body>

<header>
  <div class="container">
    <h1>AX・AI・AWS Update</h1>
    <p class="header-date">{YYYY} — {MM} — {DD} &nbsp;&nbsp;/&nbsp;&nbsp; Past 24 Hours</p>
  </div>
</header>

<nav>
  <div class="container">
    <a class="nav-link" href="#domestic">01 &nbsp; 国内 AX</a>
    <a class="nav-link" href="#ai">02 &nbsp; AI</a>
    <a class="nav-link" href="#aws">03 &nbsp; AWS</a>
    <a class="nav-link" href="#security">04 &nbsp; セキュリティ</a>
  </div>
</nav>

<main>

  <!-- 01 国内AX（AIトランスフォーメーション） -->
  <section class="section section-domestic" id="domestic">
    <div class="container">
      <div class="section-header">
        <div class="section-num">01</div>
        <div>
          <div class="section-title">
            <span>Domestic AI Transformation</span>
            国内 AX<br>最新動向
          </div>
        </div>
      </div>
      <!-- 国内AXの記事は「スライド形式カード」で繰り返し挿入（書き方は手順3の「01 国内AX と 02 AI はスライド形式カードで書く」に従う）：
      <div class="card slide">
        <div class="slide-top">
          <div class="card-service">企業名・組織名</div>
          <div class="slide-tags">
            <span class="stage">AXの段階（試行（PoC）／部門導入／全社展開／事業変革／政策・制度 のいずれか1つ）</span>
            <span class="impact impact-high">重要度 高</span>
            <span class="card-date">YYYY-MM-DD</span>
          </div>
        </div>
        <h3 class="slide-head">何が起きたかを1文で（記事タイトルの転記ではなく要点を書き直す）</h3>
        <div class="slide-body">
          <div class="kpis">
            <div class="kpi"><div class="kpi-num">数値<small>単位</small></div><div class="kpi-label">何の数かが単独で分かる説明</div></div>
            （数字枠は最大2つ。記事に明記された数値がなければ kpis を丸ごと省き、slide-body を class="slide-body no-kpi" にする）
          </div>
          <ul class="points">
            <li><b>何が</b><span>何が発表・実施されたか</span></li>
            <li><b>どう変わる</b><span>業務・組織・事業の何が変わるか</span></li>
            <li><b>今後</b><span>今後の予定（記事に記載がなければこの行を省く）</span></li>
          </ul>
        </div>
        <div class="slide-foot">
          <div class="insight"><b>Insights</b><p>金融系システムの管理職として、このニュースを自組織の AX 推進にどう活かすか・何をするとよいかを1〜2文で</p></div>
          <a class="src" href="URL" target="_blank" rel="noopener">出典: ドメイン名 →</a>
        </div>
      </div>
      -->
      <!-- アップデートなし時: <p class="empty-note">本日は過去24時間以内の新しいアップデートは確認されませんでした。</p> -->
    </div>
  </section>

  <!-- 02 AI -->
  <section class="section section-ai" id="ai">
    <div class="container">
      <div class="section-header">
        <div class="section-num">02</div>
        <div>
          <div class="section-title">
            <span>Artificial Intelligence</span>
            AI 最新<br>アップデート
          </div>
        </div>
      </div>
      <!-- AIの記事も「スライド形式カード」で繰り返し挿入（書き方は手順3の「01 国内AX と 02 AI はスライド形式カードで書く」に従う）：
      <div class="card slide">
        <div class="slide-top">
          <div class="card-service">企業名・組織名</div>
          <div class="slide-tags">
            <span class="stage">ニュースの種類（新モデル／新機能／製品・サービス／資金調達・M&A／提携・事業／研究／規制・政策 のいずれか1つ）</span>
            <span class="impact impact-high">重要度 高</span>
            <span class="card-date">YYYY-MM-DD</span>
          </div>
        </div>
        <h3 class="slide-head">何が起きたかを1文で（記事タイトルの転記ではなく要点を書き直す）</h3>
        <div class="slide-body">
          <div class="kpis">
            <div class="kpi"><div class="kpi-num">数値<small>単位</small></div><div class="kpi-label">何の数かが単独で分かる説明（ベンチマークならベンチマーク名を入れる）</div></div>
            （数字枠は最大2つ。記事に明記された数値がなければ kpis を丸ごと省き、slide-body を class="slide-body no-kpi" にする）
          </div>
          <ul class="points">
            <li><b>何が</b><span>何が発表・提供されたか</span></li>
            <li><b>どう変わる</b><span>何ができるようになるか／業界の何が変わるか</span></li>
            <li><b>今後</b><span>提供時期・対象地域・今後の予定（記事に記載がなければこの行を省く）</span></li>
          </ul>
        </div>
        <div class="slide-foot">
          <div class="insight"><b>Insights</b><p>金融系システムの管理職として、このAIを試す・評価する価値があるか、使うなら何を確認すべきかを1〜2文で</p></div>
          <a class="src" href="URL" target="_blank" rel="noopener">出典: ドメイン名 →</a>
        </div>
      </div>
      -->
      <!-- アップデートなし時: <p class="empty-note">本日は過去24時間以内の新しいアップデートは確認されませんでした。</p> -->
    </div>
  </section>

  <!-- 03 AWS -->
  <section class="section section-aws" id="aws">
    <div class="container">
      <div class="section-header">
        <div class="section-num">03</div>
        <div>
          <div class="section-title">
            <span>Amazon Web Services</span>
            AWS 最新<br>アップデート
          </div>
        </div>
      </div>
      <!-- AWSの記事は「通常カード」で繰り返し挿入（04 セキュリティも同じ通常カードを使う）：
      <div class="card">
        <div class="card-top">
          <div class="card-service">企業名・組織名</div>
          <div class="card-badges">
            <span class="impact impact-high">重要度 高</span>
            <span class="card-date">YYYY-MM-DD</span>
          </div>
        </div>
        <div class="card-title"><a href="URL" target="_blank" rel="noopener">タイトル</a></div>
        <details>
          <summary>詳細を表示</summary>
          <p class="card-desc">説明文（3〜5文）</p>
        </details>
      </div>
      -->
      <!-- アップデートなし時: <p class="empty-note">本日は過去24時間以内の新しいアップデートは確認されませんでした。</p> -->
    </div>
  </section>

  <!-- 04 セキュリティ -->
  <section class="section section-security" id="security">
    <div class="container">
      <div class="section-header">
        <div class="section-num">04</div>
        <div>
          <div class="section-title">
            <span>Cybersecurity</span>
            セキュリティ<br>最新動向
          </div>
        </div>
      </div>
      <!-- セキュリティの記事は通常カード（03 AWS のコメント参照）で繰り返し挿入 -->
      <!-- アップデートなし時: <p class="empty-note">本日は過去24時間以内の新しいアップデートは確認されませんでした。</p> -->
    </div>
  </section>

</main>

<footer>
  <div class="container">
    <span class="footer-brand">AX・AI・AWS Update</span>
    <span>{YYYY-MM-DD} &nbsp; 過去24時間以内のアップデートを自動収集。情報の正確性は各リンク先をご確認ください。</span>
  </div>
</footer>

</body>
</html>
```

### 4. コミット前検証（必須）

HTMLファイル生成後、コミットする前に、掲載した**全カード**について以下を確認する：

1. **URL実在確認**: カードの `href` のURLをfetchし、ページが実在することを確認する（本文確認のために既にfetch済みのURLは省略してよい）
2. **タイトル一致**: fetchしたページの内容とカードのタイトル・説明文が一致していることを確認する（別記事のURLを貼っていないか）
3. **日付一致**: ページ上の公開日と `card-date` が一致していることを確認する
4. **数字枠の確認（01 国内AX・02 AI のスライド）**: 数字枠の数値と表記（単位・「約」「超」など）が、fetch したページ本文にそのまま書かれていることを確認する

確認の結果、以下に該当するカードは**削除**する（修正できる場合は修正でもよい）：
- URLが404・存在しない、または別の記事を指している
- 公開日が24時間より前だった（検索サマリーの日付が間違っていた場合に起きる）

本文で確認できなかった数字枠は、カードごと削除せずにその数字枠だけを削除する（全部なくなったら `no-kpi` にする）。

fetchが403で拒否された場合は、URLの形式（ドメイン・日付パス）が正しいことを確認できていれば掲載してよい。
カードを削除した結果、セクションが空になった場合は `empty-note` を入れる。

### 5. コミット

**現在のセッションブランチ（`claude/**`）にそのままコミット＆プッシュする。**
新しいブランチを作る必要はない。auto-merge ワークフローが任意の `claude/**` ブランチからレポートを main に同期する。

```bash
mkdir -p reports
# 上記HTMLを reports/tech-report-{YYYY-MM-DD}.html として保存
git add reports/tech-report-{YYYY-MM-DD}.html
git commit -m "report: AI・AWS daily report {YYYY-MM-DD}"
git push -u origin <現在のセッションブランチ名>
```

プッシュ後はレポートが main に同期され、ブランチは自動削除される。

リポジトリ: https://github.com/hatorihb/Daily-News

アップデートが0件の場合も、「本日は過去24時間以内の新しいアップデートは確認されませんでした」と記載したHTMLをコミットすること。
