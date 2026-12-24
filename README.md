# eloquent-app-practice

## 概要
COACHTECH 教材 Tutorial 9-4「Eloquent ORM ハンズオン演習」で作成した成果物です。
`Post` モデルと `posts` テーブルを用い、投稿の一覧表示・新規作成・編集・更新・削除を行う基本的な CRUD アプリを実装しました。

## 使用技術
- PHP 8.5
- Laravel 10.x
- Eloquent ORM
- MySQL
- Docker / Laravel Sail

## 学んだこと
- **Eloquent モデルを使った CRUD 操作**：`Model::all()`、`create()`、`update()`、`delete()` などのメソッドを使い、SQL を直接書かずにデータベースを操作する流れを理解した。
- **`$fillable` を使ったマスアサインメント対策の必要性**：`$request->all()` をそのまま渡すと意図しないカラム（例：`is_admin`）まで書き換えられるリスクがあるため、モデル側の `$fillable`（ホワイトリスト）とコントローラー側のバリデーション（`$request->validate()`）で二重に防ぐ重要性を学んだ。
- **コントローラーのアクションの役割**：一覧表示（`index`）、作成画面（`create`）、保存（`store`）、編集画面（`edit`）、更新（`update`）、削除（一般的には `destroy`、今回の演習では `delete`）といった CRUD の各処理の責務整理を理解した。
- **ソフトデリート（論理削除）**：レコードを物理削除するのではなく `deleted_at` に日時を記録し、`SoftDeletes` トレイトで通常の取得結果から除外する仕組みを学んだ。

## 詰まったポイントと解決方法
- **`http://localhost` で 404 Not Found が表示された**
  - 原因：トップページ（`/`）のルートが未定義で、`/posts` 配下のルートのみ登録されていた。
  - 解決：`sail artisan route:list` で登録済みルートを確認し、`http://localhost/posts` にアクセスすることで解決。
- **`ERR_CONNECTION_REFUSED` や `ERR_INVALID_HTTP_RESPONSE` が発生した**
  - 原因：コンテナの停止状態や、ブラウザ側からのアクセス先との噛み合い切り分けができていなかった。
  - 解決：`docker ps` で起動状態とポートを確認し、`curl -i http://localhost` と `sail logs laravel.test` で「Laravel 自体から応答が返っているか」を切り分けて正常動作を確認した。

## 開発の工夫
- エラーが出た際にコードの見た目だけで判断せず、`route:list` → `docker ps` → `curl -i` → `sail logs` の順で層ごとに原因を切り分けるようにした。
- 作業終了時ややり直し時には `sail down` でコンテナを停止し、ポート競合を防ぐ運用を意識した。

## 動作確認
1. プロジェクトルートで Sail コンテナを起動する
   ```bash
   sail up -d
2. ブラウザで以下の URL にアクセスし、投稿の作成・編集・削除ができることを確認する

一覧ページ：http://localhost/posts

新規作成ページ：http://localhost/posts/create
※ / のルートは未定義のため、/posts へアクセスします。

3. 確認後、コンテナを停止する   
    sail down
    