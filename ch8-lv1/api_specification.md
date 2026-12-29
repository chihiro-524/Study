## エンドポイント一覧

| # | 操作 | HTTPメソッド | エンドポイント | 説明 | リクエストパラメータ | リクエストボディ | レスポンスボディ（正常時） | ステータスコード |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 顧客登録 | POST | `/api/customers` | 顧客情報を新規登録する | なし | `{"customerId":"string(必須)","customerName":"string(必須)","email":"string(必須)"}` | `{"customerId":"C001","customerName":"山田 太郎","email":"yamada@example.com"}` | 201 Created / 400 Bad Request / 500 Internal Server Error |
| 2 | 顧客取得（ID指定） | GET | `/api/customers/{id}` | 指定した顧客IDの顧客情報を取得する | パス: `id`（顧客ID） | なし | `{"customerId":"C001","customerName":"山田 太郎","email":"yamada@example.com"}` | 200 OK / 404 Not Found / 500 Internal Server Error |
| 3 | 注文登録 | POST | `/api/orders` | 注文レコードを新規登録する | なし | `{"orderId":"string(任意/自動採番可)","customerId":"string(必須)","productName":"string(必須)","amount":"int(必須,1以上)"}` | `{"orderId":"ORD-001","customerId":"C001","productName":"ノートPC","amount":120000}` | 201 Created / 400 Bad Request / 404 Not Found / 500 Internal Server Error |
| 4 | 注文履歴取得（顧客ID指定） | GET | `/api/customers/{customerId}/orders` | 指定した顧客の注文履歴一覧を取得する | パス: `customerId` | なし | `[{"orderId":"ORD-001","customerId":"C001","productName":"ノートPC","amount":120000}]` | 200 OK / 404 Not Found / 500 Internal Server Error |
| 5 | 合計金額取得（顧客ID指定） | GET | `/api/customers/{customerId}/orders/total` | 指定した顧客の注文合計金額を取得する | パス: `customerId` | なし | `{"customerId":"C001","totalAmount":120000}` | 200 OK / 404 Not Found / 500 Internal Server Error |

## リクエスト／レスポンス例（抜粋）

```json
// 顧客登録（POST /api/customers）リクエスト例
{
  "customerId": "C001",
  "customerName": "山田 太郎",
  "email": "yamada@example.com"
}