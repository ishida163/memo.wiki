参考記事：
https://qiita.com/itachi/items/05fbe67c7168703a34e7


### 1. Next.jsのプロジェクトの作成

カレントディレクトリにNext.jsのプロジェクトを作成する
```
npx create-next-app ./ --ts
```
※ プロジェクト名を『npx create-next-app {プロジェクト名} --ts」でも可　

開発サーバーを立ち上げて、アプリを動かす
```
npm run dev
```

### 2. ESLintの設定
```
npm i --dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-react eslint-plugin-react-hooks
```

- @typescript-eslint/parser
  - TypeScriptをESLintが理解できるようにパース(プログラムで扱えるようなデータ構造の集合体に変換)する
- @typesctipt-eslint/eslintplugin
  - ESLintのTypeScript用プラグイン(ESLintの追加ルールをまとめたnpmパッケージ)
- eslint-plugin-react
  - ESLintのReact用のプラグイン
- eslint-plugin-react-hooks
  - ESLintのReactフック用のプラグイン

### 2-2. .eslintrc.jsonの編集
ルートディレクトリの.eslintrc.jsonを以下のように編集。
```
{
  // JavaScriptの実行環境を指定
  "env": {
    "browser": true,
    "es2021": true
  },

  // 構文解析に使用するパーサーの指定
  // デフォルトではES5しかパースできない
  "parser": "@typescript-eslint/parser",

  // parserのオプションを設定
  // JSXやECMAScriptのバージョンの設定など
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": 12,
    "sourceType": "module"
  },

  // 任意のルール実行時に適用される追加の共有設定
  "settings": {
    "react": {
      "version": "detect"
    }
  },

  // 追加ルールの指定
  // pluginsにルールを指定しても、ルールは適用されていない状態
  // 追加ルールを適用する場合は、extendsかrulesで設定が必要
  "plugins": ["react", "react-hooks", "@typescript-eslint"],

  // 共有設定の適用
  // 各pluginで公開されている設定ファイルを指定することで、ルールの設定を適用
  // ルール設定が重複する場合は、後から指定したものが適用される
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/eslint-recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:prettier/recommended"
  ],

  // 個別のルール設定
  // extendsで指定した共有設定以外の個別設定
  // 0:無効, 1:警告, 2: エラー
  "rules": {
    "react/props-types": 0,
    "react/react-in-jsx-scope": 0
  }
}
```