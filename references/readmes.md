# READMEs

Read this file before writing or editing a README.

## Rules

- Open with what the project is and does, in one or two plain sentences, before badges, images or history.
- Show the way to install the project and the smallest way to use it, with the output to expect, or link to the page that does.
- Link the full documentation.
- State the status of a project that is deprecated, unfinished or limited to maintenance.
- Only when asked, say what the project does not do.
- Add a help section only when asked.
- Add a contributing section only when asked.
- Leave the license out of a README when the hosting page shows the license beside the README.
- Change the README when the code it describes changes.

## Principles

- Keep to what a newcomer needs.

## Examples: an opening

### A two-sentence opening that says what the project is and does

https://github.com/cli/cli/blob/HEAD/README.md

````text
GitHub CLI, or the gh CLI, is GitHub on the command line. It brings pull requests, issues, and other GitHub concepts to the terminal next to where you are already working with `git` and your code.
````

## Examples: installation

### An installation section of two commands, each with a naming line

https://github.com/microsoft/TypeScript/blob/HEAD/README.md

````text
## Installing

For the latest stable version:

```bash
npm install -D typescript
```

For our nightly builds:

```bash
npm install -D typescript@next
```
````

## Examples: the smallest use

### A one-line description, then installation and use, each in a short section

https://github.com/jonschlinkert/is-odd/blob/HEAD/README.md

````text
> Returns true if the given number is odd, and is an integer that does not exceed the JavaScript MAXIMUM_SAFE_INTEGER.

[...]

## Install

Install with [npm](https://www.npmjs.com/):

```sh
$ npm install --save is-odd
```

## Usage

Works with strings or numbers.

```js
const isOdd = require('is-odd');

console.log(isOdd('1')); //=> true
console.log(isOdd('3')); //=> true

console.log(isOdd(0)); //=> false
console.log(isOdd(2)); //=> false
```
````

## Examples: what the project does not do

### A limit on one platform, with the error message the user sees

https://github.com/sharkdp/bat/blob/HEAD/README.md

````text
### Cygwin

`bat` on Windows does not natively support Cygwin's unix-style paths (`/cygdrive/*`). When passed an absolute cygwin path as an argument, `bat` will encounter the following error: `The system cannot find the path specified. (os error 3)`
````

## Examples: a status or deprecation notice

### A README that opens on the project's deprecation and links the reasons

https://github.com/request/request/blob/HEAD/README.md

````text
# Deprecated!

As of Feb 11th 2020, request is fully deprecated. No new changes are expected to land. In fact, none have landed for some time.

For more information about why request is deprecated and possible alternatives refer to
[this issue](https://github.com/request/request/issues/3142).
````

## Examples: help

### Where to ask questions and what the issue list is for

https://github.com/vuejs/core/blob/HEAD/README.md

````text
## Questions

For questions and support please use [the official forum](https://forum.vuejs.org) or [community chat](https://chat.vuejs.org/). The issue list of this repo is **exclusively** for bug reports and feature requests.
````