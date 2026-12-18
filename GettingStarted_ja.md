# BeatOctant をはじめる（Dev 版）

BeatOctant は、Beat Saber で次に遊ぶ曲を、あなたのプレイの記録から推薦する仕組みです。BeatSaver のマップから作った推薦用のデータ（DB）を手元の PC で使い、推薦の計算もすべて手元で行います。

[English](GettingStarted_en.md)

> - **Dev 版（不安定版）です。** 壊れることがあります。Windows で確かめた版は限られます。[既知の問題](#既知の問題)も見てください。
> - **非公式です。** Beat Games・Meta とは関係のない、ファンが作った MOD とツールです。
> - **コードは主に AI（Anthropic の Claude）で書いています。** 何を作るかは人が決め、変更はすべて人が確かめてから取り込みます。BeatOctant はマップを作りません。BeatSaver にあるマップを推薦するだけです。
> - 困ったときや感想は、Discord の [BeatOctant サーバー](https://discord.gg/gx6k3nKZBe)へ（日本語でも英語でも）。

## 必要なもの

### システム要件

| 項目 | 要求 |
| --- | --- |
| OS | Windows 10・11（WebView2 を使う。動作の報告は [既知の問題](#既知の問題) に）または Linux |
| Beat Saber | OctantPath のリリースの本文の「Works with」に書いた版（動作を確かめた版） |
| メモリ | ゲームのほかに 1 GB 以上の空き（OctantCompass が DB を読み込むと 1 GB ほど。DB を取り込む・更新する間は、確かめる処理の分が一時的に 1 GB ほど増える） |
| ディスク | DB のファイルの 2 倍ほどの空き（取り込みで展開する） |
| Linux: Beat Saber | Steam の Proton で動かす |
| Linux: OctantCompass | WebKitGTK 4.1 と GTK 3（Debian・Ubuntu は `libwebkit2gtk-4.1-0`、Fedora は `webkit2gtk4.1`、Arch は `webkit2gtk-4.1`）。Ubuntu 24.04 で確認 |
| Linux: OctantPath Desktop | WebKitGTK 4.1 と libnotify（Debian・Ubuntu は `libwebkit2gtk-4.1-0` と `libnotify4`） |
| Linux: ファイルの選択 | zenity または kdialog（なければパスを手で入れる） |

### MOD

どれもゲームの版に合うものを入れます（MOD の管理ツールが選ぶもの）。BeatSaverVoting を使うなら、BSManager で選んでください（既定では選ばれていません）。必須の MOD の下限の版は、OctantPath の MOD の `manifest.json` の `dependsOn` にあります。

| MOD | |
| --- | --- |
| BSIPA | 必須 |
| SiraUtil | 必須 |
| BeatSaberMarkupLanguage | 必須 |
| SongCore | 必須 |
| BeatSaberPlaylistsLib | 必須 |
| BeatSaverVoting | 任意。Upvote・Downvote を推薦と、取った曲を残す・消す判断に使う |

## 取るもの

| もの | 何をするか |
| --- | --- |
| [OctantPath](https://github.com/BeatOctant/OctantPath/releases)（`OctantPath.dll`） | Beat Saber の MOD。ゲームの中で推薦を出し、曲を取ってきて入れ替える |
| [OctantCompass](https://github.com/BeatOctant/OctantCompass/releases) | ゲームの外で動く推薦のサーバー。DB を読み、OctantPath に推薦を返す |
| [DB](https://github.com/BeatOctant/OctantDB/releases) | 推薦に使うデータ。音と譜面から計算した数値で、音や譜面そのものは入っていない。OctantCompass のウインドウから取るので、手で取らなくてよい |
| [OctantPath Desktop](https://github.com/BeatOctant/OctantPath/releases) | ゲームを起動せずに、PC の画面で推薦を見て曲を選ぶ道具。なくても使える |

## 入れ方

1. `OctantPath.dll` を、ゲームのフォルダの `Plugins` に置きます。BSManager では、MOD の画面の「Import mods」で `OctantPath.dll` を選んでも置けます。依存の MOD は手動で入れてください。
2. OctantCompass を起動します。Linux では Linux 向けのものを Proton を通さずに動かします（`chmod +x` が要ります。端末からは `./octantcompass-… gui`）。
3. OctantCompass の「詳細設定」→「索引から取り込む」で「確かめる」を押し、取るものと大きさが出たら「取り込む」を押します。新しい DB が出たら、同じ操作で取り直します。
   - ネットにつながない PC では、[OctantDB の Release](https://github.com/BeatOctant/OctantDB/releases) の DB のファイル（`<版>.full.tar`）を別に取り、「ファイルから取り込む」で選ぶかパスを入れて「取り込む」を押します。取り込んだあとは、元のファイルを消してかまいません。
4. ウインドウの右上が「準備完了」になれば使えます。しばらく使わないと「休止中」になりますが、要求が来るとまた読み込むので、そのまま使えます。

   ![OctantCompass の「状態」。準備完了で、DB の版とつないだ OctantPath が並ぶ](images/compass-status.png)
5. ペアリングします（最初の 1 回。同じ PC でも要ります）。
   1. OctantCompass の「状態」で「ペアリングの合言葉」を押します（6 桁。5 分で無効）。
   2. Beat Saber の左のメニューの「OctantPath」→「OctantCompass との接続」で合言葉を入れ、「ペアリング」を押します。同じ PC なら、つなぐ先は空のままにします。
   3. 「接続済」と出ればつながっています。

OctantCompass は、ゲームより先に起動しておきます。「詳細設定」の「ログイン時に起動する」で自動にできます。Windows では、ログインしたときにウインドウを最小化で開きます（タスクバーで動いているのが分かります。ウインドウを閉じても裏で動き続けます）。

ゲームと一緒に起動したいときは（OctantCompass v0.5.0 から）、上の DB の取り込みとペアリングをウインドウで済ませてから、Steam や BSManager などの Beat Saber の起動オプションに次のように書きます（Steam では「プロパティ」→「起動オプション」）。ゲームを起動すると OctantCompass がウインドウなしで起動し、ゲームを終えると止まります（ログイン時やウインドウから前に起動していたものは止めません）。`taskset` などほかのコマンドとも前後につなげられます。起動オプションは、ゲームを起動したツールのものが使われます。Linux（Proton）では確かめました。Windows ではまだ確かめていません。

- Linux: `/path/to/octantcompass launch %command%`
- Windows: `"C:\path\to\octantcompass.exe" launch %command%`

OctantPath Desktop も、「設定」のタブで同じように合言葉を入れてつなぎます。Desktop は、ゲームとは別の環境としてつながります。

### 更新するとき

新しい版が出ると、OctantCompass のウインドウの上にリンクが出ます。OctantCompass を置き換えるときは、前の版のウインドウで「停止」を押してから実行ファイルを置き換えます。止めずに置き換えると前の版が動き続け、ウインドウの左上の版が前のままになります。DB の形式が変わったときは、「索引から取り込む」で取り直します。OctantPath は `Plugins/OctantPath.dll` を置き換えます。

## 使い方

- **ミックス**: 曲選択で曲を選び、「ミックス」を押して種類を選ぶと、その曲を起点にした並びの「下見」が出ます。合わない曲は「⇔」で入れ替えるか「✕」で外し、「曲を足す」で 1 曲ずつ足せます（20 曲まで）。取り終えた曲は「▶」で、曲選択でその曲を選べます（遊び終えて戻ると下見が開き直ります）。よければ「作成」を押すと、並んだ曲を取得してミックスのプレイリスト（名前はミックスの種類）を開きます（作るたびに置き換わります）。残したい並びは「保存」で別のプレイリストにします。

  ![ミックスの下見。曲ごとに ✕・⇔・▶ が並ぶ](images/path-mix-preview.png)
- **推薦の板**: 曲選択の上に浮かぶ板で、並びの曲を試聴し、「取得」で取って曲選択で選べます。「自動で次へ」を入れると、遊び終えて戻ったときに並びの次の曲を選びます。

  ![曲選択の上の板。上の列にアイコン、下にショートカット](images/path-panel.png)

  遊び終えると、結果画面に次の候補（Up next）が出ます。「Up next」の文字を押すと別の曲に入れ替わり、その右の「（種類） ▾」を押すと推薦の種類を一覧から選べます。設定の「Songs in Up next」を 6 にすると、2 列に 6 曲並びます。右端の漏斗の絵で、曲選択の板の絞り込みを効かせるかを切り替えます（青と点が付いていれば効いています）。

  ![結果画面の Up next。2 列に 6 曲](images/path-up-next.png)

  ![「（種類） ▾」を押して開いた種類の一覧](images/path-up-next-types.png)
- **プレイの記録が推薦に効きます**: クリア、失敗、お気に入り、Upvote を使います。遊び始めは記録が少ないので、推薦は大まかです。記録が増えれば合いやすくなることをねらっていますが、確かめきれていません。
- **Desktop**: ゲームを起動せずに、起点の曲と種類を選んで推薦を見られます。試聴して、ArcViewer で譜面を見て、プレイリストを作れます。

  ![OctantPath Desktop。左に持っている曲、中に起点と種類、右に下見と曲の詳細](images/desktop-mix-preview.png)

### 取った曲（お試し）の扱い

OctantPath が取った曲は、お試しとして `UserData/OctantPath/Levels` に置き、ふだんの `CustomLevels` とは分けています。下見の「↓」や「作成」で取った曲も、お試しです。

既定では、ゲームを起動したときに、残すことになった曲を `CustomLevels` へ移し、Downvote にした曲、しばらく（既定は 15 起動日）遊ばなかった曲、「お試しの曲の合計の上限」を超えた分の古い曲を消します。ほかのプレイリストに入っている曲は消しません。消すのは OctantPath が取ったお試しの曲だけで、自分で入れた曲とプレイの記録には触れません。

残すことになるのは、お気に入りか Upvote にした曲、何度か遊んだ曲、ランプで「残す」にした曲です。

- **ランプ**: お試し中の曲には、推薦の板の曲の行の右端と、結果画面の曲名の行の右端に橙のランプが出ます。指すと、取ってから何起動日目か（期限まで）が出ます。押すと緑になって「残す」になり、次にゲームを起動したときに `CustomLevels` へ移ります（遊んでいる間は移しません）。移るまでは、もう一度押すと戻せます。「残す」は好みの印ではないので、推薦には効きません。お気に入り・Upvote・何度か遊んだことでどのみち残る曲と、お試しでない曲には、ランプは出ません。「合計の上限」で消えるかどうかは、ランプには出ません。
- **プレイリスト**: OctantPath のプレイリストは `Playlists/OctantPath` にあります。「OctantPath Saved」には、お試しから残して `CustomLevels` に移った曲が入ります（お試し中の曲は入りません）。ミックスの「作成」で開くプレイリストに入っているだけでは、お試しの曲は守られず、期限で消えます。「保存」したミックスはほかのプレイリストと同じ扱いで、入っている曲は消しません。

消したくないときは、設定の「お試しの曲を自動で消す」を切ります。切ると、消すことも移すこともせず、そうするはずだった曲をログに書くだけになります。`settings.json` が読めないときや、期限・上限に 0 以下の値が書かれているときは、何も消しません。

## 通信

### 外部のサービスへ送るもの

ありません。プレイの記録（精度を含む）は、外部のサービスへは送りません。BeatOctant はスコアも送りません。ScoreSaber や BeatLeader の MOD を入れていれば、推薦の曲を遊んだときも、その MOD がいつもどおり送ります。OctantPath はそれを止めも変えもしません。

### 曲の取得に伴う通信

- **BeatSaver**: 曲の情報、カバー、試聴、マップの zip。OctantPath と OctantPath Desktop が、あなたが選んだ曲や、推薦に出た曲の分だけ取ります。間隔を空けて取り、BeatSaver に負担をかけないようにしています。
- **GitHub**: OctantPath Desktop が初回に、譜面のプレビューに使う ArcViewer（GPLv3、約 80 MB）を、決めた版だけ取ります。
- **GitHub**: OctantCompass が、「索引から取り込む」を押したときに、DB を OctantDB の Release から取ります。
- **GitHub**: OctantCompass が、ウインドウを開いたときと `serve` の起動のときに 1 回、そのあと動いている間は 1 日に 1 回、新しい版が出たかを GitHub の API で確かめます。届くのは IP と、OctantCompass の版を含む User-Agent だけで、取りも入れもしません。「詳細設定」の「新しい版の確認」を空にすれば確かめません。

### OctantPath と OctantCompass の間の通信

プレイの記録は、推薦を手元で計算するために、ペアリングした OctantCompass に渡します。OctantCompass は、既定では `127.0.0.1` のポート 23287 で待ち受け、同じ PC の中からしかつなげません。同じ PC なら通信は `127.0.0.1` の中で済みます。ペアリングで別の PC の OctantCompass をつなぐ先にすると、記録はその PC へ LAN で渡ります。この通信は暗号化しない HTTP です。

OctantCompass は、推薦と記録の受け渡しをペアリングした OctantPath とだけ行います（状態の確認とペアリングの受け付けには、届く端末なら答えます）。ウインドウの操作は同じ PC からだけ受け付けます。OctantCompass が自分から外へつなぐのは、上の GitHub の 2 つ（DB の取得と新しい版の確認）だけです。

OctantPath Desktop の画面は、Desktop が `127.0.0.1` で出すページで、ほかの端末からは開けません。

### DB の利用条件

CC BY-NC-SA 4.0 です。非営利で、同じ条件でなら共有できます。利用条件とクレジットは DB の中に入っていて、OctantCompass の「詳細設定」の DB の欄で読めます。

## 既知の問題

- **Windows で確かめた版は限られます。** 利用者の方が Windows で試して、OctantCompass v0.2.3（OctantPath 0.1.3、DB 2026.10.30.3）が MOD と一緒に問題なく動いたと知らせてくれました。ありがとうございます。OctantCompass の v0.3.0 から、OctantPath Desktop、「ログイン時に起動する」は、Windows ではまだ確かめていません。Windows での結果を教えてください。
- **推薦の質を確かめきれていません。** メンテナーが手首と右肘を痛めていて、長く遊んでの確認ができていません。合う・合わない、多すぎる・少なすぎるなどの感想を教えてください。
- **推薦の種類（手札）が多めです。** 使われ方が分かってから絞ります。
- **ゲーム中の曲の追加・削除がゲームとぶつからないか、確かめきれていません。** ゲームの中の画面にも、作れる形に限りがあります。
- **更新で壊れることがあります。** 各部品と DB は最新の版にそろえてください。更新で DB の取り込み直しやペアリングのし直しが要ることがあります。OctantPath のプレイの記録（`UserData/OctantPath`）は黙って消しません。作り直しが要るときは、その版の説明に先に書きます。
- **Quest 版（OctantPathAndroid）は対象外です。** 極めて初期で、ビルド済みの配布もありません。

## 困ったとき

| 出ること | 確かめること |
| --- | --- |
| 「OctantCompass につながりません」 | OctantCompass が動いているか（ウインドウが開くか）。ゲームを起動する前に OctantCompass を起動しておく |
| 「ペアリングが必要です」「ペアリングを断られました」 | OctantCompass のウインドウで合言葉を出し直して入れる（5 分で無効、5 回間違えると無効） |
| 「準備中」 | OctantCompass が DB を読み込んでいる。少し待つ |
| 「推薦は使えません」 | OctantCompass の「状態」の理由を見る。DB のファイルを取り込み直す |
| 「版が合いません」 | OctantPath と OctantCompass を、どちらも最新の版にそろえる |
| 推薦が少ない、出ない | 起点の曲が DB にないことがある。ほかの曲で試す |

知らせるときは、[Discord の BeatOctant サーバー](https://discord.gg/gx6k3nKZBe)の `#bug-reports` に、次のものを送ってください。ログにはフォルダのパス（ユーザー名を含むことがあります）や遊んだ曲の名前が入ります。送る前に、知られたくないものが入っていないか確かめてください。

- 何をしたら、何が起きたか（スクリーンショットがあると助かります）
- ゲームのフォルダの `Logs/_latest.log`。OctantPath のログは、ゲーム全体のログの中に `OctantPath` と付いた行で入っています。前に起動したときのものは、同じフォルダに日時の名前の `.log.gz` で残っています
- OctantCompass の「状態」とログ（ウインドウからコピー）
- 推薦の感想を送るときは、OctantPath の設定の「推薦のまとめを書き出す」で書いたファイル（`UserData/OctantPath/summaries/`）。中身は種類ごとの数と最近の推薦で、プレイの記録の一部です。送るかは任意です

## やめるとき

- **OctantPath**: `Plugins/OctantPath.dll` を消します。記録を残したくなければ、`UserData/OctantPath` と `Playlists/OctantPath` も消します。OctantPath が取った曲は `UserData/OctantPath/Levels` にあります。
- **OctantCompass**: 「ログイン時に起動する」を入れていたら、先にウインドウで切ります。「停止」で止めてから、実行ファイルを消します。データは、Windows は `%LOCALAPPDATA%\OctantCompass` に、Linux は `~/.config/OctantCompass`、`~/.local/state/OctantCompass`、`~/.local/share/OctantCompass` にあります。
- **OctantPath Desktop**: 実行ファイルを消します。データは、Windows は `%LOCALAPPDATA%\OctantPath\Desktop` に、Linux は `~/.config/OctantPath/Desktop`、`~/.local/state/OctantPath/Desktop`、`~/.local/share/OctantPath/Desktop`、`~/.cache/OctantPath/Desktop` にあります。使っている場所は Desktop の「設定」のタブに出ます。
- **DB**: OctantCompass のデータ（上の場所の `dbs`）にあります。OctantCompass のデータと一緒に消えます。

OctantPath は、ゲームのほかのファイル（PlayerData、お気に入り、投票の記録、スコア、リプレイ）を読むだけで、書き換えません。
