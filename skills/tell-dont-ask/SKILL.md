---
name: tell-dont-ask
description: >-
  「Tell, Don't Ask」原則に基づくコードレビューと設計支援。オブジェクトの状態を問い合わせて
  外部で判断するパターンを、オブジェクトに直接命じるパターンに変換する。カプセル化を強化し、
  責任をデータを持つオブジェクトに集約する設計を促進する。コードレビュー、新規実装、
  リファクタリング時にgetterの乱用やFeature Envyの改善が必要な場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「getterを減らしたい」「カプセル化を改善して」「Feature Envyを直して」
  「オブジェクトに責任を持たせたい」「デメテルの法則」といったOOP設計関連リクエストで起動。
---

# Tell, Don't Ask

オブジェクトに問い合わせるな、命じよ。

## 核心原則

**オブジェクトの内部状態に基づく意思決定をし、その結果で該当オブジェクトを更新してはならない。**
（『達人プログラマー 第2版』167ページ）

| アプローチ | 特徴 | 問題 |
|-----------|------|------|
| Ask | 状態を取得→呼び出し側で判断→操作 | ロジックが散在、変更に弱い |
| Tell | コンパニオンオブジェクトの関数に命じる | 責任集約、変更に強い |

関数型ドメインモデリングでは「命じる」相手はコンパニオンオブジェクトの関数である。
判断ロジック・状態遷移・集計を呼び出し側に書かず、データを定義した場所に集約する。

## 判断フロー

```
ドメインオブジェクトの利用箇所
    ↓
プロパティを参照しているか？
    ├─ YES → その後ifで判定・更新している？
    │         ├─ YES → Askパターン（問題あり）
    │         └─ NO → 表示/出力目的なら許容
    └─ NO → Tellパターン（推奨）
```

## アンチパターン検出

以下のパターンを見つけたら変換を検討：

```
❌ if (obj.x > threshold) { update(obj, ...) }        // 判断が呼び出し側に漏れる
❌ if (order.kind === "Pending") { doSomething(order) } // 分岐の散在
❌ obj.a.b.doSomething()                               // デメテルの法則違反
❌ for (const item of list) { total += item.price }    // 集計の散在
❌ if (user.role === "admin") { ... }                  // 型で表現すべき分岐
```

## 変換パターン

### 1. 状態判定の内部化

```typescript
// ❌ Ask: 状態を取得して呼び出し側で判断
if (user.age >= 18) {
  allowAccess(user);
}

// ✅ Tell: 判定ロジックをコンパニオンオブジェクトに持たせる
if (User.isAdult(user)) {
  allowAccess(user);
}
```

### 2. 条件分岐のコンパニオン関数への集約

```typescript
// ❌ Ask: kind による分岐が呼び出し側に散在
const discount =
  customer.kind === "Gold" ? customer.purchaseAmount * 0.2 : 0;

// ✅ Tell: 分岐をコンパニオン関数に集約し、assertNever で網羅性を保証
const discount = Customer.calculateDiscount(customer);
```

### 3. コレクション操作の委譲

```typescript
// ❌ Ask: 呼び出し側で集計
const total = order.items.reduce((sum, item) => sum + item.price, 0);

// ✅ Tell: コンパニオン関数に集計を任せる
const total = Order.calculateTotal(order);
```

### 4. 「値なし」の状態モデリング

```typescript
// ❌ Ask: undefined 判定の分岐が呼び出し側に散在
const label =
  user.address !== undefined ? formatAddress(user.address) : "住所未登録";

// ✅ Tell: 未登録も判別可能ユニオンの一状態として表現し、処理を集約
const label = Address.format(user.address); // Unregistered は "住所未登録" を返す
```

## 関連原則・スキル

| 原則 / スキル | 関係 |
|------|------|
| law-of-demeter | 連鎖呼び出しを避ける（`a.getB().getC()` → `a.doC()`） |
| Feature Envy | 他クラスのデータに執着 → 責任を移動 |
| 単一責任原則 | データと処理を同じ場所に |
| カプセル化 | 内部状態を隠蔽し振る舞いを公開 |
| breach-encapsulation-naming | getter命名でカプセル化破壊を明示 |

## 適用指針

### 推奨

- プロパティ参照後にif文で判定しているコード
- 同じ判定ロジックが複数箇所に散在
- オブジェクトの状態を取得→更新するパターン
- `kind` やステータスによる条件分岐の散在

### 過剰適用を避ける

- 表示/レポート目的のデータ取得
- DTO/値オブジェクトからの単純な値取得
- フレームワーク/ライブラリの制約がある場合
- コンパニオンオブジェクトが肥大化する場合は責任分割を検討

## レビュー観点

コードレビュー時の確認ポイント：

1. **プロパティ参照 + if**: 状態取得後に条件分岐していないか
2. **連鎖参照**: `a.b.c` のような多段の掘り下げはないか
3. **外部での集計**: 呼び出し側でループ/reduceによるデータ収集をしていないか
4. **kind/ステータス分岐**: コンパニオン関数への集約と引数型の制約で置換できないか

## 詳細ガイドライン

言語別の実装パターン、リファクタリング手順の詳細は [references/patterns.md](references/patterns.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `law-of-demeter`: 構造面の補完原則（直接の友人とのみ会話する）
- `first-class-collection`: コレクションへのTell, Don't Ask適用パターン
- `breach-encapsulation-naming`: カプセル化を破る必要がある場合の命名規約
