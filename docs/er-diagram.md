# 営業日報システム 要件定義書

## 1. システム概要

営業担当者が日々の訪問活動を報告し、上長がそれを確認・コメントするための営業日報管理システム。

- **バックエンド**: Ruby on Rails（APIモード）
- **フロントエンド**: React

---

## 2. ユーザーロール

| ロール | 説明 |
|--------|------|
| 営業担当者（sales） | 日報の作成・編集・提出を行う |
| 上長（manager） | 日報の閲覧・コメントを行う |

---

## 3. 機能一覧

### 3.1 認証・ユーザー管理

| No | 機能 | 説明 |
|----|------|------|
| F-01 | ログイン | メールアドレスとパスワードで認証 |
| F-02 | ログアウト | セッションを破棄 |
| F-03 | ロール制御 | ロールに応じた画面・操作の制御 |

### 3.2 日報管理

| No | 機能 | 説明 |
|----|------|------|
| F-10 | 日報作成 | 営業担当者が日付を指定して日報を新規作成する |
| F-11 | 訪問記録の追加 | 1つの日報に対して訪問先（顧客）と訪問内容を複数行追加できる |
| F-12 | 訪問記録の編集・削除 | 追加済みの訪問記録を修正・削除できる |
| F-13 | Problem記入 | 今の課題・相談事項を自由記述で記入する |
| F-14 | Plan記入 | 明日やること（予定）を自由記述で記入する |
| F-15 | 日報の提出 | 下書き状態の日報を提出済みに変更する |
| F-16 | 日報一覧 | 日付・担当者で検索し、日報を一覧表示する |
| F-17 | 日報詳細 | 日報の訪問記録・Problem・Plan・コメントを表示する |

### 3.3 コメント機能

| No | 機能 | 説明 |
|----|------|------|
| F-20 | コメント投稿 | 上長が提出済みの日報に対してコメントを投稿する |
| F-21 | コメント一覧 | 日報に紐づくコメントを時系列で表示する |

### 3.4 マスタ管理

| No | 機能 | 説明 |
|----|------|------|
| F-30 | 顧客マスタ一覧 | 顧客の一覧を表示する |
| F-31 | 顧客マスタ登録 | 新規顧客を登録する |
| F-32 | 顧客マスタ編集 | 既存顧客の情報を編集する |
| F-33 | 顧客マスタ削除 | 顧客を削除（論理削除）する |
| F-40 | ユーザー一覧 | 営業担当者・上長の一覧を表示する |
| F-41 | ユーザー登録 | 新規ユーザーを登録する |
| F-42 | ユーザー編集 | 既存ユーザーの情報を編集する |

---

## 4. 画面一覧

| No | 画面名 | 対象ロール | 概要 |
|----|--------|-----------|------|
| S-01 | ログイン画面 | 全員 | メール・パスワード入力 |
| S-02 | 日報一覧画面 | 全員 | 日付・担当者で検索、一覧表示 |
| S-03 | 日報作成・編集画面 | 営業 | 訪問記録・Problem・Planの入力フォーム |
| S-04 | 日報詳細画面 | 全員 | 日報の閲覧、コメント投稿 |
| S-05 | 顧客マスタ管理画面 | 上長 | 顧客の一覧・登録・編集 |
| S-06 | ユーザー管理画面 | 上長 | ユーザーの一覧・登録・編集 |

---

## 5. ビジネスルール

| No | ルール |
|----|--------|
| BR-01 | 1人の営業担当者につき、同じ日付の日報は1件のみ作成可能 |
| BR-02 | 1件の日報に対して訪問記録は複数登録可能（上限なし） |
| BR-03 | 日報のステータスは「下書き（draft）」→「提出済み（submitted）」の順に遷移する |
| BR-04 | 下書き状態の日報は作成者のみ編集可能 |
| BR-05 | コメントは提出済みの日報に対してのみ投稿可能 |

---

## 6. ER図

```mermaid
erDiagram
    users ||--o{ daily_reports : "作成する"
    users ||--o{ comments : "投稿する"
    daily_reports ||--o{ visit_records : "含む"
    daily_reports ||--o{ comments : "付く"
    customers ||--o{ visit_records : "訪問される"

    users {
        bigint id PK
        string name "氏名"
        string email "メールアドレス(UK)"
        string password_digest "パスワード"
        string role "ロール(sales/manager)"
        string department "部署"
        datetime created_at
        datetime updated_at
    }

    customers {
        bigint id PK
        string name "顧客名"
        string address "住所"
        string phone "電話番号"
        string email "メールアドレス"
        string contact_person "担当者名"
        text note "備考"
        datetime created_at
        datetime updated_at
    }

    daily_reports {
        bigint id PK
        bigint user_id FK "作成者(営業担当者)"
        date report_date "報告日"
        text problem "課題・相談(Problem)"
        text plan "明日やること(Plan)"
        string status "ステータス(draft/submitted)"
        datetime created_at
        datetime updated_at
    }

    visit_records {
        bigint id PK
        bigint daily_report_id FK "日報"
        bigint customer_id FK "訪問先顧客"
        text content "訪問内容"
        time visit_time "訪問時刻"
        datetime created_at
        datetime updated_at
    }

    comments {
        bigint id PK
        bigint daily_report_id FK "対象日報"
        bigint user_id FK "投稿者(上長)"
        text body "コメント内容"
        datetime created_at
        datetime updated_at
    }
```

---

## 7. テーブル定義

### 7.1 users（ユーザー / 営業マスタ）

| カラム | 型 | 制約 | 説明 |
|--------|----|------|------|
| id | bigint | PK | 主キー |
| name | string | NOT NULL | 氏名 |
| email | string | NOT NULL, UNIQUE | メールアドレス |
| password_digest | string | NOT NULL | パスワード（bcryptハッシュ） |
| role | string | NOT NULL | ロール（sales / manager） |
| department | string | | 部署 |
| created_at | datetime | NOT NULL | 作成日時 |
| updated_at | datetime | NOT NULL | 更新日時 |

### 7.2 customers（顧客マスタ）

| カラム | 型 | 制約 | 説明 |
|--------|----|------|------|
| id | bigint | PK | 主キー |
| name | string | NOT NULL | 顧客名 |
| address | string | | 住所 |
| phone | string | | 電話番号 |
| email | string | | メールアドレス |
| contact_person | string | | 担当者名 |
| note | text | | 備考 |
| created_at | datetime | NOT NULL | 作成日時 |
| updated_at | datetime | NOT NULL | 更新日時 |

### 7.3 daily_reports（日報）

| カラム | 型 | 制約 | 説明 |
|--------|----|------|------|
| id | bigint | PK | 主キー |
| user_id | bigint | FK, NOT NULL | 作成者（usersへの外部キー） |
| report_date | date | NOT NULL | 報告日 |
| problem | text | | 課題・相談（Problem） |
| plan | text | | 明日やること（Plan） |
| status | string | NOT NULL, DEFAULT 'draft' | ステータス（draft / submitted） |
| created_at | datetime | NOT NULL | 作成日時 |
| updated_at | datetime | NOT NULL | 更新日時 |

- ユニーク制約: `(user_id, report_date)`

### 7.4 visit_records（訪問記録）

| カラム | 型 | 制約 | 説明 |
|--------|----|------|------|
| id | bigint | PK | 主キー |
| daily_report_id | bigint | FK, NOT NULL | 日報（daily_reportsへの外部キー） |
| customer_id | bigint | FK, NOT NULL | 訪問先顧客（customersへの外部キー） |
| content | text | NOT NULL | 訪問内容 |
| visit_time | time | | 訪問時刻 |
| created_at | datetime | NOT NULL | 作成日時 |
| updated_at | datetime | NOT NULL | 更新日時 |

### 7.5 comments（コメント）

| カラム | 型 | 制約 | 説明 |
|--------|----|------|------|
| id | bigint | PK | 主キー |
| daily_report_id | bigint | FK, NOT NULL | 対象日報（daily_reportsへの外部キー） |
| user_id | bigint | FK, NOT NULL | 投稿者（usersへの外部キー） |
| body | text | NOT NULL | コメント内容 |
| created_at | datetime | NOT NULL | 作成日時 |
| updated_at | datetime | NOT NULL | 更新日時 |

---

## 8. 主要なリレーション

| 関係 | カーディナリティ | 説明 |
|------|-----------------|------|
| users → daily_reports | 1 : N | 営業担当者が日報を作成する |
| daily_reports → visit_records | 1 : N | 1つの日報に複数の訪問記録が含まれる |
| customers → visit_records | 1 : N | 顧客が訪問記録から参照される |
| daily_reports → comments | 1 : N | 1つの日報に複数のコメントが付く |
| users → comments | 1 : N | 上長がコメントを投稿する |
