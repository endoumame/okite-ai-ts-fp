# Parse, Don't Validate - TypeScriptパターン

## 目次

1. [NonEmptyArray](#nonemptyarray)
2. [Branded Types](#branded-types)
3. [スキーマによるParse](#スキーマによるparse)
4. [検証済み設定](#検証済み設定)
5. [共通原則](#共通原則)

---

## NonEmptyArray

「空でない」という検証結果を型として保持する。以降の処理は再チェックなしで先頭要素へ
安全にアクセスできる。

```typescript
import { ok, err, Result } from "neverthrow";

export type NonEmptyArray<T> = readonly [T, ...T[]];

type EmptyListError = Readonly<{ kind: "EmptyList" }>;

export const NonEmptyArray = {
  parse: <T>(
    list: ReadonlyArray<T>,
  ): Result<NonEmptyArray<T>, EmptyListError> => {
    const [head, ...tail] = list;
    return head !== undefined
      ? ok([head, ...tail])
      : err({ kind: "EmptyList" });
  },

  head: <T>(list: NonEmptyArray<T>): T => list[0], // 安全にアクセス可能
} as const;
```

## Branded Types

構造的部分型により、同じ `string` 同士は区別されない。バリデーションライブラリの
brand 機能で「検証済み」を型に刻む。schema の出力型が自動的に branded になるため
`as` キャストは不要。

```typescript
import { z } from "zod";

export const EmailBrand = Symbol();
const EmailSchema = z
  .string()
  .regex(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)
  .brand<typeof EmailBrand>();
export type Email = z.infer<typeof EmailSchema>;

export const Email = {
  schema: EmailSchema,
  parse: (raw: string) => EmailSchema.safeParse(raw), // .data は Email 型
} as const;
```

```typescript
export const UserIdBrand = Symbol();
const UserIdSchema = z
  .string()
  .regex(/^[a-z0-9_]{3,20}$/)
  .brand<typeof UserIdBrand>();
export type UserId = z.infer<typeof UserIdSchema>;

export const UserId = {
  schema: UserIdSchema,
  parse: (raw: string) => UserIdSchema.safeParse(raw),
} as const;
```

バリデーションライブラリ未導入のプロジェクトでは `unique symbol` パターンを使う。
この場合のみ、検証済みの値へのブランド付与に限って `as` を許容する
（ライブラリ導入後に brand 機能へ移行すること）。

```typescript
export const EmailBrand = Symbol();
type Email = string & { readonly [typeof EmailBrand]: never };
```

## スキーマによるParse

外部入力（APIリクエスト、DB結果、環境変数）は境界でスキーマにより一度だけ parse し、
内側では型を信頼する。`parse`（例外）ではなく `safeParse` を使い、Result型に変換して
Railway Oriented Programming に統合する。

```typescript
import { z } from "zod";
import { ok, err, Result } from "neverthrow";
import type { StandardSchemaV1 } from "@standard-schema/spec";

const CreateUserInput = z.object({
  id: UserId.schema,
  email: Email.schema,
  age: z.number().int().positive(),
});
type CreateUserInput = z.infer<typeof CreateUserInput>;

type ValidationError = Readonly<{
  kind: "ValidationError";
  issues: ReadonlyArray<StandardSchemaV1.Issue>;
}>;

// スキーマ→Result変換は共通ファクトリに一元化する（スキーマごとに手書きしない）
const schemaResult =
  <T>(schema: StandardSchemaV1<unknown, T>) =>
  (raw: unknown): Result<T, ValidationError> => {
    const result = schema["~standard"].validate(raw);
    if (result instanceof Promise)
      throw new TypeError("Schema validation must be synchronous");
    if (result.issues)
      return err({ kind: "ValidationError", issues: result.issues });
    return ok(result.value);
  };

const parseCreateUserInput = schemaResult(CreateUserInput);

// 境界で一度だけ parse。以降は CreateUserInput 型を信頼する
const result = parseCreateUserInput(rawBody);
```

## 検証済み設定

環境変数のような生の設定値も、起動時に一度だけ parse して検証済みの型に変換する。

```typescript
const AppConfig = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().int().min(1).max(65535),
  MAX_CONNECTIONS: z.coerce.number().int().positive(),
});
type AppConfig = z.infer<typeof AppConfig>;

const parseAppConfig = schemaResult(AppConfig);

// 起動時に一度だけ。以降のコードは AppConfig 型を信頼する
const config = parseAppConfig(process.env);
```

---

## 共通原則

### データ構造の選択

| 避ける | 推奨 | 理由 |
|--------|------|------|
| `ReadonlyArray<[K, V]>` | `ReadonlyMap<K, V>` | 重複キーを型で防ぐ |
| `ReadonlyArray<T>` (非空前提) | `NonEmptyArray<T>` | 空を型で防ぐ |
| `string` (検証済み前提) | `Email`, `UserId` (Branded) | フォーマットを型で保証 |
| オプショナルだらけの1つの型 | `kind` 判別可能ユニオン | 状態ごとの必須項目を型で保証 |

### 警戒すべきシグナル

```
✓ boolean / void を返す検証関数 → parse 関数（Result型）に変換
✓ 正規化されていない可変データ → Parseで正規化型に変換
✓ 複数箇所で重複したデータ表現 → 単一の型に統一
✓ "should never happen" → 型で不可能にできないか（assertNever の活用）
✓ `as Type` キャスト → スキーマ parse に置き換え
```
