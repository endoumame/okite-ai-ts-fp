# 集約設計パターン - TypeScript

関数型ドメインモデリング（判別可能ユニオン + コンパニオンオブジェクト + Result型）で集約を実装する。
クラスは使わず、状態変更は新しいオブジェクトを返す純粋関数で表現する。

## 目次

1. [不変集約の実装](#1-不変集約の実装)
2. [ID参照パターン](#2-id参照パターン)
3. [スマートコンストラクタ](#3-スマートコンストラクタ)
4. [不変条件の検証](#4-不変条件の検証)
5. [ドメインイベント](#5-ドメインイベント)
6. [楽観的ロック](#6-楽観的ロック)
7. [集約ルート経由のアクセス](#7-集約ルート経由のアクセス)

---

## 1. 不変集約の実装

集約の状態ごとに独立した型を定義し、`kind` を判別子とするユニオン型にまとめる。
関連する遷移関数は同名のコンパニオンオブジェクトに集約する。

```typescript
// Good: 状態ごとの型 + コンパニオンオブジェクト
type DraftOrder = Readonly<{
  kind: "DraftOrder";
  id: OrderId;
  customerId: CustomerId;
  items: ReadonlyArray<OrderItem>;
}>;

type ConfirmedOrder = Readonly<{
  kind: "ConfirmedOrder";
  id: OrderId;
  customerId: CustomerId;
  items: ReadonlyArray<OrderItem>;
  confirmedAt: Date;
}>;

type Order = DraftOrder | ConfirmedOrder;

const Order = {
  addItem: (order: DraftOrder, item: OrderItem): DraftOrder => ({
    ...order,
    items: [...order.items, item],
  }),

  confirm: (order: DraftOrder, now: Date): ConfirmedOrder => ({
    kind: "ConfirmedOrder",
    id: order.id,
    customerId: order.customerId,
    items: order.items,
    confirmedAt: now,
  }),
} as const;
```

```typescript
// Bad: 可変な集約（クラス + ミューテーション）
class Order {
  private items: OrderItem[] = [];
  constructor(readonly id: string) {}
  addItem(item: OrderItem): void {
    this.items.push(item); // 内部状態を破壊的に変更
  }
  confirm(): void {
    this.status = "confirmed"; // どの状態から呼べるか型で表現できない
  }
}
```

引数型が遷移元の状態を制約するため、「確定済み注文への明細追加」のような不正な操作は
コンパイルエラーになる。実行時チェックは不要になる。

`interface` ではなく `type` を使う（declaration merging による意図しない型の変化を防ぐ）。
スプレッド構文 `...order` で既存値を引き継ぐため、フィールド追加時の修正漏れも起きない。

## 2. ID参照パターン

他の集約とは直接参照ではなくIDで関連を持つ。IDは Branded Type で区別する。

```typescript
import { z } from "zod";

export const OrderIdBrand = Symbol();
const OrderIdSchema = z.string().uuid().brand<typeof OrderIdBrand>();
export type OrderId = z.infer<typeof OrderIdSchema>;

export const CustomerIdBrand = Symbol();
const CustomerIdSchema = z.string().uuid().brand<typeof CustomerIdBrand>();
export type CustomerId = z.infer<typeof CustomerIdSchema>;

// Good: IDによる間接参照
type DraftOrder = Readonly<{
  kind: "DraftOrder";
  id: OrderId;
  customerId: CustomerId; // IDのみ保持
  items: ReadonlyArray<OrderItem>;
}>;

// Bad: 直接参照
type DraftOrder = Readonly<{
  kind: "DraftOrder";
  id: OrderId;
  customer: Customer; // 他の集約を直接参照
  items: ReadonlyArray<OrderItem>;
}>;
```

## 3. スマートコンストラクタ

生成はコンパニオンオブジェクトの `create` / `parse` に一元化し、不変条件を検証して
Result型を返す。ドメイン層では例外を投げない。

```typescript
import { ok, err, Result } from "neverthrow";

type EmptyOrderError = Readonly<{ kind: "EmptyOrder"; orderId: OrderId }>;
type NonPositiveQuantityError = Readonly<{
  kind: "NonPositiveQuantity";
  orderId: OrderId;
  itemId: OrderItemId;
}>;
type CreateOrderError = EmptyOrderError | NonPositiveQuantityError;

const Order = {
  create: (
    id: OrderId,
    customerId: CustomerId,
    items: ReadonlyArray<OrderItem>,
  ): Result<DraftOrder, CreateOrderError> => {
    if (items.length === 0) {
      return err({ kind: "EmptyOrder", orderId: id });
    }
    const nonPositive = items.find((item) => item.quantity <= 0);
    if (nonPositive !== undefined) {
      return err({ kind: "NonPositiveQuantity", orderId: id, itemId: nonPositive.id });
    }
    return ok({ kind: "DraftOrder", id, customerId, items });
  },
} as const;
```

リポジトリからの復元は、永続化データをスキーマで parse して型を再構築する
（`as` による型アサーションは禁止。境界防御はバリデーションライブラリのスキーマで行う）。

## 4. 不変条件の検証

不変条件の検証はスマートコンストラクタと遷移関数に集約する。生成・遷移がすべて
検証済みの関数を経由するため、不正な状態のオブジェクトは存在し得ない。

```typescript
const Order = {
  // 遷移関数が Result を返し、不変条件違反を型付きエラーで表現する
  addItem: (
    order: DraftOrder,
    item: OrderItem,
  ): Result<DraftOrder, NonPositiveQuantityError> =>
    item.quantity > 0
      ? ok({ ...order, items: [...order.items, item] })
      : err({ kind: "NonPositiveQuantity", orderId: order.id, itemId: item.id }),
} as const;
```

一度検証を通った値の再検証はしない。ドメイン層内部では型を信頼する
（`DraftOrder` 型の値が渡ってきた時点で不変条件は満たされている）。

## 5. ドメインイベント

集約の状態遷移に伴うビジネス上重要な出来事をドメインイベントとして記録する。
イベントは不変なレコードとして表現する。

```typescript
type DomainEvent<TName extends string, TPayload> = Readonly<{
  eventId: string;
  eventAt: Date;
  eventName: TName;
  payload: TPayload;
  aggregateId: string;
  aggregateName: string;
}>;

type OrderConfirmedEvent = DomainEvent<
  "OrderConfirmed",
  { orderId: OrderId; customerId: CustomerId }
>;
```

イベントの生成はユースケース層の責務とし、状態とイベントは同一トランザクションで
永続化する（Outboxパターン）。この原子性はストアのインターフェースにも表現する。

```typescript
type OrderStore = Readonly<{
  save: (
    state: ConfirmedOrder,
    events: ReadonlyArray<OrderConfirmedEvent>,
  ) => ResultAsync<void, RepositoryError>;
}>;
```

`save` を一つの関数に閉じることで、「状態は更新されたがイベントは発行されない」
中途半端な書き込みを構造的に不可能にする。

## 6. 楽観的ロック

並行更新の衝突検出が必要な場合にのみバージョン番号を持たせる。

```typescript
type DraftOrder = Readonly<{
  kind: "DraftOrder";
  id: OrderId;
  customerId: CustomerId;
  items: ReadonlyArray<OrderItem>;
  version: number; // 並行制御用
}>;

// リポジトリ側でバージョンチェック
// UPDATE orders SET ... WHERE id = ? AND version = ?
```

## 7. 集約ルート経由のアクセス

内部要素の操作は集約ルートのコンパニオン関数を経由する。

```typescript
// Good: 集約ルートのコンパニオン関数経由
const updated = Order.updateItemQuantity(order, itemId, newQuantity);

// Bad: 内部オブジェクトを直接操作
order.items.find((item) => item.id === itemId)?.updateQuantity(newQuantity);
```

`Readonly<>` と `ReadonlyArray<>` により内部要素への破壊的操作はコンパイルエラーに
なるため、防御的コピーは不要。
