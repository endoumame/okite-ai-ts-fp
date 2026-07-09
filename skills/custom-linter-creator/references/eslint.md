# TypeScript (ESLint) カスタムルール実装ガイド

## 概要

ESLintのカスタムルールをローカルプラグインとして作成する。TypeScriptプロジェクトでは
`typescript-eslint` と組み合わせ、型情報を使うルールも実装できる。

## バージョン互換性

| ツール | 対象バージョン | 注意事項 |
|--------|--------------|---------|
| ESLint | 9.x | flat config（`eslint.config.js`）が標準 |
| typescript-eslint | 8.x | TypeScript構文のAST（TSTypeAliasDeclaration等）を扱う場合に必要 |
| Node.js | 18.18.0以上 | ESLint 9.x の必須要件 |

## ディレクトリ構造

```
lints/
├── package.json
├── index.js            # プラグインエントリポイント
└── rules/
    ├── no-ambiguous-suffix.js
    └── single-export-per-file.js
```

## セットアップ

**package.json:**
```json
{
  "name": "eslint-plugin-project-lints",
  "version": "1.0.0",
  "main": "index.js",
  "peerDependencies": {
    "eslint": ">=9.0.0"
  }
}
```

**index.js:**
```javascript
const noAmbiguousSuffix = require("./rules/no-ambiguous-suffix");
const singleExportPerFile = require("./rules/single-export-per-file");

module.exports = {
  rules: {
    "no-ambiguous-suffix": noAmbiguousSuffix,
    "single-export-per-file": singleExportPerFile,
  },
};
```

## ルール実装例

型エイリアス（関数型ドメインモデリングの主要構成要素）とクラスの両方を検査する例。

```javascript
// rules/no-ambiguous-suffix.js
const AMBIGUOUS_SUFFIXES = ["Manager", "Util", "Helper", "Service", "Handler"];

const findAmbiguousSuffix = (name) =>
  AMBIGUOUS_SUFFIXES.find((suffix) => name.endsWith(suffix));

module.exports = {
  meta: {
    type: "suggestion",
    docs: {
      description: "曖昧なサフィックスの使用を禁止する",
    },
    messages: {
      ambiguousSuffix:
        "型 '{{type_name}}' は曖昧なサフィックス '{{suffix}}' を使用している。\n" +
        "修正手順:\n" +
        "1. この型の責務を特定する\n" +
        "2. 責務を具体的に表す名前に変更する\n" +
        "   例: UserManager → UserRepository / UserAuthenticator\n" +
        "3. この型への全参照を新しい名前に更新する\n" +
        "コンテキスト: {{file_path}}:{{line_number}} の {{type_name}}\n" +
        "スコープ: 型定義とその参照のみ変更すること\n" +
        "理由: 曖昧な名前はコードの意図を伝えにくいため",
    },
  },
  create(context) {
    const report = (idNode) => {
      const suffix = findAmbiguousSuffix(idNode.name);
      if (suffix === undefined) return;
      context.report({
        node: idNode,
        messageId: "ambiguousSuffix",
        data: {
          type_name: idNode.name,
          suffix,
          // コンテキスト情報を動的に埋め込む
          file_path: context.filename,
          line_number: idNode.loc.start.line,
        },
      });
    };

    return {
      // type Foo = ...（typescript-eslint のパーサが必要）
      TSTypeAliasDeclaration(node) {
        report(node.id);
      },
      TSInterfaceDeclaration(node) {
        report(node.id);
      },
      ClassDeclaration(node) {
        if (node.id) report(node.id);
      },
    };
  },
};
```

**コンテキスト情報の取得方法:**
- `context.filename`: 現在のファイルパスを取得
- `node.loc.start.line`: ノードの開始行番号を取得
- `node.loc.start.column`: ノードの開始列番号を取得
- `context.sourceCode.getText(node)`: ノードのソースコードを取得

## プロジェクトへの統合

**eslint.config.js (flat config):**
```javascript
const tseslint = require("typescript-eslint");
const projectLints = require("./lints");

module.exports = [
  ...tseslint.configs.recommended,
  {
    plugins: {
      "project-lints": projectLints,
    },
    rules: {
      "project-lints/no-ambiguous-suffix": "error",
      "project-lints/single-export-per-file": "error",
    },
  },
];
```

**実行:**
```bash
npx eslint .
```

## 型情報を使うルール

`kind` 判別子の網羅性や `as` キャストの検出など、型情報が必要なルールは
`typescript-eslint` の `parserOptions.projectService` を有効にして実装する。

```javascript
// eslint.config.js
module.exports = [
  {
    languageOptions: {
      parserOptions: {
        projectService: true,
      },
    },
  },
];
```

既存ルールの活用も検討する（フルスクラッチの前に確認）:

| 強制したい規約 | 既存ルール |
|--------------|-----------|
| `as` キャストの禁止 | `@typescript-eslint/consistent-type-assertions` (`assertionStyle: "never"`) |
| `interface` より `type` | `@typescript-eslint/consistent-type-definitions` (`"type"`) |
| switch の網羅性 | `@typescript-eslint/switch-exhaustiveness-check` |
| 破壊的メソッドの禁止 | `functional/immutable-data`（eslint-plugin-functional） |
