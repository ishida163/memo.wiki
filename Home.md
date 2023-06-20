## 自分用のreact-next-typescriptの環境構築メモ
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

2. ESLintの設定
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