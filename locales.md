> Get details from the [code](https://github.com/AxiosCros/node-cli/blob/master/src/locales.js).

## Usage

- require

```js
const { locales } = require('@axiosleo/cli-tool');
```

- init

```js
locales.init({
  dir: path.join(__dirname, '../locales'), // The path to the language packs directory
  sets: ['en-US', 'zh-CN'],  // The first language set is the default
});
```

- specifies the language set

```js
locales.use('en-US');
```

- translate word

```js
const { __ } = require('@axiosleo/cli-tool').locales;

console.log(__('some word'));
```

- complete demo

```js
const { init, __, use } = require('@axiosleo/cli-tool').locales;

init({
  dir: path.join(__dirname, '../locales'),
  sets: ['en-US', 'zh-CN'],  // The first language set is the default
});

// select the language set according to the system environment
console.log(__('some word'));

// specifies the language set
use('en-US');
console.log(__('use en-US language set to translate'));
```
