# 契約1 推薦側（OctantCompass → OctantVector）: OctantVector の推薦側の関数 API

> 固さ: 後から記録する層（[憲法の原則 10](../constitution.md#10-段階と文書の固さ)）。公開（リリース）の前は実装が先で、この文書とスキーマを後から合わせます。

版 3.2 · 境界: OctantCompass → OctantVector · 実装する側: OctantVector · 形の正本: [schemas/engine-runtime/](schemas/engine-runtime/) · 例: [examples/engine-runtime/](examples/engine-runtime/)

項目の形と意味はスキーマにだけ書き、この文書は項目をまたぐ振る舞いだけを書きます（[契約の決まり](README.md)）。関数の名前と引数の並びは、この文書の表が正本です。

OctantVector の推薦側は Python の関数の集まりで、OctantCompass が同じプロセスの中でライブラリとして呼びます。OctantVector はユーザーの状態の正本を持たず、推薦に要る履歴と数値を毎回引数で受け取ります。設定ファイルは読まず、通信もしません。中で作った好みと実力をプロセスの中でキャッシュするのは構いません（正本ではないため。憲法の原則 7）。何を推薦し何を返すかの決定と理由は[推薦の定義](../plans/recommendation-definition.md)にあります。OctantCompass と OctantVector の責任の分け方は[憲法の部品と契約の地図](../constitution.md#部品と契約の地図)にあります。

## 履歴の signal の扱い

OctantCompass は signal を選り分けずに、受け取ったままの粒度で渡します。どの signal を好みと実力の推定にどう使うかは OctantVector が決め、決まりは [OctantVector 法](../octantvector/law.md) 4.1・4.2 にあります。呼ぶ側が頼ってよいのは、観測としての意味だけです。各 signal の意味（`like_removed` が否定の印でないこと、`imported_play` の回数が何を含むかなど）は [event のスキーマ](schemas/common/event.schema.json)の `type` と各項目の `description` にあります。

## 公開する関数

| 関数 | 入力 | 出力 |
| --- | --- | --- |
| `open_db(path)` | DBのフォルダ | DB。中身の情報は `info()` で読める（[info.schema.json](schemas/engine-runtime/info.schema.json)）。ハッシュ・`schemaVersion` の検証に失敗したらエラー。署名は確かめない（[署名](distribution.md#署名)） |
| `read_info(path)` | DBのフォルダ | 開かずにマニフェストだけから読んだ `info()` と同じ情報（ビューの行は持たない。ファイルは確かめない）。開いていない DB を見せるため。エラーは `open_db` と同じ |
| `recommend(db, history, request, params)` | 履歴、推薦の条件、数値 | 推薦の一覧 |
| `presets(db)` | DB | 手札と絞り込みの一覧（[絞り込み](#絞り込み)）。形は[契約3（OctantPath ↔ OctantCompass）の OpenAPI](mod-api.openapi.yaml) の `PresetsResponse` と同じ。DB のマニフェストの手札か、なければ OctantVector 同梱の既定の手札のうち、OctantVector と DB で使えるものだけ（[手札が使えるとき](#手札が使えるとき)） |
| `read_presets(path)` | DBのフォルダ | 開かずにマニフェストだけから読んだ、`presets(open_db(path))` と同じ手札の一覧（手札はマニフェストと、開けば読むビューとその語だけで決まる。ファイルは確かめない）。止まっている間や DB を手放している間も窓が手札を見せるため。エラーは `read_info` と同じ |
| `expand_preset(db, request)` | 推薦の条件（`preset` と `choices` を含んでよい） | `preset` を条件（`weights`・`all`・`narrow`・`difficulty`・`genre`・`genreFrom`・`mix`・`params` の一部・`handFilters`）に展開した条件。呼ぶ側が一緒に送った条件が優先。ただし `handFilters` は手札の値で置き換える（呼ぶ側が送った値は使わない）。`preset` がなければ `choices` も含めてそのまま返す |
| `describe(db, history, params)` | 履歴、数値 | 表示用の要約。よく似ている軸は今は返さない（2026-10-12）。`params.filters` は使わない（要約は母集団によらない） |
| `charts(db, hashes)` | マップの版の hash の一覧（大文字・小文字を問わない） | hash ごとの、DB にあるマップの作者のアカウント ID と譜面ごとの値（契約2 の `maps.parquet`・`charts.parquet` の列）。表示のためのもので、推薦の判断には使わない。DB にない hash は `unknown` に返し、旧版を現行版の値で代用しない（2026-11-27） |
| `count(db, filters)` | 絞り込みの値（形は `params.filters` と同じ） | `db` の絞り込みに合う DB のマップと譜面の数。行の一覧は返さない。`player` の絞り込みは使わず、一覧にない id と形の合わない値は止めずに `ignoredFilters` に入れる（2026-11-27） |
| `plan_update(index, local_version)` | [契約5（OctantHarvest → 配布先 → OctantCompass）](distribution.md) の索引、手元の `dbVersion`（なければ空） | 取るファイルの一覧（全量か差分の鎖、ビューパック） |
| `apply_update(files, base, out, trust)` | 取ったファイル、手元の DB のフォルダ、書き出すフォルダ、署名の確かめ方（省けば同梱の鍵だけを信頼。[署名](distribution.md#署名)） | サイズと SHA-256 を確かめ、展開した各版の署名を照らし（署名がないか合わなければ `SignatureWarning` を出して続ける。[署名](distribution.md#署名)）、差分を当てた新しい DB のフォルダ。失敗したらエラーで、手元の DB は変えない |
| `import_archive(path, out, trust)` | 索引なしで手渡しされた全量の tar 1 つ（生成側の `pack` が書く。[契約5 の非公開（探求中）の扱い](distribution.md#非公開探求中の扱い)）、書き出すフォルダ、署名の確かめ方（`apply_update` と同じ） | 展開してマニフェストの SHA-256 を照らし、全量であることを確かめ、署名を `apply_update` と同じに照らした（合わなければ `SignatureWarning` を出して続ける）新しい DB のフォルダ。失敗したらエラーで、`out` には何も残さない |

引数と戻り値の項目の形と意味は、次のスキーマの `description` にあります。

| 引数か戻り値 | スキーマ |
| --- | --- |
| `info()` | [info.schema.json](schemas/engine-runtime/info.schema.json) |
| `history` | [history.schema.json](schemas/engine-runtime/history.schema.json)（要素は[契約3（OctantPath ↔ OctantCompass）](mod-api.md) の `events` と同じ [event](schemas/common/event.schema.json)） |
| `request` | [recommend.request.schema.json](schemas/engine-runtime/recommend.request.schema.json) |
| `params`（`recommend` と `describe`） | [params.schema.json](schemas/engine-runtime/params.schema.json)。キーごとの既定値の場所は `x-defaultIn` |
| `recommend` の戻り値 | [recommend.output.schema.json](schemas/engine-runtime/recommend.output.schema.json) |
| `describe` の戻り値 | [describe.output.schema.json](schemas/engine-runtime/describe.output.schema.json) |
| `charts` の戻り値 | [charts.output.schema.json](schemas/engine-runtime/charts.output.schema.json) |
| `count` の戻り値 | [count.output.schema.json](schemas/engine-runtime/count.output.schema.json) |
| `plan_update` の `index` | [契約5（OctantHarvest → 配布先 → OctantCompass）の索引](distribution.md) |
| `apply_update` の `trust` | [契約5（OctantHarvest → 配布先 → OctantCompass）の署名](distribution.md#署名) |

理由を並べ替えに使わないこと、`score` を返さないこと、件数に足りないときの返し方は [recommend.output.schema.json](schemas/engine-runtime/recommend.output.schema.json) の `description` にあります。

- 同じ DB、同じ履歴、同じ条件からは同じ一覧を返します。そのため OctantCompass は、表示の直前でなくても前もって推薦を頼めます。例外は日数の絞り込み（`player.daysSincePlayed`）で、要求を受けた日付で母集団が変わります。前もって頼んだ一覧は、日付が変わると古くなり得ます
- 難しさは 1 本の数値ではなく、譜面の特性の空間での、その人の得意な譜面からの距離です。距離への変換、選び方と絞り込みの手順は OctantVector の中の決めごとで、考え方は[推薦の難易度合わせ](../plans/difficulty-fit.md)にあります
- 履歴や `seed` が旧版の `hash` を指すときは、同じマップの現行版に置き換えて計算し、置き換えた組を一覧全体に記録します。譜面は現行版の同じ `characteristic` と `difficulty` に置き換えるので、作り直された譜面のことがあります。置き換えた組の形はスキーマの `replacement` にあります

プレイスタイル（[契約2（DB 生成 ↔ 推薦コア）](vector-db.md)）が違う譜面は、特徴の計算方法もユーザーの得意・不得意も違い得るので、同じものとして比べません。あるプレイスタイルのプレイ記録から作った実力を別のプレイスタイルの譜面に使うのは、OctantVector がそれでよいと確かめた場合だけです（憲法の原則 2）。

## エラーの種類

推薦側の関数が出すエラーは次の 6 種類です。呼ぶ側は種類で振る舞いを分け、メッセージの文面には頼りません。

| 種類 | いつ | 出す関数 |
| --- | --- | --- |
| `DBError` | DB が使えない（ハッシュ・`schemaVersion` の検証の失敗、中身の食い違い）、更新のファイルが索引と合わない、差分を当てると知らないものを失う（[契約2（DB 生成 ↔ 推薦コア）の互換性のルール](vector-db.md#互換性のルール)） | `open_db`、`read_info`、`apply_update`、`import_archive` |
| `VersionError` | 読めない版の印（[契約2（DB 生成 ↔ 推薦コア）](vector-db.md) の `schemaVersion`、[契約5（OctantHarvest → 配布先 → OctantCompass）](distribution.md) の `indexVersion`）。`DBError` の一種 | `open_db`、`read_info`、`plan_update` |
| `RequestError` | 要求が DB に合わない（ジャンルの語、狙いの名前）か、条件の形が違う（`weights` と `all` の両方、`mix` の形、`params` の値の範囲、`handFilters` の id か値が使える絞り込みの一覧に合わない）。`params.filters` は例外で、合わない id と値は止めずに無視する（[値の形](#値の形)） | `recommend` |
| `SeedNotInDBError` | `seed` のマップか譜面が DB にない（旧版として置き換えられる場合を除く）。`RequestError` の一種 | `recommend` |
| `SeedNotEmbeddedError` | `seed` の譜面は DB の目録にあるが、使えるビューのどれにもベクトルがない（比べる基準が作れない）。`SeedNotInDBError` の一種なので、これを知らない呼び側は「DB にない」として扱える | `recommend` |
| `UnknownPresetError` | `preset` が今の手札の一覧にない。`RequestError` の一種 | `expand_preset` |

これ以外の例外は想定外のもので、OctantVector の不具合か、契約に合わない引数です。6 つの種類は `octantvector.runtime` から import できます。

## 版の付け方

- 推薦側の API の版は `octantvector.runtime.API_VERSION`（`"1.1"` の形の文字列）で名乗る。OctantVector のパッケージの版（`octantvector.__version__`）とは別に上がり、API が変わらない実装の変更ではこの版は変わらない。上げ方と、OctantCompass が確かめて食い違いを知らせる方法は[契約の版と食い違いの知らせ方](README.md#契約の版と食い違いの知らせ方)のとおり（`params` のキーの追加もマイナー版）
- OctantCompass は起動時に、メジャー版が同じで、自分が使う機能のあるマイナー版以上かを確かめる
- OctantCompass が import するのは `octantvector.runtime` だけ
- OctantVector のパッケージはセマンティックバージョニングで版を付け、版ごとに OctantVector のリポジトリに git のタグ（`v<版>` の形）を付ける。OctantCompass は OctantVector をこのタグから入れる。PyPI には今は出さない（2026-10-06 決定）

## 手札が使えるとき

手札は、契約3（OctantPath ↔ OctantCompass）の `Preset`（[OpenAPI](mod-api.openapi.yaml)）の項目に、扱い方の名前 `handling` とそのつまみ `knobs` を足したものです。扱い方の中身（距離の取り方、絞る件数など）は OctantVector のコードで、手札には書きません（[プリセットの 8 節](../plans/presets.md#8-手札の定義を配布-db-に移す2026-10-10)）。

表示名（`label`・`group`・`hint`・`genreLabels` の値、入力と選択肢の `label`）の形は OpenAPI の `LocalizedText` で、OctantVector は形を確かめてそのまま返します。`label` が空なら手札を外し、`group`・`hint` の形が違えばその項目だけ外し、`genreLabels` は DB にある語で形の合う値だけを残し、選択肢の `label` の形が違えばその選択肢だけ外します。既定の手札は英語と日本語を持ちます（2026-10-11、[プリセットの 9 節](../plans/presets.md#9-表示名の言語2026-10-11)）。

| 扱い方 | つまみ | 展開した条件 |
| --- | --- | --- |
| `near` | `weights` か `all`、`difficulty`、`genre`、`genreFrom`、`params`、`filters`（どれも任意） | 同じ名前の条件（`filters` は `handFilters`）。起点か履歴のまわりを重みで並べる |
| `narrow_then_rank` | `narrow`（必須）、`rank`（必須）、`difficulty`、`params`、`filters` | `narrow` と `weights`（= `rank`）、`handFilters`（= `filters`）。`narrow` のビューで近いマップに絞ってから、`rank` のビューで並べる |
| `mixed` | `hands`（必須。同じ一覧にあるほかの手札の id。`mixed` の手札は名指しできない）、`difficulty`、`params`、`filters` | `mix`。名指しした手札をそれぞれ展開して 1 つの一覧に混ぜる。ミックスの手札の `filters` は、名指しした手札ごとの `handFilters` に重ねる（名指しした手札の値が先。外側の要求には置かない）。要求の起点・難しさ・`params` はどの手札にも届き（`expand_preset` が各要素の要求へ写す。`recommend` は `mix` があると外側の条件を見ない）、手札自身のつまみは要求が省いたところを埋める。名指しした手札が一覧にないと、その `mixed` の手札を外す |

手札が一覧に出るのは、次をすべて満たすときだけです。何が要るかはつまみから OctantVector が判断し、手札の書き手の申告には頼りません（2026-10-10）。満たさない手札はその手札だけ外し、ほかの手札と DB は使います。

- 扱い方を OctantVector が知っていて、つまみがすべてその扱い方のもので、値が受け付けられる（`params` のキーは params のスキーマにあるもの、`difficulty` は狙いの名前か見込み）
- つまみが名指しするビューとジャンルの語がすべて DB にある（`all` は組が 2 つ以上）
- つまみの `filters` の id がすべて使える絞り込みの一覧にあり、値が形と `modes` に合う（[絞り込み](#絞り込み)）。`params.filters` はつまみに書けず、絞り込みは `filters` に書く

重み（`weights`、`narrow`、`rank`）のキーは、ビューの id か id@version です。役割名（`music` など）は表示のための札で、重みのキーには使えません。どのビューを DB に入れるかは DB を作る人が決めるので、手札はどのビューを使うかを自分で名指しします（2026-10-14。`common/hands.py` の `view_keys`）。版を付けない id は DB にあるその id のビュー（版が 2 つあればその両方で等分）を指すので、ビューの版が上がっても手札は外れません（2026-10-10）。例: `{"mert_v1_95m": 0.7, "clap_htsat_unfused": 0.3}`、`{"chart_patterns": 1}`。
- 入力がすべて OctantVector の埋められるもの。`seed` か、`name` が扱い方のつまみ（`genre`、`difficulty`）で選択肢が残る `choice`。`genre` の選択肢を省くと DB の語を使う。DB で使えない選択肢は外す。知らない種類の入力は、`optional` なら無視し、そうでなければその手札を外す

DB のマニフェストに手札があれば、それで既定の手札を全部置き換えます。同じ `id` が 2 つあれば先のものを使います。OctantVector 同梱の既定の手札は「すべて」（`all`。重みなし）の 1 枚だけです。ほかの手札はビューを名指しするので、DB を作る側が手札として配ります（OctantHarvest の `presets/official.json`。2026-10-14。[プリセットの 12 節](../plans/presets.md#12-手札はビューを名指しする2026-10-14)）。

## 絞り込み

### 手札と手段

DB のマニフェストに書かれた手札は、DB の配布者が利用者に提供する「どう推薦するか」の指示書です。OctantVector は、その指示書を遂行する手段を用意します（2026-11-14）。

- **母集団を決める手段（絞り込み）**: どの譜面を候補にするか
- **母集団から選ぶ手段（方法）**: 起点、重み、ジャンルの語と `narrow`（ベクトルの近さで選ぶ）、難しさの狙い、連想、ミックス。母集団の中だけで働く

推薦は、絞り込みで母集団を決め、方法で母集団から選ぶ、の 2 段です。絞り込みの値は 2 か所から来ます。

1. **利用者の設定**: OctantPath が要求の `params.filters` で送る（推薦の設定、[憲法の原則 5](../constitution.md#5-octantpath-は-beat-saber-側とユーザー状態を担う)）
2. **手札**: つまみ `filters` に書く（例: 「久しぶり」は `{"player.known": "only", "player.liked": "only", "player.daysSincePlayed": {"min": 30}}`）

手札が書いた id は手札の値を使い、書いていない id は利用者の設定を使います（優先は 手札 > 利用者の設定 > 絞らない）。手札の中の条件は指示書の一部で、利用者が選んだ手札なので、その手札を使う推薦のあいだだけ利用者の設定に勝ちます。利用者の設定そのものは書き換えません。手札の値に置き換えた利用者の設定の id は、戻り値の `overriddenFilters` に入ります。OctantPath がそれをどう見せるか（見せないかを含む）は OctantPath が決めます。

- `expand_preset` は、手札の `filters` を要求の `params.filters` に混ぜず、要求の `handFilters` に置きます。`recommend` が `handFilters` を `params.filters` に id ごとに重ね、`overriddenFilters` を返します
- ミックス（扱い方 `mixed`）では、`expand_preset` が名指しした手札ごとに、その手札の `filters` にミックスの手札の `filters` を重ね（名指しした手札の値が先）、`mix` の各要素の `handFilters` に置きます。外側の要求には置きません。`recommend` は要素ごとに利用者の設定と重ね、`overriddenFilters` は要素ごとの和集合にします
- 手札が絞らない値（`include`、`{}`）を書いたときも、「書いていない」ではなく、利用者の設定をその値で置き換えます（例: 手札の `player.known: include` は利用者の `player.known: exclude` に勝つ）
- `overriddenFilters` に入るのは、利用者の設定に有効な値があり、手札の値と違う id だけです。値が同じなら入れません。利用者の値が合わない値なら、`ignoredFilters` にだけ入れます
- `handFilters` は `expand_preset` だけが置きます。手札は一覧に出る前に確かめてあるので、`recommend` に来た `handFilters` が一覧と合わなければ呼ぶ側の誤りで、`RequestError` です。契約3 の要求に `handFilters` はなく、OctantCompass は MOD から受け取りません

絞るのは候補だけです。好みの基準（好意のマップ）や起点は、母集団の外にあっても基準に使います（例: `player.known: exclude` では好意のマップは候補に出ないが、「好みに近い」の基準には使う）。

### 絞り込みの元

| 元 | 例 | 値を持つところ | 一覧に出すもの | 増やすとき |
| --- | --- | --- | --- | --- |
| `db`（マップと譜面の属性） | ランク、星、作者、長さ、公開日、NPS | 配布 DB の `maps.parquet`・`charts.parquet` の列（[契約2（DB 生成 ↔ 推薦コア）](vector-db.md)） | DB のマニフェストの `filters`（その DB が出す項目）。意味・列・型・単位・表示名は[契約2 の絞り込みの項目](vector-db.md#絞り込みの項目)の表 | 契約2 の表と OctantVector の項目の表に行を足し、DB に列を入れる。OctantVector は型ごとの汎用の処理で絞り、項目ごとの絞り方のコードを持たない |
| `player`（プレイヤーとの関係） | 遊んだマップ、目標、好意のマップ、削除・Downvote したマップ、最後に遊んでからの日数、実力の範囲の外 | 履歴と実力から毎回計算する | OctantVector のコード | OctantVector を変える |
| `game`（ゲーム側の事実） | 持っているマップ | 呼ぶ側（OctantPath）が要求の `gameSets` で、id ごとにマップの hash の集合を渡す（[憲法の原則 5](../constitution.md#5-octantpath-は-beat-saber-側とユーザー状態を担う)） | OctantVector のコード | OctantVector を変え、呼ぶ側が集合を渡す |
| 要求の `exclude` | 取得に失敗した、下見に出した、お試し中 | 呼ぶ側 | 一覧に出さない（利用者が選ぶ絞り込みではない） | — |

- 同じ id はどの DB でも同じ意味・同じ単位です。値を解釈するのは OctantVector で、OctantPath は id ごとに値を保存し、単位を付けて見せるためです
- `db` の項目の正しさ（表の id で、列があり型が合うこと）は DB を作るときに確かめ、合わなければ DB を作りません。`open_db` も、列の定義だけで（行は読まずに）確かめ直し、合わなければ `DBError` です（[契約2 の互換性のルール](vector-db.md#互換性のルール)）。そのため、開ける DB については、`presets(db)` と、開かずにマニフェストだけから読む `read_presets(path)` が同じ一覧を返します
- `presets(db)` と `read_presets(path)` は、手札と一緒に、使える絞り込みの一覧（`filters`）を返します。`player` の項目、`game` の項目に続けて、DB が出す `db` の項目を並べます。形は契約3（OctantPath ↔ OctantCompass）の OpenAPI の `Filter` です
- 絞り込みの id は、元を接頭辞にします（DB が宣言するマップと譜面の属性は `db.length`、OctantVector が計算するプレイヤーとの関係は `player.known`、呼ぶ側が集合を渡すゲーム側の事実は `game.installed`）。id を見ただけで、どこが持つ絞り込みかが分かるためです。DB が宣言できるのは `db.` で始まる id だけで、ほかは DB を作るときに断ります。そのため、OctantVector があとで `player` の絞り込みを足しても、古い DB の宣言とぶつかりません

### 値の形

値の形は一覧の `type` で決まります。

- `set`: 集合を、一覧の `modes`（`"exclude"`: 外す、`"include"`: 気にしない、`"only"`: その集合だけ、のうちその絞り込みで選べるもの）のどれかで扱う
- `range`: 数値を `{"min", "max"}`（どちらも任意、両端を含む）で絞る。`{}` は絞らない。`min` か `max` があれば、値のない行は外す。`min` が `max` より大きい値は合わない値
- `values`: 文字列（か文字列のリスト）の列を、比べ方をキーにしたオブジェクトで絞る。比べ方は一覧の `ops` にあるもの:
  - `any`: 挙げた値のどれかを持つ行だけ。値のない行は外す。`{"any": []}` は何も残さない（空の母集団）
  - `all`: 挙げた値をすべて持つ行だけ（ほかの値があってもよい）。値のない行は、挙げた値があれば外す。`{"all": []}` は絞らない
  - `none`: 挙げた値のどれも持たない行だけ。値のない行は残す。`{"none": []}` は絞らない
  - 比べ方の値は文字列のリストか `"seed"`。`"seed"` は起点の譜面の値（マップの項目なら起点のマップの値）を挙げたのと同じ。起点に値がなければ、その比べ方は絞らない。起点のない要求で `"seed"` を書いた値は使わず、`ignoredFilters` に id を入れる
  - 1 つの値に比べ方を 2 つ以上書けば、すべてを満たす行だけを残す（例: `{"all": ["A", "B"], "none": ["C"]}`）。比べ方どうしの「どれか」は表さない
  - `{}` は絞らない。一覧の `ops` にない比べ方を書いた値と、リストでも `"seed"` でもない値は合わない値
  - 比べ方を足すときは、意味を変えずに名前を足し、一覧の `ops` に載せる（この契約のマイナー版）。呼ぶ側は `ops` にある比べ方だけを使う
- `set` の `db` の列（真偽）で値のない行は、偽として扱う（集合に入らない）
- 譜面の行は、その譜面の値で絞ります。マップの行（`rows: maps`）の絞り込みでは、外したマップの譜面をすべて外します

- 値の形は、OctantVector が一覧の `type` と `modes` に照らして確かめます。スキーマ（[params.schema.json](schemas/engine-runtime/params.schema.json)）は `filters` がオブジェクトであることまでしか確かめません。要求の `params.filters` の、一覧にない id と、形や `modes` に合わない値は、使わずに無視し、戻り値の `ignoredFilters` に id を入れます（DB を替えると、OctantPath に保存した値の id がなくなり得るため。推薦は止めない）。手札の `filters` が合わない手札は、一覧から外します（[手札が使えるとき](#手札が使えるとき)）
- 絞らない値は `type` で決まります（`set` は `include`、`range`・`values` は `{}`）。一覧と DB の宣言は既定値の欄を持ちません。どこにも値のない id は絞りません。何も送らなければ、母集団は DB 全体です。製品としての既定（Downvote したマップと実力の範囲の外を外す。遊んだマップと削除したマップは絞らない。範囲の外は OctantPath の難しさの上限で、既定は入）は、OctantPath の設定の既定値が持ちます（[憲法の原則 5](../constitution.md#5-octantpath-は-beat-saber-側とユーザー状態を担う)）
- 複数の絞り込みはすべて満たすものだけを残します（かけ合わせ）。集合の和（「A か B」）は今は表せません

### `player` の絞り込み（OctantVector 0.15.0）

| id | type | modes | 集合か値 |
| --- | --- | --- | --- |
| `player.known` | `set` | `exclude`・`include`・`only` | 遊んだマップ（目標を除く）: プレイ（練習モードを含む）・お気に入り・投票・導入前の記録のどれかがあるマップのうち、目標でないもの。未クリアでお気に入りか Upvote のあるマップは、遊んだかどうかによらず `player.goal` に入る。投票だけで遊んだ記録のないマップ（導入前に投票したか、履歴が消えたもの）も入る |
| `player.goal` | `set` | `exclude`・`include`・`only` | 目標（法 4.1）: お気に入りか Upvote があり、まだクリアしていないマップ。`player.known` とは重ならない |
| `player.liked` | `set` | `exclude`・`include`・`only` | 好意のマップ（法 4.1）: クリアしたマップのうち、お気に入りか Upvote があるか、クリアの後に別の日にまた遊んだもの。クリアが条件なので `player.known` に含まれ、`player.goal` とは重ならない |
| `player.deleted` | `set` | `exclude`・`include`・`only` | 利用者が削除したマップ（`user_delete` の出来事があるマップ） |
| `player.downvoted` | `set` | `exclude`・`include`・`only` | 最後の投票が Downvote のマップ（遊んだかどうかによらない） |
| `player.daysSincePlayed` | `range` | — | マップを最後に遊んでからの日数（途中終了と練習モードも数える。要求を受けた時刻の UTC の日付から数える）。単位は `days`。遊んだ記録（`play`）がなく、ほかの印（お気に入り・投票・導入前の記録）だけがあるマップは、いつ遊んだか分からないので、とても前に遊んだものとして数える（無限大。`min` だけの範囲には入り、`max` のある範囲には入らない。導入前に遊んだか、履歴が消えたマップ）。何の印もないマップは値を持たない |
| `player.outOfRange` | `set` | `exclude`・`include` | 実力の範囲の外の譜面: `ceilingFeatures` のどれかで本人の上限（直近のクリアの `ceilingPercentile`。初見の失敗が `minFailsForCurve` 以上あれば、初見のクリアの見込みが `ceilingFirstTryChance` になる値。その値が初見の譜面の指標の範囲の外なら百分位のまま）を超えるか、`floorFeatures` のどれかで下限を下回る譜面。値のない譜面と、上限を決めるクリアが `ceilingMinClears` に足りないプレイスタイルの譜面は入らない |

- どれも既定は絞らない値です（`set` は `include`、`range` は `{}`）
- `player.known` と `player.goal` は重ならないので、`player.known: exclude` でも目標は母集団に残ります。目標を出すかは `player.goal` で決めます（これまでは挑戦の狙いでだけ戻していた）。難しすぎる目標は、実力のあるプレイスタイルでは難易度合わせで外れます
- `player.deleted` と `player.downvoted` は、`player.known`・`player.goal` と重なり得ます。削除したマップをもう一度見たいときは、`player.deleted` に加えて、そのマップが入る `player.known` か `player.goal` も外さない値にします
- 削除や Downvote から時間が経ったマップをどう扱うか（集合に残すか、薄れさせるか）は [open.md の L2](../open.md#l2-ユーザーが削除したマップを出にくくする強さ) にあります

### `game` の絞り込み（OctantVector 0.18.0）

ゲーム側の事実は OctantVector には分からないので、集合は呼ぶ側が要求の `gameSets`（`{id: [hash, ...]}`）で渡します。値の決め方（利用者の設定と手札の重ね方、`overriddenFilters`）はほかの元と同じです。

| id | type | modes | 集合 |
| --- | --- | --- | --- |
| `game.installed` | `set` | `exclude`・`include`・`only` | 持っているマップ: 呼ぶ側が `gameSets["game.installed"]` で渡した hash。OctantPath では曲選択に入っているマップ（SongCore が読み込んだもの） |

- 使う値が絞らない値でない `game` の id について、要求の `gameSets` にその id の集合がなければ、絞らずに `ignoredFilters` に id を入れます（利用者の値でも手札の値でも同じ。集合を渡せない呼ぶ側や、集合を落とす古い中継でも推薦は止めない）。空の配列は「持っているマップがない」という集合です
- `gameSets` の、一覧にない id の集合は無視します。DB にない hash は飛ばします
- 手札は、ほかの元と同じく `game` の id をつまみ `filters` に書けます。遊んだマップの中から選ぶ手札（「久しぶり」）は、`game.installed: include` を書いて、利用者が持っているマップを外していても候補が残るようにします

### 方法との組み合わせ

- `narrow` は、母集団の譜面を持つマップの中で絞ります
- 難しさの許容幅を広げるのも、母集団の中でです。`player.outOfRange` が `exclude` のとき、挑戦の狙いは目標の近くが足りなければ範囲の中で一番難しいものを取り、範囲の外は戻しません
- 連想（`chainEvery`）は、母集団から次の起点を選びます
- 1 曲・1 アーティストあたりの上限は、母集団から選んだ一覧にかけます
- ジャンルの語で残す割合（`genreTopShare` など）は、母集団のマップのうちで数えます
- 母集団が空か、要る件数に足りないときは、エラーにせず、あるだけを返します（空の一覧を含む。例: 新しい利用者の「久しぶり」、重ならない `player.known: only` と `player.goal: only` の組み合わせ）

## 版ごとの変更

| 版 | 日付 | 変更 |
| --- | --- | --- |
| 1.0 | 2026-10-09 | 最初の版。パッケージの版から API の版を切り離した（OctantVector 0.3.8 と同じ API） |
| 1.0 | 2026-10-10 | 探求中の形の変更なので版を上げない（[憲法の原則 10](../constitution.md#10-段階と文書の固さ)。以下同じ）。`presets`、`expand_preset`、`SeedNotEmbeddedError`、`UnknownPresetError`、要求の `narrow`、数値の `narrowTopMaps`、重みのキーのビューの id（版なし）を足した（決定） |
| 1.0 | 2026-10-12 | 実装の今の形を記録した（決定）。`count` は呼ぶ側が必ず送る、置き換えの組の形、狙いの `clearChance`、`describe` はよく似ている軸を今は返さない、など。`params` に `mapsPerArtist`、`info()` のビューに `kind` を足した（決定） |
| 1.0 | 2026-10-14 | 重みのキーをビューの id か id@version だけにした。既定の手札を `all` の 1 枚にした。`expand_preset` は `preset` のない要求を `choices` ごと返す（決定、OctantVector 0.4.0） |
| 1.0 | 2026-10-15 | `describe` の `weakDirections` の要素を `{feature, direction, weight}` にし、`params` に `directionShrinkPlays` を足した。`recommend` は挑戦の狙いで目標のマップを既知の除外から外す（OctantVector 0.5.0） |
| 1.0 | 2026-10-17 | 手渡しされた全量の tar を取り込む `import_archive` を足した（決定、OctantVector 0.6.0） |
| 1.0 | 2026-10-18 | `info()` に DB 全体の `notice` と、ビューごとの `credits` を足した（決定、OctantVector 0.7.0） |
| 1.1 | 2026-10-19 | 開かずにマニフェストだけから読む `read_info` を足した |
| 1.1 | 2026-10-25 | `params` に足切り（`ceiling`、`ceilingFeatures`、`ceilingPercentile`、`floorFeatures`、`floorBelowMedian`、`ceilingMinClears`）を足し、API の版を 1.1 にした |
| 1.1 | 2026-10-29 | 要求に `genreFrom` と `mix`、扱い方に `mixed`、`params` に `chainEvery`・`chainFirstWeight`・`mixPriorDrafts` を足した。候補の理由に `hand` を足した |
| 1.1 | 2026-10-30 | 要求と扱い方 `near` に `all` を足した。候補の理由に、一覧を絞った語の `genre` を、手札に `genreLabels` を足した |
| 1.1 | 2026-11-03 | `params` に、好意のマップのうち最近遊んでいないものだけを出す `revisitDays` を足した |
| 1.1 | 2026-11-07 | `recommend` の各項目に、譜面のファイルから測った `nps`（色ノーツのない譜面は null）を足した。呼ぶ側は画面の NPS をこれで出し、BeatSaver の nps は使わない。知らない項目は無視するので版は上げない |
| 1.2 | 2026-11-14 | 開かずにマニフェストだけから手札を読む `read_presets` を足し、API の版を 1.2 にした（OctantVector 0.14.3） |
| 2.0 | 2026-11-14 | [絞り込み](#絞り込み)を足した: `params.filters`、`presets(db)` と `read_presets(path)` の `filters` の一覧、DB の宣言による `db` の絞り込み、`player` の `player.known`・`player.liked`・`player.daysSincePlayed`・`player.outOfRange`、戻り値の `ignoredFilters`。`player` の `player.goal`・`player.deleted`・`player.downvoted`。どの絞り込みも既定は絞らない。手札のつまみ `filters`（手札 > 利用者の設定）、要求の `handFilters`、戻り値の `overriddenFilters`。`params` の `includeKnown`・`ceiling`（`player.outOfRange` に移した）・`revisitDays`（`player.liked` と `player.daysSincePlayed` に移した）を消したので、API の版を 2.0 にした（OctantVector 0.15.0） |
| 2.0 | 2026-11-17 | `values` の値に `{"sameAsSeed": true}`（起点の譜面の値をすべて持つ行）を足した。足しただけで、今までの値の意味は変わらない（OctantVector 0.16.0） |
| 2.1 | 2026-11-27 | hash ごとの DB の値を返す `charts` と、`db` の絞り込みに合う数を返す `count` を足した。どちらも画面のための専用の処理ではなく、DB の値を返すだけの汎用の関数。足しただけなので API の版を 2.1 にした |
| 2.2 | 2026-12-06 | 絞り込みの元 `game`（ゲーム側の事実）と `game.installed`、要求の `gameSets` を足した。足しただけなので API の版を 2.2 にした（OctantVector 0.18.0） |
| 3.0 | 2026-12-10 | `values` の値を、比べ方（`any`・`all`・`none`）をキーにし、値を文字列のリストか `"seed"` にした形に替えた。`only` は `any`、`exclude` は `none`、`{"sameAsSeed": true}` は `{"all": "seed"}` に当たる。`all` と、起点の値の「どれか」（`{"any": "seed"}`）が新しく表せる。1 つの値に比べ方を 2 つ以上書けば、すべてを満たす行を残す。一覧の `values` の項目に、使える比べ方 `ops` を足した。前の形は合わない値として無視されるので、API の版を 3.0 にした（OctantVector 0.19.0） |
| 3.1 | 2026-12-11 | `params` に `ceilingFirstTryChance` を足した。初見の失敗が `minFailsForCurve` 以上あるプレイスタイルでは、`ceilingFeatures` の上限を、初見のクリアをその指標で当てはめた曲線がこの見込みを与える値にする（それまでは今までどおり `ceilingPercentile`）。足しただけなので API の版を 3.1 にした（OctantVector 0.21.0） |
| 3.2 | 2026-12-18 | 履歴の signal に `rating`（結果画面の Good・Bad、譜面ごと）を足した。クリアした譜面の最後の印が `good` なら好意、まだクリアしていなければ目標に数える（[OctantVector 法](../octantvector/law.md) 4.1）。`bad` は今は推定に使わない。足しただけなので API の版を 3.2 にした。履歴の signal に `practice_play`（練習モードのプレイ、契約3 の 4.2）も足した。遊んだマップ（`player.known`）と最後に遊んだ日（`player.daysSincePlayed`）に数え、2 回以上の練習はお気に入りと同じ印にする。クリアと実力には使わない（[OctantVector 法](../octantvector/law.md) 4.1、OctantVector 0.22.1） |
