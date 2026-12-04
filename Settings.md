# 設定の変更と保存場所

## 設定メニューから変更する

TXEditを終了し、対応版では端末から次の設定画面を開きます。上下キーで項目を選び、Enterで変更、F2で保存します。

```sh
~/.local/bin/txedit --config
```

AIの接続設定、フォント、編集ショートカット、IME、SysCtrlのVTを設定できます。AI欄はAI有効版で表示されます。保存済みチャットは会話ごとのモデルを使います。[AIチャットの保存と再開](AI-Chat)

初回セットアップを行う場合は、端末で次を実行します。

```sh
~/.local/bin/txedit --setup
```

| メニュー | 設定する内容 |
| --- | --- |
| `1` | 日本語入力とAIチャット |
| `2` | 日本語入力のみ。必要に応じてMozcの入力グループを作成・選択 |
| `3` | AIチャットのみ。接続先、モデル名、APIキー用の環境変数名を変更 |

AI有効版では3つの項目を選べます。AIを外してビルドした版では `2` のみ使えます。入力欄に既存値が表示されたら、Enterだけ押すとその値を引き継ぎます。AIを無効にする場合は、`3` を選んで有効化の質問に `n` と入力します。

AI設定の変更後はTXEditを起動し直します。日本語入力の切り替えやRGB565の起動方法は [日本語入力と画面](Japanese-Input) を参照してください。

## 設定ファイルを直接編集する

AIの設定ファイルは通常 `~/.config/txedit/config.ini` です。`XDG_CONFIG_HOME` を指定している場合は、そのディレクトリ内の `txedit/config.ini` が使われます。端末で実際の保存先を確認できます。

```sh
printf '%s\n' "${XDG_CONFIG_HOME:-$HOME/.config}/txedit/config.ini"
```

`--setup` でAI設定を一度保存しておくと、既存ファイルをそのまま編集できます。以下のURLとモデル名は例なので、利用するサービスが指定した値を入れてください。

```ini
[ai]
enabled=true
base_url=https://api.example.com/v1
model=your-model
api_key_env=TXEDIT_API_KEY
system_prompt=日本語で回答してください。
timeout=120
```

| 項目 | 意味 |
| --- | --- |
| `enabled` | AIチャットを使うなら `true`、無効にするなら `false` |
| `base_url` | APIのベースURL。TXEditが末尾に `/chat/completions` を付けます。APIキーを使う場合はHTTPSが必要です |
| `model` | 接続先が指定するモデルID |
| `api_key_env` | APIキーを渡す環境変数の**名前**。省略時は `TXEDIT_API_KEY` |
| `system_prompt` | チャット時に送る指示。省略可 |
| `timeout` | 通信のタイムアウト（秒）。省略時は120秒、上限は600秒 |

APIキー本体は環境変数で渡します。端末での入力と保存方法は [APIキーの設定と保存](API-Key) にあります。

## 設定と履歴の保存先

| 内容 | 既定の場所 |
| --- | --- |
| AIの接続設定、フォント、キー設定、入力設定 | `~/.config/txedit/config.ini` |
| 最近使ったファイルなどの作業状態 | `~/.local/state/txedit/state.ini` |
| 複数チャット対応版の会話履歴 | `~/.TXEdit/chat-*.json` |
| 旧版の会話履歴（取り込み元） | `~/.local/state/txedit/chat.json`、`chat-*.json` |
| 未保存文書の復旧データ | `~/.local/state/txedit/recovery` |

`XDG_STATE_HOME` を指定している場合は、そのディレクトリ内の `txedit/` が作業状態・復旧データ・旧版の会話履歴の参照先になります。複数チャット対応版の会話履歴の保存先は `~/.TXEdit` です。
