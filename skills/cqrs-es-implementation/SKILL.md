---
name: cqrs-es-implementation
description: >-
  TypeScriptによるCQRS/Event Sourcing実装ガイド。
  純粋関数によるイベントソーシング集約（decide/evolve）、ドメインモデルとランタイムの分離、
  状態遷移の型安全な表現、イベント設計、スキーマによるイベントシリアライズ、
  ResultAsyncベースのユースケース層、リードモデルアップデータの実装パターンを提供する。
  対象言語: TypeScript（サーバーサイド）限定。CQRS/Event Sourcingアーキテクチャが前提の場合のみ使用。
  トリガー条件: 「TypeScript」かつ「CQRS」または「Event Sourcing」が
  リクエストに含まれる場合のみ起動。CQRS/ES以外のアーキテクチャでは
  このスキルを使用してはならない。
  トリガー：「TypeScriptでCQRS/ESを実装したい」「イベントソーシング集約を書きたい」
  「decide/evolveの実装パターン」「イベントストアの設計」
  「TypeScriptでCQRSのコマンド側を実装」「リードモデルアップデータの実装」
  といったTypeScript + CQRS/ES実装リクエストで起動。
  非トリガー：「CQRSのトレードオフ」「イベントソーシングとは」「CQRSの概念を教えて」など、
  概念的な質問では起動してはならない。
---

# TypeScript CQRS/ES 実装ガイド

TypeScriptでCQRS/Event Sourcingを実装する際の具体的なパターン集。

## 適用条件

**このスキルは以下のすべてを満たす場合にのみ使用する：**

1. プログラミング言語がTypeScript（サーバーサイド）であること
2. CQRS/Event Sourcingアーキテクチャを採用していること

上記を満たさない場合は、`cqrs-tradeoffs`、`cqrs-to-event-sourcing`、`cqrs-aggregate-modeling`など
概念レベルのスキルを使用すること。

## アーキテクチャ概要

### システム全体のデータフロー

```
クライアント
    │
    ▼
コマンドAPI（GraphQL Mutation）
    │
    ▼
ユースケース層（ResultAsync）
    │
    ▼
集約実行関数（load → decide → persist）
    │
    ▼
ドメインモデル（純粋TypeScript）→ イベント生成
    │
    ▼
イベントストア（DynamoDB）
    │
    ▼
DynamoDB Streams
    │
    ▼
リードモデルアップデータ（AWS Lambda）
    │
    ▼
リードモデル（PostgreSQL）
    │
    ▼
クエリAPI（GraphQL Query）
```

### コマンド側とクエリ側の分離

| | コマンド側 | クエリ側 |
|---|---|---|
| 目的 | ビジネスルール実行 | 効率的なデータ取得 |
| データストア | DynamoDB（イベントストア） | PostgreSQL（リードモデル） |
| API | GraphQL Mutation | GraphQL Query |
| レイヤー | ドメイン → ユースケース → インターフェースアダプタ | インターフェースアダプタのみ |
| 整合性 | 強い整合性（集約内） | 結果整合性 |

**クエリ側にユースケース層はない。** GraphQL自体がユースケースに相当する。

## モジュール構成

```
packages/
├── command/
│   ├── domain/                  # ドメイン層（純粋TypeScript）
│   ├── use-case/                # ユースケース層（ResultAsync）
│   ├── interface-adapter/       # イベントストア実装、GraphQL
│   └── event-schema/            # イベントのスキーマ定義（zod等）
├── query/
│   ├── interface-adapter/       # DAO、GraphQL
│   └── migration/               # DBマイグレーション
└── infrastructure/              # 共有ユーティリティ

apps/
├── command-api/                 # コマンド側HTTPサーバー
├── query-api/                   # クエリ側HTTPサーバー
└── read-model-updater/          # AWS Lambda
```

### 依存方向

```
domain ← use-case ← interface-adapter ← apps
  │                       ↑
  │                  event-schema
  └── TypeScriptのみに依存。フレームワーク非依存。
```

## コマンド側実装パターン

### 1. イベント定義（判別可能ユニオン + バージョニング）

```typescript
type UserAccountEvent =
  | Readonly<{
      kind: "Created_V1";
      id: DomainEventId;
      entityId: UserAccountId;
      name: UserAccountName;
      emailAddress: EmailAddress;
      occurredAt: Date;
    }>
  | Readonly<{
      kind: "Renamed_V1";
      id: DomainEventId;
      entityId: UserAccountId;
      oldName: UserAccountName;
      newName: UserAccountName;
      occurredAt: Date;
    }>
  | Readonly<{
      kind: "Deleted_V1";
      id: DomainEventId;
      entityId: UserAccountId;
      occurredAt: Date;
    }>;
```

**イベント設計ルール:**

| ルール | 説明 | 例 |
|--------|------|-----|
| 過去形で命名 | 「何が起きたか」を表す | `Created`, `Renamed`, `Deleted` |
| `_V1`サフィックス | スキーマ進化に対応 | `Renamed_V1`, `Renamed_V2` |
| 不変 | `Readonly<>` で保証 | |
| 自己完結 | 変更前後の値を含む | `oldName`, `newName` |
| 必須フィールド | `id`, `entityId`, `occurredAt` | すべてのイベントに共通 |

### 2. ドメインモデル（decide関数）

**原則: ドメインモデルは純粋なTypeScriptコードで、永続化機構に一切依存しない。**

状態変更は「新しい状態とイベントのペア」を返す純粋関数（decide関数）として実装する。

```typescript
import { ok, err, Result } from "neverthrow";

type UserAccount = Readonly<{
  kind: "UserAccount";
  id: UserAccountId;
  name: UserAccountName;
  emailAddress: EmailAddress;
  createdAt: Date;
  updatedAt: Date;
}>;

type RenameError = Readonly<{
  kind: "NameSame";
  id: UserAccountId;
  name: UserAccountName;
}>;

const UserAccount = {
  // ファクトリ: 新しい状態とイベントのペアを返す
  create: (
    id: UserAccountId,
    eventId: DomainEventId,
    name: UserAccountName,
    emailAddress: EmailAddress,
    now: Date,
  ): readonly [UserAccount, UserAccountEvent] => [
    { kind: "UserAccount", id, name, emailAddress, createdAt: now, updatedAt: now },
    { kind: "Created_V1", id: eventId, entityId: id, name, emailAddress, occurredAt: now },
  ],

  // decide関数: Result<[NewState, Event], Error> を返す
  rename: (
    user: UserAccount,
    eventId: DomainEventId,
    newName: UserAccountName,
    now: Date,
  ): Result<readonly [UserAccount, UserAccountEvent], RenameError> =>
    user.name === newName
      ? err({ kind: "NameSame", id: user.id, name: newName })
      : ok([
          { ...user, name: newName, updatedAt: now },
          {
            kind: "Renamed_V1",
            id: eventId,
            entityId: user.id,
            oldName: user.name,
            newName,
            occurredAt: now,
          },
        ]),
} as const;
```

**重要なパターン:**
- 状態変更関数は `Result<[NewState, Event], Error>` を返す
- ファクトリも `[State, Event]` のペアを返す
- `now` と `eventId` は引数で注入する（テスト時に固定できる）
- ドメインモデル内で永続化機構のimportは一切ない

### 3. 集約の状態とevolve関数

集約のライフサイクルを判別可能ユニオンで表現し、イベント適用（evolve）を純粋関数として
実装する。イベントリプレイによる状態復元に使う。

```typescript
type UserAccountAggregateState =
  | Readonly<{ kind: "NotCreated"; id: UserAccountId }>
  | Readonly<{ kind: "Created"; user: UserAccount }>
  | Readonly<{ kind: "Deleted"; user: UserAccount }>;

const UserAccountAggregateState = {
  applyEvent: (
    state: UserAccountAggregateState,
    event: UserAccountEvent,
  ): UserAccountAggregateState => {
    switch (event.kind) {
      case "Created_V1":
        return state.kind === "NotCreated" && state.id === event.entityId
          ? {
              kind: "Created",
              user: {
                kind: "UserAccount",
                id: event.entityId,
                name: event.name,
                emailAddress: event.emailAddress,
                createdAt: event.occurredAt,
                updatedAt: event.occurredAt,
              },
            }
          : invalidTransition(state, event);
      case "Renamed_V1":
        return state.kind === "Created" && state.user.id === event.entityId
          ? {
              kind: "Created",
              user: { ...state.user, name: event.newName, updatedAt: event.occurredAt },
            }
          : invalidTransition(state, event);
      case "Deleted_V1":
        return state.kind === "Created" && state.user.id === event.entityId
          ? { kind: "Deleted", user: state.user }
          : invalidTransition(state, event);
      default:
        return assertNever(event);
    }
  },
} as const;
```

**状態遷移の型安全性:**
- `NotCreated` → `Created`（Created_V1イベントのみ）
- `Created` → `Created`（Renamed_V1）/ `Deleted`（Deleted_V1）
- `Deleted` → 遷移なし（どのイベントも受け付けない）
- 不正な組み合わせはプログラミングバグなので `invalidTransition`（例外）で即座に停止

### 4. イベントストアと集約実行関数

イベントストアのインターフェースは関数プロパティ記法で定義し、楽観的ロックのための
バージョンを扱う。

```typescript
type EventStore = Readonly<{
  loadEvents: (
    id: UserAccountId,
  ) => ResultAsync<ReadonlyArray<UserAccountEvent>, EventStoreError>;
  persistEvent: (
    event: UserAccountEvent,
    expectedVersion: number,
  ) => ResultAsync<void, EventStoreError>;
}>;
```

集約の実行は「復元 → decide → 永続化」を合成した関数として実装する。

```typescript
const replayState = (
  id: UserAccountId,
  events: ReadonlyArray<UserAccountEvent>,
): UserAccountAggregateState => {
  const initial: UserAccountAggregateState = { kind: "NotCreated", id };
  return events.reduce(UserAccountAggregateState.applyEvent, initial);
};

const executeRename =
  (eventStore: EventStore) =>
  (
    id: UserAccountId,
    eventId: DomainEventId,
    newName: UserAccountName,
    now: Date,
  ): ResultAsync<UserAccountId, RenameUseCaseError> =>
    eventStore
      .loadEvents(id)
      .mapErr(toUseCaseError)
      .andThen((events) => {
        const state = replayState(id, events);
        if (state.kind !== "Created") {
          return errAsync({ kind: "UserAccountNotFound", id } as const);
        }
        return UserAccount.rename(state.user, eventId, newName, now)
          .asyncAndThen(([, event]) =>
            eventStore.persistEvent(event, events.length).mapErr(toUseCaseError),
          )
          .map(() => id);
      });
```

**実行関数のルール:**
- **ドメインロジックを実行関数に書かない。** 復元・永続化の調整に徹する
- decide関数が `err` を返したら永続化しない
- decide関数が `ok` を返したらイベントを永続化する
- 楽観的ロック（expectedVersion）で並行更新の衝突を検出する

### 5. ユースケース層（ResultAsync）

```typescript
type UserAccountUseCase = Readonly<{
  createUserAccount: (
    name: UserAccountName,
    emailAddress: EmailAddress,
  ) => ResultAsync<UserAccountId, CreateUserAccountError>;
  renameUserAccount: (
    id: UserAccountId,
    newName: UserAccountName,
  ) => ResultAsync<UserAccountId, RenameUseCaseError>;
}>;

const userAccountUseCase = (
  eventStore: EventStore,
  clock: () => Date,
  newEventId: () => DomainEventId,
): UserAccountUseCase => ({
  createUserAccount: (name, emailAddress) => {
    const id = UserAccountId.generate();
    const [, event] = UserAccount.create(id, newEventId(), name, emailAddress, clock());
    return eventStore.persistEvent(event, 0).mapErr(toUseCaseError).map(() => id);
  },

  renameUserAccount: (id, newName) =>
    executeRename(eventStore)(id, newEventId(), newName, clock()),
});
```

**ユースケース層のルール:**
- **ビジネスロジックを書く場所ではない。** 処理ステップの調整役に徹する
- `ResultAsync` の合成で処理を型安全に記述
- `clock` / `newEventId` は依存として注入する（`new Date()` を直接呼ばない）
- エラーはユースケース固有のエラー型にマッピング

## シリアライズ

### スキーマによるイベントシリアライズ

イベントストアへの書き込み・読み込みはスキーマ（以下はZodの例）で検証する。
`as` キャストでの復元は禁止。

```typescript
import { z } from "zod";

const CreatedV1Schema = z.object({
  kind: z.literal("Created_V1"),
  id: DomainEventId.schema,
  entityId: UserAccountId.schema,
  name: UserAccountName.schema,
  emailAddress: EmailAddress.schema,
  occurredAt: z.coerce.date(),
});

const RenamedV1Schema = z.object({
  kind: z.literal("Renamed_V1"),
  id: DomainEventId.schema,
  entityId: UserAccountId.schema,
  oldName: UserAccountName.schema,
  newName: UserAccountName.schema,
  occurredAt: z.coerce.date(),
});

const UserAccountEventSchema = z.discriminatedUnion("kind", [
  CreatedV1Schema,
  RenamedV1Schema,
  DeletedV1Schema,
]);
```

**シリアライズ方針:**
- イベントとスナップショットの両方をスキーマで定義
- `kind` の `_V1` サフィックスでバージョンを表現し、新バージョンは新しいスキーマとして追加
- 旧バージョンのイベントも読めるように、スキーマは追加のみ（削除・変更しない）

### スナップショット戦略

| 設定 | 値 | 理由 |
|------|-----|------|
| 保存頻度 | 1000イベントごと | 起動時間とストレージのバランス |
| 保持数 | 最新2つ | リカバリ安全性の確保 |

## テスト戦略

### ドメインモデルテスト（インフラ非依存）

```typescript
import { describe, it, expect } from "vitest";

const fixedNow = new Date("2024-01-01T00:00:00Z");

describe("UserAccount", () => {
  it("ユーザー名を変更できる", () => {
    const [user] = UserAccount.create(id, eventId, name, email, fixedNow);
    const result = UserAccount.rename(user, eventId2, newName, fixedNow);

    expect(result.isOk()).toBe(true);
    result.map(([updated, event]) => {
      expect(updated.name).toBe(newName);
      expect(event.kind).toBe("Renamed_V1");
    });
  });
});
```

### 実行関数テスト（インメモリイベントストア）

```typescript
const inMemoryEventStore = (): EventStore => {
  // NOTE: テスト用の局所的な可変状態（関数外に漏れない）
  const events: UserAccountEvent[] = [];
  return {
    loadEvents: () => okAsync([...events]),
    persistEvent: (event) => {
      events.push(event);
      return okAsync(undefined);
    },
  };
};
```

### テストの分離

| レベル | 対象 | ツール | インフラ依存 |
|--------|------|--------|-----------|
| ドメイン | decide/evolve関数 | Vitest | なし |
| 実行関数 | 復元・永続化の調整 | Vitest + インメモリストア | なし |
| シリアライザ | イベントスキーマの変換 | Vitest | なし |
| 統合 | エンドツーエンド | LocalStack | あり |

## 関連スキルとの使い分け

| スキル | フォーカス | 使うタイミング |
|--------|----------|---------------|
| **本スキル** | TypeScriptでの具体的実装 | CQRS/ESをTypeScriptで実装するとき |
| cqrs-tradeoffs | CQRS採用判断のトレードオフ分析 | CQRS導入の是非を検討するとき |
| cqrs-to-event-sourcing | なぜESが必要になるかの論理的説明 | ESの必然性を理解したいとき |
| cqrs-aggregate-modeling | CQRS導入時の集約境界再定義 | 集約の粒度を見直すとき |
| aggregate-design | 集約設計ルール全般 | 集約の新規設計やレビューのとき |
| domain-building-blocks | VO/Entity/Aggregate等の設計 | ドメインモデル全体を設計するとき |

## 参考文献

- かとじゅん「Apache Pekko(もしくはAkka)で実現するCQRS/Event Sourcingシステム設計の完全開発ガイド」 - https://tech-book.precena.co.jp/entry/pekko-cqrs-es-guide
  （本スキルのアーキテクチャの原典。Scala/Pekko実装をTypeScriptの関数型パターンに置き換えている）
- Scott Wlaschin "Domain Modeling Made Functional" - decide/evolveパターンの理論的背景

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `cqrs-tradeoffs`: CQRS/ES採用判断のトレードオフ分析
- `cqrs-to-event-sourcing`: CQRSからイベントソーシングへの必然性
- `aggregate-design`: ドメインモデルとしての集約設計ルール
