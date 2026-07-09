# TypeScriptガイダンス

DDDモジュールパターンをTypeScriptで適用する際の具体的な構造例。

## ディレクトリ構造

```
domain/
  order/
    index.ts          # 再エクスポートのみ
    order.ts          # type Order + const Order（コンパニオン）
    order-id.ts       # type OrderId + const OrderId
    order-item.ts
    order-status.ts
  customer/
    index.ts
    customer.ts
    customer-id.ts
    customer-name.ts
  pricing/
    index.ts
    pricing-policy.ts
    discount.ts
    money.ts
```

**ポイント**:
- ディレクトリ名は小文字のドメイン用語（ユビキタス言語の一部になる）
- 1概念1ファイル: 判別可能ユニオンの型とコンパニオンオブジェクトを同居させる
- `index.ts` は再エクスポート専用（型や関数を直接定義しない）
- リポジトリのインターフェース（type）はユースケース層に配置し、実装はインフラ層に配置

## ファイルの中身の例

```typescript
// domain/order/order-id.ts — Branded Type + コンパニオンオブジェクト
import { z } from "zod";

export const OrderIdBrand = Symbol();
const OrderIdSchema = z.string().uuid().brand<typeof OrderIdBrand>();
export type OrderId = z.infer<typeof OrderIdSchema>;

export const OrderId = {
  schema: OrderIdSchema,
  parse: (raw: string) => OrderIdSchema.safeParse(raw),
} as const;
```

```typescript
// domain/order/index.ts — 公開APIの再エクスポート
export { OrderId } from "./order-id";
export { Order } from "./order";
export { OrderItem } from "./order-item";
```

## アンチパターン

```
❌ domain/
     entities/        # 技術駆動パッケージング
     value-objects/
     types.ts         # 型の寄せ集めファイル
```

技術的な分類（entities/, value-objects/）ではなく、ドメイン用語（order/, customer/）で
モジュールを分ける。詳細は SKILL.md 本文を参照。
