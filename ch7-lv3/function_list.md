# Ch.7 課題3：タスク管理システム 機能一覧

| 機能ID | 機能名 | 概要 | 主な入力 | 主な出力 | 関連クラス | 優先度 |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| F-001 | メンバー登録 | メンバー情報をリポジトリに保存する | メンバーID、メンバー名、ロール | 保存結果（void） | MemberRepository, Member | 高 |
| F-002 | タスク登録 | タスクを登録する | タスクID、タイトル、担当者ID、ステータス | 登録成否（boolean） | TaskService, Task | 高 |
| F-003 | タスク一覧表示 | タスク一覧を担当者名付きで出力する | なし（保持中のタスク一覧） | 表示用文字列（`[ID] タイトル (ステータス)` 等） | TaskService, Task, MemberRepository, Displayable | 高 |
| F-004 | メンバー別タスク件数表示 | メンバーごとの担当タスク数を出力する | なし（保持中のメンバー・タスク） | メンバーごとの件数表示 | TaskService, MemberRepository, Task | 中 |
| F-005 | メンバー検索（IDによる検索） | メンバーIDを指定してメンバー情報を取得する | メンバーID | Member情報（または該当なし） | MemberRepository, Member | 高 |
| F-006 | メンバー全件取得 | 登録済みの全メンバーを取得する | なし | Member配列 | MemberRepository, Member | 低 |
| F-007 | 登録メンバー数取得 | 登録済みのメンバー件数を取得する | なし | 件数（int） | MemberRepository | 低 |

## 補足メモ
- `Displayable` の `toDisplayString()` により `Task` / `Member` の表示形式を統一[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)。