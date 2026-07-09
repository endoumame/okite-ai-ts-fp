---
name: law-of-demeter
description: >-
  デメテルの法則（最小知識の原則）に基づくコードレビューと設計支援。オブジェクトの連鎖呼び出し
  （Train Wreck）を検出し、直接の友人とのみ会話する設計へ変換する。結合度の低減と
  変更容易性の向上を促進する。コードレビュー、新規実装、リファクタリング時に
  オブジェクト間の結合が深い場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「デメテルの法則」「連鎖呼び出しを減らしたい」「Train Wreckを直して」
  「結合度を下げたい」「ドット連鎖が多い」「最小知識の原則」「Law of Demeter」
  といったオブジェクト間結合関連リクエストで起動。
---

# Law of Demeter

直接の友人とだけ話せ。見知らぬ者に話しかけるな。

## 核心原則

**メソッドは「直接の友人」のメソッドだけを呼び出し、「友人の友人」には手を出さない。**

Karl Liebherr（1987年、ノースイースタン大学）が提唱。正式名称は「最小知識の原則（Principle of Least Knowledge）」。

| アプローチ | 特徴 | 問題 |
|-----------|------|------|
| 連鎖参照 | `a.b.c.doX()` | 内部構造に依存、変更に脆い |
| 委譲 | `A.doX(a)` | 結合度が低い、変更に強い |

## 4つのルール

関数 `f` が触れてよいのは、以下の4種類のみ：

| # | 許可されるアクセス先 | 説明 |
|---|---------------------|------|
| 1 | 同じコンパニオンオブジェクト内の関数 | 自分のモジュールに定義された関数 |
| 2 | `f` の引数として渡されたオブジェクトの直下のプロパティ・コンパニオン関数 | パラメータ経由の直接の友人 |
| 3 | `f` 内で生成したオブジェクト | 自分が作ったオブジェクトは友人 |
| 4 | 引数オブジェクトが直接保持する値オブジェクト | 保持しているオブジェクトは友人 |

**禁止**: 友人から取り出したオブジェクトのさらに内部を掘り下げること（＝友人の友人）

## 判断フロー

```
関数内で obj.prop や Companion.fn(obj) を使っている
    ↓
obj はどこから来たか？
    ├─ 関数の引数 → ✅ 許可（ルール2）
    ├─ 関数内で生成した → ✅ 許可（ルール3）
    ├─ 引数が直接保持する値オブジェクト → ✅ 許可（ルール4）
    └─ 別の参照から掘り出したオブジェクトのさらに内部 → ❌ 違反（友人の友人）
```

## アンチパターン検出

### Train Wreck（列車事故）

連鎖的なプロパティ参照でオブジェクトの内部構造をたどるパターン：

```
❌ order.customer.address.city
❌ user.profile.settings.theme.name
❌ app.config.database.connection.execute(query)
❌ invoice.lineItems[0].product.category
```

### 検出基準

| パターン | 問題 |
|---------|------|
| ドットが2つ以上の連鎖 | 構造依存（ただし流暢APIは例外） |
| プロパティ連鎖 + 末尾の操作 | 取得したオブジェクトの操作 = 友人の友人 |
| プロパティ連鎖 + if文 | 遠いオブジェクトの状態で分岐 |

## 変換パターン

### 1. 委譲関数の導入

```typescript
// ❌ 違反: 友人(order)の友人(shippingAddress)の内部に話しかけている
const city = order.shippingAddress.city;

// ✅ 修正: コンパニオンオブジェクトに委譲関数を追加
const city = Order.shippingCity(order);

const Order = {
  shippingCity: (order: Order): City => order.shippingAddress.city,
} as const;
```

### 2. 目的に応じた関数名

```typescript
// ❌ 違反: 内部構造を露出した参照
const email = order.customerContact.email;

// ✅ 修正: 目的を表す関数を提供
const email = Order.notificationEmail(order);
```

### 3. パラメータとして渡す

```typescript
// ❌ 違反: 遠いオブジェクトを掘り出して使用
const processOrder = (order: Order) => {
  const gateway = order.customer.paymentGateway;
  return gateway.charge(Order.total(order));
};

// ✅ 修正: 必要なオブジェクトを引数で受け取る
const processOrder = (order: Order, gateway: PaymentGateway) =>
  gateway.charge(Order.total(order));
```

### 4. 振る舞いをコンパニオン関数に移動

```typescript
// ❌ 違反: 遠いオブジェクトの状態で外部が判定
const taxed =
  order.shippingAddress.country === "JP"
    ? applyJapaneseTax(order)
    : order;

// ✅ 修正: 判定ロジックをコンパニオン関数に持たせる
const taxed = Order.applyApplicableTax(order);

const Order = {
  applyApplicableTax: (order: Order): Order =>
    Address.isDomestic(order.shippingAddress)
      ? applyJapaneseTax(order)
      : order,
} as const;
```

## 例外：違反ではないケース

### 1. 流暢API / パイプライン

```typescript
// ✅ 許可: Result型のパイプラインは同一のResultコンテキストを返す
const result = parseInput(raw)
  .andThen(validateWaiting)
  .map(transitionToEnRoute(driverId));
```

**理由**: 各ステップが同じコンテキスト（Result）を返すため、友人の友人ではなく同じ友人と会話し続けている。

### 2. データ構造（DTO）

```typescript
// ✅ 許可: DTOは振る舞いを持たない単なるデータ構造
const city = addressDto.city;
const zip = addressDto.zipCode;
```

**理由**: DTOは内部構造の隠蔽を目的としない。ただし、ドメインオブジェクトでは違反。

### 3. 配列のコレクション操作

```typescript
// ✅ 許可: filter/map チェーン
const names = users
  .filter(User.isActive)
  .map((user) => user.name);
```

**理由**: 配列APIは流暢APIの一種であり、内部構造の探索ではない。

### 4. 標準ライブラリの連鎖

```typescript
// ✅ 許可: 標準ライブラリの連鎖
const result = text.trim().toLowerCase().replace(" ", "_");
```

**理由**: 同一型（string）のメソッド連鎖であり、内部構造への依存ではない。

## 過剰適用の警告

### 「委譲関数の爆発」に注意

```typescript
// 過剰: すべてのフィールドに委譲関数を作成
const Order = {
  customerName: (order: Order) => order.customer.name,
  customerEmail: (order: Order) => order.customer.email,
  customerPhone: (order: Order) => order.customer.phone,
  customerCity: (order: Order) => order.customer.address.city,
  // ... 延々と続く
} as const;
```

**対処**: 本当に必要な操作だけを委譲する。全フィールドの委譲は設計の問題を示す。

### 判断基準

| 状況 | 対応 |
|------|------|
| 委譲関数が3個以内 | 適切 |
| 委譲関数が4個以上 | 設計を見直す（責務の分割を検討） |
| 同じ委譲先への委譲が大量 | そのオブジェクトを直接使うべきか検討 |

## 関連原則

| 原則 | 関係 |
|------|------|
| Tell, Don't Ask | 補完関係。TDAは「命じよ」、LoD は「友人にだけ」 |
| カプセル化 | LoD はカプセル化を構造的に強制する手段 |
| 疎結合 | LoD の遵守は結合度を機械的に低下させる |
| 単一責任原則 | 委譲メソッドの爆発は SRP 違反のサイン |
| breach-encapsulation-naming | getter を明示的に制限する命名規約 |

## レビュー観点

コードレビュー時の確認ポイント：

1. **ドット連鎖**: `a.b.c` 形式の連鎖が2段以上ないか
2. **プロパティ連鎖**: 取得→取得→操作のパターンはないか
3. **遠いオブジェクトへの依存**: 関数が知るべきでないオブジェクトを参照していないか
4. **例外の確認**: 流暢API / DTO / 配列操作なら許容

## 詳細ガイドライン

言語別の実装パターン、リファクタリング手順の詳細は [references/patterns.md](references/patterns.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `tell-dont-ask`: 振る舞い面の補完原則（状態を問い合わせず命じる）
- `first-class-collection`: コレクションへのデメテルの法則適用パターン
- `breach-encapsulation-naming`: 連鎖呼び出しが避けられない場合の命名規約
