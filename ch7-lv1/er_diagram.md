```mermaid
erDiagram
    customers ||--o{ orders : "places"
    orders ||--o{ order_details : "contains"
    products ||--o{ order_details : "referenced_in"
    orders ||--|| payments : "paid_by"

    customers {
        VARCHAR(50) customer_id PK
        VARCHAR(255) last_name
        VARCHAR(255) first_name
        VARCHAR(255) email
        VARCHAR(50) phone_number
        VARCHAR(50) postal_code
        VARCHAR(255) address
        DATETIME created_at
        DATETIME updated_at
    }

    products {
        VARCHAR(50) product_id PK
        VARCHAR(255) product_name
        TEXT description
        INT unit_price
        VARCHAR(50) category_id
        INT stock_quantity
        TINYINT(1) is_active
        DATETIME created_at
        DATETIME updated_at
    }

    orders {
        VARCHAR(50) order_id PK
        VARCHAR(50) customer_id FK
        VARCHAR(50) order_status
        INT total_amount
        VARCHAR(255) shipping_address
        DATETIME ordered_at
        DATETIME created_at
        DATETIME updated_at
    }

    order_details {
        INT detail_id PK
        VARCHAR(50) order_id FK
        VARCHAR(50) product_id FK
        INT quantity
        INT unit_price_at_order
        INT subtotal
        DATETIME created_at
        DATETIME updated_at
    }

    payments {
        VARCHAR(50) payment_id PK
        VARCHAR(50) order_id FK
        VARCHAR(50) payment_method
        INT paid_amount
        VARCHAR(50) payment_status
        DATETIME paid_at
        DATETIME created_at
        DATETIME updated_at
    }
```

## 補足メモ
- カーディナリティはIE記法の考え方（1対多・1対1）をもとに記載。
- `payments.order_id` は注文と1対1のため、外部キーかつ一意制約（UK）を想定。
- `products.category_id` はJavaコード上の外部キーコメントに対応（対象5テーブル外のため参照線は省略）。