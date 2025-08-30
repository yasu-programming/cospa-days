# 機能仕様書

## 1. 画面一覧

### 1.1 公開画面
| 画面名 | URL | 説明 |
|--------|-----|------|
| トップページ | / | サービス紹介、人気投稿表示 |
| 投稿一覧 | /posts | 休日プランの一覧表示 |
| 投稿詳細 | /posts/{id} | 休日プランの詳細表示 |
| ユーザープロフィール | /users/{id} | ユーザー情報と投稿一覧 |
| 検索結果 | /search | 検索・フィルタリング結果 |

### 1.2 認証必須画面
| 画面名 | URL | 説明 |
|--------|-----|------|
| マイページ | /mypage | 自分の投稿、フォロー情報 |
| 投稿作成 | /posts/create | 新規投稿フォーム |
| 投稿編集 | /posts/{id}/edit | 投稿編集フォーム |
| プロフィール編集 | /profile/edit | プロフィール情報編集 |
| 設定 | /settings | アカウント設定 |

### 1.3 認証画面
| 画面名 | URL | 説明 |
|--------|-----|------|
| ログイン | /login | ログインフォーム |
| 新規登録 | /register | ユーザー登録フォーム |
| パスワードリセット | /password/reset | パスワードリセット |

## 2. 機能詳細

### 2.1 ユーザー登録機能

#### 入力項目
- メールアドレス（必須、一意）
- パスワード（必須、8文字以上）
- パスワード確認（必須）
- ニックネーム（必須、20文字以内）
- 生年月日（任意）
- 性別（任意）

#### バリデーション
- メールアドレス：形式チェック、重複チェック
- パスワード：最小文字数、英数字混在推奨
- ニックネーム：文字数制限、禁止ワードチェック

#### 処理フロー
1. フォーム入力
2. バリデーション
3. メール認証送信
4. アカウント作成
5. 自動ログイン

### 2.2 投稿作成機能

#### 入力項目

**基本情報（必須）**
- タイトル（100文字以内）
- カテゴリー（選択式）
  - グルメ
  - エンタメ
  - スポーツ
  - アウトドア
  - インドア
  - ショッピング
  - 学習
  - その他
- 総費用（数値入力）

**タイムライン（必須1件以上）**
- 時刻（時間選択）
- 活動内容（500文字以内）
- 費用（数値入力）
- 場所（100文字以内）
- 外部リンク（URL、任意）

**詳細情報（任意）**
- 概要説明（1000文字以内）
- おすすめポイント（500文字以内）
- 注意事項（500文字以内）
- タグ（最大10個）
- 画像（最大5枚、各5MB以内）

#### 処理フロー
1. フォーム入力
2. プレビュー確認
3. バリデーション
4. 画像アップロード
5. データベース保存
6. SNS連携（任意）

### 2.3 検索機能

#### 検索条件
- フリーワード検索
- カテゴリー（複数選択可）
- 価格帯
  - 0円
  - 1-1,000円
  - 1,001-3,000円
  - 3,001-5,000円
  - 5,001-10,000円
  - 10,001円以上
- 所要時間
  - 1時間以内
  - 半日（4時間）
  - 1日
  - 2日以上
- 地域（都道府県）
- 投稿者の年齢層
- 投稿者の性別
- 投稿日（期間指定）

#### ソート条件
- 新着順
- 人気順（いいね数）
- コスパ順（満足度/費用）
- 価格順（安い/高い）

### 2.4 いいね機能

#### 仕様
- ログインユーザーのみ利用可能
- 1投稿につき1回のみ
- いいね取り消し可能
- いいね数をリアルタイム表示

### 2.5 コメント機能

#### 仕様
- ログインユーザーのみ投稿可能
- 500文字以内
- 編集・削除可能（投稿者のみ）
- 通報機能あり

### 2.6 フォロー機能

#### 仕様
- ユーザー間のフォロー関係
- フォロー/フォロワー一覧表示
- フォロー中ユーザーの投稿をタイムライン表示
- フォロー通知

## 3. データベース設計

### 3.1 テーブル一覧

#### users（ユーザー）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | ユーザーID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | メールアドレス |
| password | VARCHAR(255) | NOT NULL | パスワード（ハッシュ） |
| nickname | VARCHAR(50) | NOT NULL | ニックネーム |
| bio | TEXT | NULL | 自己紹介 |
| avatar | VARCHAR(255) | NULL | アバター画像URL |
| birth_date | DATE | NULL | 生年月日 |
| gender | ENUM | NULL | 性別 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

#### posts（投稿）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 投稿ID |
| user_id | BIGINT | FK, NOT NULL | ユーザーID |
| title | VARCHAR(100) | NOT NULL | タイトル |
| category | VARCHAR(50) | NOT NULL | カテゴリー |
| total_cost | INT | NOT NULL | 総費用 |
| description | TEXT | NULL | 概要説明 |
| recommend_point | TEXT | NULL | おすすめポイント |
| notes | TEXT | NULL | 注意事項 |
| status | ENUM | NOT NULL | ステータス（下書き/公開） |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

#### timelines（タイムライン）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | タイムラインID |
| post_id | BIGINT | FK, NOT NULL | 投稿ID |
| time | TIME | NOT NULL | 時刻 |
| activity | TEXT | NOT NULL | 活動内容 |
| cost | INT | NULL | 費用 |
| location | VARCHAR(100) | NULL | 場所 |
| link | VARCHAR(255) | NULL | 外部リンク |
| order | INT | NOT NULL | 表示順 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

#### likes（いいね）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | いいねID |
| user_id | BIGINT | FK, NOT NULL | ユーザーID |
| post_id | BIGINT | FK, NOT NULL | 投稿ID |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

#### comments（コメント）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | コメントID |
| user_id | BIGINT | FK, NOT NULL | ユーザーID |
| post_id | BIGINT | FK, NOT NULL | 投稿ID |
| content | TEXT | NOT NULL | コメント内容 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

#### follows（フォロー）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | フォローID |
| follower_id | BIGINT | FK, NOT NULL | フォロワーユーザーID |
| followed_id | BIGINT | FK, NOT NULL | フォロー対象ユーザーID |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

#### tags（タグ）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | タグID |
| name | VARCHAR(50) | UNIQUE, NOT NULL | タグ名 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

#### post_tags（投稿タグ中間テーブル）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| post_id | BIGINT | FK, NOT NULL | 投稿ID |
| tag_id | BIGINT | FK, NOT NULL | タグID |

#### post_images（投稿画像）
| カラム名 | 型 | 制約 | 説明 |
|----------|-----|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 画像ID |
| post_id | BIGINT | FK, NOT NULL | 投稿ID |
| url | VARCHAR(255) | NOT NULL | 画像URL |
| order | INT | NOT NULL | 表示順 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

## 4. API仕様

### 4.1 認証API

#### POST /api/register
ユーザー登録

**リクエスト**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "password_confirmation": "password123",
  "nickname": "ユーザー名"
}
```

**レスポンス**
```json
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "nickname": "ユーザー名"
  },
  "token": "..."
}
```

#### POST /api/login
ログイン

**リクエスト**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**レスポンス**
```json
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "nickname": "ユーザー名"
  },
  "token": "..."
}
```

### 4.2 投稿API

#### GET /api/posts
投稿一覧取得

**パラメータ**
- page: ページ番号
- per_page: 1ページあたりの件数
- category: カテゴリー
- min_cost: 最小費用
- max_cost: 最大費用
- keyword: キーワード

**レスポンス**
```json
{
  "data": [
    {
      "id": 1,
      "title": "東京日帰り散歩",
      "category": "アウトドア",
      "total_cost": 3000,
      "user": {
        "id": 1,
        "nickname": "ユーザー名"
      },
      "likes_count": 10,
      "comments_count": 5
    }
  ],
  "meta": {
    "current_page": 1,
    "last_page": 10,
    "per_page": 20,
    "total": 200
  }
}
```

#### POST /api/posts
投稿作成

**リクエスト**
```json
{
  "title": "東京日帰り散歩",
  "category": "アウトドア",
  "total_cost": 3000,
  "description": "東京都内を散歩しました",
  "timelines": [
    {
      "time": "10:00",
      "activity": "東京駅集合",
      "cost": 0,
      "location": "東京駅"
    }
  ],
  "tags": ["東京", "散歩", "日帰り"]
}
```

## 5. エラー処理

### 5.1 エラーコード一覧

| コード | 説明 | 対処法 |
|--------|------|--------|
| 400 | 不正なリクエスト | 入力内容を確認 |
| 401 | 認証エラー | ログインが必要 |
| 403 | アクセス権限なし | 権限を確認 |
| 404 | リソースが見つからない | URLを確認 |
| 422 | バリデーションエラー | 入力内容を修正 |
| 500 | サーバーエラー | 時間を置いて再試行 |

### 5.2 バリデーションメッセージ

| 項目 | メッセージ |
|------|-----------|
| 必須項目未入力 | この項目は必須です |
| 文字数超過 | {max}文字以内で入力してください |
| メール形式エラー | 正しいメールアドレスを入力してください |
| パスワード不一致 | パスワードが一致しません |
| 重複エラー | このメールアドレスは既に登録されています |