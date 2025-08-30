# データベース設計書

## 1. ER図

```mermaid
erDiagram
    users ||--o{ posts : "投稿"
    users ||--o{ likes : "いいね"
    users ||--o{ comments : "コメント"
    users ||--o{ follows : "フォロー/フォロワー"
    posts ||--o{ timelines : "タイムライン"
    posts ||--o{ likes : "受ける"
    posts ||--o{ comments : "受ける"
    posts ||--o{ post_tags : "持つ"
    posts ||--o{ post_images : "持つ"
    tags ||--o{ post_tags : "付与される"

    users {
        bigint id PK
        string email UK
        string password
        string nickname
        text bio
        string avatar
        date birth_date
        enum gender
        timestamp created_at
        timestamp updated_at
        timestamp email_verified_at
    }

    posts {
        bigint id PK
        bigint user_id FK
        string title
        string category
        integer total_cost
        text description
        text recommend_point
        text notes
        enum status
        integer view_count
        timestamp published_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    timelines {
        bigint id PK
        bigint post_id FK
        time time
        text activity
        integer cost
        string location
        string link
        integer order
        timestamp created_at
        timestamp updated_at
    }

    likes {
        bigint id PK
        bigint user_id FK
        bigint post_id FK
        timestamp created_at
    }

    comments {
        bigint id PK
        bigint user_id FK
        bigint post_id FK
        text content
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    follows {
        bigint id PK
        bigint follower_id FK
        bigint followed_id FK
        timestamp created_at
    }

    tags {
        bigint id PK
        string name UK
        integer use_count
        timestamp created_at
    }

    post_tags {
        bigint post_id FK
        bigint tag_id FK
    }

    post_images {
        bigint id PK
        bigint post_id FK
        string url
        string caption
        integer order
        timestamp created_at
    }
```

## 2. テーブル定義詳細

### 2.1 users（ユーザー）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | ユーザーID |
| email | VARCHAR(255) | NO | - | UNIQUE | メールアドレス |
| password | VARCHAR(255) | NO | - | - | パスワード（ハッシュ化） |
| nickname | VARCHAR(50) | NO | - | INDEX | ニックネーム |
| bio | TEXT | YES | NULL | - | 自己紹介 |
| avatar | VARCHAR(255) | YES | NULL | - | アバター画像URL |
| birth_date | DATE | YES | NULL | - | 生年月日 |
| gender | ENUM('male','female','other','not_specified') | YES | 'not_specified' | - | 性別 |
| email_verified_at | TIMESTAMP | YES | NULL | - | メール認証日時 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 更新日時 |

### 2.2 posts（投稿）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | 投稿ID |
| user_id | BIGINT UNSIGNED | NO | - | INDEX, FK | ユーザーID |
| title | VARCHAR(100) | NO | - | INDEX | タイトル |
| category | VARCHAR(50) | NO | - | INDEX | カテゴリー |
| total_cost | INT UNSIGNED | NO | 0 | INDEX | 総費用（円） |
| description | TEXT | YES | NULL | FULLTEXT | 概要説明 |
| recommend_point | TEXT | YES | NULL | - | おすすめポイント |
| notes | TEXT | YES | NULL | - | 注意事項 |
| status | ENUM('draft','published','archived') | NO | 'draft' | INDEX | ステータス |
| view_count | INT UNSIGNED | NO | 0 | - | 閲覧数 |
| published_at | TIMESTAMP | YES | NULL | INDEX | 公開日時 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | INDEX | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 更新日時 |
| deleted_at | TIMESTAMP | YES | NULL | - | 削除日時（論理削除） |

### 2.3 timelines（タイムライン）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | タイムラインID |
| post_id | BIGINT UNSIGNED | NO | - | INDEX, FK | 投稿ID |
| time | TIME | NO | - | - | 時刻 |
| activity | TEXT | NO | - | - | 活動内容 |
| cost | INT UNSIGNED | YES | 0 | - | 費用（円） |
| location | VARCHAR(100) | YES | NULL | - | 場所 |
| link | VARCHAR(255) | YES | NULL | - | 外部リンク |
| order | INT | NO | 0 | INDEX | 表示順 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 更新日時 |

### 2.4 likes（いいね）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | いいねID |
| user_id | BIGINT UNSIGNED | NO | - | INDEX, FK | ユーザーID |
| post_id | BIGINT UNSIGNED | NO | - | INDEX, FK | 投稿ID |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |

**複合ユニークキー**: (user_id, post_id)

### 2.5 comments（コメント）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | コメントID |
| user_id | BIGINT UNSIGNED | NO | - | INDEX, FK | ユーザーID |
| post_id | BIGINT UNSIGNED | NO | - | INDEX, FK | 投稿ID |
| content | TEXT | NO | - | - | コメント内容 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | INDEX | 作成日時 |
| updated_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 更新日時 |
| deleted_at | TIMESTAMP | YES | NULL | - | 削除日時（論理削除） |

### 2.6 follows（フォロー）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | フォローID |
| follower_id | BIGINT UNSIGNED | NO | - | INDEX, FK | フォロワーユーザーID |
| followed_id | BIGINT UNSIGNED | NO | - | INDEX, FK | フォロー対象ユーザーID |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |

**複合ユニークキー**: (follower_id, followed_id)

### 2.7 tags（タグ）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | タグID |
| name | VARCHAR(50) | NO | - | UNIQUE | タグ名 |
| use_count | INT UNSIGNED | NO | 0 | INDEX | 使用回数 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |

### 2.8 post_tags（投稿タグ中間テーブル）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| post_id | BIGINT UNSIGNED | NO | - | INDEX, FK | 投稿ID |
| tag_id | BIGINT UNSIGNED | NO | - | INDEX, FK | タグID |

**複合プライマリキー**: (post_id, tag_id)

### 2.9 post_images（投稿画像）

| カラム名 | データ型 | NULL | デフォルト | インデックス | 説明 |
|----------|----------|------|------------|--------------|------|
| id | BIGINT UNSIGNED | NO | AUTO_INCREMENT | PRIMARY | 画像ID |
| post_id | BIGINT UNSIGNED | NO | - | INDEX, FK | 投稿ID |
| url | VARCHAR(255) | NO | - | - | 画像URL |
| caption | VARCHAR(255) | YES | NULL | - | キャプション |
| order | INT | NO | 0 | - | 表示順 |
| created_at | TIMESTAMP | NO | CURRENT_TIMESTAMP | - | 作成日時 |

## 3. インデックス設計

### 3.1 パフォーマンス向上のためのインデックス

#### posts テーブル
- `idx_posts_user_status`: (user_id, status) - ユーザーの投稿一覧取得用
- `idx_posts_category_status_published`: (category, status, published_at) - カテゴリー別一覧用
- `idx_posts_total_cost`: (total_cost) - 価格帯検索用
- `idx_posts_fulltext`: FULLTEXT(title, description) - 全文検索用

#### likes テーブル
- `idx_likes_post_count`: (post_id) - いいね数カウント用

#### comments テーブル
- `idx_comments_post_created`: (post_id, created_at) - 投稿別コメント一覧用

#### follows テーブル
- `idx_follows_follower`: (follower_id) - フォロー一覧用
- `idx_follows_followed`: (followed_id) - フォロワー一覧用

## 4. 制約とルール

### 4.1 外部キー制約

| テーブル | カラム | 参照先 | ON DELETE | ON UPDATE |
|----------|--------|--------|-----------|-----------|
| posts | user_id | users(id) | RESTRICT | CASCADE |
| timelines | post_id | posts(id) | CASCADE | CASCADE |
| likes | user_id | users(id) | CASCADE | CASCADE |
| likes | post_id | posts(id) | CASCADE | CASCADE |
| comments | user_id | users(id) | CASCADE | CASCADE |
| comments | post_id | posts(id) | CASCADE | CASCADE |
| follows | follower_id | users(id) | CASCADE | CASCADE |
| follows | followed_id | users(id) | CASCADE | CASCADE |
| post_tags | post_id | posts(id) | CASCADE | CASCADE |
| post_tags | tag_id | tags(id) | CASCADE | CASCADE |
| post_images | post_id | posts(id) | CASCADE | CASCADE |

### 4.2 チェック制約

- posts.total_cost >= 0
- timelines.cost >= 0
- posts.view_count >= 0
- tags.use_count >= 0

### 4.3 トリガー

#### 投稿公開時
- published_at を現在時刻に設定

#### いいね追加/削除時
- 投稿のいいね数を更新（非正規化カラムを追加する場合）

#### タグ使用時
- tags.use_count を更新

## 5. パーティショニング戦略

### 5.1 将来的な検討事項

大量データに対応するため、以下のパーティショニングを検討：

- posts テーブル：年月でレンジパーティション
- likes テーブル：post_id でハッシュパーティション
- comments テーブル：created_at で年月パーティション

## 6. バックアップとリカバリ

### 6.1 バックアップ戦略

- 日次：フルバックアップ
- 時間毎：差分バックアップ
- リアルタイム：バイナリログレプリケーション

### 6.2 リカバリ目標

- RPO（Recovery Point Objective）：1時間
- RTO（Recovery Time Objective）：4時間

## 7. セキュリティ考慮事項

### 7.1 暗号化

- パスワード：bcrypt でハッシュ化
- 個人情報：必要に応じて暗号化

### 7.2 アクセス制御

- アプリケーション用ユーザー：CRUD権限のみ
- 管理者用ユーザー：必要最小限の権限
- バックアップ用ユーザー：読み取り専用

## 8. マイグレーション計画

### 8.1 初期マイグレーション順序

1. users テーブル
2. posts テーブル
3. timelines テーブル
4. tags テーブル
5. post_tags テーブル
6. post_images テーブル
7. likes テーブル
8. comments テーブル
9. follows テーブル

### 8.2 データ移行時の考慮事項

- 外部キー制約は一時的に無効化
- バッチ処理で段階的に移行
- 移行後のデータ整合性チェック