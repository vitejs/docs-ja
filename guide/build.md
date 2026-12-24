# 本番環境用のビルド

作成したアプリケーションを本番環境にデプロイするには、`vite build` コマンドを実行するだけです。デフォルトでは、ビルドのエントリーポイントとして `<root>/index.html` を使用し、静的ホスティングサービスで提供するのに適したアプリケーションバンドルを生成します。一般的なサービスについてのガイドは [静的サイトのデプロイ](./static-deploy) をご覧ください。

<ScrimbaLink href="https://scrimba.com/intro-to-vite-c03p6pbbdq/~037q?via=vite" title="Building for Production">Scrimba でインタラクティブなレッスンを見る</ScrimbaLink>

## ブラウザーの互換性 {#browser-compatibility}

デフォルトでは、プロダクションバンドルはメジャーリリースごとに固定された日付時点の [Baseline](https://web-platform-dx.github.io/baseline/) Widely Available と互換性のある最小のブラウザーバージョンをターゲットにします。このメジャーにおけるデフォルトのブラウザーサポート範囲は次のとおりです:

<!-- Search for the `ESBUILD_BASELINE_WIDELY_AVAILABLE_TARGET` constant for more information -->

- Chrome >=111
- Edge >=111
- Firefox >=114
- Safari >=16.4

[`build.target` 設定オプション](/config/build-options.md#build-target)を介してカスタムターゲットを指定でき、最も低いターゲットは `es2015` です。より低いターゲットが設定された場合、Vite は[ネイティブ ESM の動的インポート](https://caniuse.com/es6-module-dynamic-import)と [`import.meta`](https://caniuse.com/mdn-javascript_operators_import_meta) に依存するため、以下の最小ブラウザサポート範囲が必要です:

<!-- Search for the `defaultEsbuildSupported` constant for more information -->

- Chrome >=64
- Firefox >=67
- Safari >=11.1
- Edge >=79

Vite はデフォルトでは構文変換のみを扱い **Polyfill をカバーしていない** ことに注意してください。ユーザーのブラウザーの UserAgent 文字列に基づいて Polyfill バンドルを自動生成する https://cdnjs.cloudflare.com/polyfill/ をチェックしてみてください。

レガシーブラウザーは [@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) を介してサポートすることができます。このプラグインはレガシーチャンクとそれに対応する ES 言語機能 Polyfill を自動的に生成します。レガシーチャンクは ESM をネイティブにサポートしていないブラウザーでのみ条件付きで読み込まれます。

## Public Base Path

- 関連: [静的アセットの取り扱い](./assets)

ネストしたパブリックパスの下にプロジェクトをデプロイする場合は [`base` 設定オプション](/config/shared-options.md#base) を指定するだけでそれに伴いすべてのアセットパスが書き換えられます。このオプションは `vite build --base=/my/public/path/` のようにコマンドラインフラグとして指定することもできます。

JS でインポートされたアセット URL、CSS の `url()` 参照、`.html` ファイルのアセット参照はビルド時にこのオプションを考慮して自動的に調整されます。

例外はその場で動的に URL を連結する必要がある場合です。この場合は、グローバルに注入された `import.meta.env.BASE_URL` 変数を使用することができ、これがベースのパブリックパスになります。この変数はビルド時に静的に置き換えられるので、そのままの形で表示されなければならないことに注意してください（つまり、`import.meta.env['BASE_URL']` は動作しません）。

ベースパスの高度な制御については、[高度なベースパスの設定](#advanced-base-options)を参照してください。

### 相対的な base

ベースパスが事前にわからない場合は、相対的なベースパスとして `"base": "./"` または `"base": ""` を設定できます。これにより、生成されるすべての URL が各ファイルに対して相対的なものになります。

:::warning 相対的な base を使用する場合の古いブラウザーのサポート

相対的な base には `import.meta` の対応が必要です。[`import.meta` に対応していないブラウザー](https://caniuse.com/mdn-javascript_operators_import_meta)をサポートする必要がある場合、[`legacy` プラグイン](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy) が利用できます。

:::

IIFE や UMD などのフォーマットを使用するブラウザー向けビルドでは、Vite は相対的なアセット URL を解決する際のフォールバックの base として `document.baseURI` を使用することがあります。そのため、HTML の `<base href>` がそれらの URL の解決先に影響を与える可能性があります。ドキュメントの base は必ずアプリケーションの管理下に置いてください。

## ビルドのカスタマイズ

ビルドは様々な [build 設定オプション](/config/build-options.md) でカスタマイズできます。特に、基礎となる [Rolldown options](https://rolldown.rs/reference/) を `build.rolldownOptions` で直接調整することができます:

```js [vite.config.js]
export default defineConfig({
  build: {
    rolldownOptions: {
      // https://rolldown.rs/reference/
    },
  },
})
```

例えば、ビルド時にのみ適用されるプラグインを使って複数の Rolldown 出力を指定することができます。

## チャンク戦略

チャンクの分割方法は [`build.rolldownOptions.output.codeSplitting`](https://rolldown.rs/reference/OutputOptions.codeSplitting) で設定できます（[Rolldown ドキュメント](https://rolldown.rs/in-depth/manual-code-splitting)参照）。フレームワークを使用する場合は、チャンクの分割方法の構成についてそのフレームワークのドキュメントを参照してください。

## 読み込みエラーのハンドリング

Vite は動的インポートの読み込みに失敗したときに `vite:preloadError` イベントを出力します。`event.payload` には元のインポートエラーが含まれます。`event.preventDefault()` を呼んだ場合、エラーはスローされません。

```js twoslash
window.addEventListener('vite:preloadError', (event) => {
  window.location.reload() // たとえば、ページをリロードする
})
```

[リトライ可能なモジュールの読み込み](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import#browser_compatibility)に対応しているブラウザーでは、一時的なネットワークエラーや HTTP エラーが発生した後に、アプリケーションやフレームワークが元の動的インポートを再試行できます。古いブラウザーは失敗結果をモジュールマップにキャッシュするため、ページのリロードが必要です。

新しいデプロイが行われると、ホスティングサービスは前回のデプロイからアセットを削除することがあります。その結果、新しいデプロイメントの前にあなたのサイトを訪れたユーザーがインポートエラーに遭遇してしまう可能性があります。このエラーが起こるのは、そのユーザーのデバイス上で実行されているアセットが古くなり、対応する削除された古いチャンクをインポートしようとしてしまうためです。このイベントは、このような状況に対処するのに便利です。この場合、HTML ファイルに `Cache-Control: no-cache` を設定してください。そうしないと古いアセットが参照され続けてしまいます。

## ファイル変更時のリビルド

`vite build --watch` で Rolldown のウォッチャーを有効にすることができます。 また、`build.watch` を介して基礎となる [`WatcherOptions`](https://rolldown.rs/reference/InputOptions.watch) を直接調整することもできます:

```js [vite.config.js]
export default defineConfig({
  build: {
    watch: {
      // https://rolldown.rs/reference/InputOptions.watch
    },
  },
})
```

`--watch` フラグを有効にすると、バンドル対象のファイルを変更した際に再ビルドがトリガーされます。設定ファイルとその依存関係の変更には、ビルドコマンドの再起動が必要です。

## マルチページアプリ {#multi-page-app}

以下のようなソースコード構造があるとします:

```
├── package.json
├── vite.config.js
├── index.html
├── main.js
└── nested
    ├── index.html
    └── nested.js
```

開発時には、`/nested/` に移動またはリンクするだけで、通常の静的ファイルサーバーと同じように期待通りに動作します。

ビルド時には、エントリーポイントとして複数の `.html` ファイルを指定するだけです:

```js twoslash [vite.config.js]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  input: {
    main: resolve(import.meta.dirname, 'index.html'),
    nested: resolve(import.meta.dirname, 'nested/index.html'),
  },
})
```

別のルートを指定した場合でも、入力パスを解決する際には `import.meta.dirname` が `vite.config.js` ファイルのフォルダーになることに注意してください。そのため、`resolve` の引数に自分の `root` エントリーを追加する必要があります。

HTML ファイルの場合、Vite は `rolldownOptions.input` オブジェクトのエントリーに指定された名前を無視し、代わりに dist フォルダーに HTML アセットを生成する際にファイルの解決済み ID を尊重することに注意してください。これにより、開発サーバーの動作方法と一貫した構造が保証されます。

## ライブラリーモード {#library-mode}

ブラウザー向けのライブラリーを開発していると、実際のライブラリーをインポートしたテスト/デモページにほとんどの時間を費やすことになると思われます。Vite を使えば、`index.html` をその目的のために使うことができスムーズな開発を行うことができます。

配布のためにライブラリーをバンドルするときには [`build.lib` 設定オプション](/config/build-options.md#build-lib) を使用します。また、ライブラリーにバンドルしたくない依存関係、例えば `vue` や `react` などは必ず外部化してください:

::: code-group

```js twoslash [vite.config.js（単一エントリー）]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: resolve(import.meta.dirname, 'lib/main.js'),
      name: 'MyLib',
      // 適切な拡張子が追加されます
      fileName: 'my-lib'
    },
    rolldownOptions: {
      // ライブラリーにバンドルされるべきではない依存関係を
      // 外部化するようにします
      external: ['vue'],
      output: {
        // 外部化された依存関係のために UMD のビルドで使用する
        // グローバル変数を提供します
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})
```

```js twoslash [vite.config.js（複数エントリー）]
import { resolve } from 'node:path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    lib: {
      entry: {
        'my-lib': resolve(import.meta.dirname, 'lib/main.js'),
        secondary: resolve(import.meta.dirname, 'lib/secondary.js'),
      },
      name: 'MyLib',
    },
    rolldownOptions: {
      // ライブラリーにバンドルされるべきではない依存関係を
      // 外部化するようにします
      external: ['vue'],
      output: {
        // 外部化された依存関係のために UMD のビルドで使用する
        // グローバル変数を提供します
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})
```

:::

エントリーファイルには、パッケージのユーザーがインポートできるエクスポートが含まれることになります:

```js [lib/main.js]
import Bar from './Bar.vue'
import Foo from './Foo.vue'
export { Foo, Bar }
```

この設定で `vite build` を実行するとライブラリーの出荷を目的とした Rollup プリセットが使用され 2 つのバンドルフォーマットが生成されます:

- `es` と `umd`（単一のエントリー用）
- `es` と `cjs`（複数のエントリー用）

フォーマットは [`build.lib.formats`](/config/build-options.md#build-lib) オプションで設定できます。

```
$ vite build
building for production...
dist/my-lib.js      0.08 kB / gzip: 0.07 kB
dist/my-lib.umd.cjs 0.30 kB / gzip: 0.16 kB
```

ライブラリーに推奨される `package.json`:

::: code-group

```json [package.json（単一エントリー）]
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.umd.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.umd.cjs"
    }
  }
}
```

```json [package.json（複数エントリー）]
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.cjs"
    },
    "./secondary": {
      "import": "./dist/secondary.js",
      "require": "./dist/secondary.cjs"
    }
  }
}
```

:::

### CSS サポート

ライブラリーが CSS をインポートしている場合、ビルドされた JS ファイルとは別に、単一の CSS ファイルとしてバンドルされます（例えば、`dist/my-lib.css` など）。デフォルトのファイル名は `build.lib.fileName` ですが、[`build.lib.cssFileName`](/config/build-options.md#build-lib) で変更することもできます。

ユーザーがインポートできるように、`package.json` で CSS ファイルをエクスポートできます:

```json {12}
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.umd.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.umd.cjs"
    },
    "./style.css": "./dist/my-lib.css"
  }
}
```

::: tip ファイル拡張子
`package.json` が `"type": "module"` を含まない場合、Vite は Node.js の互換性のため異なるファイル拡張子を生成します。`.js` は `.mjs` に、`.cjs` は `.js` になります。
:::

::: tip 環境変数
ライブラリーモードでは、すべての [`import.meta.env.*`](./env-and-mode.md) の使用箇所はプロダクション用にビルドする際、静的に置き換えられます。ただし、`process.env.*` の使用箇所はそうではないので、ライブラリーの利用者は動的にそれを変更できます。これが望ましくない場合は、例えば `define: { 'process.env.NODE_ENV': '"production"' }` を使用して静的に置き換えたり、[`esm-env`](https://github.com/benmccann/esm-env) を使用してバンドラーやランタイムとの互換性を高めることができます。
:::

::: warning 高度な使い方
ライブラリーモードには、ブラウザー向けのライブラリーや JS フレームワークライブラリーのためのシンプルで opinionated な設定が含まれています。非ブラウザーライブラリーをビルドする場合、または高度なビルドフローを必要とする場合は、[tsdown](https://tsdown.dev/) または [Rolldown](https://rolldown.rs/) を直接使用できます。
:::

## 高度なベースパスの設定 {#advanced-base-options}

::: warning
この機能は実験的です。[フィードバックをしてください](https://github.com/vitejs/vite/discussions/13834)。
:::

高度なユースケースでは、異なるキャッシュ戦略を利用する場合を例として、デプロイされたアセットファイルとパブリックファイルが別々のパスに存在することがあります。
ユーザーは 3 つの異なるパスにデプロイすることを選択することがあります:

- 生成されたエントリー HTML ファイル（SSR により処理されることがある）
- 生成されたハッシュ付きのアセット（JS や CSS や画像などのほかのファイル）
- コピーされた[パブリックファイル](assets.md#the-public-directory)

このような事例では単一の静的な [base](#public-base-path) だけでは不十分です。実験的な `renderBuiltUrl` プラグインフックを使用すると、ビルド時に、ビルドされた URL を変更できます。

```ts
import type { Plugin } from 'vite'

const publicCdn: Plugin = {
  name: 'public-cdn',
  renderBuiltUrl: {
    filter: { type: ['public'] },
    handler(specifier) {
      if (specifier.type === 'url') {
        return {
          type: 'url',
          value: {
            ...specifier.value,
            protocol: 'https:',
            hostname: 'cdn.example.com',
          },
        }
      }
      return specifier
    },
  },
}
```

マッチした各フックは、直前のフックの結果を受け取ります。フックのコンテキストは、現在のビルド環境を `this.environment` として公開します。URL のパス名とフラグメントには、URL エンコードされた形式が使用されます。クエリーパラメーターの読み取りと更新には `searchParams` を使用してください。

出力されたチャンク間のインポートと再エクスポートを絞り込むには `static-import` を、出力されたチャンク間のリテラルの動的インポートを絞り込むには `dynamic-import` を使用します。Vite は、書き換えられた指定子をモジュールプリロードと、生成されたチャンクのインポートマップにも引き継ぎます。JavaScript では、`hostId` は出力チャンクのファイル名であり、ハッシュのプレースホルダーがまだ含まれている場合があります。

Vite は `experimental.renderBuiltUrl` 設定オプションもサポートしています。設定されている場合は、プラグインフックよりも優先されます。

```ts twoslash
import type { UserConfig } from 'vite'
// prettier-ignore
const config: UserConfig = {
// ---cut-before---
experimental: {
  renderBuiltUrl(filename, { hostType }) {
    if (hostType === 'js') {
      return { runtime: `window.__toCdnUrl(${JSON.stringify(filename)})` }
    } else {
      return { relative: true }
    }
  },
},
// ---cut-after---
}
```

ハッシュ付きのアセットファイルとパブリックファイルが一緒にデプロイされていない場合は、関数に渡される 2 つ目の `context` パラメーターに含まれるアセット `type` を使って、それぞれのグループに対する設定を独立して定義できます。

```ts twoslash
import path from 'node:path'
import type { UserConfig } from 'vite'
// prettier-ignore
const config: UserConfig = {
// ---cut-before---
experimental: {
  renderBuiltUrl(filename, { hostId, hostType, type }) {
    if (type === 'public') {
      return 'https://www.domain.com/' + filename
    } else if (path.extname(hostId) === '.js') {
      return {
        runtime: `window.__assetsPath(${JSON.stringify(filename)})`
      }
    } else {
      return 'https://cdn.domain.com/assets/' + filename
    }
  },
},
// ---cut-after---
}
```

渡される `filename` はデコードされた URL であり、関数が URL 文字列を返す場合には、その文字列もデコードする必要があるということに注意してください。Vite は URL をレンダリングする時にエンコーディングを自動的に処理します。ランタイムコードはそのままレンダリングされるため、`runtime` を持つオブジェクトが返される場合には、必要な場所で自分自身でエンコーディングを処理する必要があります。

JavaScript のプリロードの依存関係では、`filename` と `hostId` に `!~{001}~` のような Rolldown のハッシュプレースホルダーが含まれることがあります。これらのパスを使用する URL やランタイム式を返す場合は、プレースホルダーをそのまま保持してください。
Vite は、リテラルのプレースホルダーと、`!~%7B001%7D~` や `!~%7b001%7d~` のように波括弧がパーセントエンコードされたプレースホルダーの両方を受け入れ、どちらの形式も最終的なハッシュに解決します。
