# TypeScript実装パターン

## 完全な実装例

`Readonly<>` な型 + コンパニオンオブジェクトで実装する。すべての操作は純粋関数であり、
変更系の操作は新しいインスタンスを返す。

```typescript
import { ok, err, Result } from "neverthrow";

type Orders = Readonly<{
  values: ReadonlyArray<Order>;
}>;

type EmptyOrdersError = Readonly<{ kind: "EmptyOrders" }>;

const Orders = {
  of: (values: ReadonlyArray<Order>): Orders => ({ values }),

  empty: (): Orders => ({ values: [] }),

  // 制約付きの生成はスマートコンストラクタで（例: 空を許さない）
  createNonEmpty: (
    values: ReadonlyArray<Order>,
  ): Result<Orders, EmptyOrdersError> =>
    values.length > 0 ? ok({ values }) : err({ kind: "EmptyOrders" }),

  // 集計
  totalAmount: (orders: Orders): Money =>
    orders.values.map((order) => order.amount).reduce(Money.add, Money.zero),

  count: (orders: Orders): number => orders.values.length,

  // フィルタリング（新しいインスタンスを返す）
  pending: (orders: Orders): Orders => ({
    values: orders.values.filter(Order.isPending),
  }),

  overdue: (orders: Orders, now: Date): Orders => ({
    values: orders.values.filter(Order.isOverdue(now)),
  }),

  // 検索
  findById: (orders: Orders, id: OrderId): Order | undefined =>
    orders.values.find((order) => order.id === id),

  // 不変な追加
  add: (orders: Orders, order: Order): Orders => ({
    values: [...orders.values, order],
  }),

  // 不変な削除
  remove: (orders: Orders, id: OrderId): Orders => ({
    values: orders.values.filter((order) => order.id !== id),
  }),

  // 状態判定
  isEmpty: (orders: Orders): boolean => orders.values.length === 0,

  hasOverdue: (orders: Orders, now: Date): boolean =>
    orders.values.some(Order.isOverdue(now)),
} as const;
```

要素側のコンパニオンオブジェクトに述語を定義し、宣言的に組み合わせる。
時刻に依存する述語は `now` を引数で受け取る（テストで時刻を固定できる）。

```typescript
const Order = {
  isPending: (order: Order) => order.kind === "Pending",
  isOverdue: (now: Date) => (order: Order) =>
    order.kind === "Pending" && order.dueDate.getTime() < now.getTime(),
} as const;
```

## 走査・変換

内部配列を直接公開する代わりに、変換関数を提供する。

```typescript
const Orders = {
  // 射影が必要な場合は map を提供
  map: <T>(orders: Orders, f: (order: Order) => T): ReadonlyArray<T> =>
    orders.values.map(f),
} as const;

// 使用例: 表示用の変換
const summaries = Orders.map(orders, Order.toSummary);
```

`values` プロパティは `ReadonlyArray<>` であるため、外部から参照されても破壊的変更は
できない。ただし、外部での `filter` / `reduce` の散在（Askパターン）を見つけたら
コンパニオン関数への集約を検討する。

## テストパターン

フィクスチャは `as const satisfies Type` で定義し、判別子のリテラル型を保つ。

```typescript
import { describe, it, expect } from "vitest";

const pendingOrder = {
  kind: "Pending",
  id: "order-1" as OrderId,
  amount: Money.of(100),
} as const satisfies Order;

describe("Orders", () => {
  it("空のコレクションを作成できる", () => {
    const orders = Orders.empty();
    expect(Orders.isEmpty(orders)).toBe(true);
    expect(Orders.count(orders)).toBe(0);
  });

  it("合計金額を計算できる", () => {
    const orders = Orders.of([
      { ...pendingOrder, amount: Money.of(100) },
      { ...pendingOrder, id: "order-2" as OrderId, amount: Money.of(200) },
    ]);
    expect(Orders.totalAmount(orders)).toEqual(Money.of(300));
  });

  it("ステータスでフィルタできる", () => {
    const orders = Orders.of([pendingOrder, completedOrder]);
    expect(Orders.count(Orders.pending(orders))).toBe(1);
  });

  it("追加しても元のコレクションは変わらない", () => {
    const original = Orders.of([pendingOrder]);
    const added = Orders.add(original, completedOrder);

    expect(Orders.count(original)).toBe(1);
    expect(Orders.count(added)).toBe(2);
  });
});
```

## リファクタリング手順

### Step 1: 型とコンパニオンオブジェクトの作成

```typescript
// 最小限のラッパーから始める
type Orders = Readonly<{
  values: ReadonlyArray<Order>;
}>;

const Orders = {
  of: (values: ReadonlyArray<Order>): Orders => ({ values }),
} as const;
```

### Step 2: 既存コードの置換

```typescript
// 変更前
const orders: ReadonlyArray<Order> = await orderRepository.findAll();

// 変更後
const orders = Orders.of(await orderRepository.findAll());
const list = orders.values; // 一時的に直接参照で移行
```

### Step 3: ロジックの移動

```typescript
// 外部にあるロジックを見つける
const total = orders.values.reduce((sum, o) => sum + o.amount, 0);

// コンパニオンオブジェクトに移動
const total = Orders.totalAmount(orders);
```

### Step 4: 直接参照の解消

外部の集計・フィルタロジックをすべてコンパニオン関数へ移動したら、呼び出し側に残る
`orders.values` への直接参照を新しい関数呼び出しに置き換える。
