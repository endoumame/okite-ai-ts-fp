---
name: domain-building-blocks
description: >-
  DDDのビルディングブロック（値オブジェクト、エンティティ、集約、ドメインサービス）の設計ガイド。
  ドメインモデリング、エンティティ設計、集約境界の決定、値オブジェクトの実装時に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「値オブジェクトを作りたい」「集約の設計」「ドメインサービスの書き方」
  「エンティティと値オブジェクトの違い」「DDDで実装したい」等のドメインモデリング関連リクエストで起動。
---

# ドメインモデルのビルディングブロック

関数型ドメインモデリング（判別可能ユニオン + コンパニオンオブジェクト + Result型）で
DDDのビルディングブロックを実装する。

ドメイン駆動設計では、適切なドメインモデルのビルディングブロックを使うことが重要です。

## 値オブジェクトの活用

値オブジェクトは、以下の特性を持つオブジェクトです：

- **識別子を持たない**: 属性のみで同一性を判断
- **不変**: 一度作成したら変更できない
- **自己完結的**: 他のエンティティへの参照を持たない

`Readonly<>` な型とコンパニオンオブジェクトで実装する。生成はスマートコンストラクタ
（`create`）に一元化し、制約違反は `kind` 判別子付きの型付きエラーで返す。

```typescript
import { ok, err, Result } from "neverthrow";

type Currency = "JPY" | "USD" | "EUR";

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
type InsufficientAmountError = Readonly<{
  kind: "InsufficientAmount";
  amount: number;
  subtrahend: number;
}>;

const Money = {
  create: (amount: number, currency: Currency): Result<Money, NegativeAmountError> =>
    amount >= 0 ? ok({ amount, currency }) : err({ kind: "NegativeAmount", amount }),

  add: (left: Money, right: Money): Result<Money, CurrencyMismatchError> =>
    left.currency === right.currency
      ? ok({ amount: left.amount + right.amount, currency: left.currency })
      : err({ kind: "CurrencyMismatch", left: left.currency, right: right.currency }),

  subtract: (
    left: Money,
    right: Money,
  ): Result<Money, CurrencyMismatchError | InsufficientAmountError> => {
    if (left.currency !== right.currency) {
      return err({ kind: "CurrencyMismatch", left: left.currency, right: right.currency });
    }
    if (left.amount < right.amount) {
      return err({
        kind: "InsufficientAmount",
        amount: left.amount,
        subtrahend: right.amount,
      });
    }
    return ok({ amount: left.amount - right.amount, currency: left.currency });
  },

  equals: (left: Money, right: Money): boolean =>
    left.amount === right.amount && left.currency === right.currency,

  format: (money: Money): string => `${money.amount} ${money.currency}`,
} as const;
```

単一のプリミティブ値をラップする値オブジェクト（`Email`, `UserId` 等）は、
バリデーションライブラリの brand 機能で実装する（`domain-primitives-and-always-valid`
スキル参照）。

## エンティティと集約

エンティティと集約は以下の原則に従って設計します：

1. **エンティティ**:
    - 識別子を持つ
    - ライフサイクルを持つ
    - その状態が時間とともに変化する
2. **集約**:
    - トランザクション整合性の単位
    - 1つの集約ルートと複数の子エンティティや値オブジェクトから構成
    - 外部からは集約ルートを通じてのみアクセス可能

ライフサイクル（状態）は判別可能ユニオンで表現し、状態遷移は新しいオブジェクトを返す
純粋関数として実装する。引数型が遷移元の状態を制約するため、「確定済み注文への商品追加」
のような不正な操作はコンパイルエラーになる。

```typescript
type DraftOrder = Readonly<{
  kind: "DraftOrder";
  id: OrderId;
  orderItems: ReadonlyArray<OrderItem>;
}>;

type ConfirmedOrder = Readonly<{
  kind: "ConfirmedOrder";
  id: OrderId;
  orderItems: ReadonlyArray<OrderItem>;
  confirmedAt: Date;
}>;

type Order = DraftOrder | ConfirmedOrder;

type EmptyOrderError = Readonly<{ kind: "EmptyOrder"; orderId: OrderId }>;

const Order = {
  create: (id: OrderId): DraftOrder => ({
    kind: "DraftOrder",
    id,
    orderItems: [],
  }),

  // 引数型 DraftOrder が「確定前のみ追加可能」を保証する（実行時チェック不要）
  addOrderItem: (
    order: DraftOrder,
    item: Readonly<{ productId: ProductId; quantity: Quantity; unitPrice: Money }>,
  ): DraftOrder => ({
    ...order,
    orderItems: [...order.orderItems, OrderItem.create(item)],
  }),

  confirm: (order: DraftOrder, now: Date): Result<ConfirmedOrder, EmptyOrderError> =>
    order.orderItems.length > 0
      ? ok({
          kind: "ConfirmedOrder",
          id: order.id,
          orderItems: order.orderItems,
          confirmedAt: now,
        })
      : err({ kind: "EmptyOrder", orderId: order.id }),

  // エンティティの同一性はIDで判断する
  sameIdentityAs: (left: Order, right: Order): boolean => left.id === right.id,
} as const;
```

## ドメインサービス

複数のエンティティや値オブジェクトにまたがる操作はドメインサービスとして実装します。
関数名はユビキタス言語に対応させ、純粋関数として定義する。

```typescript
// エンティティ例: 口座（入出金はエンティティの責務）
type BankAccount = Readonly<{
  kind: "BankAccount";
  id: BankAccountId;
  balance: Money;
}>;

const BankAccount = {
  deposit: (
    account: BankAccount,
    amount: Money,
  ): Result<BankAccount, CurrencyMismatchError> =>
    Money.add(account.balance, amount).map((balance) => ({ ...account, balance })),

  withdraw: (
    account: BankAccount,
    amount: Money,
  ): Result<BankAccount, CurrencyMismatchError | InsufficientAmountError> =>
    Money.subtract(account.balance, amount).map((balance) => ({ ...account, balance })),
} as const;

// ドメインサービスの例: 口座間送金（2つの口座にまたがる操作）
type TransferError = Readonly<{
  kind: "TransferError";
  fromId: BankAccountId;
  toId: BankAccountId;
  cause: CurrencyMismatchError | InsufficientAmountError;
}>;

const bankAccountTransfer = (
  from: BankAccount,
  to: BankAccount,
  amount: Money,
): Result<readonly [BankAccount, BankAccount], TransferError> =>
  BankAccount.withdraw(from, amount)
    .andThen((newFrom) =>
      BankAccount.deposit(to, amount).map(
        (newTo) => [newFrom, newTo] as const,
      ),
    )
    .mapErr((cause) => ({
      kind: "TransferError",
      fromId: from.id,
      toId: to.id,
      cause,
    }));
```

エラーには原因（`cause`）を型付きフィールドとして保持させ、呼び出し側が文字列パース
なしで分岐できるようにする。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `aggregate-design`: ビルディングブロックを束ねる集約の設計ルール
- `domain-model-first`: テストファーストでビルディングブロックを実装する開発手順
- `parse-dont-validate`: 値オブジェクトを型レベルで設計するパターン
- `domain-primitives-and-always-valid`: ドメインプリミティブとスマートコンストラクタの設計
