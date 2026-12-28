## 1. categories（カテゴリマスタ）
商品カテゴリの階層構造を管理するテーブル。

| カラム名 | 論理名 | データ型 | NOT NULL | PK | FK | デフォルト値 | コメント |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| category_id | カテゴリID | VARCHAR(50) | YES | YES | - | - | 例: CAT-01 |
| category_name | カテゴリ名 | VARCHAR(255) | YES | - | - | - | 例: 家電、書籍 |
| parent_category_id | 親カテゴリID | VARCHAR(50) | - | - | categories.category_id | NULL | NULLはルートカテゴリ |
| description | カテゴリ説明 | TEXT | - | - | - | - | カテゴリ説明 |
| display_order | 表示順 | INT | YES | - | - | 0 | 表示順 |
| is_active | 有効フラグ | TINYINT(1) | YES | - | - | 1 | 0=false, 1=true |
| created_at | 登録日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 登録日時 |
| updated_at | 更新日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 更新日時 |

## 2. products（商品マスタ）
商品の基本情報・価格を管理するテーブル。

| カラム名 | 論理名 | データ型 | NOT NULL | PK | FK | デフォルト値 | コメント |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| product_id | 商品ID | VARCHAR(50) | YES | YES | - | - | 例: PROD-0001 |
| product_name | 商品名 | VARCHAR(255) | YES | - | - | - | 商品名 |
| category_id | カテゴリID | VARCHAR(50) | YES | - | categories.category_id | - | Categoryへの外部キー |
| sku | SKUコード | VARCHAR(50) | YES | - | - | - | 例: SKU-ABC-001 |
| unit_price | 販売単価 | INT | YES | - | - | 0 | 販売単価（税抜） |
| cost_price | 仕入単価 | INT | YES | - | - | 0 | 仕入単価 |
| description | 商品説明 | TEXT | - | - | - | - | 商品説明 |
| is_active | 販売中フラグ | TINYINT(1) | YES | - | - | 1 | 0=false, 1=true |
| created_at | 登録日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 登録日時 |
| updated_at | 更新日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 更新日時 |

## 3. stocks（在庫）
商品ごとの在庫数・発注点を管理するテーブル。

| カラム名 | 論理名 | データ型 | NOT NULL | PK | FK | デフォルト値 | コメント |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| id | 在庫ID | INT | YES | YES | - | AUTO_INCREMENT | 自動採番（PK） |
| product_id | 商品ID | VARCHAR(50) | YES | - | products.product_id | - | Productへの外部キー（1対1想定） |
| quantity | 現在在庫数 | INT | YES | - | - | 0 | 現在在庫数 |
| reorder_point | 発注点 | INT | YES | - | - | 0 | この数を下回ったら発注 |
| reorder_quantity | 発注数量 | INT | YES | - | - | 0 | 発注数量 |
| warehouse_location | 保管場所 | VARCHAR(255) | - | - | - | - | 例: A-3-2 |
| created_at | 登録日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 在庫更新日時 |

## 4. product_images（商品画像）
商品に紐づく画像URLと表示順を管理するテーブル。

| カラム名 | 論理名 | データ型 | NOT NULL | PK | FK | デフォルト値 | コメント |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| id | 画像ID | INT | YES | YES | - | AUTO_INCREMENT | 自動採番（PK） |
| product_id | 商品ID | VARCHAR(50) | YES | - | products.product_id | - | Productへの外部キー |
| image_url | 画像URL | VARCHAR(255) | YES | - | - | - | 画像のURL |
| alt_text | 代替テキスト | VARCHAR(255) | - | - | - | - | 代替テキスト |
| is_primary | メイン画像フラグ | TINYINT(1) | YES | - | - | 0 | 0=false, 1=true |
| sort_order | 表示順 | INT | YES | - | - | 0 | 表示順 |
| created_at | 登録日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 登録日時 |
| updated_at | 更新日時 | DATETIME | YES | - | - | CURRENT_TIMESTAMP | 更新日時 |