# 目次

[[_TOC_]]

# 概要

新しいプロジェクトで同じようなReactプロジェクトを作りたいときの、環境構築のやりかたメモ
（別のプロジェクトで書いたものを貼り付けました）

# 設定ファイル一覧

## `package.json` (抜粋)

dependencies, devDependenciesを入れる →scriptsのとこをコピペ
```
 "dependencies": {
    "next": "^9.2.2",
    "react": "^16.12.0",
    "react-dom": "^16.12.0"
  },
  "devDependencies": {
    "babel-plugin-module-resolver": "^4.0.0",
    "eslint": "^6.8.0",
    "eslint-plugin-react": "^7.18.3"
  },
  "scripts": {
    "dev": "next",
    "build": "next build",
    "start": "next start"
  }
```

## `.eslintrc.json`

手動で書いたのは

- `extends`の`plugin:react/recommended`
- `rules`の`react/prop-types: off`

```
{
  "env": {
    "browser": true,
    "es6": true
  },
  "extends": ["eslint:recommended", "plugin:react/recommended"],
  "globals": {
    "Atomics": "readonly",
    "SharedArrayBuffer": "readonly"
  },
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": 2018,
    "sourceType": "module"
  },
  "plugins": ["react"],
  "rules": {
    "react/prop-types": "off"
  }
}
```

## `.babelrc`

```
{
  "presets": ["next/babel"],
  "plugins": [
    [
      "module-resolver",
      {
        "root": ["./"],
        "alias": {
          "@": "./"
        }
      }
    ]
  ]
}
```

## `.gitignore`

```
# build output
.next

# dependencies
node_modules
```

# やること

## packageを入れる

`package.json`のdependencies, devDependenciesのpackageを`yarn add`してく

## `package.json`に`scripts`を追加

```
"scripts": {
    "dev": "next",
    "build": "next build",
    "start": "next start"
  }
```

## ESLintを初期化

```
eslint --init
```

で色々聞かれるので、設定していく

```
- How would you like to use ESLint? > To check syntax and find problems
- What type of modules does your project use? > JavaScript modules (import/export)
- Which framework does your project use? > React
- Where does your code run? > Browser
- What format do you want your config file to be in? > JSON
- The config that you've selected requires the following dependencies: Would you like to install them now with npm? > No
```

## 設定ファイルを書く

- `.babelrc`
- `.eslintrc.json`

の2つをいじる

最終的にどうなるかは↑を見てね

### `.babelrc`

- pluginにmodule-resolver
- presetsにnext/babel

を追加

### `.eslintrc.json`

- extendsに`plugin:react/recommended`
- rulesに`react/prop-types": "off"`

を追加

## `.gitignore`を書く

`.next`, `node_modules`がいらない

# 参考

Next.jsプロジェクトの作り方: https://nextjs.org/learn/basics/getting-started/setup

入れるパッケージについてのちょっとくわしい解説: https://gitlab.com/jkk-web/tech-baito-web/-/wikis/Packages-&-Plugins