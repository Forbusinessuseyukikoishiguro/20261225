# 横版（横長スライド）ハンズオン（Codex 用の手順）

このフォルダーは、研修の原稿（Markdown）から、横長（16:9）のスライド風HTMLを作ります。
Claude Code でも使えます（同じ内容の SKILL.md を見てください）。

## 目的

原稿の「## 見出し（分数）」を1枚のスライドにし、1つのHTMLファイルを作る。

## 手順

1. 原稿（例：`講義.md`）を、このフォルダーの中に置く。
2. このフォルダーで、次のコマンドを実行する。
   - Mac・Linux：`python3 scripts/build_slides.py 講義.md`
   - Windows：`python scripts\build_slides.py 講義.md`
3. 「できました: 講義.html」と出たら、成功。ブラウザで開く。

## 原稿の決まり

- 「## 見出し（10分）」が、1枚のスライドになる。末尾の分数は時間割に入る。
- 表紙（title、subtitle）、時間割、「おわり」は自動で付く。
- 囲みは `:::note`、`:::tip`、`:::warn`、`:::demo`、`:::script`、`:::ask`、`:::check` で始め、`:::` で閉じる。
- コマンドは、バッククォート3つで囲み、名前を付ける（コピーボタンが付く）。
- 表は `|` で区切る。箇条書きは `- ` か `1. `。入れ子と `####` は使えない。
- 1枚は14行まで。多いと注意が出る。

## 直すときの場所

- 見た目と送りの動き：`assets/slides.css`、`assets/slides.js`
- 原稿の解析：`scripts/build_slides.py`
- 仕組みの説明：`docs/仕組み.md`

## 変更したら、必ず確かめる

1. 試験を実行する：`python3 -m unittest discover -s tests -p "test_*.py"`（Windowsは `python`）
2. 見本を作り直す：`python3 scripts/build_slides.py templates/sample_handson.md -o templates/sample_handson.html`
3. 結果がOKで、見本が10枚、時間割の合計が50分であることを確かめる。

## 注意

- 外部のライブラリは使わない。Pythonの標準機能だけで動く。
- AIを呼び出さない。変換は、インターネットに接続しない。
- 原稿に、パスワード、APIキー、実在の個人名、実在のメールアドレスを入れない。
