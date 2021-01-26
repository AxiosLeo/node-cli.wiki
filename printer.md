> Get details from the [code](https://github.com/AxiosCros/node-cli/blob/master/src/printer.js).

## Usage

```js
const { printer } = require('@axiosleo/cli-tool');

// Print some string on the console without EOL.
printer.print('<some-string>');

// Print some string on the console with EOL.
printer.println('<some-string>');

// Print fixed-length strings
printer.fixed(content, length = 10, fillPosition = 'l', fill = ' ');
```
