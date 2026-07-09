---
name: breach-encapsulation-naming
description: >-
  内部表現を暴露する関数の濫用を防ぐための命名規約スキル。ドメインモデルの内部表現を
  外部に取り出す必要がある場合（永続化、JSON変換など）に `breachEncapsulationOf` プレフィックスを
  付与することで、カプセル化を破っていることを明示する。
  これにより、Tell Don't Ask原則の違反を未然に防ぎ、内部表現への意図しない依存を抑制する。
  コードレビュー、新規実装、リファクタリング時に内部表現の公開設計が必要な場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「getterの命名規約」「カプセル化を破るgetter」「永続化用のgetter」
  「breachEncapsulation」「内部表現を取り出したいが濫用を防ぎたい」といった命名関連リクエストで起動。
---

# Breach Encapsulation Naming

内部表現を暴くなら「カプセル化を破っている」と名前で叫べ。

## 核心原則

**ドメインモデルの内部表現を外部に取り出す関数には `breachEncapsulationOf` プレフィックスを付与し、カプセル化を破っていることを明示する。**

| アプローチ | 特徴 | 効果 |
|-----------|------|------|
| 無名の投影関数 (`toProps()`, `raw()`) | 気軽に使える | 濫用されやすい |
| 明示的な関数 (`breachEncapsulationOfItems()`) | 使用時に「破っている」と意識 | 濫用を抑制 |

## なぜこの命名規約が必要か

### ジレンマ

関数型ドメインモデリングでは、ドメインオブジェクトは `Readonly<>` なレコードとして
透過的に定義される。それでも「意図的に隠している内部表現」は存在する：

1. **集約の内部構造**: 明細リストや状態判別子は、コンパニオン関数経由で操作すべき（Tell Don't Ask）
2. **`Sensitive<T>` の中身**: PII はクロージャで包み、シリアライズ時に自動マスクする
3. **現実の制約**: 永続化やDTO変換では内部表現をまるごと取り出す必要がある
4. **問題**: 取り出し関数が無害な名前だと、ビジネスロジックでも使ってしまう

### 解決策

取り出し関数を「長くて目立つ名前」にすることで：
- 使うたびに「これは例外的な使用だ」と意識させる
- コードレビューで発見しやすくなる
- 静的解析ツール（ESLintカスタムルール）で検出可能になる

## 命名パターン

### 基本形式

```
breachEncapsulationOf<PropertyName>
```

コンパニオンオブジェクトの関数として定義する。

```typescript
const Order = {
  // 永続化・シリアライズ用の内部表現取り出し
  breachEncapsulationOfItems: (order: Order): ReadonlyArray<OrderItem> =>
    order.items,
  breachEncapsulationOfStatus: (order: Order): string => order.kind,
} as const;
```

## 適用判断フロー

```
内部表現の取り出し関数が必要か？
    ↓
├─ NO → 作らない（Tell Don't Ask: コンパニオン関数に命じる）
│
└─ YES → 対象は？
          │
          ├─ 値オブジェクト（Branded Type） → そのまま使用でOK
          │   （検証済みの不変な値であり、Askパターンが発生しにくい）
          │
          ├─ Sensitive<T> → unwrap の呼び出しを永続化層/送信境界に限定
          │
          └─ 集約・エンティティ → breachEncapsulationOf を使用
                            │
                            └─ なぜ必要？
                                ├─ 永続化/シリアライズ → ✅ 許容
                                ├─ 表示/UI → ✅ 許容
                                ├─ テスト → ✅ 許容
                                └─ ビジネスロジック → ❌ Tell パターンに変換
```

### 値オブジェクト vs 集約

| 種類 | 特徴 | 方針 |
|------|------|------|
| 値オブジェクト（Branded Type） | 検証済み・不変・等価性で識別 | 直接使用可 |
| 集約・エンティティ | 状態遷移とビジネスルールを持つ | 内部表現の取り出しは `breachEncapsulationOf` |

**理由**: 値オブジェクトは検証済みの不変値であり、参照しても「状態を取得→外部で判断→更新」というAskパターンが発生しにくい。

## アンチパターン検出

以下のパターンを見つけたら警告：

```typescript
// ❌ breachEncapsulationOf + if → Tell Don't Ask違反
if (Order.breachEncapsulationOfStatus(order) === "Draft") {
  // ロジック
}

// ❌ breachEncapsulationOf + 計算 → ロジックが外部に漏れている
const total = Order.breachEncapsulationOfItems(order)
  .reduce((sum, item) => sum + item.price, 0);

// ❌ 連鎖呼び出し → デメテルの法則違反
Order.breachEncapsulationOfCustomerContact(order).address.city;
```

## 許容される使用例

### 1. 永続化層（リポジトリ実装）

```typescript
// ✅ 永続化のための取り出しは許容
const toRow = (order: Order): OrderRow => ({
  id: order.id,
  status: Order.breachEncapsulationOfStatus(order),
  items: Order.breachEncapsulationOfItems(order).map(toItemRow),
});
```

### 2. JSONシリアライズ

```typescript
// ✅ DTOへの変換は許容
const toJson = (user: User): UserJson => ({
  id: user.id,
  name: User.breachEncapsulationOfName(user),
});
```

### 3. テストでのアサーション

```typescript
// ✅ テストでの検証は許容
it("名前を変更できる", () => {
  const renamed = User.rename(user, newName);
  expect(User.breachEncapsulationOfName(renamed)).toBe("New Name");
});
```

### 4. デバッグ/ログ出力

```typescript
// ✅ デバッグ目的は許容（PIIはSensitiveで自動マスクされる）
logger.debug({ orderStatus: Order.breachEncapsulationOfStatus(order) });
```

## 実装ガイドライン

```typescript
type ConfirmedOrder = Readonly<{
  kind: "ConfirmedOrder";
  id: OrderId;
  items: ReadonlyArray<OrderItem>;
}>;

const Order = {
  // ✅ ビジネスロジックはコンパニオン関数として提供（Tellパターン）
  confirm: (order: DraftOrder, now: Date): ConfirmedOrder => ({
    kind: "ConfirmedOrder",
    id: order.id,
    items: order.items,
  }),

  containsProduct: (order: Order, productId: ProductId): boolean =>
    order.items.some((item) => item.productId === productId),

  // ✅ 永続化・シリアライズ用はカプセル化を破ることを明示
  breachEncapsulationOfItems: (order: Order): ReadonlyArray<OrderItem> =>
    order.items,
} as const;
```

## コードレビュー観点

| チェック項目 | 対応 |
|-------------|------|
| `breachEncapsulationOf` + `if` | Tellパターンへの変換を提案 |
| `breachEncapsulationOf` + 計算 | 計算ロジックをコンパニオン関数に移動 |
| ドメイン層・ユースケース層での使用 | 永続化/シリアライズ以外なら警告 |
| 連鎖参照 | 委譲関数の追加を提案 |
| 無名の投影関数 (`toProps()`, `raw()`) | `breachEncapsulationOf` への変更を提案 |

## 静的解析との連携

### カスタムリントルール例

```
# 検出ルール
1. breachEncapsulationOf の後に if/switch が続く → 警告
2. ドメイン層・ユースケース層で breachEncapsulationOf を呼び出している → 警告
3. Sensitive の unwrap を永続化層/送信境界以外で呼び出している → 警告
```

## 関連スキル

| スキル | 関係 |
|--------|------|
| tell-dont-ask | 本スキルの前提。内部表現に依存しない設計を優先 |
| first-class-collection | コレクションのカプセル化にも同じ原則を適用 |
| domain-building-blocks | 値オブジェクト設計との整合性 |

## 参考文献

- かとじゅん「ドメインオブジェクトのためのGetter/Setter」(2018)
    - https://blog.j5ik2o.me/entry/2018/08/14/134125
    - 本スキルの原典。カプセル化の歴史的劣化とbreachEncapsulationOf命名規約の提案

## 詳細ガイドライン

詳細な実装パターンは [references/patterns.md](references/patterns.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `tell-dont-ask`: 内部表現への依存を避けるべき理由の基盤原則
- `law-of-demeter`: 連鎖参照が違反する構造面の原則
- `first-class-collection`: コレクションのカプセル化パターン
