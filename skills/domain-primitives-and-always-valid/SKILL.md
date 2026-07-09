---
name: domain-primitives-and-always-valid
description: >-
  Domain PrimitivesとAlways-Valid Domain Modelの設計原則に基づき、ドメインモデルの型安全性と不変条件を
  保証する設計・実装を支援する。プリミティブ型の濫用を防ぎ、構築時検証・不変性・自己完結性を備えた
  ドメイン固有の型を設計する。コードレビュー、新規実装、リファクタリング時に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「ドメインプリミティブを作りたい」「Always-Validなモデルを設計」「プリミティブ型をラップしたい」
  「構築時に検証したい」「無効な状態を型で防ぎたい」「Smart Constructorパターン」等のリクエストで起動。
---

# Domain Primitives & Always-Valid Domain Model

プリミティブ型を信頼せず、ドメイン固有の型で不変条件を強制する。

## 核心原則

### Domain Primitives（Secure by Design）

**プリミティブ型をそのまま使わず、ドメイン固有の最小単位の型でラップする。**

| 特性 | 説明 |
|------|------|
| 構築時検証 | 無効な値でインスタンスを作成できない |
| 不変（Immutable） | 一度作成されたら変更できない |
| 自己完結 | 他のエンティティへの参照を持たない |
| ドメイン操作の集約 | その型に関連する操作をコンパニオンオブジェクトに集約 |
| 引数の取り違え防止 | 同じプリミティブ型でも異なる Branded Type として区別 |

### Always-Valid Domain Model

**ドメインモデルは常に有効な状態にあることを型システムで保証する。**

```
オブジェクトが存在する = そのオブジェクトは有効である
```

## プリミティブ型の危険性

プリミティブ型をそのまま使うと、**本番環境で初めて発覚するバグ**を生む。

### 1. 無効な値がシステムを汚染する

```typescript
// ❌ プリミティブ型：無効な値が素通りする
const transfer = (from: string, to: string, amount: number) => {
  // 負の金額で送金 → 受取人の残高が減り、送金者の残高が増える！
  db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", [amount, from]);
  db.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", [amount, to]);
};

transfer("alice", "bob", -10000); // コンパイルOK、テストも通る、本番で大損害
```

### 2. 引数の取り違えがテストをすり抜ける

```typescript
// ❌ 同じ型の引数が並ぶと、取り違えてもコンパイラが検出できない
const createUser = (firstName: string, lastName: string, email: string) => { ... };

// 姓名を逆に渡している。単体テストでは「動く」ので見逃される
createUser("Smith", "John", "john@example.com");
// → DB: firstName="Smith", lastName="John" 😱
```

### 3. セキュリティホールを生む

```typescript
// ❌ 検証なしのstringはSQLインジェクションの温床
const findUser = (email: string) =>
  db.query(`SELECT * FROM users WHERE email = '${email}'`);

findUser("'; DROP TABLE users; --"); // 💀
```

### 4. 異なる単位の混同

```typescript
// ❌ 両方ともnumber。単位の違いをコンパイラが検出できない
const calculateDistance = (meters: number, feet: number): number => { ... };

// 火星探査機が墜落した原因（実話：Mars Climate Orbiter, 1999年）
const result = calculateDistance(altitudeInFeet, thrustInMeters);
```

### なぜテストで発見できないのか

| 問題 | テストの限界 |
|------|------------|
| 負の金額 | 正常系テストでは正の値しか使わない |
| 引数の順序 | 両方とも文字列なので型エラーにならない |
| 境界値 | 全ての組み合わせをテストすることは不可能 |
| 単位の混同 | 両方とも数値なので計算は「正しく」動く |

**型で制約すれば、これらはすべてコンパイル時に検出できる。**

## アンチパターン検出

以下のパターンを見つけたらDomain Primitiveへの変換を検討：

```
❌ sendEmail(to: string, subject: string)          // stringはEmailではない
❌ createUser(age: number)                          // numberは年齢の制約を持たない
❌ processOrder(amount: number, currency: string)   // 別々に渡すと不整合の可能性
❌ type User = { email: string }                    // 検証なしで無効な値を保持できる
❌ if (!isValidEmail(s)) return err(...)            // 検証後も同じstring型
❌ schedule(room: string, start: string, end: string) // 引数の取り違えが検出できない
```

### 引数取り違えの危険性

同じプリミティブ型の引数が複数並ぶと、**コンパイラがバグを検出できない**：

```typescript
// ❌ 引数を取り違えてもコンパイルが通る
const schedule = (room: string, startTime: string, endTime: string) => { ... };
schedule("10:00", "11:00", "Room A"); // バグだがコンパイルOK

// ✅ Branded Typeで区別すればコンパイルエラーで検出
const schedule = (room: MeetingRoom, start: Time, end: Time) => { ... };
schedule(time1, time2, room); // コンパイルエラー: expected MeetingRoom, found Time
```

## 設計パターン

バリデーションライブラリ（以下は Zod の例）の brand 機能と Smart Constructor
（コンパニオンオブジェクトの `parse`）で実装する。schema の出力型が自動的に
branded になるため `as` キャストは不要。

### 1. Smart Constructor（Branded Type）

```typescript
import { z } from "zod";

// ❌ 検証されていない生のstringをそのまま使う
type Email = string;

// ✅ スキーマ + Branded Typeで検証を強制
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

### 2. 複合値のカプセル化

```typescript
import { ok, err, Result } from "neverthrow";

// ❌ 関連する値を別々に渡す
const calculatePrice = (amount: number, currency: string): number => { ... };

// ✅ 複合値を単一の型でカプセル化し、操作をコンパニオンオブジェクトに集約
type Money = Readonly<{
  amount: number;
  currency: Currency;
}>;

type NegativeAmountError = Readonly<{ kind: "NegativeAmount"; amount: number }>;
type CurrencyMismatchError = Readonly<{
  kind: "CurrencyMismatch";
  left: Currency;
  right: Currency;
}>;

const Money = {
  create: (amount: number, currency: Currency): Result<Money, NegativeAmountError> =>
    amount >= 0 ? ok({ amount, currency }) : err({ kind: "NegativeAmount", amount }),

  add: (left: Money, right: Money): Result<Money, CurrencyMismatchError> =>
    left.currency === right.currency
      ? ok({ amount: left.amount + right.amount, currency: left.currency })
      : err({ kind: "CurrencyMismatch", left: left.currency, right: right.currency }),
} as const;
```

### 3. 範囲制約型

```typescript
// ❌ 任意のnumberを受け入れる
const setAge = (age: number) => { ... };

// ✅ 有効な範囲のみを表現するBranded Type
export const AgeBrand = Symbol();
const AgeSchema = z.number().int().min(0).max(150).brand<typeof AgeBrand>();
export type Age = z.infer<typeof AgeSchema>;

export const Age = {
  schema: AgeSchema,
  parse: (raw: number) => AgeSchema.safeParse(raw),
} as const;
```

### 4. NonEmpty型

```typescript
// ❌ 空の可能性がある配列
const processItems = (items: ReadonlyArray<Item>) => { ... };

// ✅ 空でないことを型で保証
type NonEmptyArray<T> = readonly [T, ...T[]];
type EmptyListError = Readonly<{ kind: "EmptyList" }>;

const NonEmptyArray = {
  parse: <T>(
    items: ReadonlyArray<T>,
  ): Result<NonEmptyArray<T>, EmptyListError> => {
    const [head, ...tail] = items;
    return head !== undefined ? ok([head, ...tail]) : err({ kind: "EmptyList" });
  },

  head: <T>(items: NonEmptyArray<T>): T => items[0], // 常に安全にアクセス可能
} as const;
```

## 判断フロー

```
プリミティブ型を使おうとしている
    ↓
この値にドメイン固有の制約があるか？
    ├─ Yes → Domain Primitiveを作成
    │    ├─ フォーマット制約 → スキーマ（regex等） + brand
    │    ├─ 範囲制約 → スキーマ（min/max） + brand
    │    ├─ 複合値 → 関連する値をまとめた型 + コンパニオンオブジェクト
    │    └─ 非空制約 → NonEmptyArray<T>
    └─ No → プリミティブ型のままでOK（稀）
```

## レビュー観点

コードレビュー時の確認ポイント：

1. **プリミティブ型の露出**: `string`, `number`などがドメインの概念を表現していないか
2. **構築時検証**: コンパニオンオブジェクトの `parse` / `create` で不変条件を検証しているか
3. **不変性**: 型は `Readonly<>` で定義されているか
4. **`as` キャストの排除**: brand 機能で branded 型を得ているか（手動 brand + `as` は不可）
5. **ドメイン操作**: 関連する操作はコンパニオンオブジェクトに集約されているか

## 適用指針

### 推奨

- ID型（UserId, OrderId, ProductId等）
- 連絡先情報（Email, PhoneNumber, Address等）
- 金融情報（Money, Currency, Percentage等）
- 測定値（Temperature, Distance, Weight等）
- 非空コレクション（NonEmptyArray<T>）

### 過剰適用を避ける

- 一時的なローカル変数
- プライベートな内部実装の詳細
- 外部ライブラリとの境界（ただし変換層で型を適用）

### プリミティブ型への変換が許容される場面

**ドメイン境界を越える際は、プリミティブ型への変換が必要かつ正当である。**

```
ドメイン層（ドメイン固有型を使用）
    │
    │  ← ここで変換（永続化層/シリアライズ層）
    ↓
境界層（JSON, DB, 外部API）← プリミティブ型が必要
```

| 場面 | 理由 | 例 |
|------|------|-----|
| JSONシリアライズ | 標準フォーマットはプリミティブ型のみ | `{"quantity": 5}` |
| データベース永続化 | RDBのカラム型はプリミティブ | `INSERT INTO orders (quantity) VALUES (5)` |
| 外部API連携 | 外部システムはドメイン型を知らない | REST APIのリクエスト/レスポンス |
| ログ出力 | 人間が読める形式が必要 | `logger.info({ quantity })` |

```typescript
// ✅ 永続化層での正当な使用例
const save = (order: Order): ResultAsync<void, RepositoryError> =>
  ResultAsync.fromPromise(
    // Branded Type は実行時にはプリミティブなのでそのまま永続化できる
    db.execute("INSERT INTO orders (id, quantity) VALUES (?, ?)", [
      order.id,
      order.quantity,
    ]),
    (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
  );

const findById = (id: OrderId): ResultAsync<Order | undefined, RepositoryError> =>
  ResultAsync.fromPromise(
    db.queryOne("SELECT * FROM orders WHERE id = ?", [id]),
    (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
  ).map((row) =>
    // プリミティブ型 → ドメイン型への変換（スキーマで検証付き）
    row === undefined ? undefined : OrderSchema.parse(row),
  );
```

**原則**: ドメイン層内ではドメイン固有型を徹底し、境界を越える瞬間だけ変換する。

## 関連スキルとの使い分け

| スキル | フォーカス | 使うタイミング |
|--------|----------|---------------|
| **本スキル** | 型の設計と構築時検証 | 新しいドメイン型を設計するとき |
| parse-dont-validate | 検証結果の型への変換 | validate→parse変換をレビューするとき |
| domain-building-blocks | DDD戦術パターン全般 | エンティティ/集約/サービスの設計時 |

## 参考文献

- Dan Bergh Johnsson et al. "Secure by Design" - Domain Primitivesの原典
- Alexis King "Parse, don't validate" - Always-Valid原則の理論的背景
- Scott Wlaschin "Domain Modeling Made Functional" - 型駆動設計の実践
- Einar Landre "Prefer Domain-Specific Types to Primitive Types" in "97 Things Every Programmer Should Know" - コンパイラにバグを見つけさせる

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `parse-dont-validate`: 型レベルで不変式を保証する設計哲学
- `when-to-wrap-primitives`: プリミティブ型をラップすべきかの判断基準
- `domain-building-blocks`: ドメインプリミティブが構成する値オブジェクトの設計
