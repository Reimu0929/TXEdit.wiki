# 日本語入力と画面

実機に `dbus`、`fcitx5`、`fcitx5-mozc` を用意し、`txedit --setup` で日本語入力を選びます。TXEditは必要に応じてMozcを含む `TXEdit-Mozc` グループを設定します。

RGB565モードで起動すると、TXEditは同じセッションD-Bus上のFcitxを再利用し、動いていなければ自動起動します。D-Busは、TXEditがFcitxとキー入力、変換候補、確定文字をやり取りする通信路です。

- 半角／全角またはCtrl+Kで入力方式を切り替えます。画面右上は英数が `A`、Mozcが `あ` です。
- US配列の場合は起動時に `--us` を指定します。
- 実機でSDL KMSDRM経路が暗転する場合は `--drm-rgb565` を使います。
- 複数チャット対応版では、AIペインを開いた状態でも、変換候補は左の編集ペインで入力行を避けて表示されます。

変換とVT復帰の確認手順は [ビルドと検証](https://github.com/Reimu0929/TXEdit/blob/main/IMPLEMENTATION.md#実機の初期設定とmozcの確認) にあります。
