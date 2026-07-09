# エラーハンドリングガイドライン詳細

## 目次

1. [回復可能なエラーの詳細](#回復可能なエラーの詳細)
2. [回復不能なエラーの詳細](#回復不能なエラーの詳細)
3. [実装パターン](#実装パターン)
4. [エラー型設計パターン](#エラー型設計パターン)

---

## 回復可能なエラーの詳細

### 特徴

- 外部要因や入力に起因
- 呼び出し元で適切に対処可能
- プログラムの継続実行が可能

### 代表的な例

- ビジネスルール違反、バリデーションエラー
- 外部システム接続エラー、タイムアウト
- リソース未発見、権限不足、リソース競合

---

## 回復不能なエラーの詳細

### 特徴

- プログラムの前提条件違反
- 開発者のバグを示す
- 即座に停止すべき状態

### 種類と対応

| 種類 | 説明 | 対応 |
|------|------|-----|
| 到達不可コード | 論理的にありえない分岐 | `assertNever`（網羅性チェック） |
| 型で防げない前提条件違反 | スキーマ検証の非同期化など契約違反 | `throw new TypeError(...)` |
| 予期しないインフラ障害 | DB接続断など | フレームワークのエラーハンドラに委譲 |

まず型で防げないかを検討する。判別可能ユニオンと引数型の制約で表現できる前提条件は、
実行時チェックではなくコンパイルエラーにする（例: `Waiting` 状態のみ受け取る遷移関数）。

---

## 実装パターン

以下は neverthrow の例。byethrow / fp-ts / option-t でも同じ設計原則を適用する
（合成APIは `.andThen()` / `pipe` + `chain` / `flatMapForResult` と読み替える）。

### 同期処理: Result

```typescript
import { ok, err, Result } from "neverthrow";

type FindUserError =
  | Readonly<{ kind: "InvalidUserId"; raw: string }>
  | Readonly<{ kind: "UserNotFound"; userId: UserId }>;

const ensureFound = (userId: UserId) => (
  user: User | undefined,
): Result<User, FindUserError> =>
  user !== undefined ? ok(user) : err({ kind: "UserNotFound", userId });
```

### 非同期処理: ResultAsync

Promise を返す処理（DBクエリ、HTTP呼び出し）は `ResultAsync.fromPromise` で包み、
エラーマッパーで型付きエラーに変換する。

```typescript
import { ResultAsync } from "neverthrow";

type RepositoryError = Readonly<{ kind: "RepositoryError"; cause: unknown }>;

const findById = (id: UserId): ResultAsync<User | undefined, RepositoryError> =>
  ResultAsync.fromPromise(
    db.queryOne("SELECT * FROM users WHERE id = ?", [id]),
    (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
  ).map((row) => (row === undefined ? undefined : UserSchema.parse(row)));
```

`fromSafePromise` は「絶対に reject しない」Promise 専用。DBクエリやHTTP呼び出しを
包むと、reject 時にエラーが Result のレールを迂回して unhandled rejection になる。

```typescript
// ❌ DB呼び出しは reject しうる — fromSafePromise はその可能性を握りつぶす
ResultAsync.fromSafePromise(deps.getUser(userId));

// ✅ fromPromise + 明示的なエラーマッパー
ResultAsync.fromPromise(
  deps.getUser(userId),
  (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
);
```

### 合成: Railway Oriented Programming

各ステップが Result を返し、エラー発生時は後続ステップがスキップされる。

```typescript
const assignDriverUseCase =
  (requestResolver: RequestResolver, requestStore: RequestStore) =>
  (requestId: RequestId, driverId: DriverId, now: Date) =>
    requestResolver
      .findById(requestId)
      .andThen(ensureWaiting)
      .map(transitionToEnRoute(driverId))
      .andThrough((enRoute) => requestStore.save(enRoute));
```

### コントローラ層でのエラー変換

ドメインエラー→HTTPレスポンス変換はコントローラ層の責務。`kind` で分岐し、
`assertNever` で網羅性を保証する。

```typescript
const toHttpResponse = (error: AssignDriverError): Response => {
  switch (error.kind) {
    case "RequestNotFound":
      return notFound(`Request ${error.requestId} not found`);
    case "InvalidState":
      return conflict(`Expected ${error.expectedKind}, got ${error.currentKind}`);
    case "DriverNotAvailable":
      return unprocessableEntity(`Driver ${error.driverId} is not available`);
    default:
      return assertNever(error);
  }
};
```

---

## エラー型設計パターン

### `kind` を判別子とする判別可能ユニオン

エラー型は `kind` を判別子とし、コンテキストを**型付きフィールド**として持たせる。
`message` は表示用の補助であって、値の唯一の置き場にしない（呼び出し側に文字列パースを
強いることになる）。

```typescript
// ✅ Good: 型付きフィールドでコンテキストを保持
type AssignDriverError =
  | Readonly<{ kind: "RequestNotFound"; requestId: RequestId }>
  | Readonly<{ kind: "InvalidState"; currentKind: string; expectedKind: "Waiting" }>
  | Readonly<{ kind: "DriverNotAvailable"; driverId: DriverId; message?: string }>;

// ❌ Bad: driverId が message の中にしか存在しない
type DriverNotAvailableError = Readonly<{
  kind: "DriverNotAvailableError";
  message: string; // "Driver drv-123 is not available in zone zone-A"
}>;
```

### ユースケース単位のエラー型

各ユースケースが返すエラー型は、そのユースケース固有にする。すべてを共通エラー型
（`AppError`）に詰め込むと、呼び出し側は実際に起こりうるエラーを型から判断できなくなる。

```typescript
// ✅ Good: ユースケース固有のエラー型
type AssignDriverError = RequestNotFoundError | InvalidStateError | DriverNotAvailableError;
type StartTripError = RequestNotFoundError | InvalidStateError;

// ❌ Bad: 全エラーを1つの型に詰め込む
type AppError = RequestNotFoundError | InvalidStateError | DriverNotAvailableError | ...;
```

共通の変種（`RequestNotFoundError` など）は個別の型として定義し、ユースケースごとの
ユニオンで合成する。
