# Output Template

ドメインモデル提案の出力テンプレート。TypeScriptスケルトンコード付きMarkdown形式。

## 目次

- [全体構成](#全体構成) - ドキュメント全体のMarkdown構造
- [スケルトンコードの記法規約](#スケルトンコードの記法規約) - 集約/エンティティ/値オブジェクト等の記法

## 全体構成

````markdown
# ドメインモデル提案: {コンテキスト名}

## 概要
- 分析対象: {分析したコードの範囲}
- 発見した集約: N個
- 発見した値オブジェクト: N個
- 発見したドメインサービス: N個

## 集約一覧

### {集約名} 集約

**責務**: {一文で説明}
**整合性境界**: {何を一貫性のある単位として守るか}
**根拠**: {既存コードのどこからこの集約を導出したか}

```typescript
// === 状態ごとの型（判別可能ユニオン） ===
type Active{集約名} = Readonly<{
  kind: "Active{集約名}";
  id: {集約名}Id;              // Identity
  name: {Name型};              // 値オブジェクト
  items: ReadonlyArray<{ローカルエンティティ名}>; // ローカルエンティティ
}>;

type {集約名} = Active{集約名} | ...;

// === Invariants (不変条件) ===
// - {不変条件1の説明}
// - {不変条件2の説明}

// === コンパニオンオブジェクト ===
const {集約名} = {
  // Smart Constructor（生成時の検証。違反は型付きエラー）
  create: (params...): Result<Active{集約名}, Create{集約名}Error> => ...,

  // Commands（状態変更。新しいインスタンスを返す純粋関数）
  changeName: (self: Active{集約名}, newName: {Name型}): Active{集約名} => ...,
  addItem: (
    self: Active{集約名},
    item: {ローカルエンティティ名},
  ): Result<Active{集約名}, AddItemError> => ..., // 不変条件チェック

  // Queries（状態参照）
  isActive: (self: {集約名}) => self.kind === "Active{集約名}",
  totalAmount: (self: {集約名}): Money => ...,
} as const;
```

#### ローカルエンティティ: {ローカルエンティティ名}

```typescript
type {ローカルエンティティ名} = Readonly<{
  id: {ローカルエンティティ名}Id; // 集約内でのみ一意
  // properties...
}>;

const {ローカルエンティティ名} = {
  // methods...
} as const;
```

---

## 値オブジェクト一覧

### {値オブジェクト名}

**由来**: {既存コードのどのフィールド/概念から導出したか}
**制約**: {検証ルール}

```typescript
// Branded Type + スキーマによる構築時検証
export const {値オブジェクト名}Brand = Symbol();
const {値オブジェクト名}Schema = z
  .{基底型}()
  .{検証ルール}
  .brand<typeof {値オブジェクト名}Brand>();
export type {値オブジェクト名} = z.infer<typeof {値オブジェクト名}Schema>;

export const {値オブジェクト名} = {
  schema: {値オブジェクト名}Schema,
  parse: (raw: {基底型}) => {値オブジェクト名}Schema.safeParse(raw),
  // Behavior: {ドメイン固有の操作}
} as const;
```

---

## ドメインサービス一覧

### {ドメインサービス名}

**責務**: {一文で説明}
**根拠**: {なぜエンティティ/値オブジェクトに属さないか}

```typescript
const {ドメインサービス名} = (param1: Type1, param2: Type2): ResultType => {
  // {処理の概要}
};
```

---

## 集約関連図

```
{集約A} --[IDで参照]--> {集約B}
{集約A} ◆--[包含]--> {ローカルエンティティ}
{集約A} ○--[使用]--> {値オブジェクト}
```

## 既存コードとの対応表

| 既存コード | 提案するドメインモデル | 分類 |
|-----------|----------------------|------|
| {既存クラス/テーブル} | {提案モデル} | 集約/エンティティ/VO/サービス |
````

## スケルトンコードの記法規約

| 記法 | 意味 |
|------|------|
| `kind` 判別子付きの `Readonly<>` 型 | 集約・エンティティの状態表現 |
| コンパニオンオブジェクト（型と同名の `const`） | 関連する関数の集約 |
| Branded Type + スキーマ | 値オブジェクト（構築時検証） |
| `create: (...) => Result<T, E>` | Smart Constructor（生成時の検証） |
| `Result<T, E>` | 成功/失敗を表す型（例外を投げない） |
| `ReadonlyArray<T>` | 不変コレクション |
| 新しいインスタンスを返す純粋関数 | 不変性（既存を変更せず新規作成） |
