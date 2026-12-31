## 1. MemberRepository.findById(String)

- **メソッド名**：MemberRepository.findById(String)
- **処理概要**：メンバーIDをキーに登録済みメンバーを検索する
- **引数**：
  - `memberId`（String）：検索対象の担当者ID
- **戻り値**：Member（一致したメンバー情報。見つからない場合は `null`）
- **処理ステップ**：
  1. `i = 0` から `count - 1` までループする
  2. `if` `members[i].getMemberId().equals(memberId)` が true の場合：
     - `members[i]` を返却して終了する
  3. `else`（一致しない場合）：次の要素へ進む
  4. ループ終了後、`null` を返却する
- **例外・特記事項**：
  - 対象メンバーが存在しない場合は `null` を返す
  - `members[i]` または `members[i].getMemberId()` が `null` の場合は `NullPointerException` の可能性があるため、呼び出し側で `null` チェックが望ましい

## 2. TaskService.addTask(Task)

- **メソッド名**：TaskService.addTask(Task)
- **処理概要**：タスクを `tasks` 配列に登録する
- **引数**：
  - `task`（Task）：登録対象のタスクオブジェクト
- **戻り値**：boolean（登録成功時 `true`、配列上限到達などで失敗時 `false`）
- **処理ステップ**：
  1. `if` `taskCount < tasks.length` の場合：
     - `tasks[taskCount]` に `task` を格納する
     - `taskCount` を 1 インクリメントする
     - `true` を返却する
  2. `else`（配列上限に達している場合）：
     - `false` を返却する
- **例外・特記事項**：
  - 配列サイズ（`tasks.length`）の上限に達している場合は登録せず `false` を返す
  - 呼び出し側で戻り値を確認し、登録失敗時のエラーハンドリングを行う必要がある

## 3. TaskService.printTaskList()

- **メソッド名**：TaskService.printTaskList()
- **処理概要**：登録済みタスクの一覧を、担当者名・ロール付きで標準出力に表示する
- **引数**：なし
- **戻り値**：void（なし）
- **処理ステップ**：
  1. ヘッダー `===== タスク一覧 =====` を出力する
  2. `i = 0` から `taskCount - 1` までループする
  3. `task = tasks[i]` を取得する
  4. `member = memberRepository.findById(task.getAssigneeId())` を呼び出す
  5. `if` `member != null` の場合：
     - `task.toDisplayString()`、`member.getMemberName()`、`member.getRole()` を整形して出力する
  6. `else`（該当メンバーが見つからない場合）：何も出力せず次の要素へ進む
- **例外・特記事項**：
  - 担当者IDに対応するメンバーが存在しない場合（`member == null`）はスキップされる
  - `task.getAssigneeId()` が `null` の場合は `findById` 側の挙動に依存するため注意