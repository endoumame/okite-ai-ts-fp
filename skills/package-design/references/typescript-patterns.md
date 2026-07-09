# TypeScript 固有のパッケージングパターン

## 目次

- [モジュール階層設計](#モジュール階層設計)
- [公開範囲の制御](#公開範囲の制御)
- [パッケージ分割の判断](#パッケージ分割の判断)
- [再エクスポートパターン](#再エクスポートパターン)
- [パッケージ間のエラー設計](#パッケージ間のエラー設計)
- [依存方向](#依存方向)
- [メトリクス計測](#メトリクス計測)
- [よく使うモジュールパターン](#よく使うモジュールパターン)

## モジュール階層設計

### フラット vs ネスト

**フラット（小規模ならこちらを優先）:**
```
src/
├── index.ts
├── user.ts
├── auth.ts
└── error.ts
```

**ネスト（複雑なドメイン向け）:**
```
src/
├── index.ts
├── user/
│   ├── index.ts      # 再エクスポートのみ
│   ├── user.ts       # type User + コンパニオンオブジェクト
│   ├── user-id.ts
│   └── user-name.ts
└── auth/
    └── ...
```

### 1概念1ファイル

各ドメイン概念（型 + コンパニオンオブジェクト）は専用ファイルに置く。
`types.ts` や `models.ts` のような寄せ集めファイルは禁止（型と振る舞いが分離し、
循環依存の温床になる）。

```
// ❌ types.ts に型を集約し、コンパニオンを別ファイルに
// types.ts — ItemId, ItemType, Status, Priority, Item, Config, ...

// ✅ 概念ごとにファイルを分割
// item-id.ts — type ItemId + const ItemId（コンパニオン）
// item-type.ts — type ItemType + const ItemType（コンパニオン）
// status.ts — type Status + const Status（コンパニオン）
```

## 公開範囲の制御

TypeScript には可視性修飾子によるパッケージ境界がないため、`index.ts`（バレルファイル）
からの再エクスポートで公開APIを定義する。

| 手段 | 用途 |
| --- | --- |
| `index.ts` から再エクスポート | パッケージの公開 API 契約 |
| `index.ts` から再エクスポートしない | パッケージ内部（規約による private） |
| `package.json` の `exports` フィールド | npm パッケージのサブパス公開制御 |
| ESLint（`no-restricted-imports` / boundaries 系プラグイン） | 内部モジュールへの直接 import の禁止を機械的に強制 |

**目安:** まずは非公開（再エクスポートしない）、必要になったら公開。

## パッケージ分割の判断

### 単一パッケージ（デフォルト）
以下に該当する場合:
- 変更が一緒に起きる
- 共有の型チェックを一体で回したい
- 規模が小さい

### npm workspaces / モノレポ分割
以下に該当する場合:
- 独立したバージョン/リリースが必要
- ビルド時間がボトルネック
- 明確な API 境界がある
- 依存セットが異なる

**ワークスペース構成例:**
```
my-project/
├── package.json (workspaces)
├── packages/
│   ├── core/
│   │   └── package.json
│   ├── api/
│   │   └── package.json
│   └── cli/
│       └── package.json
```

## 再エクスポートパターン

### バレルファイル

`index.ts` は再エクスポート専用とし、型や関数を直接定義しない。

```typescript
// user/index.ts - 公開 API をまとめる
export { User } from "./user";
export { UserId } from "./user-id";
export type { UserRepository } from "./user-repository";
// repository の実装は再エクスポートしない（内部に留める）
```

**注意**: バレルファイル経由の循環依存に注意する。パッケージ内部のモジュール同士は
バレルを経由せず相対パスで直接 import する。

## パッケージ間のエラー設計

エラー型は `kind` を判別子とする判別可能ユニオンで定義し、パッケージ境界で合成する。

### モジュール別エラー + ユニオン合成（推奨）

```typescript
// user/user-error.ts
export type UserError =
  | Readonly<{ kind: "UserNotFound"; userId: UserId }>
  | Readonly<{ kind: "InvalidUserName"; raw: string }>;

// auth/auth-error.ts
export type AuthError =
  | Readonly<{ kind: "TokenExpired"; expiredAt: Date }>
  | Readonly<{ kind: "InvalidToken" }>;

// ユースケースごとに必要なエラーだけをユニオンで合成
type LoginError = UserError | AuthError;
```

すべてを1つの `AppError` に詰め込むと、呼び出し側が実際に起こりうるエラーを型から
判断できなくなる（error-handling スキル参照）。

## 依存方向

```
┌──────────────────────────────────┐
│            アプリケーション       │
│  (main.ts, CLI, HTTP handlers)   │
└─────────────┬────────────────────┘
              │ 依存
              ▼
┌──────────────────────────────────┐
│             ユースケース              │
│ (ユースケース関数、リポジトリの type 定義) │
└─────────────┬────────────────────┘
              │ 依存
              ▼
┌──────────────────────────────────┐
│              ドメイン             │
│  (判別可能ユニオン、コンパニオン   │
│   オブジェクト、Branded Type)     │
└──────────────────────────────────┘
              ▲
              │ 実装
┌─────────────┴────────────────────┐
│           インフラ層              │
│   (DB 実装、外部 API)             │
└──────────────────────────────────┘
```

ドメインは外部依存を持たない（安定・抽象）。
ユースケース層はビジネスロジックを記述する層ではない。オーケストレーションの責務。
インフラ層はユースケース層の type（ポート）を実装する（不安定・具体）。

## メトリクス計測

TypeScript エコシステムでパッケージメトリクスを計測する方法:

| 目的 | ツール/手法 | 備考 |
| --- | --- | --- |
| モジュール間依存グラフ | `dependency-cruiser`, `madge` | 循環検出に使える |
| 循環依存検出 | `madge --circular`, `dependency-cruiser` | CI に組み込み可能 |
| 依存方向ルールの強制 | `dependency-cruiser` のルール定義, `eslint-plugin-boundaries` | アーキテクチャテスト |
| Ca/Ce の近似 | `dependency-cruiser` の出力 + 集計 | import 文の方向を数える |

**実務の進め方**:
1. `dependency-cruiser` でモジュール依存グラフを可視化する
2. 循環がないことを確認する（ADP）
3. 安定側（domain, core）が不安定側（infrastructure, adapter）に依存していないことを確認する（SDP）
4. 依存ルールを CI に組み込む

## よく使うモジュールパターン

### 値オブジェクトのモジュール

1概念1ファイルで、Branded Type とコンパニオンオブジェクトを同居させる。

```
user/
├── user-id.ts     # type UserId + const UserId（schema, parse）
├── email.ts       # type Email + const Email
└── money.ts       # type Money + const Money
```

### Repository パターン

```typescript
// usecases/user/user-repository.ts（ポート定義）
export type UserRepository = Readonly<{
  findById: (id: UserId) => ResultAsync<User | undefined, RepositoryError>;
  store: (user: User) => ResultAsync<void, RepositoryError>;
}>;

// infrastructure/postgres/pg-user-repository.ts（実装）
export const pgUserRepository = (db: Database): UserRepository => ({
  findById: (id) => /* ... */,
  store: (user) => /* ... */,
});
```
