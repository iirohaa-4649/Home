# 動画編集ホームページ（いろは）

GitHub Pagesで公開するためのファイル一式です。

## ファイル構成

- `index.html` … ページ本体
- `assets/ghost-idle.png` … トップのおばけの画像（index.htmlから読み込まれます）
- `README.md` … このファイル

## 公開手順（GitHub Pages）

1. GitHubにログインし、右上の「＋」→「New repository」でリポジトリを作成する（Publicを選ぶ）
2. 「uploading an existing file」を開き、このフォルダの中身をすべてアップロードして「Commit changes」
   ※ `assets` フォルダごとアップロードしてください。フォルダ構成が変わると画像が表示されません
3. リポジトリの「Settings」→ 左メニューの「Pages」を開く
4. 「Build and deployment」の Source で「Deploy from a branch」、Branch で「main / (root)」を選んで Save
5. 数分待つと `https://（ユーザー名）.github.io/（リポジトリ名）/` で公開されます

## 更新するとき

Museのページ（編集者用モード）で内容を直したら、「GitHub用ファイル一式」をダウンロードし直して、同じリポジトリに上書きアップロードしてください。
