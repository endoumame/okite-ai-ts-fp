---
name: first-class-collection
description: >-
  ファーストクラスコレクションパターンの設計・実装を支援。コレクションをラップする専用の型と
  コンパニオンオブジェクトの設計、ドメインロジックの集約、不変性の確保をガイド。コードレビュー、
  新規実装、リファクタリング時にコレクション操作ロジックが散在している場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「コレクションをラップしたい」「リストのロジックを集約」「ファーストクラスコレクション」
  「コレクション操作が散在」「Order[]をOrders型に」といったコレクション設計関連リクエストで起動。
---

# First Class Collection

コレクションをラップする専用の型を定義し、ドメインロジックをコンパニオンオブジェクトに集約する。

## 核心原則

**コレクションをラップする型は、コレクション以外のプロパティを持たない。**
（ThoughtWorks Anthology, Object Calisthenics Rule 4）

| アプローチ | 特徴 | 問題 |
|-----------|------|------|
| 生のコレクション | `ReadonlyArray<Order>` | ロジック散在、ドメイン概念の欠如 |
| ファーストクラス | `Orders` 型 + コンパニオン | 責任集約、ドメイン表現、不変性保証 |

## 判断フロー

```
コレクション型のプロパティ/変数
    ↓
ビジネスロジック（集計/フィルタ/バリデーション）が必要か？
    ├─ YES → ファーストクラスコレクション化を検討
    │         ├─ 同じ操作が複数箇所にあるか？ → 必須
    │         └─ 1箇所のみ → 将来性を考慮して判断
    └─ NO → 生のコレクションで可
```

## アンチパターン検出

以下のパターンを見つけたら変換を検討：

```
❌ orders.filter(o => o.kind === "Pending")            // 複数箇所で同じフィルタ
❌ items.reduce((sum, i) => sum + i.price, 0)          // 呼び出し側で集計
❌ if (users.length === 0) throw new Error(...)        // バリデーション散在
❌ for (const o of orders) { if (isOverdue(o)) ... }   // 外部でループ処理
❌ orders.push(order)                                   // 破壊的変更
```

## 変換パターン

### 1. 基本構造

コレクションを `Readonly<>` な型でラップし、操作はコンパニオンオブジェクトの純粋関数として定義する。

```typescript
// ❌ 生のコレクション
const orders: ReadonlyArray<Order> = [...];

// ✅ ファーストクラスコレクション
type Orders = Readonly<{
  values: ReadonlyArray<Order>;
}>;

const Orders = {
  of: (values: ReadonlyArray<Order>): Orders => ({ values }),

  // ドメインロジックをここに集約
} as const;
```

### 2. 集計ロジックの集約

```typescript
// ❌ 呼び出し側で集計
const total = orders.values.reduce((sum, order) => sum + order.amount, 0);

// ✅ コンパニオンオブジェクトに集約
const Orders = {
  totalAmount: (orders: Orders): Money =>
    orders.values
      .map((order) => order.amount)
      .reduce(Money.add, Money.zero),
} as const;
```

### 3. フィルタリングの内部化

```typescript
// ❌ 外部でフィルタリング
const pending = orders.values.filter((o) => o.kind === "Pending");

// ✅ ドメイン用語で関数化（コンパニオン述語を利用した宣言的スタイル）
const Orders = {
  pending: (orders: Orders): Orders => ({
    values: orders.values.filter(Order.isPending),
  }),
} as const;
```

### 4. バリデーションの集約

生成をスマートコンストラクタに一元化し、制約違反は Result 型で返す（例外を投げない）。

```typescript
import { ok, err, Result } from "neverthrow";

type EmptyOrdersError = Readonly<{ kind: "EmptyOrders" }>;

// ❌ 外部でバリデーション
if (orders.length === 0) {
  throw new Error("注文がありません");
}

// ✅ スマートコンストラクタで検証
const Orders = {
  create: (values: ReadonlyArray<Order>): Result<Orders, EmptyOrdersError> =>
    values.length > 0 ? ok({ values }) : err({ kind: "EmptyOrders" }),
} as const;
```

### 5. 不変な追加操作

```typescript
// ❌ 破壊的変更
orders.values.push(newOrder); // ReadonlyArray ならコンパイルエラー

// ✅ 新しいインスタンスを返す
const Orders = {
  add: (orders: Orders, order: Order): Orders => ({
    values: [...orders.values, order],
  }),
} as const;
```

`Readonly<>` / `ReadonlyArray<>` で定義しているため、破壊的操作はコンパイルエラーになる。
防御的コピーは不要。

## 設計指針

### ファーストクラスコレクション化すべきもの

- ドメインで名前がつくコレクション（「注文一覧」「在庫リスト」等）
- 集計・フィルタリング・検証ロジックを持つ
- 複数箇所から同じ操作をされる
- ビジネスルールに関わる制約がある

### 生のコレクションで良いもの

- 純粋なデータ転送（DTO内のリスト）
- フレームワーク/ライブラリの制約
- 一時的な中間データ
- ロジックが不要な単純なグループ化

## レビュー観点

1. **ロジック散在**: 同じコレクション操作が複数箇所にないか
2. **ドメイン概念**: コレクションにビジネス上の名前があるか
3. **不変性**: `ReadonlyArray<>` で定義され、操作が新しいインスタンスを返しているか
4. **責任**: Tell, Don't Askに従っているか

## 関連原則

| 原則 | 関係 |
|------|------|
| Tell, Don't Ask | コレクションに問い合わせず命じる |
| 単一責任原則 | コレクション操作を一箇所に集約 |
| DRY | 重複するコレクション操作を排除 |
| カプセル化 | 操作をコンパニオンオブジェクトに集約 |

## 詳細ガイドライン

詳細パターン、走査・変換の実装、テスト方法は [references/patterns.md](references/patterns.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `tell-dont-ask`: コレクションに命じるパターンの基盤原則
- `law-of-demeter`: コレクション内部への直接アクセスを防ぐ原則
- `intent-based-dedup`: 同じ構造のコレクションでも意図が異なれば共通化しない判断
