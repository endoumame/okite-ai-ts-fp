---
name: error-handling
description: >-
  エラーハンドリングのベストプラクティスを適用するスキル。回復可能性を基準にしたエラー設計、
  Result型の使用、ドメインエラーとシステムエラーの適切な分類を支援する。コードレビュー、
  新規実装、リファクタリング時にエラー処理パターンの改善が必要な場合に使用。
  対象言語: TypeScript（サーバーサイド）。トリガー：「エラー処理を改善して」
  「Result型を使いたい」「例外設計をレビューして」「回復可能なエラーの設計」といった
  エラーハンドリング関連リクエストで起動。
---

# エラーハンドリング

回復可能性を基準にしたエラーハンドリング設計を支援する。

## 基本方針

**ドメインロジック（ビジネスルール）では Result 型を採用する。**

- ドメイン層のエラーは呼び出し元が判断すべき → 型で明示
- 例外は制御フローではなく、本当の異常事態に限定
- 戻り値の型を見るだけでエラーの可能性が分かる設計

## 判断フロー

```
エラー発生
    ↓
回復可能か？
    ├─ YES → Result型で表現
    └─ NO → 例外で即座に停止
```

| 回復可能 | 回復不能 |
|----------|----------|
| ビジネスルール違反 | 型で防げない前提条件違反（プログラミングバグ） |
| 外部システムエラー | 到達不可コード（`assertNever`） |
| 権限不足・リソース競合 | 予期しないインフラ障害（フレームワークに委譲） |

## 回復可能なエラー

Result型で表現し、呼び出し元に判断を委ねる。エラー型は `kind` を判別子とする
判別可能ユニオンで定義し、コンテキストを型付きフィールドで持たせる。

```typescript
import { ok, err, Result } from "neverthrow";

type FindUserError =
  | Readonly<{ kind: "InvalidUserId"; raw: string }>
  | Readonly<{ kind: "UserNotFound"; userId: UserId }>;

const findUser = (raw: string): ResultAsync<User, FindUserError> =>
  UserId.parse(raw)
    .mapErr((): FindUserError => ({ kind: "InvalidUserId", raw }))
    .asyncAndThen((userId) =>
      repository
        .findById(userId)
        .andThen((user) =>
          user !== undefined
            ? ok(user)
            : err<User, FindUserError>({ kind: "UserNotFound", userId }),
        ),
    );
```

## 回復不能なエラー

型で防げないプログラムの前提条件違反は即座に停止する。ただし、型で表現できる制約は
型で防ぐのが先（判別可能ユニオン + 引数型の制約で、実行時チェック自体を不要にする）。

```typescript
// 到達不可コード → assertNever（網羅性の保証）
const assertNever = (value: never): never => {
  throw new Error(`unreachable: ${JSON.stringify(value)}`);
};

switch (order.kind) {
  case "Draft":
    return handleDraft(order);
  case "Confirmed":
    return handleConfirmed(order);
  default:
    return assertNever(order); // 状態追加時にコンパイルエラーで検出
}
```

予期しないインフラ障害（DB接続断など）はドメインコードで握りつぶさず、
フレームワークのエラーハンドラに委譲する。

## 推奨ライブラリ

プロジェクトの `package.json` を確認し、導入済みのResult型ライブラリに従う。
未導入の場合は以下の優先順で提案する。

| 優先 | ライブラリ | 選択基準 |
|------|-----------|----------|
| 1 | `neverthrow` | Result のみで十分な場合（軽量・シンプル、`ResultAsync` あり） |
| 2 | `@praha/byethrow` | 軽量な Result が必要で neverthrow を使わない場合 |
| 3 | `fp-ts` | 関数型全般を使う場合（Option, Task, IO, Reader 等） |
| 4 | `option-t` | plain object ベースの Result が必要な場合 |

## 詳細ガイドライン

実装パターン、エラー型設計の詳細は [references/guidelines.md](references/guidelines.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `error-classification`: エラーの分類（Error, Defect, Fault, Failure）に基づく処理方式の選択
- `domain-building-blocks`: ドメイン操作におけるResultの適用
- `repository-design`: リポジトリのエラー処理パターン（同期・非同期）
