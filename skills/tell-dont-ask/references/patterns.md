# Tell, Don't Ask - TypeScriptパターン

関数型ドメインモデリング（判別可能ユニオン + コンパニオンオブジェクト + Result型）における
Tell, Don't Ask の適用パターン。「命じる」相手はコンパニオンオブジェクトの関数であり、
判断ロジックを呼び出し側に散在させないことが核心となる。

## 目次

1. [状態遷移の内部化](#1-状態遷移の内部化)
2. [判定ロジックのコンパニオン関数化](#2-判定ロジックのコンパニオン関数化)
3. [判別可能ユニオンによる分岐の集約](#3-判別可能ユニオンによる分岐の集約)
4. [コレクション操作の委譲](#4-コレクション操作の委譲)
5. [デメテルの法則違反の修正](#5-デメテルの法則違反の修正)
6. [リファクタリング手順](#リファクタリング手順)

---

## 1. 状態遷移の内部化

呼び出し側が状態を調べて判断し外部から更新するのではなく、遷移関数をコンパニオン
オブジェクトに集約する。引数型が遷移元の状態を制約するため、判定の大半は型チェックに
置き換わる。

```typescript
type PendingOrder = Readonly<{
  kind: "PendingOrder";
  id: OrderId;
  total: number;
}>;

type ProcessingOrder = Readonly<{
  kind: "ProcessingOrder";
  id: OrderId;
  total: number;
}>;

type Order = PendingOrder | ProcessingOrder;

// ❌ Ask: 呼び出し側が状態を調べて判断し、遷移ルールが呼び出し側に漏れる
const processOrder = (order: Order): Order =>
  order.kind === "PendingOrder" && order.total > 0
    ? { ...order, kind: "ProcessingOrder" }
    : order;

// ✅ Tell: 遷移関数をコンパニオンオブジェクトに集約。引数型が遷移元を制約する
const Order = {
  startProcessing: (order: PendingOrder): ProcessingOrder => ({
    ...order,
    kind: "ProcessingOrder",
  }),
} as const;
```

## 2. 判定ロジックのコンパニオン関数化

型で表現しきれないビジネスルール（残高チェック等）は、コンパニオン関数の内部で判定し、
Result型で結果を返す。呼び出し側は判断せず、命じて結果を受け取るだけになる。

```typescript
import { ok, err, Result } from "neverthrow";

type ActiveAccount = Readonly<{
  kind: "ActiveAccount";
  id: AccountId;
  balance: number;
}>;

type InsufficientBalanceError = Readonly<{
  kind: "InsufficientBalance";
  accountId: AccountId;
  requested: number;
  balance: number;
}>;

// ❌ Ask: 呼び出し側が残高を調べてから引き出す（判定ロジックが散在する）
const processPayment = (account: ActiveAccount, amount: number): ActiveAccount =>
  account.balance >= amount
    ? { ...account, balance: account.balance - amount }
    : account;

// ✅ Tell: 判定と更新をコンパニオン関数に閉じ込め、失敗は型付きエラーで返す
const Account = {
  withdraw: (
    account: ActiveAccount,
    amount: number,
  ): Result<ActiveAccount, InsufficientBalanceError> =>
    account.balance >= amount
      ? ok({ ...account, balance: account.balance - amount })
      : err({
          kind: "InsufficientBalance",
          accountId: account.id,
          requested: amount,
          balance: account.balance,
        }),
} as const;
```

凍結中の口座から引き出せないといった状態依存のルールは、`ActiveAccount` のように
引数型で表現し、実行時判定を型チェックに置き換える。

## 3. 判別可能ユニオンによる分岐の集約

`kind` による分岐が呼び出し側のあちこちに現れるのは Ask パターンの兆候。分岐を
コンパニオン関数に集約し、`assertNever` で網羅性を保証する。

```typescript
type GoldCustomer = Readonly<{ kind: "Gold"; purchaseAmount: number }>;
type SilverCustomer = Readonly<{ kind: "Silver"; purchaseAmount: number }>;
type RegularCustomer = Readonly<{ kind: "Regular"; purchaseAmount: number }>;
type Customer = GoldCustomer | SilverCustomer | RegularCustomer;

// ❌ Ask: 割引率の分岐が呼び出し側に散在する（追加時に全箇所の修正が必要）
const discount =
  customer.kind === "Gold"
    ? customer.purchaseAmount * 0.2
    : customer.kind === "Silver"
      ? customer.purchaseAmount * 0.1
      : 0;

// ✅ Tell: 分岐をコンパニオン関数に集約
const Customer = {
  calculateDiscount: (customer: Customer): number => {
    switch (customer.kind) {
      case "Gold":
        return customer.purchaseAmount * 0.2;
      case "Silver":
        return customer.purchaseAmount * 0.1;
      case "Regular":
        return 0;
      default:
        return assertNever(customer);
    }
  },
} as const;

const discount = Customer.calculateDiscount(customer);
```

### 「値なし」も状態としてモデリングする

`undefined` 判定の分岐が呼び出し側に散在するのは Null チェック版の Ask パターン。
未登録も判別可能ユニオンの一状態として表現し、処理をコンパニオン関数に集約する。

```typescript
type RegisteredAddress = Readonly<{ kind: "Registered"; city: string; street: string }>;
type UnregisteredAddress = Readonly<{ kind: "Unregistered" }>;
type Address = RegisteredAddress | UnregisteredAddress;

// ❌ Ask: undefined 判定が呼び出し側に散在
const label = user.address !== undefined ? formatAddress(user.address) : "住所未登録";

// ✅ Tell: 未登録も状態として持ち、整形をコンパニオン関数に集約
const Address = {
  format: (address: Address): string => {
    switch (address.kind) {
      case "Registered":
        return `${address.city} ${address.street}`;
      case "Unregistered":
        return "住所未登録";
      default:
        return assertNever(address);
    }
  },
} as const;

const label = Address.format(user.address);
```

## 4. コレクション操作の委譲

コレクションを取得して外部で集計するのではなく、コレクションを持つ型のコンパニオン
関数に集計を任せる。内部は `filter` / `map` / `reduce` で宣言的に書く。

```typescript
type Cart = Readonly<{
  id: CartId;
  items: ReadonlyArray<CartItem>;
}>;

const CartItem = {
  isActive: (item: CartItem) => item.kind === "Active",
} as const;

// ❌ Ask: 集計ロジックが呼び出し側に漏れる
const activeItems = cart.items.filter((item) => item.kind === "Active");
const total = activeItems.reduce((sum, item) => sum + item.price, 0);

// ✅ Tell: コンパニオン関数に集計を任せる
const Cart = {
  activeTotal: (cart: Cart): number =>
    cart.items
      .filter(CartItem.isActive)
      .reduce((sum, item) => sum + item.price, 0),
} as const;

const total = Cart.activeTotal(cart);
```

## 5. デメテルの法則違反の修正

ネストした構造を連鎖参照で掘り進むのではなく、各レベルに委譲関数を用意する。

```typescript
// ❌ Ask (Train Wreck): Order の内部構造への知識が呼び出し側に漏れる
const city = order.shippingAddress.city;
const label = `${order.shippingAddress.city} ${order.shippingAddress.street}`;

// ✅ Tell: 必要な情報を直接返すコンパニオン関数を提供
const Order = {
  shippingCity: (order: Order): string => order.shippingAddress.city,
  shippingLabel: (order: Order): string =>
    Address.format(order.shippingAddress),
} as const;

const city = Order.shippingCity(order);
```

単純な1段のプロパティ参照（表示目的など）は許容される。問題になるのは、内部構造への
知識を前提とした多段の掘り下げと、その後の判断ロジックである。

---

## リファクタリング手順

### Step 1: Askパターンの特定

```
検索対象:
- プロパティ参照後の if 文（判断ロジックの散在）
- kind による分岐が複数の呼び出し側に重複
- ループや reduce によるコレクション集計の散在
- 連鎖的なプロパティ参照 (a.b.c.d)
```

### Step 2: 責任の分析

```
問い:
1. この判定ロジックは誰の責任か？
2. このデータを持っているのは誰か？
3. この処理は他の場所でも重複していないか？
4. この判定は引数型（状態の型）で置き換えられないか？
```

### Step 3: コンパニオン関数への移動

```
変換パターン:
1. 判定・遷移ロジックをデータ所有者のコンパニオンオブジェクトに移動
2. 状態依存のルールは引数型（判別可能ユニオンの個別状態）で制約
3. 失敗しうる操作は Result 型を返す
4. 呼び出し側を更新し、散在していた分岐を削除
```

### Step 4: テストの更新

```
確認事項:
- 振る舞いが変わっていないこと
- 新しいコンパニオン関数が正しく動作すること
- エッジケースが網羅されていること（assertNever で網羅性を担保）
```

---

## 警戒すべきシグナル

| シグナル | 対応 |
|----------|------|
| プロパティ参照後の `if` 文 | 判定関数をコンパニオンオブジェクトに追加 |
| `{ ...obj, x: obj.x + n }` の散在 | 操作関数をコンパニオンオブジェクトに追加 |
| `a.b.c.doD()` | 委譲関数を各レベルに追加 |
| `switch (obj.kind)` の重複 | コンパニオン関数に分岐を集約し `assertNever` で網羅 |
| `for` / `reduce` + アキュムレータの散在 | 集計関数をコレクション所有者に追加 |
