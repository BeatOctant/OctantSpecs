# OctantSpecs を直すとき

OctantSpecs の文書を書き足したり直したりするときの決まりです。どの文書に何があるかは [README の文書の地図](README.md#文書の地図)にあります。

## 何が起きたら、どこに書くか

| 起きたこと | 書く場所 |
| --- | --- |
| 決まった | いま守る決まりとして、該当する文書に書く。いつ・何を・なぜ決めたかを [decisions.md](decisions.md) の区分に 1 行足す |
| やめた・置き換えた | 該当する文書から消すか書き換え、[decisions.md の「やめたこと・置き換えたこと」](decisions.md#やめたこと置き換えたこと)に 1 行足す（やめた日・やめたこと・理由・代わり）。元の決定の行は消さない |
| 決まっていないことが出た | [open.md](open.md) にだけ書く（番号、問い、いま、いつまでに）。番号は使い直さない。ほかの文書は open.md へリンクする |
| 未決が決まった | open.md から行を消し、上の「決まった」と同じに書く。途中で決まったことや作ったことの経緯も、open.md に積まずに同じように移す |
| 段階ごとの方針が変わった | [roadmap.md](roadmap.md)。方針だけを書き、問いや済んだことは open.md や各文書に置いて書き写さない |
| 回数・件数・重みなどの値を変えた | コードに同梱した既定値のファイルだけを直す（下の「値の正本」）。文書には値を書き写さない。値を決めた理由は decisions.md に残す |
| 実装と文書が食い違った | 文書の頭の「固さ」で分ける。固める核なら実装を直さず、open.md に報告として置く。後から記録する層なら、実装に合わせて OctantSpecs を直す PR を出す（まとめて 1 つの PR にしてよい） |
| 確かめずに書いた | 「推測」と書く |

## 文書の決まり

- 憲法と食い違う文書や実装は、憲法に合わせて直します。憲法を変えるときはメンテナーが判断します（[憲法の原則 9](constitution.md#9-ai-が変えてよい範囲と人間の判断が要る範囲)）。
- 主語は書かず、BeatOctant として書きます。決める・承認するなど役割の名前が要るところだけ「メンテナー」と書きます（誰がメンテナーかは [README](README.md#メンテナー)）。考えや課題、手元の環境やデータは、人を主語にせずに書きます（例: 「検討中（日付）」「課題（日付）」「開発用の PC」「開発に使った 1 人分の記録」）。
- このリポジトリはそのまま公開します。人や手元の環境を特定できること（名前、パス、連絡の原文など）と、作業の途中の記録（監査、レビュー、下書き、生のデータ）は書かず、リンクもしません。それらはメンテナーの手元に置き、ここには結論と理由だけを書きます。
- 1 つの事柄は 1 か所にだけ書きます。ほかの文書で必要なときはリンクし、内容を書き写しません。場所によって違うことが書かれているのを防ぐためです。
- 仕様に関わる文書はすべてこのリポジトリに置きます。両方に関わるもの（契約、全体の計画、両方に効く決定）は最上位と `contracts/`、`plans/` に、片方だけに関わるものはリポジトリ名のフォルダ（`octantvector/` など）に置きます。
- 直下の `GettingStarted_ja.md` と `GettingStarted_en.md` は利用者に向けて書き直したもので、仕様の写しとはみなしません。利用者が仕様を読まなくても使えるように書き、仕様へのリンクに頼りません。仕様や画面が変わったら、合わせて直します。「既知の問題」も、直ったものは消し、新しく分かったものは足します。日本語と英語は同じ PR で合わせて直します。
- コードの変更で仕様が変わるときは、コードの PR と一緒にこのリポジトリへの PR も出します。公開（リリース）の前は、契約の形や計画は後から合わせてよい（[憲法の原則 10](constitution.md#10-段階と文書の固さ)）。
- 部品のパッケージの版（OctantVector 0.5.0 など）と、ゲームや外の MOD の今の版は、本文に書きません。いつからのことかは日付で書き、要るときは PR か Issue の番号を添えます。今の組み合わせはどこにも書き写しません。支えるのは各部品の最新の版どうしだけで、依存の版の正本は各リポジトリの依存のファイル（`pyproject.toml`、`OCTANTSPECS_REF`、`mod/qpm.json` など）です。ゲームの版は各リポジトリの README の冒頭にだけ書きます。版を書くのは、契約の版（各契約の冒頭と「版ごとの変更」）、[決まったことの記録](decisions.md)、確かめたときの記録（「1.40.8 の環境で確認」のように、そのとき確かめた版）だけです。
- ファイルの場所と、コードが番号で指す節（`plans/presets.md` の節など）は動かしません。消した節は見出しを残します。
- main への変更は PR にし、メンテナーが承認してからマージします。
- BeatOctant に置く公開の写しは PR と Issue を受けません。写しを読んで気づいたことは [Discord の BeatOctant サーバー](https://discord.gg/gx6k3nKZBe)で知らせてもらい、直すのはこのリポジトリの PR で行います。脆弱性の知らせ方は [SECURITY.md](SECURITY.md) にあります。

## 文書の頭の「固さ」と「正本」

各文書の題の下に、次の 1 行があります。

- **固さ**: 固める核（先に決め、実装と食い違ったら報告する）か、後から記録する層（実装が先で、文書を後から合わせる）か。どちらかは[憲法の原則 10](constitution.md#10-段階と文書の固さ)が決めます。
- **正本**: その文書の中身の正本がどこにあるか（この文書、スキーマ、コード）。正本がコードのものは、文書とコードが違えばコードが正しいとみなし、文書を直します。

## 値の正本

回数、件数、重みなどの数値は設定 JSON で変えられるようにします。既定値の正本はコードに同梱した既定値のファイルです。

- OctantPath: `src/OctantPath.Core/Settings/defaults.json`
- OctantCompass: `src/octantcompass/defaults.json`
- OctantHarvest: `src/octantharvest/defaults.json`
- OctantVector: `src/octantvector/common/params.py` と `src/octantvector/generation/config.py`

## ほかの repo を使うとき

- 本線のコード（`src/` など、配布物に入るもの）は、ほかの repo の公開の口だけを使います。OctantVector なら `octantvector.runtime`・`octantvector.generation`・`octantvector.plugin` から import できる名前で、その下のモジュールは使いません
- テストは、ほかの repo の内部を使ってかまいません。例: OctantVectorPlugins のテストは、Demucs を動かさないように `octantvector.generation.encoders.stem` の分離器を偽物に差し替え、登録されたビューを `octantvector.generation.encoders.get` で引きます。ほかの repo の内部が変わってテストが落ちたら、テストのほうを直します。テストのためだけに公開の口は足しません
- `spikes/`（OctantPath は `probes/` も）は、[憲法の原則 10](constitution.md#10-段階と文書の固さ) のとおり、ほかの repo の内部を使ってかまいません。本線のコードと配布物は `spikes/` に依存しません

## 検査

`python3 tools/check.py` が、スキーマ、例、Markdown のリンクと見出しへのリンクを確かめます。PR の CI でも同じものが走ります。

## 公開の写し

Organization BeatOctant の写しは、メンテナーが `python3 tools/mirror.py` で作ります。引数なしは空打ちで、写しを作業フォルダに作り、関所の結果を出すだけです。`--push` を付けたときだけ送ります。外すもの、関所、版のタグの扱い、写しのリポジトリに要る設定は、スクリプトの冒頭に書いています。決めた語の一覧は、どの repo にも入れずに `~/.config/beatoctant/mirror-words.txt` に置きます（[decisions.md](decisions.md#全体と段階) の 2026-10-22・2026-10-23）。

## Release の本文

部品ごとの版で出し、形を変えるときはその版の本文に先に書きます（[decisions.md](decisions.md#全体と段階) の 2026-10-22）。写しに `v*` のタグを送ると CI が下書きを作るので、メンテナーが次の型で本文を書き直して公開します。

- 英語で、短く書きます。変化は大きいものだけを 1 行ずつ書きます
- 「Fixed」には、前の公開版にあって利用者が気づきうるバグの直しを 1 行ずつ書きます（直ったか利用者が確かめられるように）。公開していない変更の直しは書きません。無ければ節ごと省きます
- 「When you upgrade」は、変わらないものも空けずに書きます
- 「Pre-release」の印は付けません
- 付けたファイルの説明は書きません（名前で分かる）
- OctantPath は、ゲームの入った PC でビルドした MOD の DLL を手で足します（`.pdb` は付けない）

````markdown
**Dev build: unstable, and things may break between versions.**

## Works with

- Beat Saber <版> (PC), OctantPath <vX.Y.Z>, OctantCompass <vX.Y.Z>, DB <dbVersion>

## Tested on

- <OS>, Beat Saber <版> <Proton などの版>

## When you upgrade

- Play records, settings and pairing: kept  <!-- 変わるときは、どうするかを書く -->
- DB: no re-import needed
- Also update: <ほかの部品 / none>

## Changes

- <利用者に見える変化>

## Fixed

- <直ったこと。前はどうだったか>

Known issues: [GettingStarted](https://github.com/BeatOctant/OctantSpecs/blob/main/GettingStarted_en.md) · Feedback: [Discord](https://discord.gg/gx6k3nKZBe)
````
