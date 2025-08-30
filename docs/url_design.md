# URL設計書

## 1. 概要

本書は「コスパデイズ」のURL設計を定義したものです。RESTfulな設計を基本とし、直感的で分かりやすいURL構造を採用しています。

## 2. URL設計原則

### 2.1 基本方針
- RESTfulな設計を採用
- 意味が分かりやすいURLパス
- 階層構造を適切に表現
- 小文字とハイフンを使用（スネークケースは避ける）

### 2.2 HTTPメソッドの使い分け
- GET：リソースの取得、画面表示
- POST：リソースの作成、ログイン等の処理
- PUT/PATCH：リソースの更新
- DELETE：リソースの削除

## 3. URL体系

### 3.1 一般ユーザー向け（/）
一般公開されているページおよび認証後のユーザーページ

### 3.2 管理者向け（/admin）
管理者のみアクセス可能な管理画面

### 3.3 API（/api）
外部連携やAjax通信用のAPIエンドポイント

## 4. 認証レベル

| レベル | 説明 | 対象URL例 |
|--------|------|-----------|
| 公開 | 誰でもアクセス可能 | /, /posts, /users/{id} |
| 認証必須 | ログインユーザーのみ | /mypage, /posts/create |
| 投稿者のみ | リソースの作成者のみ | /posts/{id}/edit |
| 管理者のみ | 管理者権限が必要 | /admin/* |

## 5. 主要なURL一覧

### 5.1 公開ページ

| URL | 説明 |
|-----|------|
| / | トップページ |
| /posts | 投稿一覧 |
| /posts/{id} | 投稿詳細 |
| /search | 検索ページ |
| /users/{id} | ユーザープロフィール |
| /tags/{tag} | タグ別投稿一覧 |

### 5.2 認証関連

| URL | 説明 |
|-----|------|
| /register | 会員登録 |
| /login | ログイン |
| /logout | ログアウト |
| /password/reset | パスワードリセット |

### 5.3 マイページ関連

| URL | 説明 |
|-----|------|
| /mypage | マイページトップ |
| /mypage/drafts | 下書き一覧 |
| /mypage/bookmarks | ブックマーク一覧 |
| /profile/edit | プロフィール編集 |
| /settings | アカウント設定 |

### 5.4 投稿関連

| URL | 説明 |
|-----|------|
| /posts/create | 新規投稿 |
| /posts/{id}/edit | 投稿編集 |
| /posts/{id}/like | いいね |
| /posts/{id}/comments | コメント |

## 6. ルーティンググループ

### 6.1 認証不要グループ
```php
Route::group([], function () {
    // 公開ページのルート
});
```

### 6.2 認証必須グループ
```php
Route::middleware(['auth'])->group(function () {
    // ログインユーザー向けルート
});
```

### 6.3 管理者グループ
```php
Route::prefix('admin')->middleware(['auth:admin'])->group(function () {
    // 管理者向けルート
});
```

### 6.4 APIグループ
```php
Route::prefix('api')->middleware(['api'])->group(function () {
    // APIルート
});
```

## 7. 命名規則

### 7.1 ルート名
- リソース名.アクション形式を使用
- 例：posts.index, posts.show, posts.create

### 7.2 コントローラー
- リソース名Controller形式を使用
- 名前空間で役割を分離
- 例：PostController, Admin\PostController, Api\PostController

### 7.3 ビューファイル
- ディレクトリ構造でグループ化
- blade.php拡張子を使用
- 例：posts/index.blade.php, admin/posts/index.blade.php

## 8. パラメータ設計

### 8.1 パスパラメータ
- リソースの識別子として使用
- 例：/posts/{id}, /users/{id}

### 8.2 クエリパラメータ
- フィルタリングやページネーションに使用
- 例：/posts?category=outdoor&page=2

### 8.3 リクエストボディ
- POST, PUT, DELETEリクエストで使用
- JSON形式またはフォームデータ

## 9. エラーハンドリング

| ステータスコード | 説明 | リダイレクト先 |
|------------------|------|----------------|
| 401 | 未認証 | /login |
| 403 | アクセス権限なし | エラーページ |
| 404 | ページが見つからない | /404 |
| 419 | CSRFトークンエラー | 元のページ |
| 500 | サーバーエラー | /500 |

## 10. SEO対策

### 10.1 URL構造
- 意味のあるキーワードを含む
- 階層を深くしすぎない（3階層以内）
- 日本語URLは避ける

### 10.2 正規化
- trailing slashの統一（なし）
- wwwありなしの統一
- HTTPSへの統一

### 10.3 特殊ページ
- /sitemap.xml：サイトマップ
- /robots.txt：クローラー制御
- /feed：RSSフィード

## 11. バージョニング（API）

### 11.1 URL方式
```
/api/v1/posts
/api/v2/posts
```

### 11.2 ヘッダー方式（将来的に検討）
```
Accept: application/vnd.cospadays.v1+json
```

## 12. 注意事項

### 12.1 セキュリティ
- 機密情報をURLに含めない
- IDは推測困難な値を使用（UUID等を検討）
- rate limitingの実装

### 12.2 パフォーマンス
- 適切なキャッシュ設定
- 不要なリダイレクトを避ける
- CDNの活用を検討

### 12.3 保守性
- 一貫性のある命名規則
- ドキュメントの更新
- テストの充実