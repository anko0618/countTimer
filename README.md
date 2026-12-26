# 2027 COUNTDOWN — NEXT / CHAPTER

GitHub Pagesで公開できる、2027年カウントダウンサイトです。

## 入っている機能
- 2027年1月1日までのリアルタイムカウントダウン
- 2027年の経過率
- 次のクリスマスまでの日数
- 日時を自由に指定するカスタムカウントダウン
- 日本時間のデジタル時計
- ストップウォッチ
- 全画面表示・共有ボタン
- Giscusによるコメント欄（初期設定が必要）

## GitHub Pagesで公開する
1. GitHubで新しい **Public** リポジトリを作成（例: `2027-countdown`）。
2. このZIPを解凍し、中の `index.html` と `README.md` をリポジトリ直下にアップロード。
3. リポジトリの **Settings → Pages** を開く。
4. **Deploy from a branch** を選び、Branchを `main`、フォルダを `/(root)` にしてSave。
5. 数分待つと `https://ユーザー名.github.io/2027-countdown/` で公開されます。

## コメント機能（Giscus）を有効にする
GitHub Pagesは静的サイトなので、HTMLだけでは投稿内容をサーバーに保存できません。Giscusを使うとGitHub Discussionsをコメント保存先にできます。

1. リポジトリをPublicにする。
2. リポジトリの **Settings → General → Features → Discussions** を有効にする。
3. GitHubでGiscusアプリを開き、対象リポジトリへのアクセスを許可する: https://github.com/apps/giscus
4. Giscus設定ページを開く: https://giscus.app/ja
5. リポジトリ名を入力し、Discussion Categoryは `Announcements` などを選ぶ。
6. 表示された埋め込みコードから `data-repo`、`data-repo-id`、`data-category`、`data-category-id` などの値をコピー。
7. `index.html` の一番下にある `GISCUS SETUP` コメント部分を見つけ、コメントアウトを外して、値を自分のものに置き換える。
   - `<!-- GISCUS SETUP: ...` から最後の `-->` までが対象です。
   - `<script ...></script>` をコメントの外に置いてください。
8. 保存してGitHubへアップロード。ページを再読み込みするとコメント欄が表示されます。

## メモ
- コメントの投稿にはGitHubアカウントでの認証が必要です。
- GiscusはGitHub Discussionsにコメントを保存します。コメントを使うにはPublicリポジトリが必要です。
- `data-mapping="pathname"` はページURLごとにコメントを分けます。
- サイト内の時計・カウントダウンは閲覧者の端末で動きます。日本時間（JST）を基準にしています。
