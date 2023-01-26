For transformation, you need to select one compiler of below:

  - [`ttypescript`](https://github.com/cevek/ttypescript)
  - [`ts-patch`](https://github.com/nonara/ts-patch)

When you adapt `ttypescript` compiler, you have to use `ttsc` command instead of `tsc`.

Otherwise you select `ts-patch`, you can use pure(?) TypeScript compiler command `tsc`. However, it modifies JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some unexpected problem when you update typescript version after the setup process.




## Setup Wizard
```bash
npx typia setup
    --compiler (ttypescript|ts-patch)
    --manager (npm|pnpm|yarn)
    --project {tsconfig.json file path}
```

### `ttypescript`
Just type `npx typia setup`, that's all.

Also, you can specify package manager or target tsconfig.json file like below:

```bash
npx typia setup --manager npm
npx typia setup --manager pnpm
npx typia setup --manager yarn

npx typia setup --project tsconfig.json
npx typia setup --project tsconfig.test.json
```

After the setup, you can compile `typia` utilized code by using `ttsc` ([`ttypescript`](https://github.com/cevek/ttypescript)) command. If you want to run your TypeScript file directly through `ts-node`, add `-C ttypescript` argument like below:

```bash
# COMPILE THROUGH TTYPESCRIPT
npx ttsc

# RUN TS-NODE WITH TTYPESCRIPT
npx ts-node -C ttypescript src/index.ts
```

### `ts-patch`
If you want to use only `tsc` command, you can choose another option: [`ts-patch`](https://github.com/nonara/ts-patch). 

Set it up through `npx typia setup ts-patch` command and compile your project with pure(?) TypeScript compiler (`tsc`). When you want to run your TypeScript file directly, just use the pure `ts-node`, too. 

However, note that, the `ts-patch` will modify JavaScript files in `node_modules/typescript` directly. Therefore, it may cause some problems when you update typescript version after the `setup` process, until running `npm run prepare` command.

```bash
# SETUP
npx typia setup --compiler ts-patch

#COMPILE
npx tsc
npx ts-node src/index.ts

# AFTER UPDATE, HAVE TO RUN PREPARE COMMAND
npm install --save-dev typescript@latest
npm run prepare
```

## npm packages
### `ttypescript`
At first, install this `typia` by the `npm install` command. 

Also, you need additional `devDependencies` to compile the TypeScript code with transformation. Therefore, install those all libraries `typescript`, `ttypescript` and `ts-node`. Inform that, `ttypescript` is not mis-writing. Do not forget to install the `ttypescript`.

```bash
npm install --save typia

# ENSURE THOSE PACKAGES ARE INSTALLED
npm install --save-dev typescript
npm install --save-dev ttypescript
npm install --save-dev ts-node
```

### `ts-patch`
If you've adopted `ts-patch` instead of `ttypescript`, you need to run `npx ts-patch install` command after the installation of dependencies.

```bash
npm install --save typia

# COMPILERS
npm install --save-dev typescript
npm install --save-dev ts-patch

# ADDITIONAL COMMAND REQUIRED
npx ts-patch install
```

Also, open `package.json` and add a `prepare` script that ensuring the `npx ts-patch install` command would be automatically runned whenever install the 

```json
{
  "scripts": {
    "prepare": "ts-patch install"
  }
}
```



## `tsconfig.json`
After the installation, you've to configure `tsconfig.json` file like below. 

Add a property `transform` and its value as `typia/lib/transform` into `compilerOptions.plugins` array. When configuring, I recommend you to use the `strict` option, to enforce developers to distinguish whether each property is nullable or undefindable.

Also, you can configure additional properties like `numeric` and `functional`. The first, `numeric` is an option whether to test `Number.isNaN()` and `Number.isFinite()` to numeric value or not. The second, `functional` is an option whether to test function type or not. Default values of those options are all `true`.

```typescript
{
  "compilerOptions": {
    "strict": true,
    "plugins": [
      {
        "transform": "typia/lib/transform",
        // "functional": true, // validate function type
        // "numeric": true, // check `isNaN()` and `isFinite()`
      }
    ]
  }
}
```

### `ttypescript`
After the `tsconfig.json` definition, you can compile `typia` utilization code by using `ttypescript`. If you want to run your TypeScript file through `ts-node`, use `-C ttypescript` argument like below.

```bash
# COMPILE
npx ttsc

# WITH TS-NODE
npx ts-node -C ttypescript src/index.ts
```

### `ts-patch`
Otherwise you've adapted `ts-patch`, just use the `npx tsc` and `npx ts-node` command.

```bash
# COMPILE
npx tsc

# RUN TS-NODE
npx ts-node src/index.ts
```




## vite
### `ttypescript`
Just open `vite.config.ts` file and assign `typescript: ttsc` property like below.

For reference, don't forget running [Setup Wizard](#setup-wizard) or configuring [`tsconfig.json`](#tsconfigjson) file of above.

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import typescript from "@rollup/plugin-typescript";
import ttsc from "ttypescript";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    react(),
    typescript({
      typescript: ttsc,
    })
  ]
});
```

### `ts-patch`
If you've adopted `ts-patch`, you need to configure `vite.config.ts` file like below.

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import typescript from "@rollup/plugin-typescript";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    react(),
    typescript()
  ]
});
```




## webpack
If you're using `webpack` with `ts-loader`, configure the `webpack.config.js` file like below.

```javascript
const transform = require("typia/lib/transform").default;

module.exports = {
    // I am hiding the rest of the webpack config
    module: {
        rules: [
            {
                test: /\.(ts|tsx)$/,
                exclude: /node_modules/,
                loader: 'ts-loader',
                options: {
                    getCustomTransformers: program => ({
                        before: [transform(program)]
                        // before: [
                        //     transform(program, {
                        //         functional: true,
                        //         numeric: true
                        // })
                        // ]
                    })
                }
            }
        ]
    }
};
```