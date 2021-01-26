> Get details from the [code](https://github.com/AxiosCros/node-cli/blob/master/src/locales.js).

## Usage

```js
const { __, use } = require('@axiosleo/cli-tool').locales;

console.log(__('some word')); // translate word

use('en-US'); // specifies the language set from sets([en-US,zh-CN])

console.log(__('use en-US language set to translate'));
```
