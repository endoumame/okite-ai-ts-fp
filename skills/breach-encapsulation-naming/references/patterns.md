# Breach Encapsulation Naming - TypeScriptパターン

## 目次

1. [基本実装](#基本実装)
2. [Sensitive型との連携](#sensitive型との連携)
3. [永続化層での使用](#永続化層での使用)
4. [リファクタリング手順](#リファクタリング手順)

---

## 基本実装

集約のコンパニオンオブジェクトで、ビジネスロジック（Tellパターン）と
内部表現の取り出し（breachパターン）を明確に分ける。

```typescript
import { ok, err, Result } from "neverthrow";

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
  // ========================================
  // ビジネスロジック（Tellパターン）
  // ========================================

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

  isConfirmed: (order: Order) => order.kind === "ConfirmedOrder",

  containsProduct: (order: Order, productId: ProductId): boolean =>
    order.items.some((item) => item.productId === productId),

  totalAmount: (order: Order): Money =>
    order.items.map((item) => item.amount).reduce(Money.add, Money.zero),

  // ========================================
  // カプセル化を破る取り出し関数（永続化/シリアライズ用）
  // ========================================

  breachEncapsulationOfItems: (order: Order): ReadonlyArray<OrderItem> =>
    order.items,

  breachEncapsulationOfStatus: (order: Order): Order["kind"] => order.kind,
} as const;
```

呼び出し側の使い分け：

```typescript
// ✅ ユースケース層: Tellパターンのみを使用
const confirmed = Order.confirm(draft, now);
const total = Order.totalAmount(order);

// ❌ ユースケース層で breach を使うのは違反
const items = Order.breachEncapsulationOfItems(order); // レビューで指摘対象
const total = items.reduce((sum, item) => sum + item.amount, 0);
```

## Sensitive型との連携

PII は `Sensitive<T>` で包み、シリアライズ時に自動マスクする。`unwrap` の呼び出しは
永続化層・外部送信境界に限定し、それ以外での使用は breach と同様にレビューで検出する。

```typescript
type Patient = Readonly<{
  id: PatientId;
  name: Sensitive<string>;
  email: Sensitive<string>;
}>;

// ✅ 永続化層: unwrap は行変換関数の内部のみで使用
const toRow = (patient: Patient): PatientRow => ({
  id: patient.id,
  name: patient.name.unwrap(),
  email: patient.email.unwrap(),
});

// ❌ ドメイン層・ユースケース層での unwrap は違反
if (patient.email.unwrap().endsWith("@example.com")) { ... }
```

## 永続化層での使用

```typescript
type OrderRow = Readonly<{
  id: string;
  customerId: string;
  status: string;
  items: ReadonlyArray<OrderItemRow>;
}>;

const toRow = (order: Order): OrderRow => ({
  id: order.id,
  customerId: order.customerId,
  status: Order.breachEncapsulationOfStatus(order),
  items: Order.breachEncapsulationOfItems(order).map(toItemRow),
});

const orderStore: OrderStore = {
  save: (order, events) =>
    ResultAsync.fromPromise(
      db.transaction(async (tx) => {
        await tx.upsert("orders", toRow(order));
        await tx.insertAll("outbox", events.map(toEventRow));
      }),
      (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
    ),
};
```

復元時は逆に、行データをスキーマで parse してドメイン型を再構築する
（`as` による型アサーションは使わない）。

```typescript
const findById = (id: OrderId): ResultAsync<Order | undefined, RepositoryError> =>
  ResultAsync.fromPromise(
    db.selectOne("orders", { id }),
    (cause): RepositoryError => ({ kind: "RepositoryError", cause }),
  ).map((row) => (row === undefined ? undefined : OrderSchema.parse(row)));
```

## リファクタリング手順

### Step 1: 既存の投影・取り出し関数を特定

ドメイン層のソースコードを検索し、内部表現を暴露する関数を特定する。

**検索パターン例**:

| 検索パターン | 対象 |
|-------------|------|
| `toProps\|raw\(\)\|internal` | 無名の投影関数 |
| `\.unwrap\(\)` | Sensitive の取り出し |
| `\.items\b` などの内部コレクション直接参照 | 呼び出し側の構造依存 |

### Step 2: 使用箇所を分類

| 使用箇所 | 対応 |
|----------|------|
| 永続化層 | `breachEncapsulationOf` に変更 |
| シリアライズ | `breachEncapsulationOf` に変更 |
| テスト | `breachEncapsulationOf` に変更 |
| ビジネスロジック | Tellパターン（コンパニオン関数）に変換 |

### Step 3: 段階的移行

```typescript
const Order = {
  // Step 3a: 新しい関数を追加
  breachEncapsulationOfItems: (order: Order): ReadonlyArray<OrderItem> =>
    order.items,

  // Step 3b: 古い投影関数に @deprecated を付与
  /** @deprecated breachEncapsulationOfItems を使用すること */
  rawItems: (order: Order): ReadonlyArray<OrderItem> => order.items,
} as const;

// Step 3c: 使用箇所を順次移行
// Step 3d: 古い関数を削除
```

### Step 4: 静的解析ルールの追加

```yaml
# ESLintカスタムルール例
- pattern: "breachEncapsulationOf.*\\)\\s*(===|!==|>|<)"
  message: "breachEncapsulationOf の結果で分岐しない。コンパニオン関数に判定を移動する"
- pattern: "breachEncapsulationOf"
  in: "src/domain/**, src/usecase/**"
  message: "ドメイン層・ユースケース層で breachEncapsulationOf を使用しない"
```
