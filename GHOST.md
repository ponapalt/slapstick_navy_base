# GHOST.md

このゴーストに固有の情報です。AI エージェントは作業の前に、`ukagaka-developer` スキルの指示（`AGENTS.md` のスタブが案内します）とあわせて読みます。
作者が自由に書き換えるファイルで、スキルの更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: 鎮守府の不可思議な日常（インストール先のフォルダ名は `slapstick_navy_base`）
- キャラクター（`sakura.name` / `kero.name`）: `\0` は秘書艦、`\1` は愉快な艦娘たち。どちらも固定のキャラクターではなく、艦娘の表（`aya_flagship_table.txt`）にいる艦娘が、そのときの秘書艦や話し相手になる
- 作者（`craftman` / `craftmanw`）: Team "Debuggable Fleet"（蟲永多造船所）。連絡先は https://github.com/ponapalt/slapstick_navy_base （`craftmanurl`。`readme.txt` には以前の連絡先 http://navy.shillest.net/ が書いてある）
- 配布先・ネットワーク更新の URL: ゴーストは https://ponadocs.shillest.net/slapstick_navy_base/ （GitHub Pages）、同梱バルーン slapstick_dock は https://ponadocs.shillest.net/slapstick_navy_base/slapstick_dock/
- 元にしたテンプレートやゴースト: 簡易記法は「あやりりす/EX」（`aya_lilith*.dic`。yaya-dic の `aya_lilith` を古い版のまま取り込んだもので、`system/` の submodule のものは読んでいない）。艦娘の仕組みは、このゴースト独自の「Operation NavyBase」（`aya_flagship.txt`）
- SHIORI: YAYA（`yaya.dll` 6.08.11.0、Tc608-11 = 600 系）。辞書、SHIORI の入出力、ファイル、セーブデータの文字コードは UTF-8（`ghost/master/yaya.txt` の `charset.*`）。`charset.save.old` と `charset.extension` だけ Shift_JIS（理由は `yaya.txt` のコメント）
- YAYA の仕様書: https://yaya-shiori.github.io/yaya-docs/ （文法と関数は推測で書かず、ここで確かめる）

## 管理方法

- 以前は SVN（`svn://svn.shillest.net/slapstick_navy_base/trunk`、r389）で管理していた。GitHub の git 管理に移行した。履歴は引き継いでいない
- SVN の `WORK` フォルダはこのリポジトリに含めていない
- システム辞書 `ghost/master/system` は yaya-dic の submodule。clone 直後は `git submodule update --init` が要る
- 元の SVN のシステム辞書は、2018 年末の yaya-dic に対して手を入れていなかった（`ghostuptimes` の加算が無かっただけで、古いテンプレートの差）。そのため、ゴースト側へ出した改変は無い。ただし、これまでどおり `compatible.dic` は読まず（`system_config.txt` でコメントアウト）、`lint.dic` は新しく読む
- コミットと push は、作者が頼んだときだけ行う
- `profile/`、`yaya_variable.cfg`、`ssp_shiori_log.txt`、`updates2.dau`、`ngm.dat` などの実行時のファイルは git で管理していない（`.gitignore`）

## ライセンス

- 辞書、シェル、バルーンとも、`readme.txt` に「様々な開発担当が関わっているため、現時点で無断の転載・二次利用等は不可」とある。二次利用は、作者（`craftmanurl` のリポジトリ）に問い合わせること
- 「艦隊これくしょん」の非公式な二次創作ゴースト。原作は (C)2013 DMM.com/KADOKAWA GAMES（`readme.txt`）
- シェル（`shell/master`）: `descript.txt` の作者は uka-base（伺鎮守府）。個々の画像の作者と、改変・再配布できるかは未確認（艦娘の表の「作者」の列に、艦ごとの作者名がある）。作者に確かめるまで、画像を改変しない
- バルーン slapstick_dock: 「鎮守府の不可思議な日常」専用（`slapstick_dock/readme.txt`）。ほかのゴーストに使うと、改行位置などが狂うことがある

## 辞書の構成

- 読み込む辞書（`ghost/master/yaya.txt` の `dic` / `dicdir`）: `system_config.txt` と `lilith_config.txt`（`include`）、`aya_flagship.txt`、`yaya_word.txt`、`yaya_string.txt`、`yaya_aitalk.txt`、`yaya_bootend.txt`、`yaya_change.txt`、`yaya_mouse.txt`、`yaya_menu.txt`、`yaya_etc.txt`
- 緊急モード（`yaya_emerg.txt`）: ない
- システム辞書（`ghost/master/system/`）: yaya-dic の submodule。`system_config.txt` が `system/yaya_base/` の `config.dic`、`shiori3.dic`、`optional.dic`、`lint.dic` を、順番を決めて読む。中は書き換えない（変更が要るなら上流の yaya-dic に提案する）。YAYA の設定辞書は `system/yaya_base/config.dic` で、ゴースト側に `yaya_config.txt` は無い
- あやりりす（簡易記法）: `lilith_config.txt` が `aya_lilith_config.dic`、`aya_lilith.dic`、`aya_lilith_ex_config.dic`、`aya_lilith_ex.dic` を読む。設定は `aya_lilith_config.dic` と `aya_lilith_ex_config.dic`
- あやりりす EX の設定（`aya_lilith_ex_config.dic`）: ヘッダは `\0` が `Ａ`、`\1` が `Ｂ`、以下 `Ｃ`〜`Ｊ`。標準表情は `\0` が 7400、`\1` が 100
- 辞書の文字コードは UTF-8（BOM なし）、改行は LF（`.gitattributes` の `text=auto eol=lf`）。`readme.txt`（ゴースト本体とバルーン）も UTF-8 にした。ただし `ghost/master/extension/` の同梱文書は、元の文字コード（Shift_JIS）と改行（CRLF）のまま（`.gitattributes` で `-text`）。`extension/` の SAORI（`effect.dll`、`scribble.dll` など）は古い Shift_JIS の DLL なので、`charset.extension` は Shift_JIS のまま

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `aya_flagship.txt` | 艦娘（秘書艦）の仕組みの本体（Operation NavyBase の Core System）。艦娘の表の読み込み、名前・語尾・一人称の取得、サーフェス番号の変換 |
| `aya_flagship_table.txt` | 艦娘の表。タブ区切りで、サーフェス番号、作者、名前、読み、艦級、艦種、あだ名、一人称、提督の呼び方、口調、カテゴリ、ランダムトークに出すか、秘書艦にできるか、など（`FS_NameTableArray` が読む） |
| `yaya_aitalk.txt` | ランダムトーク（`ランダムトーク通常` など） |
| `yaya_bootend.txt` | 起動・終了のトーク（`OnWindowStateRestore` など） |
| `yaya_change.txt` | ゴースト切り替え時のトーク |
| `yaya_mouse.txt` | マウス操作（なでなで、ダブルクリック、ころころ）。関数名は「種別 + 艦名 + 部位」（例: `なでなで暁Head`） |
| `yaya_menu.txt` | メニュー（`MenuTalk` など）、カウンタースクリプト |
| `yaya_etc.txt` | `OnSurfaceRestore`、インストールや消滅のイベント、そのほかのイベント |
| `yaya_string.txt` | SHIORI の resource（`On_username`、`On_homeurl`、ボタンの名前など） |
| `yaya_word.txt` | 単語群 |
| `aya_lilith*.dic` | あやりりす / あやりりす EX の本体と設定 |

新しいイベントに反応させるときに書く場所: 起動・終了は `yaya_bootend.txt`、切り替えは `yaya_change.txt`、マウスは `yaya_mouse.txt`、メニューは `yaya_menu.txt`、そのほかのイベントは `yaya_etc.txt`。ランダムトークは `yaya_aitalk.txt`。

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0` | 秘書艦（艦娘の表から、そのときの秘書艦） | 艦ごとに違う。一人称、提督の呼び方、語尾は、艦娘の表の「一人称」「提督呼称」「口調」の列にある | 艦ごとに決まった番号。下の説明を見る |
| `\1` | 愉快な艦娘たち（`\0` 以外で話す艦娘） | 同上 | 同上 |

- サーフェス番号の付け方（`shell/master/surfaces.txt` の冒頭のコメント）: `surfaceXYYYZZ` の `YYY` が図鑑番号、`ZZ` がサーフェス番号（0〜99。0〜9 が基本の配置）、`X` は希望がかぶったときの回避用。艦娘の表の「Surface」の列は、`YYY` に 100 を掛けた番号（例: 長門は 100、陸奥は 200）。表は約 260 行ある
- 艦娘の表と、トークの艦名のあとの番号（`天龍５` の `５`）を使って、艦娘のサーフェスを選ぶ。番号ごとの表情は艦ごとの画像で決まるので、`scripts/dump-surface.ps1` で見てから使うこと。ここには固定の表を持たない
- 当たり判定（`surfaces.txt` の `collision`）: 艦ごとに部位の名前があり（例: `Head`）、`yaya_mouse.txt` の関数名の末尾になる。全部の艦の一覧は `surfaces.txt` を見る
- トークで使わないサーフェス（アニメーション用の部品など）: `shell/master/surfacetable.txt` の `__disabled` グループに並んでいる
- シェルの一覧（`shell/` 以下と、その作者）: `shell/master`（作者は uka-base、伺鎮守府）。立ち絵の部品は `element/` の下を、番号のフォルダ（`025`、`050`、…、`1075`）に分けて置いている
- バルーン: slapstick_dock。バルーンが特殊で、`\0` と `\1` 以降で 1 行の文字数が変わる（`yaya_aitalk.txt` の冒頭の注意）。トークでは改行位置にこだわらない

## トークの書き方

- トークは、あやりりす EX の簡易記法で書く。艦名にサーフェス番号を添え、全角のコロン `：` で台詞をつなぐ。艦名の前に `待ち多め` `待ち無し` のような指定が付く行や、台詞の頭に `＜大破＞` が付く行もある（意味は `aya_flagship.txt` の `あやりりすEXPreTranslate` と近くの既存のトークで確かめる）
- 例（`yaya_aitalk.txt`）:

  ```
  <<'
  天龍５龍田０：天龍ちゃん、肩凝ってるわねえ。
  天龍５：あー。なんでだろうなー。戦闘疲れかなあ？
  龍田０：巨乳は、肩が凝るものなのよ。
  '>>
  ```

- トークは `ランダムトーク通常 : array` のような関数の中に、`<<'` と `'>>` で囲んで並べる
- 注意: 簡易記法の細かい約束は、推測で書かない。足すときは近くの既存のトークに合わせる。語尾、一人称、呼び方は、艦娘の表から取る

## 配布の仕組み

- push → `auto check` が通る → `auto deploy`（`.github/workflows/auto_deploy.yml`）が、`build-site.ps1` でサイトを作って Pages に出す。nar は Releases（タグ `latest`）にも置く
- nar は 2 つ。`slapstick_navy_base.nar`（バルーン同梱のゴースト本体。`build-site.ps1` が作る）と、`slapstick_navy_base-balloon.nar`（バルーン slapstick_dock 単体）。単体の nar は `build-nar.ps1` がゴーストのルートしか受け付けないので、`git archive --format=zip` で `slapstick_dock/` の追跡ファイルを zip にして作る（`install.txt` が最上位に来る）
- バルーンは自前の更新ファイルを持つ（`slapstick_dock/descript.txt` に自前の `homeurl`）。`.updateignore` の `/slapstick_dock/` で、ゴーストの更新ファイルからは外している。更新ファイルは Pages の `slapstick_dock/` に出る

## 独自のルール

- `ghost/master/descript.txt` の `homeurl`、`yaya_string.txt` の `On_homeurl`、`slapstick_dock/descript.txt` の `homeurl`、`.ukagaka/descript.txt` の `homeurl` は、配布先 URL（上の「このゴーストについて」）をそろえる。ゴーストの起動中は `On_homeurl` が優先される
- 以前の配布先（http://ms.shillest.net/ghost/slapstick_navy_base/ と http://ms.shillest.net/balloon/slapstick_dock/）から更新している利用者がいる。移るまでは、旧配布先の更新ファイルを残す（`references/workflows/pages.md` の「homeurl を移す」）。この作業はサーバ側の設定で、このリポジトリには含めない
- metainfo（`.ukagaka/`）の UUID は、metainfo のフォルダの URL（https://ponadocs.shillest.net/slapstick_navy_base/.ukagaka/ ）から計算した。URL を変えたら計算し直す
- 古い `ghost/master/descript.txt` の `ballon,slapstick_dock` は、`balloon` のつづりの誤りの可能性がある（直すとゴーストが slapstick_dock で始まるようになる。未対応）
