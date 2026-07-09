---
name: repository-placement
description: >-
  リポジトリインターフェースの配置場所に関するガイド。クリーンアーキテクチャにおいて
  リポジトリインターフェースをドメイン層ではなくユースケース層に配置すべき理由を解説。
  ドメインモデルとリポジトリの結合防止、構造による設計意図の強制を主眼とする。
  トリガー：「リポジトリをどこに置く」「リポジトリインターフェースの配置」「ドメイン層にリポジトリ」
  「クリーンアーキテクチャでリポジトリ」等のリポジトリ配置関連リクエストで起動。
---

# リポジトリインターフェースの配置

## 結論

**リポジトリインターフェースはユースケース層に置く。ドメイン層には置かない。**

## なぜドメイン層に置くと問題か

### 物理的な近さが結合を誘発する

同じ層にあると、ドメインモデルがリポジトリを使いやすくなる：

```typescript
// ❌ 集約の遷移関数の中でリポジトリを使ってしまう
const Order = {
  withRelatedOrder: (
    order: Order,
    relatedId: OrderId,
    repo: OrderRepository, // ← 同じ層にあるから気軽に渡してしまう
  ): ResultAsync<Order, RepositoryError> =>
    repo
      .findById(relatedId)
      .map((related) => ({ ...order, relatedOrders: [...order.relatedOrders, related] })),
} as const;
```

```typescript
// ❌ ドメインサービスがリポジトリだらけになる
const orderPricing = (
  orderRepo: OrderRepository,
  customerRepo: CustomerRepository,
  productRepo: ProductRepository,
  inventoryRepo: InventoryRepository,
  // リポジトリの注入が増え続ける
) => ({ ... });
```

### ドメインが「永続化」を知ってしまう

```typescript
// ドメイン層にこれがあるということは...
type OrderRepository = Readonly<{
  store: (order: Order) => ResultAsync<void, RepositoryError>; // ← 「保存」という概念を知っている
  findById: (id: OrderId) => ResultAsync<Order | undefined, RepositoryError>; // ← 「取得」という概念を知っている
}>;
```

ドメインモデルは**純粋なビジネスルール**だけを持つべき。

## ユースケース層に置く利点

### 構造が設計意図を強制する

```
[ドメイン層]              ← リポジトリをimportできない = 結合しない
     ↑
[ユースケース層]          ← リポジトリインターフェース定義（出力ポート）
     ↑
[インターフェースアダプタ層] ← リポジトリ実装（入力/出力アダプタ）
```

物理的な距離がガードレールになる：

- ドメインモデルからimportしにくい（別パッケージ/モジュール）
- 「リポジトリはユースケース層のポート」という意図が構造で伝わる
- 集約がIDで参照するルールを守りやすい

### 集約のID参照ルールを自然に守れる

```typescript
// ✅ 集約は他の集約をIDで参照
type Order = Readonly<{
  kind: "Order";
  id: OrderId;
  customerId: CustomerId; // Customer実体ではなくID
  productIds: ReadonlyArray<ProductId>;
}>;

// ユースケース層でリポジトリを使って解決
const placeOrderUseCase =
  (orderRepo: OrderRepository, customerRepo: CustomerRepository) =>
  (command: PlaceOrderCommand) =>
    customerRepo
      .findById(command.customerId) // ユースケース層で必要な集約を取得
      .andThen(ensureFound(command.customerId))
      .map((customer) => /* ... */);
```

## 検出パターン

### ドメイン層にリポジトリがある兆候

```
domain/
  order/
    order.ts
    order-repository.ts  ← ❌ ここにある
```

### インターフェースアダプタ層にリポジトリインターフェースがある兆候

```
interface-adapters/
  repositories/
    order-repository.ts  ← ❌ ここにある（インターフェース定義が実装側にある）
```

### 正しい配置

```
domain/
  order/
    order.ts       ← type Order + コンパニオンオブジェクト
    order-id.ts    ← type OrderId + コンパニオンオブジェクト

usecases/  (または application/, interactor/)
  order/
    order-repository.ts       ← インターフェース定義（type OrderRepository）

interface-adapters/  (または adapters/, infra/)
  repositories/
    pg-order-repository.ts    ← 実装
```

## DDDとの関係

**DDDの伝統的解釈**では、リポジトリはドメインの一部（集約のライフサイクル管理）とされる。

**しかし実践上は**、ドメイン層に置くと結合が生まれやすい。クリーンアーキテクチャの規約では、
リポジトリインターフェースはユースケース層の出力ポートとして扱う。

| アプローチ | メリット | デメリット |
|-----------|---------|-----------|
| ドメイン層に配置 | DDDの教科書通り | 結合が生まれやすい |
| ユースケース層に配置 | 規約に一致/依存方向が明確 | DDDの純粋主義と異なる |

**推奨**: ユースケース層に配置し、構造でガードする。

## レビューチェックリスト

1. **配置確認**: リポジトリインターフェースがユースケース層にあるか？
2. **結合確認**: ドメインモデル（エンティティ/集約）がリポジトリをimportしていないか？
3. **ID参照確認**: 集約が他の集約を実体ではなくIDで参照しているか？

## 参考

- Martin, Robert C. "Clean Architecture" (2017)
- Vernon, Vaughn. "Implementing Domain-Driven Design" (2013)

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `clean-architecture`: リポジトリ配置の基盤となる4層アーキテクチャ
- `aggregate-design`: リポジトリが対応する集約の設計ルール
- `repository-design`: リポジトリの命名・CQS・メソッド設計
