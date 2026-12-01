# 初回起動とインストール

Dockerのある開発機では、`./tools/build-i386.sh AI=1 BUILD=build-i386-ai` で実機用バイナリを作れます。実機の `~/.local/bin/txedit` に配置して起動します。転送と不足ライブラリの確認方法は [利用ガイド](https://github.com/Reimu0929/TXEdit/blob/main/USAGE.md#debian-12-i386にインストール) にあります。

LOOX本体の画面とキーボードでログインし、次を実行します。

```sh
~/.local/bin/txedit --setup
~/.local/bin/txedit --drm-rgb565
```

AI有効版のセットアップでは `1` で日本語入力とAI、`2` で日本語入力のみ、`3` でAIのみを設定できます。復旧データがない状態でファイル名を省略すると、空の新規文書が開きます。Ctrl+Sでファイル名を指定して保存します。

設定を後から変えるには [設定の変更と保存場所](Settings)、AIを使うには [APIキーの設定と保存](API-Key) を参照してください。

- `libcurl.so.4` が見つからなければ、Debian 12の `libcurl4` を追加します。
- SSHから試す場合は `--terminal` を使います。RGB565表示はアクティブな物理コンソールで起動します。
