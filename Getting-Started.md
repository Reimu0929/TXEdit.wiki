# 初回起動とインストール

## インストールと更新

Dockerのある開発機では、`./tools/build-i386.sh AI=1 BUILD=build-i386-ai` で実機用バイナリを作れます。開発機から実機へ転送し、実機の `~/.local/bin/txedit` に配置します。更新する場合は、入れ替える前に実機で動いているTXEditを終了します。

開発機のリポジトリ直下で実行します。`user@debian-host` は実機のユーザー名とホスト名に置き換えます。

```sh
scp build-i386-ai/txedit user@debian-host:/tmp/txedit-ai
```

実機で実行します。

```sh
mkdir -p ~/.local/bin
install -m 755 /tmp/txedit-ai ~/.local/bin/txedit
```

更新後も設定や保存済みのAPIキーは引き継がれます。不足ライブラリの確認は [利用ガイド](https://github.com/Reimu0929/TXEdit/blob/main/USAGE.md#debian-12-i386にインストール) を参照してください。

## 物理コンソールから起動

LOOX本体の画面とキーボードでログインし、次を実行します。

```sh
~/.local/bin/txedit --setup
~/.local/bin/txedit --drm-rgb565
```

VGAモニターで本文を編集するには、2行目を `~/.local/bin/txedit --vga-editor` に替えます。DisplayLinkの画面を接続して会話を開き、F10を2回押すと、そちらにチャットを表示できます。対応版の起動オプションは `~/.local/bin/txedit --help` で確認できます。[AIチャットの画面切り替えとテンキー操作](AI-Chat)

AI有効版のセットアップでは `1` で日本語入力とAI、`2` で日本語入力のみ、`3` でAIのみを設定できます。復旧データがない状態でファイル名を省略すると、空の新規文書が開きます。新規文書の保存や作業フォルダーの変更は [文書の保存と作業フォルダー](Documents) を参照してください。

設定を後から変えるには [設定の変更と保存場所](Settings)、AIチャットの初回設定、チャットの作成・再開は [AIチャット](AI-Chat) を参照してください。

- `libcurl.so.4` が見つからなければ、Debian 12の `libcurl4` を追加します。
## SSHから起動

SSHで接続した端末では端末モードを使います。

```sh
~/.local/bin/txedit --terminal
```

`txedit --terminal` で `--drm-rgb565 requires a physical console` と出る場合は、`type -a txedit` でエイリアスや関数を確認します。上のように実行ファイルのパスを直接指定すると回避できます。`Run from the active physical console` が出た場合は、RGB565モードを物理コンソールで起動するか、SSHで端末モードを使います。

保存済みのAPIキーを使って起動する場合は [APIキーの設定と保存](API-Key) の `tx --terminal` を使います。
