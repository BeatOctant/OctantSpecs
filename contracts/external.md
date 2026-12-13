# 外部依存（こちらでは決められないもの）

> 固さ: 固める核（外へ出るもの: BeatSaver などからの取得の仕方、スコアの送信）。実装と食い違ったら、実装を直さず [open.md](../open.md) に報告します（[憲法の原則 10](../constitution.md#10-段階と文書の固さ)）。正本: この文書。

どの契約にも属さず、相手の形式に従うしかないものです。

相手の形式に従うしかないので、読み取る部分を差し替えやすい部品にして、上の契約の形に変換します。

## 相手ごとの扱い

### BeatSaver API

- 使う場所: OctantHarvest の収集、MOD の問い合わせとダウンロード、OctantPath Desktop の問い合わせとダウンロード、Desktop の画面のカバーと試聴の中継（`/api/cdn`）、Quest 版 OctantPath の PC のプロキシ（ネットにつながない Quest の MOD の問い合わせ・カバー・試聴・zip を PC が中継する。2026-10-20 決定）
- 変換先: 契約4（OctantHarvest の収集結果 → OctantVector）の入力形式
- 取得の決まり:
  - 公開されたレート制限はない（[API の説明](https://api.beatsaver.com/docs)に記載がなく、応答にも `X-RateLimit-*` や `Retry-After` が付かない。2026-10-03 確認）
  - [利用規約](https://beatsaver.com/policy/tos)（2025-01-06 版）に自動ダウンロードを禁じる条項はないが、サイトに負担をかける使い方とサイトのコンテンツの商用化は禁止（Account Policy）で、BeatSaver はいつでもアクセスを止められる
  - 他人のコンテンツを明示の許可なく再公開・使用することも禁止（Content Policy の Beatmap Rights。主に他人のマップを BeatSaver に上げる場面の条項と読める。推測）なので、zip・譜面・カバー・試聴は配らない
  - 配布 DB（事実と計算した数値の表）を配ることは、運営への問い合わせ（配るのは数値だけ、削除されたマップは消す、と伝えた）への返事「It's an open API」（2026-10-17）を了承とみなした（2026-10-17）
  - そのため、`/maps/ids` と `/maps/hash`（1 回に 50 件まで）でまとめて問い合わせ、キーから 1 件を引くとき（OctantPath Desktop の起点の検索。OctantPath #31）だけ `/maps/id/{key}` を使い、API へのリクエストは直列にして間隔を空ける
  - マップの zip の取得（CDN）は、同時数と 1 秒あたりの開始数に上限を設ければ並べてよく、上限は取る部品の設定で決める（2026-10-06 決定）
  - 429 には間隔を延ばして再試行し（`Retry-After` があればそれより早く送らない。OctantPath は上限を超える指定なら待たずに失敗にする）、どの部品か分かる User-Agent（OctantPath か OctantHarvest）を付ける
  - zip・カバー・試聴は https の beatsaver.com とその下からだけ取り、転送の先も確かめる
  - Desktop の中継（`/api/cdn`）は、1 つの応答の大きさ・同時数・待ち時間に上限を設ける（設定 `cdnMaxMegabytes`・`cdnConcurrency`・`cdnTimeoutSeconds`。OctantPath #32）
  - Quest 版の PC のプロキシ（OctantPathAndroid の `proxy/`）も、同じく API を直列にして間隔を空け、CDN は同時数と開始数に上限を設け、1 つの応答の大きさと待ち時間に上限を設け、User-Agent は OctantPath（Quest proxy）にする
  - 中継するのは https の beatsaver.com とその下だけで、応答は解釈しない（照会・取得の判断と hash の照合は Quest の MOD がする）
  - ミラーを持つ用途（OctantHarvest のクロール）は、API の説明が勧める `wss://ws.beatsaver.com/maps` の更新通知を使わず、前回の完了した取得を起点に `/maps/latest?sort=UPDATED` と `/maps/deleted` で変わった分だけを取り、投票の変化は `GET /vote?since=` 1 回で直す
  - `/maps/latest` は共作者（`collaborators`）を返さない（合作のマップ 5547d・55182 で、`sort=UPDATED` と `sort=CREATED` のどちらも。`/maps/id`・`/maps/ids`・`/search/text` は返す。2026-11-27 確認）。そのため OctantHarvest のクロールは、たどって見たマップ（差分では更新のあったマップ）から削除されたものを除き、`/maps/ids` で 50 件ずつ引き直して `collaborators` だけを取る。ほかの API と同じく直列で間隔を空ける（2026-11-27 決定）
  - 全体をたどるのは、完了した取得がないとき、最後の全体の取得から `crawl.fullWalkDays` 日たったとき、`crawl --full` のときだけ（2026-10-14、OctantHarvest #33。この形のままにする: 2026-10-16）
  - 負荷の見積もり（推測。実測していない）: 全体の取得は約 1,450 回（約 14.5 万マップ、1 ページ 100 件、間隔 1 秒以上で 25 分以上）に共作者の引き直しの約 2,940 回（50 件ずつ。50 分以上）が足される。差分の日は、10 回前後に更新のあったマップの数の 50 分の 1（1,200 件なら 24 回）が足され、`fullWalkDays` が 30 日ならならして 1 日 160 回前後
  - 差分では次の全体の取得まで直らないものがある（`updatedAt` の動かない ranked・qualified と星の変化（2026-11-16 にカタログどうしを比べて確かめた: 全体の取得どうしで旗の変わったマップ 10 のうち `updatedAt` が動いたのは 2）、推測: 削除せず非公開にしたマップ、1 ページ 100 件が同じ時刻のときの残り、`updatedAt` が動かない共作者の変化）

### 導入前のプレイの記録

- 相手: 導入前のプレイの記録（SongPlayHistory の `UserData/SongPlayData.json`、DataRecorder の `UserData/DataRecorder/beatsaber.db`）
- 使う場所: OctantPath（導入前の記録の取り込み。憲法の原則 5。取り込み元は 2026-10-03 決定、[過学習の設計の「過去のプレイ記録の取り込み元」](../plans/personal-data-overfitting.md#過去のプレイ記録の取り込み元)）
- 変換先: 契約3（OctantPath ↔ OctantCompass）の `play`（`source` 付き）
- 扱い:
  - ファイルの形は実装するときに、開発の環境のファイルで確かめてここに書く

### Upvote・いいねのローカルファイル

- 使う場所: OctantPath（同上）
- 変換先: 契約1（OctantCompass・OctantHarvest → OctantVector）のシグナル
- 扱い:
  - BeatSaverVoting の投票は `UserData/votedSongs.json`（UTF-8 の JSON）
  - キーは小文字の `hash`、値は `{"hash": キーと同じ hash, "voteType": "Upvote" か "Downvote"}` で、マップキーは入らない
  - 投票し直すと上書きされ、取り消しで消える処理はない（開発の 1.40.8 の環境の BeatSaverVoting 2.4.6 のファイルと逆コンパイルしたソースで 2026-10-03 確認）
  - そのため投票の取り消しの signal はなく、投票し直しは新しい `upvote` か `downvote` として送る

### MusicBrainz と ListenBrainz

- 相手: MusicBrainz（アーティスト ID への照合）と ListenBrainz（似たアーティスト）（[近いアーティスト](vector-db.md#ビューの種類)。2026-10-11 決定）
- 使う場所: OctantHarvest の取り込み（`octantharvest artists`）
- 変換先: 契約2（DB 生成 ↔ 推薦コア）のアーティストの表と近さ（形は未定）
- 扱い:
  - 名前で検索し、上位の点で名前・並べ替え用の名前・別名のどれかが完全に一致したときだけ ID を付ける（違う ID は別のアーティストの近さを持ち込むため、迷ったら付けない）
  - ListenBrainz の API は 1 秒に 1 回までで、連絡先の入った User-Agent が要る（[API の説明](https://listenbrainz.readthedocs.io/en/latest/users/api/index.html)、2026-10-11 確認）
  - MusicBrainz の API も IP ごとに平均 1 秒に 1 回までで、超えると 503 になる（[速度の上限](https://musicbrainz.org/doc/MusicBrainz_API/Rate_Limiting)、2026-10-11 確認）
  - 上限はサービスごとなので、2 つは並べて同時に引いてよい
  - MusicBrainz は混んでいるときも 503 を返す（`Retry-After` が 1 秒など短いことがある）。429・5xx・切れた接続は拒否ではないので、回数の上限なしで返答が出るまで再試行する。待ち時間はそのサービスで続けて失敗した数で倍にし（上限 5 分）、`Retry-After` より早く送らない。答えが返れば元に戻す。404 は「なし」、ほかの 4xx（403 など）は拒否としてすぐに止める。再試行でも 1 秒に 1 回の間隔は守る（OctantHarvest #110）
  - MusicBrainz の中核データは CC0（[データのライセンス](https://musicbrainz.org/doc/About/Data_License)、2026-10-11 確認）
  - ListenBrainz の似たアーティストのデータは CC0（2026-10-17 確認。商用の利用には寄付を求めている。[decisions.md](../decisions.md#近いアーティスト)）

### プレイリスト形式と SongCore

- 使う場所: MOD
- 変換先: 変換なし
- 扱い:
  - 既存の形式に従う

### Hugging Face

- 相手: Hugging Face（配る DB のビューが使うモデルの重み。CLAP、MERT、Demucs など。WavLM は公式の DB に入れない（[決まったこと](../decisions.md#配布)））
- 使う場所:
  - OctantHarvest の `octantharvest models` だけ
  - OctantVector とプラグインは取りに行かず、`models_dir` から読む（[OctantVector の設計](../octantvector/design.md)）
- 変換先: 変換なし
- 扱い:
  - リポジトリと 40 桁の revision を固定して取り、ファイルごとの SHA-256 を `models.json` に記録し、記録と違うファイルは置き換えない（2026-10-16 にこの形を採った）
  - ライセンスはモデルごと
  - MERT は CC BY-NC 4.0 で、`octantvector-mert` はそのモデルのコードの写しを含むので、パッケージ全体も CC BY-NC 4.0（[エンコーダ](../octantvector/encoders.md)）

### ArcViewer

- 相手: [ArcViewer](https://github.com/AllPoland/ArcViewer)（GPLv3）
- 使う場所: OctantPath Desktop の譜面のプレビュー
- 変換先: 変換なし
- 扱い:
  - 初回の起動で、deploy ブランチの決めたコミット（コミットと版は OctantPath の `ArcViewerMirror.cs`）のビルドを raw.githubusercontent.com から取り、ファイルごとに大きさと SHA-256 を照合する
  - 合わなければ何も残さない
  - そのときはプレビューを出さず、公開サイト（allpoland.github.io）には切り替えない（2026-10-16。切り替えると ArcViewer がブラウザから BeatSaver の API と CDN を引き、上の User-Agent と間隔の外になるため）
  - マップは Desktop が手元の zip を渡す

### GitHub の Release（新しい版の確認）

- 相手: GitHub の API の最新の Release（`GET /repos/{owner}/{repo}/releases/latest`。既定は `https://api.github.com/repos/BeatOctant/OctantCompass/releases/latest`。設定 `release_url`）
- 使う場所: OctantCompass（2026-11-01 決定）
- 変換先: 変換なし
- 扱い:
  - 答えの `tag_name` を今の版と比べ、新しければ、窓に `html_url`（Release のページ）へのリンクを出し、`serve` はログ（端末で動くときは端末にも）に 1 行出す。取りも入れもしない（自動の更新ではない。[憲法の原則 10](../constitution.md#10-段階と文書の固さ)）
  - 見るのは、窓を開いたときと `serve` の起動のときに 1 回、そのあと開いている・動いている間は 1 日に 1 回
  - ログインせずに引く（上限は IP ごとに 1 時間 60 回で、これに比べて十分少ない）。GitHub に届くのは IP と User-Agent（OctantCompass の版を含む。[契約5 の取得の決まり](distribution.md)と同じもの）だけ
  - https だけ。失敗したら何も出さず、起動を止めない
  - 設定 `release_url` を null にすれば見に行かない。既定は入
  - ゲームの版に合うかは判断しない（Release のページで確かめてもらう）

## マップを取る先

MOD がマップを取る先は設定で変えられるようにします。将来、推薦に出そうなマップを前もってローカルに置く仕組みを足すときのためで、試験のあいだ BeatSaver に負担をかけないためでもあります（[推薦の定義](../plans/recommendation-definition.md)の「速さが要る通信」、2026-10-08 決定）。取る先は BeatSaver か、ローカルのフォルダです。フォルダは `<hash の先頭 2 文字>/<hash>.zip` の形で、中身は BeatSaver が配る zip のままです（契約4（OctantHarvest の収集結果 → OctantVector）のアーカイブの `maps/` と同じ形なので、そのまま指せます。hash の大文字と小文字は区別しません）。MOD はフォルダを読むだけです。

## スコアの送信

いまはどこにも送っていません。プレイの記録（精度を含む）は、手元で推薦を計算するために、ペアリングした OctantCompass に渡し、そこから OctantVector に渡すだけです（2026-10-17）。

## 票の送信

OctantPath は BeatSaver に票を送りません。認証（Steam の認証チケットなど）も持ちません（2026-10-29）。

- OctantPath の好意ボタンは OctantPath の中だけの印で、BeatSaver の投票とは別のものです
- 設定で入れたときだけ、好意ボタンを押すと、BeatSaverVoting の Upvote ボタンを OctantPath が代わりに押します。票を送るのも `votedSongs.json` を書くのも BeatSaverVoting で、OctantPath は送り手になりません
  - 既定は切
  - BeatSaverVoting を入れていない環境では、この設定を出しません。ボタンが見つからないときは押さずに終わります
  - 好意ボタンは譜面ごとの印、Upvote はマップに 1 票なので、設定には「マップに Upvote」と書きます
  - 設定を入れる前に付けた好意に、さかのぼって票を入れません
- BeatSaverVoting は Steam の認証チケットと Steam ID を BeatSaver に送って投票します（GitHub の旧版 1.3.2 のソースで 2026-10-29 確認。2.4.6 も同じかは推測）。他の MOD 向けの公開 API はないので、押し方は結果画面のボタンを reflection で押す形です（推測。[open.md](../open.md#u7-好意ボタンの置き場所と印の形) で確かめる）
