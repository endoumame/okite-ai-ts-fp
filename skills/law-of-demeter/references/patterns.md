# Law of Demeter - TypeScriptパターン

関数型ドメインモデリング（判別可能ユニオン + コンパニオンオブジェクト）における
デメテルの法則の適用パターン。委譲は「委譲メソッド」ではなく「コンパニオンオブジェクトの
委譲関数」として実装する。

## 目次

1. [委譲関数の導入](#1-委譲関数の導入)
2. [条件判定の移動](#2-条件判定の移動)
3. [引数で渡す](#3-引数で渡す)
4. [計算責任の移動](#4-計算責任の移動)
5. [オプショナルチェーンの注意](#5-オプショナルチェーンの注意)
6. [依存の絞り込み](#6-依存の絞り込み)
7. [リファクタリング手順](#リファクタリング手順)

---

## 1. 委譲関数の導入

```typescript
// ❌ 違反: 配送先住所を整形するために内部構造を3段掘り下げる
const shippingLabel = (order: Order): Label =>
  formatAddress(order.customer.address);

// ✅ 修正: 各レベルのコンパニオンオブジェクトに委譲関数を追加
const shippingLabel = (order: Order): Label =>
  Order.shippingLabel(order);

const Order = {
  shippingLabel: (order: Order): Label =>
    Customer.shippingLabel(order.customer),
} as const;

const Customer = {
  shippingLabel: (customer: Customer): Label =>
    Address.format(customer.address),
} as const;
```

## 2. 条件判定の移動

```typescript
// ❌ 違反: 遠いオブジェクトの状態で分岐
const canShipToCustomer = (order: Order): boolean =>
  Country.isInShippableRegion(order.customer.address.country);

// ✅ 修正: 各レベルのコンパニオンオブジェクトに判定を持たせる
const canShipToCustomer = (order: Order): boolean =>
  Order.isShippable(order);

const Order = {
  isShippable: (order: Order): boolean =>
    Customer.isInShippableRegion(order.customer),
} as const;

const Customer = {
  isInShippableRegion: (customer: Customer): boolean =>
    Address.isInShippableRegion(customer.address),
} as const;

const Address = {
  isInShippableRegion: (address: Address): boolean =>
    Country.isShippable(address.country),
} as const;
```

## 3. 引数で渡す

```typescript
// ❌ 違反: ユースケースが内部構造を掘り下げて依存を取り出す
const sendReceipt = (order: Order) => {
  const sender = order.customer.notificationPreferences.emailSender;
  return sender.send(Order.toReceipt(order));
};

// ✅ 修正: 必要な依存を引数で受け取る（ユースケース層でのDI）
const sendReceipt = (order: Order, sender: EmailSender) =>
  sender.send(Order.toReceipt(order));
```

## 4. 計算責任の移動

```typescript
// ❌ 違反: 呼び出し側がモデルの内部を探索して計算
const orderSummaryTotal = (order: Order): number => {
  const rate = order.customer.membership.discountRate;
  return order.total * (1 - rate);
};

// ✅ 修正: 計算責任をコンパニオンオブジェクトに移動
const orderSummaryTotal = (order: Order): number =>
  Order.discountedTotal(order);

const Order = {
  discountedTotal: (order: Order): number =>
    order.total * (1 - Customer.discountRate(order.customer)),
} as const;
```

## 5. オプショナルチェーンの注意

```typescript
// ❌ 注意: オプショナルチェーンは実行時エラーを防ぐが、LoD違反は残る
const city = user?.address?.city;

// ✅ 修正: 委譲関数で構造を隠蔽（さらに良いのは「未登録」を状態としてモデリング）
const city = User.city(user);

const User = {
  city: (user: User): City | undefined => user.address?.city,
} as const;
```

`undefined` の分岐が呼び出し側に散在する場合は、tell-dont-ask スキルの
「値なしの状態モデリング」（判別可能ユニオンで未登録状態を表現）を適用する。

## 6. 依存の絞り込み

関数が構造全体を受け取って内部を掘り下げるのではなく、必要な部分だけを型で要求する。

```typescript
// ❌ 違反: 具象型の内部構造に依存
const notifyCustomer = (order: Order): ResultAsync<void, NotifyError> =>
  sendEmail(order.customer.contactInfo.email, "Order shipped");

// ✅ 修正: 必要な値だけを関数プロパティ型で要求
type NotificationTarget = Readonly<{
  notificationEmail: Email;
}>;

const notifyCustomer = (
  target: NotificationTarget,
): ResultAsync<void, NotifyError> =>
  sendEmail(target.notificationEmail, "Order shipped");

// 呼び出し側で必要な値だけを組み立てる
const target = { notificationEmail: Order.notificationEmail(order) } as const;
```

---

## リファクタリング手順

### Step 1: 違反箇所の特定

```
検索対象:
- ドット連鎖が2段以上のプロパティ参照（a.b.c）
- プロパティ連鎖の末尾での操作・分岐（a.b.c.doX(), if (a.b.c === ...)）
```

### Step 2: 例外の除外

```
以下は違反ではない:
- Result型パイプライン（.andThen().map()）などの流暢API
- 配列のコレクション操作（filter/map/reduce）
- DTO のフィールドアクセス
- 標準ライブラリの同一型メソッドチェーン
```

### Step 3: 委譲関数の設計

```
問い:
1. この連鎖は何を達成したいのか？（目的の特定）
2. 目的を表す関数名は何か？（命名）
3. どのコンパニオンオブジェクトがその関数を持つべきか？（責任の配置）
4. 中間オブジェクトにも委譲が必要か？（連鎖の分解）
```

### Step 4: 段階的な変換

```
手順:
1. 最も外側の型のコンパニオンオブジェクトに目的関数を追加
2. 中間の型のコンパニオンオブジェクトに必要な委譲関数を追加
3. 呼び出し側を新しい関数に変更
4. 他に同じ連鎖を使っている箇所を検索・変更
```

### Step 5: 検証

```
確認事項:
- 振る舞いが変わっていないこと
- 委譲関数が過剰でないこと（3個以内が目安）
- 新しい関数名が目的を適切に表していること
- テストが通ること
```

---

## 警戒すべきシグナル

| シグナル | 対応 |
|----------|------|
| `a.b.c` | 委譲関数を `A` のコンパニオンオブジェクトに追加 |
| `a.b.c.doD()` | 振る舞いを `A` のコンパニオンオブジェクトに移動 |
| `if (a.b.c === x)` | 判定関数を `A` のコンパニオンオブジェクトに追加 |
| オプショナルチェーン `a?.b?.c` | 委譲関数で隠蔽、または状態としてモデリング |
| 委譲関数が4個以上 | 設計見直し（責務の分割） |
