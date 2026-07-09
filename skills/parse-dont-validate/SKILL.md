---
name: parse-dont-validate
description: >-
  「Parse, don't validate」原則に基づくコードレビューと設計支援。validateパターン（チェックして結果を捨てる）
  をparseパターン（チェック結果を型で保持）に変換し、型システムで不変式を強制する設計を促進する。
  コードレビュー、新規実装、リファクタリング時にvalidation関数の改善が必要な場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「バリデーションを改善して」「型で保証したい」「shotgun parsingを直して」
  「不正な状態を型で防ぎたい」「Maybeを減らしたい」といった型安全性関連リクエストで起動。
---

# Parse, Don't Validate

情報を捨てるvalidationから、情報を保持するparsingへ変換する。

## 核心原則

**チェック結果を捨てずに型で保持する。**

| アプローチ | 戻り値 | 情報 | 問題 |
|-----------|--------|------|------|
| Validate | `()` / `void` / `bool` | 捨てる | 再チェック必要、型が保証しない |
| Parse | 型付き値 | 保持 | 一度のチェックで済む、型が保証 |

## 判断フロー

```
チェック関数を書こうとしている
    ↓
戻り値は何か？
    ├─ () / void / bool → Validateパターン（問題あり）
    └─ 新しい型 → Parseパターン（推奨）
```

## アンチパターン検出

以下のパターンを見つけたら変換を検討：

```
❌ validate*() → ()
❌ check*() → bool
❌ assert*() → ()（表明目的以外）
❌ is*() → bool（分岐後に同じ値を使う場合）
❌ "should never happen" コメント
❌ case None/null の after 正常ケース
```

## 変換パターン

### 1. NonEmpty変換

```typescript
import { ok, err, Result } from "neverthrow";

// ❌ Validate: 情報を捨てる（呼び出し後も型は T[] のまま）
const validateNonEmpty = (list: ReadonlyArray<string>): boolean =>
  list.length > 0;

// ✅ Parse: 情報を保持する（検証結果が NonEmptyArray 型として残る）
type NonEmptyArray<T> = readonly [T, ...T[]];
type EmptyListError = Readonly<{ kind: "EmptyList" }>;

const parseNonEmpty = <T>(
  list: ReadonlyArray<T>,
): Result<NonEmptyArray<T>, EmptyListError> => {
  const [head, ...tail] = list;
  return head !== undefined ? ok([head, ...tail]) : err({ kind: "EmptyList" });
};
```

### 2. 重複キー検出

```typescript
// ❌ Validate: チェックして捨てる（呼び出し後も重複しうる型のまま）
const checkNoDuplicateKeys = (
  pairs: ReadonlyArray<readonly [string, unknown]>,
): boolean =>
  pairs.every(([key], index) => pairs.findIndex(([k]) => k === key) === index);

// ✅ Parse: 重複が構造的に存在しない ReadonlyMap に変換して保持
type DuplicateKeyError = Readonly<{ kind: "DuplicateKey"; key: string }>;

const parseToMap = (
  pairs: ReadonlyArray<readonly [string, unknown]>,
): Result<ReadonlyMap<string, unknown>, DuplicateKeyError> => {
  const duplicated = pairs.find(
    ([key], index) => pairs.findIndex(([k]) => k === key) !== index,
  );
  return duplicated === undefined
    ? ok(new Map(pairs))
    : err({ kind: "DuplicateKey", key: duplicated[0] });
};
```

### 3. Smart Constructor

```typescript
// ❌ 検証されていない生の string をそのまま使う
type Email = string;

// ✅ Parse: スキーマ + Branded Type で「検証済み」を型として保証
import { z } from "zod";

export const EmailBrand = Symbol();
const EmailSchema = z.string().email().brand<typeof EmailBrand>();
export type Email = z.infer<typeof EmailSchema>;

export const Email = {
  schema: EmailSchema,
  parse: (raw: string) => EmailSchema.safeParse(raw), // .data は Email 型（as 不要）
} as const;
```

## Shotgun Parsing

**避けるべき**: 入力検証がコード全体に散らばるパターン。

```
❌ 処理開始 → 部分処理 → 検証失敗 → ロールバック困難
✅ 境界で完全Parse → 処理は型を信頼 → 安全
```

## 適用指針

### 推奨

- システム境界での入力処理（JSON, CLI引数, DB値）
- 複雑な不変式を持つドメインモデル
- `Maybe`/`Option`が頻出する箇所
- "should never happen" コメントがある箇所

### 過剰適用を避ける

- 単一の`error "impossible"`だけなら改修コスト大
- 既存APIとの互換性が必要な場合
- パフォーマンスクリティカルなホットパス

## レビュー観点

コードレビュー時の確認ポイント：

1. **戻り値チェック**: `void`/`()`を返す検証関数はないか
2. **型の精度**: より精密な型で表現できないか
3. **境界の明確さ**: 入力パースはシステム境界で完結しているか
4. **shotgun**: 検証ロジックがコード全体に散らばっていないか

## 詳細ガイドライン

言語別の実装パターン、型設計の詳細は [references/patterns.md](references/patterns.md) を参照。

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `domain-primitives-and-always-valid`: スマートコンストラクタによるドメインプリミティブの設計
- `when-to-wrap-primitives`: プリミティブ型をラップすべきかの判断基準
- `domain-building-blocks`: 値オブジェクトの設計（parseパターンの適用先）
