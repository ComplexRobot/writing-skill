# Commit messages

Read this file before writing a commit message.

## Rules

- Copy the project's form for the subject, for trailers and for issue references.
- Write the subject as an imperative summary of what the change does, with no period at the end.
- Keep the subject within 72 characters.
- Leave the body out when the subject says everything.
- Open the body with the problem as it is now, in the present tense. Give the fix after the problem, in the imperative.
- Give the reason as the mechanism, the exact condition and the effect, and name the functions, fields and flags involved.
- Leave to the diff what the diff shows.
- Say what the change costs, leaves out or still gets wrong.
- Back a claim of speed or size with numbers measured before and after the change.
- In a refactor, say that behavior does not change.
- In a revert, give the reason for reverting.
- In a security fix, name the harm an attacker could do.
- Name an earlier commit by its short hash and subject, and an issue in the project's form.
- Summarize the relevant points of a discussion in the message itself.
- Keep one logical change in one commit.
- Use "I" only for what the author did or measured, and leave out thanks, praise of the change and the story of the work.
- Wrap the body at 72 columns, with a blank line after the subject.

## Examples: one line with no body

### A one-line message that names the bug and the method

https://github.com/django/django/commit/ca5746b8680a5e7e14014d365c0610f825df1dae

````text
Fixed #37143 -- Added missing chunk_size=None check to QuerySet.aiterator().

[...]
````

## Examples: a bug fix with its cause

### A parsing bug shown with concrete inputs, then the new rule

https://github.com/llvm/llvm-project/commit/71c6d97a1150533f968b474a2386336b9194ae11

````text
[Support] Fix parsing of line offsets in verify directives (#233305)

`@+N` and `@-N` offsets were parsed with `getAsInteger(0, ...)` and the
result was never checked. So `@+010` was read as octal (8), `@+08`
failed to parse and left the offset uninitialized, and offsets before
the start or past the end of the file silently wrapped around.

Always force decimal parsing and report an error if they are invalid or
out of bounds. Line 0 is still allowed because MLIR uses it for the
implicit top-level module.

[...]
````

## Examples: a new feature

### A new encoding variant explained by its one difference from the old one

https://github.com/postgres/postgres/commit/e1d917182c1953b16b32a39ed2fe38e3d0823047

````text
Add support for base64url encoding and decoding

This adds support for base64url encoding and decoding, a base64
variant which is safe to use in filenames and URLs.  base64url
replaces '+' in the base64 alphabet with '-' and '/' with '_',
thus making it safe for URL addresses and file systems.

[...]
````

## Examples: a refactor with no change in behavior

### A field becomes a method, and the message says that behavior does not change

https://github.com/golang/go/commit/94819a5099134862869593c0ad31547d9ecf8a59

````text
net/http/internal/http2: turn Framer.getReadBuf func field into a method

The field was never configurable: it was unexported and only ever set
to its one default implementation by NewFramer, even in its previous
life in x/net/http2. Make it a plain method, removing the per-Framer
closure allocation and the indirection, and drop the stale TODO about
making it configurable.

No behavior change.

[...]
````

## Examples: a performance change with numbers

### The quadratic cost named, then the fix and the time before and after

https://github.com/llvm/llvm-project/commit/d5a22c0d1c26b45c725a101ced5bb8a6d8271421

````text
[LLD][COFF] Avoid repeated vector insertion during thunk creation (up to 10x improvement for large links) (#241059)

Inserting each range-extension thunk into OutputSection::chunks shifts
the remaining chunk pointers. When many chunks need thunks, this makes
chunk-list construction quadratic.

Append the original chunks and their thunks to a new vector and swap it
into the output section, preserving their order and the existing thunk
placement, reuse, relocation rewriting, and retry policy. Newly created
range-extension thunks need no additional visit because they inherit the
no-op extendRanges implementation.

On my x64 Windows machine it reduces a large ARM64 debug link from 43
minutes down to 2 minutes.

Tested with ninja -C build check-lld-coff: 559 passed, 6 unsupported.

[...]
````

## Examples: a revert

### A short revert that names the regression it fixes

https://github.com/python/cpython/commit/35a000974a97248ffe4137ac01373f391cfc3728

````text
Revert "gh-158445: Allocate memory in the heap in Py_GetVersion() (#158608)" (#159519)

This reverts commit f5e913c7f710794421e48437f45a65f190830cbf.

Truncating the static buffer to 20 bytes caused a regression in debuggers
and crash reporters checking `version` static buffer, see:
https://github.com/python/cpython/pull/158608#issuecomment-6027641907
````

## Examples: a dependency or build change

### A dependency update with its reason and the commands that were run

https://github.com/golang/go/commit/dc913c316a00d7233e14c80fc4d829a79f5c97b6

````text
all: update vendored dependencies

The Go 1.26 code freeze has recently started. This is a time to update
all golang.org/x/... module versions that contribute packages to the
std and cmd modules in the standard library to latest master versions.

For #36905.

[git-generate]
go install golang.org/x/build/cmd/updatestd@latest
go install golang.org/x/tools/cmd/bundle@latest
updatestd -goroot=$(pwd) -branch=master

[...]
````

## Examples: a change that leaves something unfixed, or follows a discussion

### An assertion removed after a discussion, with the failing case named

https://github.com/postgres/postgres/commit/b8926a5b4bb82e3c56855185da4106d24d26154c

````text
Remove assertion from PortalRunMulti

We have an assertion to ensure that a command tag has been assigned by
the time we're done executing, but if we happen to execute a command
with no queries, the assertion would fail.  Per discussion, rather than
contort things to get a tag assigned, just remove the assertion.

[...]
````

## Examples: a security fix

### A double free on an error path, told step by step

https://github.com/python/cpython/commit/4ecf6ca1b3d1eb8bb9afd0c0b9dfdbebdc9e05fc

````text
gh-151818: Fix double-free in _CALL_LIST_APPEND on allocation failure (#151826)

_CALL_LIST_APPEND stole the arg stackref via PyStackRef_AsPyObjectSteal
and passed it to _PyList_AppendTakeRef. When the list's backing array
failed to grow, _PyList_AppendTakeRef decreffed the item, but the stale
stackref remained on the value stack. The exception unwinder then closed
it a second time, causing a double-free / use-after-free.

Fix by giving _PyList_AppendTakeRef a separate reference via Py_NewRef
and closing the stackref explicitly on success. On the error path the
stackref still holds a valid reference, so the exception unwinder can
safely close it.
````