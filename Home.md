# @axiosleo/cli-tool

[![NPM version](https://img.shields.io/npm/v/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)
[![npm download](https://img.shields.io/npm/dm/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)

> Design for quickly developing CLI applications with Node.js

## Installation

```bash
npm install @axiosleo/cli-tool
```

## Quickly initialize application

- Initialize application

```bash
npm install @axiosleo/cli-tool -g

cli-tool init <app-name>
```

- Make command file

```bash
# make command file
cli-tool make <command-name> <commands-dir-path>

# for example
cli-tool make test ./commands/
# will generate ./commands/test.js command file
```

- [Quickly Start](Quickly-Start)
- [Command Example](Command-Example)

## Utils

  - [debug](debug)
  - [printer](printer)
  - [locales](locales)
  - [Workflow](workflow)
  - [Configuration](config)

## License

This project is open-sourced software licensed under the [MIT](LICENSE).
