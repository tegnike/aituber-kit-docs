# 合成音声設定

## 概要

合成音声設定では、AIキャラクターの音声合成に関する設定を行います。様々な音声合成エンジンを選択し、声質やパラメータを調整することができます。

```bash
# 使用する音声合成エンジン
# chibi-tts,
# voicevox, koeiromap, google, stylebertvits2, aivis_speech, aivis_cloud_api, gsvitts,
# elevenlabs, openai, azure, cartesia, waffle
NEXT_PUBLIC_SELECT_VOICE="voicevox"
```

::: warning 注意
リアルタイムAPIモードまたはオーディオモードが有効な場合、合成音声設定は使用されません。
:::

## 合成音声エンジンの選択

AIキャラクターが使用する音声合成エンジンを選択します。以下のエンジンがサポートされています：

- VOICEVOX：日本語に特化した高品質な音声合成エンジン
- [Chibi TTS](#chibi-tts)：ブラウザ内で動く日本語専用エンジン（v2.83.0以降）
- Koeiromap：日本語向けの感情表現が豊かな音声合成エンジン
- Google Text-to-Speech：多言語に対応したGoogle Cloud Text-to-Speechサービス
- Style-Bert-VITS2：スタイル制御可能な高品質音声合成エンジン（日・英・中対応）
- AivisSpeech：Style-Bert-VITS2モデルが簡単に使用できる日本語音声合成エンジン
- Aivis Cloud API：AivisSpeechのクラウド版
- GSVI TTS：カスタマイズ可能な音声合成エンジン
- ElevenLabs：多言語に対応した高品質音声合成サービス
- Cartesia：高品質な音声合成サービス
- Waffle (Aniwaffle)：日本語に特化した、感情豊かな音声合成サービス（v2.82.0以降）
- OpenAI TTS：多言語に対応したOpenAIの音声合成サービス
- Azure TTS：Microsoft Azureが提供する多言語音声合成サービス

## ボイステスト

ボイステストでは、選択した音声合成エンジンの音声を再生します。

### ボイステストの実行

1. 音声合成エンジンを選択します。
2. 必要に応じて各設定項目を入力します。
3. ボイステストに再生したいテキストを入力します。
4. 「再生する」ボタンをクリックします。
5. 音声が再生されます。

## Chibi TTS（v2.83.0以降） {#chibi-tts}

Chibi TTSはブラウザ内で日本語の文章を読み上げます。音声合成用のAPIキーやサーバーは不要です。会話に使うAIサービスは別途設定してください。

1. HTTPSまたは `localhost` でAITuberKitを開き、[基本設定](/guide/basic-settings)で言語を日本語にします。
2. 「かんたん設定」の「声」または「合成音声設定」で「chibi-ttsを使用する」を選びます。
3. 音声モデルを `int4`（デフォルト）か `int8`、話者を `mio`（デフォルト）か `yamato` から選びます。
4. 「合成音声設定」の「ボイステスト」に日本語の文章を入力し、「再生する」を押します。

![Chibi TTSで音声モデルと話者を選ぶ画面](/images/voice_chibi_f7m2k.webp)

初回はHugging Faceから読み辞書とモデルをダウンロードするため、再生までに時間がかかります。日本語以外の言語に切り替えると、音声合成エンジンはGoogle Text-to-Speechに変わります。日本語に戻したときは、Chibi TTSを選び直してください。

VRMでは、発話中の音声の強弱に合わせて口が開閉します。笑顔のときも、言葉の切れ目で口が閉じやすくなります。

### 環境変数で初期値を指定する

```bash
NEXT_PUBLIC_SELECT_VOICE="chibi-tts"
# chibi-tts（ブラウザ内で日本語を合成 / Japanese TTS in the browser）
# 音声モデル / Model: int4, int8
NEXT_PUBLIC_CHIBI_TTS_MODEL="int4"
# 話者 / Voice: mio, yamato
NEXT_PUBLIC_CHIBI_TTS_VOICE="mio"
```

## VOICEVOX

```bash
# サーバーURL
VOICEVOX_SERVER_URL=http://localhost:50021
# 話者ID
NEXT_PUBLIC_VOICEVOX_SPEAKER=46
# 速度
NEXT_PUBLIC_VOICEVOX_SPEED=1.0
# ピッチ
NEXT_PUBLIC_VOICEVOX_PITCH=0.0
# 抑揚
NEXT_PUBLIC_VOICEVOX_INTONATION=1.0
```

[VOICEVOX](https://voicevox.hiroshiba.jp/)は日本語に特化した高品質な音声合成エンジンです。

### サーバーURL

VOICEVOX Engine APIにアクセスするためのURLを設定します。ローカルでVOICEVOXを実行している場合の標準的なURLは `http://localhost:50021` です。

公開環境で `VOICEVOX_SERVER_URL` をサーバー側環境変数として設定する場合、このURLを使うTTS APIは `AITUBERKIT_SERVER_SECRET_ACCESS_MODE` の制御対象になります。公開デモでは `demo`、外部アプリや管理用途では `protected` を設定してください。

### 話者選択

VOICEVOXで利用可能な話者から選択します。「話者リストを更新」ボタンで最新の話者リストを取得できます。「ボイスを試聴する」ボタンで選択した話者の音声をテスト再生できます。

同一マシンでAITuberKitとVOICEVOXを動かしている場合、既定の `disabled` モードのまま話者リストを更新できます。別ホストのVOICEVOXを利用する場合は、そのOriginを `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS` に追加してください。公開URLでは必要に応じて `protected` または `demo` を利用してください。

### 音声パラメータ調整

- **話速**：0.5〜2.0の範囲で調整可能（値が大きいほど速く話します）
- **音高**：-0.15〜0.15の範囲で調整可能（値が大きいほど高い声になります）
- **抑揚**：0.0〜2.0の範囲で調整可能（値が大きいほど抑揚が強くなります）

## Koeiromap

```bash
# APIキー
NEXT_PUBLIC_KOEIROMAP_KEY=
```

[Koeiromap](https://koemotion.rinna.co.jp)は、日本語向けの感情表現が豊かな音声合成エンジンです。現在はKoemotionという名称に変更されています。

### APIキー

Koeiromap APIを使用するためのAPIキーを設定します。APIキーは[Koemotion](https://koemotion.rinna.co.jp)から取得できます。

### プリセットと調整

- **プリセット**：「かわいい」「元気」「かっこいい」「渋い」のプリセットから選択できます
- **x軸**：-10〜10の範囲で声質を調整します
- **y軸**：-10〜10の範囲で声質を調整します

## Google Text-to-Speech

```bash
# 認証用のJSONファイルのパス
GOOGLE_APPLICATION_CREDENTIALS="./credentials.json"
# APIキー
GOOGLE_TTS_KEY=""
# 言語/モデル設定
NEXT_PUBLIC_GOOGLE_TTS_TYPE=
```

Google Cloud Text-to-Speechは多言語に対応した音声合成サービスです。

### 設定

- **言語選択**：使用する言語/音声モデルを設定します
- **認証**：APIキーまたは認証用のJSONファイル（credentials.json）が必要です

詳細な音声モデルは[Google Cloud公式ドキュメント](https://cloud.google.com/text-to-speech/docs/voices)を参照してください。

## Style-Bert-VITS2

```bash
# サーバーURL
STYLEBERTVITS2_SERVER_URL=""
# APIキー
STYLEBERTVITS2_API_KEY=""
# モデルID
NEXT_PUBLIC_STYLEBERTVITS2_MODEL_ID=0
# スタイル
NEXT_PUBLIC_STYLEBERTVITS2_STYLE=Neutral
# SDP/DP混合比
NEXT_PUBLIC_STYLEBERTVITS2_SDP_RATIO=0.2
# 話速
NEXT_PUBLIC_STYLEBERTVITS2_LENGTH=1.0
```

[Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2)は、スタイル制御が可能な高品質音声合成エンジンです。日本語、英語、中国語に対応しています。

### サーバーURL

Style-Bert-VITS2サーバーのURLを設定します。

### APIキー

RunPod用で起動した場合に必要な項目です。基本的には設定不要です。

### 音声パラメータ調整

- **モデルID**：使用するモデルのIDを指定します
- **スタイル**：音声のスタイルを指定します（例：Neutral）
- **SDP/DP混合比**：0.0〜1.0の範囲で調整可能
- **話速**：0.0〜2.0の範囲で調整可能

## AivisSpeech

```bash
# サーバーURL
AIVIS_SPEECH_SERVER_URL=http://localhost:10101
# 話者ID
NEXT_PUBLIC_AIVIS_SPEECH_SPEAKER=888753760
# 速度
NEXT_PUBLIC_AIVIS_SPEECH_SPEED=1.0
# ピッチ
NEXT_PUBLIC_AIVIS_SPEECH_PITCH=0.0
# テンポの緩急
NEXT_PUBLIC_AIVIS_SPEECH_TEMPO_DYNAMICS="1.0"
# スタイルの強さ
NEXT_PUBLIC_AIVIS_SPEECH_INTONATION_SCALE="1.0"
# 音声前の無音時間
NEXT_PUBLIC_AIVIS_SPEECH_PRE_PHONEME_LENGTH="0.1"
# 音声後の無音時間
NEXT_PUBLIC_AIVIS_SPEECH_POST_PHONEME_LENGTH="0.1"
```

[AivisSpeech](https://aivis-project.com/)は日本語音声合成エンジンです。

### サーバーURL

AivisSpeechサーバーのURLを設定します。ローカルでAivisSpeechを実行している場合の標準的なURLは `http://localhost:10101` です。

公開環境で `AIVIS_SPEECH_SERVER_URL` をサーバー側環境変数として設定する場合、このURLを使うTTS APIは `AITUBERKIT_SERVER_SECRET_ACCESS_MODE` の制御対象になります。公開デモでは `demo`、外部アプリや管理用途では `protected` を設定してください。

### 話者選択

AivisSpeechで利用可能な話者から選択します。「話者リストを更新」ボタンで最新の話者リストを取得できます。

同一マシンでAITuberKitとAivisSpeechを動かしている場合、既定の `disabled` モードのまま話者リストを更新できます。別ホストのAivisSpeechを利用する場合は、そのOriginを `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS` に追加してください。公開URLでは必要に応じて `protected` または `demo` を利用してください。

### 音声パラメータ調整

- **話速**：0.5〜2.0の範囲で調整可能（値が大きいほど速く話します）
- **話者選択**：利用可能な話者から選択します
- **話速**：0.5〜2.0の範囲で調整可能
- **ピッチ**：-0.15〜0.15の範囲で調整可能
- **テンポの緩急**：0.5〜2.0の範囲で調整可能
- **スタイルの強さ**：0.0〜2.0の範囲で調整可能（スタイルの影響を受けます）
- **音声前の無音時間**：0.0〜1.0の範囲で調整可能
- **音声後の無音時間**：0.0〜1.0の範囲で調整可能

## Aivis Cloud API

```bash
# APIキー
AIVIS_CLOUD_API_KEY=""
# モデルUUID
NEXT_PUBLIC_AIVIS_CLOUD_MODEL_UUID=""
# スタイルID
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_ID="0"
# スタイル名
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_NAME=""
# スタイル名を使用するかどうか（true/false）
NEXT_PUBLIC_AIVIS_CLOUD_USE_STYLE_NAME="false"
# 速度
NEXT_PUBLIC_AIVIS_CLOUD_SPEED="1.0"
# ピッチ
NEXT_PUBLIC_AIVIS_CLOUD_PITCH="0.0"
# テンポの緩急
NEXT_PUBLIC_AIVIS_CLOUD_TEMPO_DYNAMICS="1.0"
# 感情表現強さ
NEXT_PUBLIC_AIVIS_CLOUD_INTONATION_SCALE="1.0"
# 音声前の無音時間
NEXT_PUBLIC_AIVIS_CLOUD_PRE_PHONEME_LENGTH="0.1"
# 音声後の無音時間
NEXT_PUBLIC_AIVIS_CLOUD_POST_PHONEME_LENGTH="0.1"
```

[Aivis Cloud API](https://hub.aivis-project.com/cloud-api/)はAivisSpeechのクラウド版です。

### APIキー
Aivis Cloud APIを使用するためのAPIキーを設定します。 APIキーは[Aivis Cloud](https://hub.aivis-project.com/cloud-api/)から取得できます。

### モデルUUID
使用するモデルのUUIDを設定します。モデルは[AivisHub](https://hub.aivis-project.com/)に一覧があるので、そちらを参照してください。

### スタイルID / スタイル名
使用するスタイルのIDまたは名前を設定します。各モデルの詳細画面から確認できます。デフォルトは `0` または `ノーマル` です。

### 音声パラメータ調整
- **話速**：0.5〜2.0の範囲で調整可能（値が大きいほど速く話します）
- **ピッチ**：-0.15〜0.15の範囲で調整可能（値が大きいほど高い声になります）
- **テンポの緩急**：0.5〜2.0の範囲で調整可能
- **感情表現強さ**：0.0〜2.0の範囲で調整可能（スタイルの影響を受けます）
- **音声前の無音時間**：0.0〜1.0の範囲で調整可能
- **音声後の無音時間**：0.0〜1.0の範囲で調整可能

## GSVI TTS

```bash
# サーバーURL
GSVI_TTS_URL=http://127.0.0.1:5000/tts
# 旧クライアント公開設定（互換用）
NEXT_PUBLIC_GSVI_TTS_URL=""
# モデルID
NEXT_PUBLIC_GSVI_TTS_MODEL_ID=0
# バッチサイズ
NEXT_PUBLIC_GSVI_TTS_BATCH_SIZE=2
# 話速
NEXT_PUBLIC_GSVI_TTS_SPEECH_RATE=1.0
```

GSVI TTSはカスタマイズ可能な音声合成エンジンです。日本語、中国語（簡体字・繁体字）、英語、韓国語のUI言語で利用できます。それ以外の言語を選択した場合は、Google Text-to-Speechに自動で切り替わります。

### サーバーURL

GSVI TTSサーバーのURLを設定します。新規設定ではサーバー側の `GSVI_TTS_URL` を使用し、AITuberKitの `/api/tts-gsvi` 経由で音声を取得します。同一マシンのループバックURLは既定の `disabled` モードでも利用できます。`NEXT_PUBLIC_GSVI_TTS_URL` は旧設定との互換用です。

### 音声パラメータ調整

- **モデルID**：使用するモデルのIDを指定します
- **バッチサイズ**：推論速度に影響します（1〜100、大きいほど速いが、メモリ使用量も増加）
- **話速**：0.5〜2.0の範囲で調整可能

## ElevenLabs

```bash
# APIキー
ELEVENLABS_API_KEY=""
# ボイスID
ELEVENLABS_VOICE_ID=""
```

[ElevenLabs](https://elevenlabs.io/api)は多言語に対応した高品質音声合成サービスです。

### APIキー

ElevenLabs APIを使用するためのAPIキーを設定します。

### ボイスID

使用する音声のIDを設定します（[ElevenLabs API](https://api.elevenlabs.io/v1/voices)から確認できます）

## Cartesia

```bash
# APIキー
CARTESIA_API_KEY=""
# モデルID
NEXT_PUBLIC_CARTESIA_VOICE_ID=""
```

[Cartesia](https://cartesia.ai/)は高品質な音声合成サービスです。

### APIキー

Cartesia APIを使用するためのAPIキーを設定します。 APIキーは[Cartesia](https://cartesia.ai/)から取得できます。無料で利用可能です。

### モデルID
使用する音声のモデルIDを設定します。モデルは[こちら](https://docs.cartesia.ai/api-reference/voices/list)から確認できます。

## Waffle (Aniwaffle)（v2.82.0以降）

```bash
# APIキー
ANIWAFFLE_API_KEY=""
# ボイスID（空なら ANIWAFFLE_VOICE_ID、なければ内蔵ボイス「凪」）
NEXT_PUBLIC_ANIWAFFLE_VOICE_ID=""
# サーバー側のボイスID（設定画面のボイスIDが空のときに使用）
ANIWAFFLE_VOICE_ID=""
```

[Waffle](https://aniwaffle.com)は、Aniwaffleが提供する日本語に特化した感情豊かな音声合成APIです。

### APIキー

Waffle APIを使用するためのAPIキーを設定します。APIキーは[Aniwaffle](https://aniwaffle.com)から取得できます。設定画面で入力しない場合は、サーバー側の `ANIWAFFLE_API_KEY` を使用します。

### ボイスタイプ選択

APIキーを入力して「話者リストを更新」を押すと、そのAPIキーで利用できるボイスの一覧をWaffleから取得し、ドロップダウンから選択できます。APIキーが入力済みの場合は、設定画面を開いたときにも一覧を取得します。

### ボイスID

ボイスIDは直接入力することもできます。空欄の場合は、サーバー側の環境変数 `ANIWAFFLE_VOICE_ID`、それも未設定なら内蔵ボイス「凪」（`builtin_voice_062`）を使用します。

ほかのボイスを使う場合は、Aniwaffle の Studio でボイスを開き、「More actions › Copy ID」でIDをコピーしてください。詳しくは[Waffleのボイスに関するドキュメント](https://aniwaffle.com/docs/voices)を参照してください。

### 感情表現と音タグ

キャラクターの感情は、自動で声の演技に反映されます。`happy` / `angry` / `sad` / `surprised` はWaffleの感情タグとして送信され、`neutral` / `relaxed` はタグなしで読み上げます。

会話文に含まれる次の音タグは、そのままWaffleに渡します。これ以外の `[...]` や `<...>` 形式のタグは、送信前に取り除きます。

`[sighing]` `[gasping]` `[panting]` `[sniffing]` `[laughing]` `[groaning]` `[crying]` `[coughing]`

::: tip
サーバー側の `ANIWAFFLE_API_KEY` / `ANIWAFFLE_VOICE_ID` を使用するリクエストには、[サーバーサイド秘匿環境変数](/guide/ai/model-provider#サーバーサイド秘匿環境変数)のアクセス制御が適用されます。設定画面で自分のAPIキーを入力している場合は対象になりません。
:::

## OpenAI TTS

```bash
# APIキー
OPENAI_TTS_KEY=""
# ボイスタイプ
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# モデル
NEXT_PUBLIC_OPENAI_TTS_MODEL=tts-1
# 話速
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

OpenAIの提供する多言語音声合成サービスです。

### APIキー

OpenAI APIを使用するためのAPIキーを設定します。

### 音声パラメータ調整

- **ボイスタイプ**：alloy、echo、fable、onyx、nova、shimmerから選択可能
- **モデル**：tts-1（標準）またはtts-1-hd（高品質）またはgpt-4o-mini-ttsから選択可能
- **話速**：0.25〜4.0の範囲で調整可能

## Azure OpenAPI TTS

```bash
# APIキー
AZURE_TTS_KEY=""
# エンドポイント
AZURE_TTS_ENDPOINT=""
# ボイスタイプ
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# 話速
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

Microsoft Azureが提供する多言語音声合成サービスです。

### APIキー

Azure TTS APIキーを設定します。

### エンドポイント

Azure TTSのエンドポイントURLを設定します。

### 音声パラメータ調整

- **ボイスタイプ**：使用する音声タイプを選択します
- **話速**：0.25〜4.0の範囲で調整可能
