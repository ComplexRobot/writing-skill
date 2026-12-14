# Issues

Read this file before writing or rewriting an issue.

## Rules for every issue

- Follow the form of the project's existing issues and its template: their sections, their length and the form of a checklist line.
- Write the title as the symptom or the outcome wanted, in specific words someone would search for.
- State the point within the first 20 words.
- Put one problem or one outcome in one issue.
- State each requirement in the issue's own voice, without quoting the conversation the requirement came from.

## A bug report

- Give the steps to reproduce first, then the actual and the expected result, then the version and the system as text copied from the tool.
- Give the smallest input that reproduces the bug.
- In a regression, name the version that worked and the version that broke.
- Give numbers in a performance report, and the advisory or the harm in a security report.
- Mark an interpretation as an interpretation, and say so when the bug does not happen every time.

## A task or a feature request

- Open with the problem, then state the outcome wanted.
- Describe the outcome as behaviour a reader can check, and leave the method to whoever does the work.
- Keep a design in a linked document.

## A tracking issue

- Open with one sentence of scope.
- Write each checklist line as one step, with its link.
- List only the open questions that nobody would otherwise think to ask.
- Leave out a section for what happens anyway during the work.
- Leave out an opening clause that restates what a linked issue or a label already shows.

## Principles

- Keep a checklist line to about six words.

## Examples: a bug report

### A bug report on data loss from a child process, with the expected and actual counts

https://github.com/nodejs/node/issues/7184

````text
child-process: data loss with piped stdout

- **Version**: v6.2.1
- **Platform**: Linux rachmaninoff 4.5.3-1-ARCH #1 SMP PREEMPT Sat May 7 20:43:57 CEST 2016 x86_64 GNU/Linux
- **Subsystem**: child-process

When the stdout of a spawned process is piped into a writable stream that doesn't read fast enough, and the spawned process exits, node will put it into flowing mode and data will be lost.

I have the following minimal testcase that pipes a simple child process to a PassThrough stream, and only after the process has exited the through stream is piped to node's stdout.
- **Expected output**: All numbers from 1 to 36000
- **Actual output**: On my machine it stops at around 32000

``` javascript
const spawn = require('child_process').spawn;
const stream = require('stream');

const through = new stream.PassThrough();

const p = spawn('seq', [ '36000' ]);

p.on('exit', function(code) {
    setImmediate(function() {
        through.pipe(process.stdout);
    });
});

p.stdout.pipe(through);
```
````

## Examples: a feature request that states the problem first

### A feature request: the surprise, a code workaround, then the request

https://github.com/rust-lang/rust/issues/23818

````text
`print!` macro should flush stdout

As stdout is line-buffered, stdout is not implicitly flushed until a new-line is encountered. This means that the `print!` macro does not act like a `println!` without the newline as the documentation suggests. To be equivalent, the user must explicitly flush stdout like the following:

``` rust
use std::io::prelude::*;
use std::io;

fn main() {
    print!("Type something: ");
    io::stdout().flush().ok().expect("Could not flush stdout");

    // Read stdin, etc.
}
```

For easy use of the print macros, the user should not need to know about how I/O flushing works. As such, `print!` should explicitly flush stdout itself.
````

## Examples: a proposal that links its design

### A proposal issue that sends the reader to a discussion for background

https://github.com/golang/go/issues/61410

````text
net/http: enhanced ServeMux routing

[...]

We propose to expand the [standard HTTP mux](https://pkg.go.dev/net/http#ServeMux)'s capabilities by adding two features: distinguishing requests based on HTTP method (GET, POST, ...) and supporting wildcards in the matched paths.

[...]

See the top post of [this discussion](https://github.com/golang/go/discussions/60227) for background and motivation.
````

## Examples: a tracking issue

### A tracking issue for documentation work, grouped by area, with the finished steps ticked

https://github.com/python/cpython/issues/145912

````text
Tracking issue for free-threading docs

### Documentation

## Summary

This is a tracking issue for the ongoing effort to improve thread safety documentation in CPython, covering both Python-level guarantees for built-in types and C API-level annotations for extension authors.

[...]

### C API thread safety annotations (gh-145254)

- [x] Define five annotation levels: `incompatible`, `compatible`, `distinct`, `shared`, `atomic`
- [x] gh-145255
- [x] Add thread safety levels reference section to `threadsafety.rst`
````

## Examples: a task that sets work for someone

### A task: the problem, the fix, a count, an example and the work split by directory

https://github.com/kubernetes/kubernetes/issues/105678

````text
replace ExpectEqual(someBoolean, ...)

### What would you like to be added?

The `test/e2e` tests are full of assertions which compare a boolean against true or false, often without any additional explanation. When those assertions fail, the error message is useless for understanding what went wrong, often just saying:
```
      Apr 22 09:03:41.130: Expected
          <bool>: false
      to equal
          <bool>: true
```

[...]

Such locations can be found by grepping:
```
$ git grep 'Expect.*Equal([^,]*, *\(true\|false\)' | wc -l
272
```

[...]

It makes sense to split this work into individual PRs, one per OWNERS file under test/e2e. Here's a list of directories:
- [ ] test/e2e/apimachinery @hunknownz
- [x] test/e2e/apps: https://github.com/kubernetes/kubernetes/pull/109944
````

## Examples: a documentation issue

### A documentation issue: the gap in the documentation, the harm and the request

https://github.com/nodejs/node/issues/6578

````text
docs do not state at what version an API was introduced (or deprecated)

<!-- Enter your issue details below this comment. -->

node documentation just documents the current node, but to write portable node.js, its important to know about when APIs were introduced (or changed incompatibly)

I regularly find developers attempting to use features that only exist on the most recent Node.js versions, such as the `v8` module, without realizing it doesn't exist on some LTS versions.

It would be quite helpful if the API docs were annotated with the version in which an API was introduced.
````

### A documentation issue that names the gap and the harm the gap causes

https://github.com/rust-lang/rust/issues/51430

````text
Many `From` implementations are undocumented

While `std::convert::From` has [very detailed high level documentation](https://doc.rust-lang.org/std/convert/trait.From.html), the implementations often lack docs on how they work and use the default "performs the conversion" boilerplate.

This at least includes all `String` methods, also, all integer conversions. Both of these can have interesting behaviour, especially in relation to each other. For example, the different allocation behaviour between `From<Box<str>>` and `From<&'a str>` is notable and hard to figure out from the source, as it goes through three layers of indirection.
````

## Examples: a question

### A two-sentence question about plans

https://github.com/nodejs/node/issues/33954

````text
When will CommonJS modules (require) be deprecated and removed?

Just curious if this is planned to happen, or is it something no one is thinking about yet?
````

## Examples: a security issue

### A security issue with a runnable example and a list of advisories

https://github.com/nodejs/node/issues/31951

````text
Disable __proto__

There have been quite a few CVE related to `__proto__` in the last while. I think it would be good to have a flag to enable/disable it.

A quick example:

```js
const payload = '{"__proto__": null}'
const a = {}
console.log("Before : " + a) // this works
Object.assign(a, JSON.parse(payload))
console.log("After : " + a) // this crashes
```

(It's not strictly related to JSON, as it can also apply to multipart data or other serialization format).

Some vulnerabilities:
* https://www.npmjs.com/advisories/1480
* https://snyk.io/vuln/npm:hoek:20180212
* https://www.npmjs.com/advisories/577
* (There are probably way more)
````