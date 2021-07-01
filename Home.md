# @axiosleo/cli-tool

[![NPM version](https://img.shields.io/npm/v/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)
[![npm download](https://img.shields.io/npm/dm/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)
[![CI Build Status](https://github.com/AxiosCros/node-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/AxiosCros/node-cli/actions/workflows/ci.yml)
[![](https://codecov.io/gh/AxiosCros/node-cli/branch/master/graph/badge.svg)](https://codecov.io/gh/AxiosCros/node-cli)
[![License](https://img.shields.io/github/license/AxiosCros/node-cli?color=%234bc524)](LICENSE)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli/refs/branch/master)

> Design for quickly developing CLI applications using Node.js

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

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli?ref=badge_large)
