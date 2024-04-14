参考記事：<br/>
https://qiita.com/itachi/items/05fbe67c7168703a34e7<br/>
https://qiita.com/howdy39/items/6e2c75861bc5a14b2acf<br/>


### 1. Next.jsのプロジェクトの作成

カレントディレクトリにNext.jsのプロジェクトを作成する
```
npx create-next-app ./ --ts
```
※ プロジェクト名を『npx create-next-app {プロジェクト名} --ts」でも可　 プロジェクト名に大文字使えないので注意

開発サーバーを立ち上げて、アプリを動かす
```
npm run dev
```
### 3-3. Prettierの実行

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

2024/4/14 eslint-plugin-prettierも必要
```
npm install eslint-plugin-prettier@latest --save-dev
```

### 3. .eslintrc.jsonの編集
ルートディレクトリの.eslintrc.jsonを以下のように編集。　※2024/4/14 バージョンアップによりこの手順は飛ばす※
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

### 4. ESLintの実行
### 2-3. ESLintの実行
package.jsonのscriptsに以下を追加。
srcディレクトリ直下の.ts, .tsxファイルのみ適用する

```
"scripts": {
  "lint": "eslint --ext .ts,.tsx src",
  "lint:fix": "eslint --ext .ts,.tsx src --fix",
}
```

以下のコマンドを実行
```
npm run lint
```

### 3. Prettierの設定
```
npm i --dev prettier eslint-config-prettier
```

### .prettierrc.jsonの作成
```
{
  "tabWidth"; 2, // タブをスペースに変換する際のスペース文字数
  "trailingComma"; "es5", // 配列やオブジェクトの末尾の要素もしくはプロパティ値にカンマを付加するか
  "semi"; false, // ステートメントの末尾にセミコロンをつけるか
  "singleQuote"; true // 文字列をシングルクォートで囲うか
}
```

### 3-3. Prettierの実行
package.jsonのscriptsに以下を追加。
```
"scripts": {
  "format": "prettier --write --ignore-path .gitignore './**/*.{js,jsx,ts,tsx,json,css}'"
}
```

以下のコマンドを実行
```
npm run format
```
