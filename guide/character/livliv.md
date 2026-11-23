# LivLivの設定

## 概要

LivLiv（v2.82.0以降）は、[LivLiv Player](https://github.com/livliv-dev/player) の `.livliv` ファイルをキャラクターとして表示する方式です。VRM、Live2D、PNGTuberに続く4つ目のキャラクターモデルとして選択できます。

**環境変数**:

```bash
# LivLivモデル（.livliv）のパス。空なら未選択
NEXT_PUBLIC_SELECTED_LIVLIV_PATH=""

# LivLiv位置・サイズ設定（位置は画面の幅・高さに対する割合）
NEXT_PUBLIC_LIVLIV_SCALE="1.0"
NEXT_PUBLIC_LIVLIV_OFFSET_X="0"
NEXT_PUBLIC_LIVLIV_OFFSET_Y="0"
```

::: warning ライセンスについて
LivLivのキャラクターはAITuberKitに同梱されておらず、AITuberKitのライセンスの対象外です。LivLivが作った精選キャラクターは、個人の配信・動画（プラットフォームからの収入を含む）に使えます。企業や団体の商用利用と、他の作者のキャラクターは、それぞれの条件に従ってください。

AITuberKitではLivLivの画面上のロゴを表示せず、READMEの記載をクレジットとしています。このロゴの扱いはAITuberKit向けのもので、LivLiv Playerのライセンスを変えるものではありません。利用者自身の文字表記や、第三者の表記はそのまま表示されます。
:::

## 動作要件

LivLivの表示にはWebGL 2に対応したブラウザが必要です。対応していない場合は、キャラクターの代わりにメッセージが表示されます。

## モデルの選択

キャラクター設定でモデルタイプに「LivLiv」を選ぶと、ドロップダウンからモデルを選択できます。モデルが選択されていない間は、画面に「モデルを選ぶか、.livliv をドロップしてください。」と表示されます。

モデルを用意する方法は3つあります。

### LivLivのキャラクターから選ぶ

ドロップダウンの「LivLiv のキャラクター」には、LivLivが公開している精選キャラクターが表示されます。一覧とモデルはLivLiv Playerの公開ページから読み込むため、インターネット接続が必要です。読み込めない場合、この項目は表示されません。

キャラクターの詳細は、設定画面の「LivLiv のキャラクター」リンク（[LivLiv Playerの紹介ページ](https://github.com/livliv-dev/player#featured-characters)）から確認できます。

### .livliv ファイルを開く

「.livliv を開く」ボタンからファイルを選ぶか、キャラクター表示エリアに `.livliv` ファイルをドラッグ&ドロップします。

- 開いたファイルはそのブラウザに保存され、次回以降もドロップダウンから選択できます
- 同じ名前のファイルを開くと、保存済みのモデルを置き換えます
- 開けるファイルは200MiBまでです
- ほかのブラウザや端末からは利用できません

### public/livliv に配置する

すべての端末で使うモデルは、`public/livliv` に配置します。`.livliv` ファイル、または `model.json` を含むフォルダが一覧に表示されます。

```
public/livliv/
├── my-character.livliv        # .livliv ファイル
└── another-character/         # model.json を含むフォルダ
    └── model.json
```

環境変数で初期モデルを指定する場合は、`NEXT_PUBLIC_SELECTED_LIVLIV_PATH` に `/livliv/my-character.livliv` や `/livliv/another-character/` のようなパスを設定します。

## 位置・サイズの調整

キャラクターをドラッグすると位置を移動できます。PCでは、マウスホイールで拡大・縮小できます。調整した位置とサイズは保存されます。

設定画面の「位置とサイズをリセット」を押すと、初期状態に戻ります。

環境変数で初期値を指定することもできます。

- **スケール** (`NEXT_PUBLIC_LIVLIV_SCALE`): モデルの表示サイズ（0.1〜3.0、デフォルト: 1.0）
- **X座標オフセット** (`NEXT_PUBLIC_LIVLIV_OFFSET_X`): 水平方向の位置。画面の幅に対する割合で、右が正の値です
- **Y座標オフセット** (`NEXT_PUBLIC_LIVLIV_OFFSET_Y`): 垂直方向の位置。画面の高さに対する割合で、上が正の値です

## 表情と口パク

- 音声の音量に応じて口が動きます。GPT-Live-1の音声にも連動します
- 感情タグは表情に反映されます。`happy` は笑顔、`angry` / `sad` / `surprised` は対応する表情になり、`neutral` と `relaxed` は通常の表情のままです。モデルに該当する表情がない場合も通常の表情になります
- モーションタグには対応していません
- キャラクターはマウスポインターの動きに反応します

## モデルについての注意点

- 制限モードでは `public/livliv` のモデル一覧は空になります。詳しくは[制限モード](/guide/restricted-mode)を参照してください
- [埋め込みウィジェット](/guide/other/embed-widget)では、`modelType` に `livliv` を指定し、表示するモデルを `selectedLivlivPath` で指定できます
