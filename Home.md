# @axiosleo/cli-tool

[![CI Build Status](https://github.com/AxiosCros/node-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/AxiosCros/node-cli/actions/workflows/ci.yml)
[![NPM version](https://img.shields.io/npm/v/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)
[![npm download](https://img.shields.io/npm/dm/@axiosleo/cli-tool.svg?style=flat-square)](https://npmjs.org/package/@axiosleo/cli-tool)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli?ref=badge_shield)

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

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FAxiosCros%2Fnode-cli?ref=badge_large)
