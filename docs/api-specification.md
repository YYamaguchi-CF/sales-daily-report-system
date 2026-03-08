# 営業日報システム API仕様書

## 共通仕様

### ベースURL

```
/api
```

### 認証方式

- JWT（JSON Web Token）によるBearer認証
- ログインAPI以外の全エンドポイントで認証必須

```
Authorization: Bearer <token>
```

### リクエスト形式

- Content-Type: `application/json`

### レスポンス形式

- Content-Type: `application/json`

### 共通レスポンスコード

| コード | 説明 |
|--------|------|
| 200 | 成功 |
| 201 | 作成成功 |
| 204 | 削除成功（レスポンスボディなし） |
| 400 | リクエスト不正（バリデーションエラー） |
| 401 | 認証エラー（トークン無効・期限切れ） |
| 403 | 権限エラー（ロール不足） |
| 404 | リソースが見つからない |
| 422 | バリデーションエラー |

### 共通エラーレスポンス

```json
{
  "error": {
    "code": "validation_error",
    "message": "バリデーションエラーが発生しました",
    "details": [
      { "field": "email", "message": "メールアドレスを入力してください" }
    ]
  }
}
```

### ページネーション

一覧取得APIはページネーションパラメータを受け付ける。

| パラメータ | 型 | デフォルト | 説明 |
|-----------|------|----------|------|
| page | integer | 1 | ページ番号 |
| per_page | integer | 20 | 1ページあたりの件数（最大100） |

ページネーション付きレスポンス:

```json
{
  "data": [],
  "meta": {
    "current_page": 1,
    "total_pages": 5,
    "total_count": 98,
    "per_page": 20
  }
}
```

---

## 1. 認証API

### 1.1 ログイン

ユーザー認証を行い、JWTトークンを返却する。

| 項目 | 内容 |
|------|------|
| メソッド | POST |
| パス | `/api/auth/login` |
| 認証 | 不要 |
| 対応画面 | S-01 |

**リクエスト**

```json
{
  "email": "yamada@example.com",
  "password": "password123"
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| email | string | ○ | メールアドレス |
| password | string | ○ | パスワード |

**レスポンス（200 OK）**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "name": "山田太郎",
    "email": "yamada@example.com",
    "role": "sales",
    "department": "東京営業部"
  }
}
```

**エラーレスポンス（401 Unauthorized）**

```json
{
  "error": {
    "code": "authentication_failed",
    "message": "メールアドレスまたはパスワードが正しくありません"
  }
}
```

---

### 1.2 ログアウト

セッションを無効化する。

| 項目 | 内容 |
|------|------|
| メソッド | DELETE |
| パス | `/api/auth/logout` |
| 認証 | 必要 |
| 対応画面 | 共通ヘッダー |

**レスポンス（200 OK）**

```json
{
  "message": "ログアウトしました"
}
```

---

### 1.3 現在のユーザー情報取得

ログイン中のユーザー情報を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/auth/me` |
| 認証 | 必要 |
| 対応画面 | 共通ヘッダー |

**レスポンス（200 OK）**

```json
{
  "user": {
    "id": 1,
    "name": "山田太郎",
    "email": "yamada@example.com",
    "role": "sales",
    "department": "東京営業部"
  }
}
```

---

## 2. 日報API

### 2.1 日報一覧取得

検索条件に合致する日報の一覧を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/daily_reports` |
| 認証 | 必要 |
| 権限 | 全ロール（営業は自分の日報のみ） |
| 対応画面 | S-02 |

**クエリパラメータ**

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| date_from | string (date) | - | 報告日の開始日（YYYY-MM-DD） |
| date_to | string (date) | - | 報告日の終了日（YYYY-MM-DD） |
| user_id | integer | - | 担当者ID（上長のみ指定可） |
| status | string | - | ステータス（draft / submitted） |
| page | integer | - | ページ番号 |
| per_page | integer | - | 1ページあたりの件数 |

**レスポンス（200 OK）**

```json
{
  "data": [
    {
      "id": 1,
      "report_date": "2026-02-08",
      "status": "submitted",
      "user": {
        "id": 1,
        "name": "山田太郎"
      },
      "visit_count": 3,
      "created_at": "2026-02-08T09:00:00+09:00",
      "updated_at": "2026-02-08T17:30:00+09:00"
    }
  ],
  "meta": {
    "current_page": 1,
    "total_pages": 5,
    "total_count": 98,
    "per_page": 20
  }
}
```

---

### 2.2 日報詳細取得

指定した日報の詳細（訪問記録・コメント含む）を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/daily_reports/:id` |
| 認証 | 必要 |
| 権限 | 全ロール（営業は自分の日報のみ） |
| 対応画面 | S-04 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | 日報ID |

**レスポンス（200 OK）**

```json
{
  "data": {
    "id": 1,
    "report_date": "2026-02-08",
    "status": "submitted",
    "problem": "競合他社の値引き攻勢が激しく、契約更新が難航している。",
    "plan": "ABC社に追加提案書を持参。XYZ社の契約書を準備する。",
    "user": {
      "id": 1,
      "name": "山田太郎",
      "department": "東京営業部"
    },
    "visit_records": [
      {
        "id": 1,
        "customer": {
          "id": 10,
          "name": "株式会社ABC"
        },
        "visit_time": "10:00",
        "content": "新規提案の打ち合わせ。先方の課題をヒアリングし、提案書を提示した。"
      },
      {
        "id": 2,
        "customer": {
          "id": 20,
          "name": "株式会社XYZ"
        },
        "visit_time": "14:00",
        "content": "契約更新の確認。来月末の更新に向けた条件を協議した。"
      }
    ],
    "comments": [
      {
        "id": 1,
        "body": "ABC社の件、値引きではなく付加価値で勝負しましょう。",
        "user": {
          "id": 3,
          "name": "鈴木部長"
        },
        "created_at": "2026-02-08T18:30:00+09:00"
      }
    ],
    "created_at": "2026-02-08T09:00:00+09:00",
    "updated_at": "2026-02-08T17:30:00+09:00"
  }
}
```

---

### 2.3 日報新規作成

日報を新規作成する。訪問記録も同時に登録する。

| 項目 | 内容 |
|------|------|
| メソッド | POST |
| パス | `/api/daily_reports` |
| 認証 | 必要 |
| 権限 | 営業のみ |
| 対応画面 | S-03 |

**リクエスト**

```json
{
  "daily_report": {
    "report_date": "2026-02-08",
    "problem": "競合他社の値引き攻勢が激しい。",
    "plan": "ABC社に追加提案書を持参する。",
    "status": "draft",
    "visit_records_attributes": [
      {
        "customer_id": 10,
        "visit_time": "10:00",
        "content": "新規提案の打ち合わせ"
      },
      {
        "customer_id": 20,
        "visit_time": "14:00",
        "content": "契約更新の確認"
      }
    ]
  }
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| daily_report.report_date | string (date) | ○ | 報告日（YYYY-MM-DD） |
| daily_report.problem | string | - | 課題・相談（Problem） |
| daily_report.plan | string | - | 明日やること（Plan） |
| daily_report.status | string | ○ | ステータス（draft / submitted） |
| daily_report.visit_records_attributes | array | - | 訪問記録の配列 |
| daily_report.visit_records_attributes[].customer_id | integer | ○ | 顧客ID |
| daily_report.visit_records_attributes[].visit_time | string (time) | - | 訪問時刻（HH:MM） |
| daily_report.visit_records_attributes[].content | string | ○ | 訪問内容 |

**レスポンス（201 Created）**

```json
{
  "data": {
    "id": 1,
    "report_date": "2026-02-08",
    "status": "draft",
    "problem": "競合他社の値引き攻勢が激しい。",
    "plan": "ABC社に追加提案書を持参する。",
    "user": {
      "id": 1,
      "name": "山田太郎"
    },
    "visit_records": [
      {
        "id": 1,
        "customer": { "id": 10, "name": "株式会社ABC" },
        "visit_time": "10:00",
        "content": "新規提案の打ち合わせ"
      },
      {
        "id": 2,
        "customer": { "id": 20, "name": "株式会社XYZ" },
        "visit_time": "14:00",
        "content": "契約更新の確認"
      }
    ],
    "comments": [],
    "created_at": "2026-02-08T09:00:00+09:00",
    "updated_at": "2026-02-08T09:00:00+09:00"
  }
}
```

**エラーレスポンス（422 Unprocessable Entity）**

```json
{
  "error": {
    "code": "validation_error",
    "message": "バリデーションエラーが発生しました",
    "details": [
      { "field": "report_date", "message": "この日付の日報は既に作成されています" }
    ]
  }
}
```

---

### 2.4 日報更新

既存の日報を更新する。訪問記録の追加・更新・削除も同時に処理する。

| 項目 | 内容 |
|------|------|
| メソッド | PATCH |
| パス | `/api/daily_reports/:id` |
| 認証 | 必要 |
| 権限 | 営業のみ（本人かつ下書き状態のみ） |
| 対応画面 | S-03 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | 日報ID |

**リクエスト**

```json
{
  "daily_report": {
    "problem": "競合他社の値引き攻勢が激しく、契約更新が難航している。",
    "plan": "ABC社に追加提案書を持参。XYZ社の契約書を準備する。",
    "status": "submitted",
    "visit_records_attributes": [
      {
        "id": 1,
        "customer_id": 10,
        "visit_time": "10:00",
        "content": "新規提案の打ち合わせ（内容更新）"
      },
      {
        "id": 2,
        "_destroy": true
      },
      {
        "customer_id": 30,
        "visit_time": "16:00",
        "content": "新規開拓の飛び込み訪問"
      }
    ]
  }
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| daily_report.report_date | string (date) | - | 報告日 |
| daily_report.problem | string | - | 課題・相談 |
| daily_report.plan | string | - | 明日やること |
| daily_report.status | string | - | ステータス |
| daily_report.visit_records_attributes | array | - | 訪問記録の配列 |
| daily_report.visit_records_attributes[].id | integer | - | 更新・削除時は既存のID |
| daily_report.visit_records_attributes[]._destroy | boolean | - | trueで削除 |
| daily_report.visit_records_attributes[].customer_id | integer | ○ | 顧客ID |
| daily_report.visit_records_attributes[].visit_time | string (time) | - | 訪問時刻 |
| daily_report.visit_records_attributes[].content | string | ○ | 訪問内容 |

**レスポンス（200 OK）**

日報詳細取得（2.2）と同じ形式。

**エラーレスポンス（403 Forbidden）**

```json
{
  "error": {
    "code": "forbidden",
    "message": "提出済みの日報は編集できません"
  }
}
```

---

## 3. コメントAPI

### 3.1 コメント投稿

日報に対してコメントを投稿する。

| 項目 | 内容 |
|------|------|
| メソッド | POST |
| パス | `/api/daily_reports/:daily_report_id/comments` |
| 認証 | 必要 |
| 権限 | 上長のみ（提出済み日報のみ） |
| 対応画面 | S-04 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| daily_report_id | integer | 日報ID |

**リクエスト**

```json
{
  "comment": {
    "body": "ABC社の件、値引きではなく付加価値で勝負しましょう。"
  }
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| comment.body | string | ○ | コメント内容 |

**レスポンス（201 Created）**

```json
{
  "data": {
    "id": 1,
    "body": "ABC社の件、値引きではなく付加価値で勝負しましょう。",
    "user": {
      "id": 3,
      "name": "鈴木部長"
    },
    "created_at": "2026-02-08T18:30:00+09:00"
  }
}
```

**エラーレスポンス（403 Forbidden）**

```json
{
  "error": {
    "code": "forbidden",
    "message": "下書き状態の日報にはコメントできません"
  }
}
```

---

## 4. 顧客API

### 4.1 顧客一覧取得

顧客マスタの一覧を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/customers` |
| 認証 | 必要 |
| 権限 | 全ロール |
| 対応画面 | S-03（プルダウン）, S-05 |

**クエリパラメータ**

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| keyword | string | - | 顧客名で部分一致検索 |
| page | integer | - | ページ番号 |
| per_page | integer | - | 1ページあたりの件数 |

**レスポンス（200 OK）**

```json
{
  "data": [
    {
      "id": 10,
      "name": "株式会社ABC",
      "address": "東京都千代田区1-1-1",
      "phone": "03-1234-5678",
      "email": "info@abc.co.jp",
      "contact_person": "田中一郎",
      "note": "",
      "created_at": "2026-01-10T10:00:00+09:00",
      "updated_at": "2026-01-10T10:00:00+09:00"
    }
  ],
  "meta": {
    "current_page": 1,
    "total_pages": 3,
    "total_count": 45,
    "per_page": 20
  }
}
```

---

### 4.2 顧客詳細取得

指定した顧客の詳細を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/customers/:id` |
| 認証 | 必要 |
| 権限 | 全ロール |
| 対応画面 | S-05 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | 顧客ID |

**レスポンス（200 OK）**

```json
{
  "data": {
    "id": 10,
    "name": "株式会社ABC",
    "address": "東京都千代田区1-1-1",
    "phone": "03-1234-5678",
    "email": "info@abc.co.jp",
    "contact_person": "田中一郎",
    "note": "大口顧客。毎月定例訪問あり。",
    "created_at": "2026-01-10T10:00:00+09:00",
    "updated_at": "2026-01-10T10:00:00+09:00"
  }
}
```

---

### 4.3 顧客新規登録

顧客を新規登録する。

| 項目 | 内容 |
|------|------|
| メソッド | POST |
| パス | `/api/customers` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-05 |

**リクエスト**

```json
{
  "customer": {
    "name": "株式会社NEW",
    "address": "大阪府大阪市北区2-2-2",
    "phone": "06-9876-5432",
    "email": "info@new.co.jp",
    "contact_person": "佐藤三郎",
    "note": ""
  }
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| customer.name | string | ○ | 顧客名 |
| customer.address | string | - | 住所 |
| customer.phone | string | - | 電話番号 |
| customer.email | string | - | メールアドレス |
| customer.contact_person | string | - | 担当者名 |
| customer.note | string | - | 備考 |

**レスポンス（201 Created）**

```json
{
  "data": {
    "id": 50,
    "name": "株式会社NEW",
    "address": "大阪府大阪市北区2-2-2",
    "phone": "06-9876-5432",
    "email": "info@new.co.jp",
    "contact_person": "佐藤三郎",
    "note": "",
    "created_at": "2026-02-08T10:00:00+09:00",
    "updated_at": "2026-02-08T10:00:00+09:00"
  }
}
```

---

### 4.4 顧客更新

既存の顧客情報を更新する。

| 項目 | 内容 |
|------|------|
| メソッド | PATCH |
| パス | `/api/customers/:id` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-05 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | 顧客ID |

**リクエスト**

```json
{
  "customer": {
    "phone": "03-1111-2222",
    "contact_person": "田中二郎"
  }
}
```

送信したフィールドのみ更新される（部分更新）。

**レスポンス（200 OK）**

顧客詳細取得（4.2）と同じ形式。

---

### 4.5 顧客削除

顧客を論理削除する。

| 項目 | 内容 |
|------|------|
| メソッド | DELETE |
| パス | `/api/customers/:id` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-05 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | 顧客ID |

**レスポンス（204 No Content）**

レスポンスボディなし。

**エラーレスポンス（422 Unprocessable Entity）**

```json
{
  "error": {
    "code": "has_references",
    "message": "訪問記録が紐づいているため削除できません"
  }
}
```

---

## 5. ユーザーAPI

### 5.1 ユーザー一覧取得

ユーザーの一覧を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/users` |
| 認証 | 必要 |
| 権限 | 上長のみ（一覧管理）/ 全ロール（担当者プルダウン用） |
| 対応画面 | S-02（プルダウン）, S-06 |

**クエリパラメータ**

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| role | string | - | ロールで絞り込み（sales / manager） |
| page | integer | - | ページ番号 |
| per_page | integer | - | 1ページあたりの件数 |

**レスポンス（200 OK）**

```json
{
  "data": [
    {
      "id": 1,
      "name": "山田太郎",
      "email": "yamada@example.com",
      "role": "sales",
      "department": "東京営業部",
      "created_at": "2026-01-01T00:00:00+09:00",
      "updated_at": "2026-01-01T00:00:00+09:00"
    }
  ],
  "meta": {
    "current_page": 1,
    "total_pages": 1,
    "total_count": 10,
    "per_page": 20
  }
}
```

---

### 5.2 ユーザー詳細取得

指定したユーザーの詳細を返却する。

| 項目 | 内容 |
|------|------|
| メソッド | GET |
| パス | `/api/users/:id` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-06 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | ユーザーID |

**レスポンス（200 OK）**

```json
{
  "data": {
    "id": 1,
    "name": "山田太郎",
    "email": "yamada@example.com",
    "role": "sales",
    "department": "東京営業部",
    "created_at": "2026-01-01T00:00:00+09:00",
    "updated_at": "2026-01-01T00:00:00+09:00"
  }
}
```

---

### 5.3 ユーザー新規登録

ユーザーを新規登録する。

| 項目 | 内容 |
|------|------|
| メソッド | POST |
| パス | `/api/users` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-06 |

**リクエスト**

```json
{
  "user": {
    "name": "新人営業",
    "email": "newbie@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "role": "sales",
    "department": "東京営業部"
  }
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| user.name | string | ○ | 氏名 |
| user.email | string | ○ | メールアドレス |
| user.password | string | ○ | パスワード（8文字以上） |
| user.password_confirmation | string | ○ | パスワード確認 |
| user.role | string | ○ | ロール（sales / manager） |
| user.department | string | - | 部署 |

**レスポンス（201 Created）**

```json
{
  "data": {
    "id": 11,
    "name": "新人営業",
    "email": "newbie@example.com",
    "role": "sales",
    "department": "東京営業部",
    "created_at": "2026-02-08T10:00:00+09:00",
    "updated_at": "2026-02-08T10:00:00+09:00"
  }
}
```

**エラーレスポンス（422 Unprocessable Entity）**

```json
{
  "error": {
    "code": "validation_error",
    "message": "バリデーションエラーが発生しました",
    "details": [
      { "field": "email", "message": "このメールアドレスは既に使用されています" },
      { "field": "password", "message": "パスワードは8文字以上で入力してください" }
    ]
  }
}
```

---

### 5.4 ユーザー更新

既存のユーザー情報を更新する。

| 項目 | 内容 |
|------|------|
| メソッド | PATCH |
| パス | `/api/users/:id` |
| 認証 | 必要 |
| 権限 | 上長のみ |
| 対応画面 | S-06 |

**パスパラメータ**

| パラメータ | 型 | 説明 |
|-----------|------|------|
| id | integer | ユーザーID |

**リクエスト**

```json
{
  "user": {
    "department": "大阪営業部"
  }
}
```

送信したフィールドのみ更新される（部分更新）。パスワードを変更しない場合は `password` フィールドを送信しない。

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| user.name | string | - | 氏名 |
| user.email | string | - | メールアドレス |
| user.password | string | - | 新しいパスワード（空欄で変更なし） |
| user.password_confirmation | string | - | パスワード確認（password指定時は必須） |
| user.role | string | - | ロール |
| user.department | string | - | 部署 |

**レスポンス（200 OK）**

ユーザー詳細取得（5.2）と同じ形式。

---

## API一覧（サマリ）

| No | メソッド | エンドポイント | 権限 | 説明 |
|----|---------|--------------|------|------|
| 1.1 | POST | /api/auth/login | 不要 | ログイン |
| 1.2 | DELETE | /api/auth/logout | 全員 | ログアウト |
| 1.3 | GET | /api/auth/me | 全員 | 現在のユーザー情報取得 |
| 2.1 | GET | /api/daily_reports | 全員 | 日報一覧取得 |
| 2.2 | GET | /api/daily_reports/:id | 全員 | 日報詳細取得 |
| 2.3 | POST | /api/daily_reports | 営業 | 日報新規作成 |
| 2.4 | PATCH | /api/daily_reports/:id | 営業 | 日報更新 |
| 3.1 | POST | /api/daily_reports/:id/comments | 上長 | コメント投稿 |
| 4.1 | GET | /api/customers | 全員 | 顧客一覧取得 |
| 4.2 | GET | /api/customers/:id | 全員 | 顧客詳細取得 |
| 4.3 | POST | /api/customers | 上長 | 顧客新規登録 |
| 4.4 | PATCH | /api/customers/:id | 上長 | 顧客更新 |
| 4.5 | DELETE | /api/customers/:id | 上長 | 顧客削除 |
| 5.1 | GET | /api/users | 全員 | ユーザー一覧取得 |
| 5.2 | GET | /api/users/:id | 上長 | ユーザー詳細取得 |
| 5.3 | POST | /api/users | 上長 | ユーザー新規登録 |
| 5.4 | PATCH | /api/users/:id | 上長 | ユーザー更新 |
