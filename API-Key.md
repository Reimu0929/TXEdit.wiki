# APIキーの設定と保存

先にAI有効版の `--config` または `--setup` で接続先とモデル名を設定します。以下は `api_key_env=TXEDIT_API_KEY` の例です。別の環境変数名を設定した場合は、例の `TXEDIT_API_KEY` をすべてその名前に置き換えてください。[設定ファイルの詳細](Settings)

## 現在の端末で使う

LOOXのBashで、まず次の1行だけを実行します。

```bash
read -rsp 'APIキー: ' TXEDIT_API_KEY
```

`APIキー:` が表示されたら、キー本体だけを貼り付けるか入力してEnterを押します。`-s` が付いているので入力中は画面に表示されません。引用符内の `APIキー: ` は画面に出る案内です。

同じ端末で以下を実行します。キーが空なら、その場で知らせます。

```bash
if [[ -n ${TXEDIT_API_KEY:-} ]]; then
    export TXEDIT_API_KEY
    "$HOME/.local/bin/txedit" --drm-rgb565
else
    echo 'APIキーが未入力です'
fi
```

SSHで起動する場合は、上の `--drm-rgb565` を `--terminal` に置き換えます。環境変数はそのシェルとそこから起動したプロセスに渡ります。別の端末に移る場合や、再起動後も使う場合は、次の保存方法を使います。

## 再起動後も使う

同じユーザーで使う端末に、権限 `600` のキーファイルを作ります。キーは平文で保存されるため、自分だけが管理できる端末で使ってください。物理コンソールで貼り付けが難しい場合は、同じユーザーでLOOXへSSH接続して保存まで済ませ、起動はLOOX本体の物理コンソールで行えます。

1. 上の `read` コマンドでキーを入力します。
2. 次を実行してキーを保存します。空の入力では既存のファイルを更新しません。

   ```bash
   if [[ -n ${TXEDIT_API_KEY:-} ]]; then
       (
           umask 077
           dir="${XDG_CONFIG_HOME:-$HOME/.config}/txedit"
           mkdir -p -- "$dir" || exit 1
           tmp=$(mktemp -- "$dir/.api-key.XXXXXX") || exit 1
           trap 'rm -f -- "$tmp"' EXIT
           printf '%s\n' "$TXEDIT_API_KEY" > "$tmp" &&
               mv -fT -- "$tmp" "$dir/api-key" &&
               echo 'APIキーを保存しました'
       )
   else
       echo 'APIキーが空なので保存しませんでした'
   fi
   ```

3. `~/.bashrc` に次を追加します。すでに `tx` 関数を登録している場合は置き換えます。

   ```bash
   tx() {
       local key_file="${XDG_CONFIG_HOME:-$HOME/.config}/txedit/api-key"
       local api_key=${TXEDIT_API_KEY:-}
       if [[ -z $api_key && -r $key_file ]]; then
           api_key=$(<"$key_file")
       fi
       if [[ ${1:-} != --terminal ]]; then
           set -- --drm-rgb565 "$@"
       fi
       TXEDIT_API_KEY="$api_key" "$HOME/.local/bin/txedit" "$@"
   }
   ```

4. `source ~/.bashrc` を実行し、物理コンソールでは `tx`、SSHでは `tx --terminal` で起動します。`tx` で新規文書または復旧文書を開き、`tx ~/memo.txt` でファイルを指定できます。キーファイルがなくても編集はできます。

キーファイルの場所は通常 `~/.config/txedit/api-key` です。この例では `tx` 関数がファイルを読み込みます。`~/.local/bin/txedit` を直接実行する場合は、環境変数を渡してください。

## 別のログインから保存を確認する

`source ~/.bashrc` で定義されるのは `tx` 関数です。APIキーは `tx` の実行時に読み込まれるため、別のログインで `TXEDIT_API_KEY` が空でも、保存済みのキーは使えます。同じユーザーでログインし、次のようにキー本体を表示せず確認できます。

```bash
key_file="${XDG_CONFIG_HOME:-$HOME/.config}/txedit/api-key"
if [[ -r "$key_file" && -s "$key_file" ]]; then
    echo '保存済み'
else
    echo 'キーファイルが空、または読み取れません'
fi
type -t tx
```

`保存済み` と `function` が出たら、`tx` で保存済みのキーを使えます。`function` が出ない場合は `~/.bashrc` の関数を確認し、`source ~/.bashrc` を実行します。

## キーを差し替える・確認する

発行元で新しいキーを用意し、`read` と保存手順をもう一度実行します。TXEditを起動し直すと新しいキーを使えます。`tx` は現在のシェルに入っているキーを優先するため、保存済みのキーを使うには `unset TXEDIT_API_KEY` を実行してから起動します。

- **入力できたか確認したい** — `[[ -n ${TXEDIT_API_KEY:-} ]] && echo 入力済み` で、現在のシェルの値を表示せず確認できます。
- **保存先と権限を確認したい** — `ls -l -- "${XDG_CONFIG_HOME:-$HOME/.config}/txedit/api-key"` を実行します。`-rw-------` が権限 `600` です。
- **HTTP 401／403が出る** — キーの有効期限、`api_key_env` と変数名の一致、接続先、モデルへのアクセス権を確認します。
- **キーをチャットやGitHubなどに貼った** — 発行元で無効化し、新しいキーに差し替えます。キーは `config.ini`、`~/.bashrc`、Issueやログに書かず、上記の入力手順で渡します。
