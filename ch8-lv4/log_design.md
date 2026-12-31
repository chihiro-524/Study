## ログ設計一覧

| ログID | ログレベル | 出力タイミング | ログメッセージ例 | 出力先 | 備考 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| LOG-001 | DEBUG | 顧客検索開始（`findById` 呼び出し時） | `[DEBUG] CustomerRepository - 顧客検索開始: customerId={customerId}` | アプリケーションログ | 開発・デバッグ時の調査用 |
| LOG-002 | INFO | 顧客検索成功（顧客が見つかった時） | `[INFO] CustomerRepository - 顧客検索成功: customerId={customerId}` | アプリケーションログ | 正常取得の記録 |
| LOG-003 | WARN | 顧客検索失敗（顧客が見つからなかった時 / `null` 返却） | `[WARN] CustomerRepository - 顧客が見つかりません: customerId={customerId}` | アプリケーションログ | 呼び出し側で例外へつながるため注意喚起 |
| LOG-004 | INFO | 請求書生成開始（`generateInvoice` 呼び出し時） | `[INFO] InvoiceService - 請求書生成開始: customerId={customerId}, 明細件数={itemCount}` | アプリケーションログ | 処理開始の記録 |
| LOG-005 | INFO | 請求書生成完了（正常に処理が完了した時） | `[INFO] InvoiceService - 請求書生成完了: customerId={customerId}, 税込合計={totalWithTax}円` | アプリケーションログ | 税抜合計・消費税（10%）計算後の確定ログ |
| LOG-006 | ERROR | 例外発生（`IllegalArgumentException` など例外が起きた時） | `[ERROR] InvoiceService - 請求書生成失敗（顧客が見つかりません）: customerId={customerId}` | エラーログ | スタックトレースも併せて出力・監視対象 |
