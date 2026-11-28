# OctantHarvest の収集の仕組みとスクリプト

> 固さ: 後から記録する層（[憲法の原則 10](../constitution.md#10-段階と文書の固さ)）。正本はコード（`src/octantharvest/crawl/`）です。BeatSaver からの取得の決まりは固める核で、[外部依存](../contracts/external.md#beatsaver-api)にあります。

`octantharvest crawl` と `daily` がする収集の中身と、その下で動く 2 つのスクリプトの使い方です。使い方の入口は [OctantHarvest の README](https://github.com/BeatOctant/OctantHarvest/blob/main/README.md) です。スクリプトのパスは OctantHarvest のリポジトリの中の位置です。

## 差分の収集

収集（`crawl` と `daily`）は、毎回 BeatSaver のカタログ全体をたどり直しはしません（2026-10-14）。いちばん新しい完了した取得を起点に、その後に更新・追加されたマップ（`sort=UPDATED`）と削除されたマップ（`/maps/deleted`）だけを取って起点のカタログに当て、同じ形の完全なカタログを作ります。投票ではマップの `updatedAt` が変わらないので、最後に `GET /vote` で、投票のあったマップの upvote・downvote・score を直します。未完了や失敗した取得は起点にしません。`crawl.keepCaptures` で古い取得を消すときも、次の起点になるいちばん新しい完了した取得は残ります。

カタログ全体をたどるのは、次のときだけです。プレイ数などほかの統計と、`updatedAt` の変わらない変化は、このときに直ります。

- 完了した取得がまだないとき
- 起点がもとにしている最後の全体の取得から、`crawl.fullWalkDays` 日（0 なら自動ではたどらない）たったとき
- 直すために `crawl --full` を実行したとき

```bash
.venv/bin/octantharvest crawl --full
```

`--full` は、その日の取得がまだないときだけ動きます。その日の取得があるときは、そのフォルダを消してから実行します。途中で止まった取得は、`--full` なしの `crawl` で、始めたときのやり方のまま続きから取れます。起点にするいちばん新しい完了した取得のカタログが、その `manifest.json` の記録と合わないときは、その日の取得を始める前に止まります。そのフォルダを消せば一つ前の完了した取得から、`crawl --full` なら全体をたどって取ります。

## スクリプトを直接使う

`crawl` と `daily` は、次の 2 つのスクリプトを設定の数値で呼びます。単独でも動きます。

### カタログの取得

BeatSaver の公開メタデータ API から全マップのカタログを取ります。ログインは使わず、マップの zip もダウンロードしません。リクエストは直列で、429 には `Retry-After` に従って待ちます。止めても、同じコマンドをもう一度実行すると続きから再開します。

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py self-test
```

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py capture --output ./beatsaver-catalogue-capture
```

少しだけ試すときは `--max-pages 3` を付けます。この場合はわざと未完了のまま止まり、`manifest.json` は作りません。

前の完了した取得を `--base` に渡すと、全体をたどらずに、その後に変わった分だけを取ります（差分。`crawl` と `daily` はこちらを使います）。

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py capture --output ./capture-2 --base ./beatsaver-catalogue-capture
```

取得は次の段階で進みます。`status` で状態を見られます。

- `base_created`: `sort=CREATED` で、取得を始めた時刻より前に作られた全マップをたどる。差分では、この代わりに `--base` の取得のカタログから始める
- `delta_updated`: 取得中（差分では、起点の取得の `snapshotCutoff` の 1 時間前から）に更新・新規作成されたマップを足す
- `delta_deleted`: `delta_updated` の終わりまでに削除されたマップを除く
- `collaborators`: `/maps/latest` は共作者を返さないので、`base_created` と `delta_updated` で見たマップ（差分では `delta_updated` で見たもの）から `delta_deleted` のものを除き、`/maps/ids` で 50 件ずつ引いて `collaborators` だけをカタログに当てる。共作者のいないマップの応答には `collaborators` がなく、カタログにも足さない。差分で更新のなかったマップは、起点のカタログの記録のまま
- `votes`: `GET /vote` で、取得を始めた時刻（差分では起点の取得を始めた時刻）の 1 時間前から投票のあったマップの upvote・downvote・score を直す。投票では `updatedAt` が動かないため

`createdAt` を軸にするのは、長い取得の間にマップが更新されても、ページの位置がずれて取りこぼさないためです。API のカーソルには時刻が同じときの順番がありません。`delta_updated` と `delta_deleted` は、100 件ちょうどのページのあと、その末尾の時刻の 1 マイクロ秒前から取り直すので、時刻の同じマップを取りこぼしません（同じ時刻のマップが 1 ページ 100 件を埋めるときは、その時刻の後へ進み、`manifest.json` に警告を残します）。`base_created` では、100 件ちょうどのページの末尾で時刻が重なったときに警告を残します。差分の取得は起点の取得のカタログを読むので、`build` で作り直すには起点の取得が残っている必要があります。途中で止めた取得は、始めたときのやり方（全体か、どの起点からの差分か）のまま再開します。

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py status --output ./beatsaver-catalogue-capture
```

最後まで成功したときだけ `manifest.json` ができます。検証と、保存済みのページからの作り直しもできます。

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py verify --output ./beatsaver-catalogue-capture --require-manifest
```

```bash
python3 src/octantharvest/crawl/beatsaver_catalogue_capture.py build --output ./beatsaver-catalogue-capture
```

出力のフォルダには次のものができます。OctantVector が読むのは `catalogue.jsonl.gz` です。

| ファイル | 中身 |
| --- | --- |
| `catalogue.jsonl.gz` | 削除されていないマップのカタログ。1 行に 1 マップの JSON |
| `tombstones.jsonl.gz` | 削除されたマップの ID と時刻 |
| `manifest.json` | 完了したときだけできる。取得の範囲、ページの証拠、ダイジェスト、件数、差分なら起点の取得（`base`） |
| `build-summary.json` | カタログを作ったときの件数とダイジェスト |
| `capture-state.json` | 再開用の状態 |
| `ledger.jsonl` | リクエストごとの URL、カーソル、応答のダイジェスト、件数 |
| `raw/` | 受け取った応答そのもの（gzip） |
| `source/swagger.json.gz` | 取得したときの API の説明 |

### アーカイブのダウンロード

カタログにあるすべての版（`versions[].hash`）の zip を 1 回ずつダウンロードし、`<出力先>/maps/<hash の先頭 2 文字>/<hash>.zip` に置きます。転送の長さ、zip の全メンバーの CRC を確かめてから書き込み、zip の SHA-256 を `download.journal.jsonl` に記録します。止めても、同じコマンドをもう一度実行すると続きから再開します。

```bash
python3 src/octantharvest/crawl/beatsaver_bulk_download.py ./beatsaver-catalogue-capture/catalogue.jsonl.gz /path/to/archive --dry-run
```

```bash
python3 src/octantharvest/crawl/beatsaver_bulk_download.py ./beatsaver-catalogue-capture/catalogue.jsonl.gz /path/to/archive
```

- 一時ファイルは `/dev/shm`（なければ HDD 以外の `/tmp`）に置き、HDD に書くのは 1 つのスレッドだけです
- 一時的なエラー（429、5xx、タイムアウト）は待ってから再試行し、後の回にまわします。404・410・451 は「なし」として記録します
- 403、空き容量の不足など、人が見るべき状態では止まります
- 上にないそのほかの一時的でない失敗（ほかの HTTP のエラー、`--max-file-mib` を超える zip、BeatSaver の外への転送）は「止めた」として記録します。何回続けても後の回にまわる版も「止めた」にします（`--give-up-after-runs`）

「なし」と「止めた」の版は、次の回からは飛ばします（後の回にまわり続けて止めた版だけは、`--recheck-given-up-days` の日数がたつともう一度試します）。`--max-file-mib` を上げたあとなどに取り直すときは、`--retry-blocked`（「止めた」の版）か `--retry-permanent`（「なし」の版）を付けて、このスクリプトを手で動かします。`crawl` と `daily` はこの 2 つを渡しません。

数値（並列数、1 秒あたりの開始数、タイムアウトなど）とその既定値は `--help` に出ます。`crawl` と `daily` は、設定ファイルの `crawl.catalogue`・`crawl.download` に書いた値だけを渡し、書かなかった値はスクリプトの既定値のままです。

## 由来

2 つのスクリプトは、開発用の PC にあった既存のものを取り込みました。元のファイルは、作業用の非公開のリポジトリの最初のコミットにそのまま入っています。

| いまの名前 | 元のファイル | 元の sha256 |
| --- | --- | --- |
| `src/octantharvest/crawl/beatsaver_bulk_download.py` | `beatsaver_bulk_download_v0.2.1.py` | `0e641d81b9f2369ef1a4c178d82c558165be4886b45dd5bf3945c49694f30131` |
| `src/octantharvest/crawl/beatsaver_catalogue_capture.py` | `beatsaver_catalogue_capture_v2.py` | `bcd39b4aa453ce7d8bdb6bac6e91eac5b1cbe376e6f189ff4792fc2b5fc8071a` |

取り込んだあとも OctantHarvest の部品として手を入れています（User-Agent の既定値、壊れた zip の扱い、あきらめるまでの回数と再確認、使わない部分の削除など）。何を変えたかは、作業用の非公開のリポジトリの git の履歴にあります（公開の写しには履歴がありません）。
