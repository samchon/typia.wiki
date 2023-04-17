Moved to https://typia.io/docs/

<!-- ## Setup Wizard
```bash
npm install --save typia
npx typia setup
    --compiler (ttypescript|ts-patch)
    --manager (npm|pnpm|yarn)
    --project {tsconfig.json file path}
```

![Setup Wizard](images/setup.png)

When you type only `npx nestia setup` command, wizard will ask you which compiler to use.

If you choose [ttypescript](https://github.com/cevek/ttypescript), you should compile `typia` utilization code through `ttsc` command, instead of `tsc`. Also, when you want to run TypeScript file directly by `ts-node`, you should use `-C ttypescript` argument.

```bash
# COMPILE THROUGH TTYPESCRIPT
npx ttsc

# RUN TS-NODE WITH TTYPESCRIPT
npx ts-node -C ttypescript src/index.ts
```

Otherwise, you choose [ts-patch](https://github.com/nonara/ts-patch), you can use original `tsc` command. However, [ts-patch](https://github.com/nonara/ts-patch) hacks `node_modules/typescript` source code. Also, whenever update `typescript` version, you've to run `npm run prepare` command repeatedly.

By the way, when using `@nest/cli`, you must just choose [ts-patch](https://github.com/nonara/ts-patch)

```bash
# USE ORIGINAL TSC COMMAND
tsc
npx ts-node src/index.ts

# WHENVER UPDATE
npm install --save-dev typescript@latest
npm run prepare
```




## NPM Packages
### `ttypescript`
At first, install this `typia` by the `npm install` command. 

Also, you need additional `devDependencies` to compile the TypeScript code with transformation. Therefore, install those all libraries `typescript`, `ttypescript` and `ts-node`. Inform that, `ttypescript` is not mis-writing. Do not forget to install the `ttypescript`.

```bash
npm install --save typia

# ENSURE THOSE PACKAGES ARE INSTALLED
npm install --save-dev typescript
npm install --save-dev ts-node
npm install --save-dev ttypescript
```

### `ts-patch`
If you've adopted `ts-patch` instead of `ttypescript`, you need to run `npx ts-patch install` command after the installation of dependencies.

```bash
npm install --save typia

# COMPILERS
npm install --save-dev typescript
npm install --save-dev ts-node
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




## Vite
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




## Webpack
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
``` -->