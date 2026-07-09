---
name: repository-design
description: >
  DDDにおけるリポジトリの設計ルールとアンチパターンを提供する。集約単位の命名規則、
  CQS（Command Query Separation）に基づくメソッド設計、入出力の型制約をチェックする。
  コードレビュー、新規実装、リファクタリング時にリポジトリ設計の問題を検出する場合に使用。
  対象言語: TypeScript（サーバーサイド）。
  トリガー：「リポジトリの設計をレビュー」「Repository名がおかしい」「findByIdの戻り値」
  「リポジトリがDTOを返している」「テーブル名でリポジトリを作ってしまった」
  「集約単位のリポジトリ」「リポジトリのアンチパターン」「リポジトリのCQS」
  といったリポジトリ設計関連リクエストで起動。
---

# Repository Design

リポジトリは集約のI/Oに特化した責務である。

## 設計原則

### 命名規則

リポジトリ名は `集約名 + Repository` でなければならない。

```text
# NG: テーブル名ベース
OrdersTableRepository
UserAccountsRepository  (テーブル名 user_accounts に由来)

# NG: DTOベース
OrderDtoRepository
UserResponseRepository

# OK: 集約名ベース
OrderRepository
UserRepository
```

**検出基準**: リポジトリ名に `Table`, `Dto`, `Entity`, `Record`, `Row` 等のインフラ用語が含まれている。

### CQS（Command Query Separation）

リポジトリのメソッドはCQSに従う。各メソッドはコマンド（状態変更、戻り値なし）またはクエリ（状態変更なし、値を返す）のいずれかである。

**Query（問い合わせ）**: 集約を返す。副作用なし。

**Command（命令）**: 集約を受け取り、voidを返す。状態を変更する。

### 単件・複数件I/O

リポジトリのインターフェースは、関数プロパティ記法の `type` として定義する
（メソッド記法は双変性により型安全性を損なうため使わない）。

**単件I/O**:

```typescript
type OrderRepository = Readonly<{
  // Query: 単件取得
  findById: (id: OrderId) => ResultAsync<Order | undefined, RepositoryError>;

  // Command: 単件保存
  store: (order: Order) => ResultAsync<void, RepositoryError>;
}>;
```

**複数件I/O**:

```typescript
type OrderRepository = Readonly<{
  // Query: 複数件取得
  findByIds: (ids: ReadonlyArray<OrderId>) => ResultAsync<ReadonlyArray<Order>, RepositoryError>;

  // Command: 複数件保存
  storeMulti: (orders: ReadonlyArray<Order>) => ResultAsync<void, RepositoryError>;
}>;
```

### エラー処理パターン

エラーはResult型（`ResultAsync`）で表現するのを基本とする。
エラー方式の詳細な設計指針は `error-handling` スキルを参照。

**ResultAsync方式（推奨）**:

```typescript
type OrderRepository = Readonly<{
  // Query: Result型でエラーを返す
  findById: (id: OrderId) => ResultAsync<Order | undefined, RepositoryError>;

  // Command
  store: (order: Order) => ResultAsync<void, RepositoryError>;
}>;
```

**Promise方式（例外をフレームワークに委譲する場合）**:

```typescript
type OrderRepository = Readonly<{
  findById: (id: OrderId) => Promise<Order | undefined>;
  store: (order: Order) => Promise<void>;
}>;
```

## アンチパターン

### findByIdの戻り値が集約でない

```typescript
// NG: DTOを返す
findById: (id: OrderId) => ResultAsync<OrderDto, RepositoryError>;

// NG: テーブル行を返す
findById: (id: OrderId) => ResultAsync<OrderRow, RepositoryError>;

// NG: エンティティの一部を返す
findById: (id: OrderId) => ResultAsync<OrderSummary, RepositoryError>;

// OK: 集約を返す
findById: (id: OrderId) => ResultAsync<Order | undefined, RepositoryError>;
```

### ドメインロジックを含むメソッド名

リポジトリは集約のI/O（保存・取得・削除）のみを担う。ドメイン固有の操作をメソッド名に含めてはならない。

```typescript
// NG: ドメインロジックがリポジトリに漏れている
leave: (userId: UserId) => ...          // 「退会」はドメインの振る舞い
activate: (orderId: OrderId) => ...     // 「有効化」はドメインの振る舞い
cancel: (orderId: OrderId) => ...       // 「キャンセル」はドメインの振る舞い
approve: (requestId: RequestId) => ...  // 「承認」はドメインの振る舞い
rename: (userId: UserId) => ...         // 「名前の変更」はドメインの振る舞い

// NG: DB操作を想起するメソッド名(リポジトリはDB以外の実装もありえるため)
insert: (order: Order) => ...           // INSERT文を連想
update: (order: Order) => ...           // UPDATE文を連想
select: (id: OrderId) => ...            // SELECT文を連想
upsert: (order: Order) => ...           // UPSERT文を連想

// OK: コレクションとしてのI/O操作
store: (user: User) => ResultAsync<void, RepositoryError>;
put: (order: Order) => ResultAsync<void, RepositoryError>;
add: (order: Order) => ResultAsync<void, RepositoryError>;
delete: (order: Order) => ResultAsync<void, RepositoryError>;
findById: (id: OrderId) => ResultAsync<Order | undefined, RepositoryError>;
storeMulti: (orders: ReadonlyArray<Order>) => ResultAsync<void, RepositoryError>;
findByIds: (ids: ReadonlyArray<OrderId>) => ResultAsync<ReadonlyArray<Order>, RepositoryError>;
```

**許可されるメソッド名**: 
- 単体系
  - `store`
  - `findById`
  - `delete`
  - `put`
  - `remove`
  - `add`
- 複数形
  - `storeMulti`
  - `findByIds`
  - `deleteMulti`
  - `putMulti`
  - `addMulti`

等のI/O操作。

**禁止されるメソッド名**:
- ドメイン用語: `leave`, `activate`, `cancel`, `approve` 等
- DB操作用語: `insert`, `update`, `select`, `upsert` 等

**正しい設計**: ドメインロジックは集約のメソッドで実行し、リポジトリはその結果を保存するだけ。

```typescript
// 集約のコンパニオン関数でドメインロジックを実行し、リポジトリは保存するだけ
userRepository
  .findById(userId)
  .andThen(ensureFound(userId))
  .map(User.leave) // 集約のコンパニオン関数
  .andThen((leftUser) => userRepository.store(leftUser));
```

### リポジトリから別のリポジトリを呼び出す

リポジトリの実装内で別のリポジトリを呼び出してはならない。集約間の調整はユースケース層（アプリケーションサービス）の責務である。

**理由**:
- **集約境界の違反**: リポジトリは1つの集約に対して1つ。別のリポジトリへの依存は集約境界が正しく設計されていない兆候
- **責務の混在**: リポジトリの責務は「集約の永続化と復元」であり、他の集約の取得はその責務に含まれない
- **隠れた結合**: 集約間の依存がインフラ層に埋もれ、発見・変更が困難になる
- **テスト困難性**: リポジトリのテストに別のリポジトリのモックが必要になる

```typescript
// NG: リポジトリの実装が別のリポジトリに依存
const orderRepository = (
  db: Database,
  productRepository: ProductRepository, // 別リポジトリへの依存
): OrderRepository => ({
  store: (order) =>
    productRepository
      .findById(order.productId)
      .andThen(/* ... */),
  // ...
});

// OK: ユースケース層で調整
const placeOrderUseCase =
  (orderRepository: OrderRepository, productRepository: ProductRepository) =>
  (command: PlaceOrderCommand) =>
    productRepository
      .findById(command.productId)
      .andThen(ensureFound(command.productId))
      .map((product) => Order.create(command.orderId, product.id, command.quantity))
      .andThen((order) => orderRepository.store(order));
```

**検出基準**: リポジトリのコンストラクタまたはメソッド内で別のリポジトリを参照している。

### storeの引数・戻り値の違反

```typescript
// NG: DTOを受け取る
store: (dto: OrderDto) => ResultAsync<void, RepositoryError>;

// NG: 保存後のDBレコードを返す（CQS違反）
store: (order: Order) => ResultAsync<OrderRow, RepositoryError>;

// NG: IDを返す（CQS違反）
store: (order: Order) => ResultAsync<OrderId, RepositoryError>;

// OK: 集約を受け取り、voidを返す
store: (order: Order) => ResultAsync<void, RepositoryError>;
```

## チェック手順

1. リポジトリのインターフェース/トレイトを特定する
2. 命名が `集約名 + Repository` であるか確認する
3. 各メソッドがCQSに従っているか確認する
   - Query: 集約を返す、副作用なし
   - Command: 集約を受け取る、voidを返す
4. 入出力の型が集約であるか確認する
5. 違反があれば具体的な修正案を提示する

## 関連スキル（併読推奨）
このスキルを使用する際は、以下のスキルも併せて参照すること：
- `repository-placement`: リポジトリインターフェースの配置場所（ユースケース層 vs ドメイン層）
- `aggregate-design`: リポジトリが永続化する集約の設計ルール
- `error-handling`: リポジトリの同期・非同期パターンにおけるエラー処理方式
