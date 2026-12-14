# Pull requests

Read this file before writing a pull request's title or description.

## Rules

- Follow the project's template and the project's rules for titles.
- Write the title as what the change does, in the imperative, naming the area.
- Give the reason in the description: the problem first, then the approach taken.
- Say how the change was checked, such as tests, numbers before and after, a screenshot or steps to try it.
- Name the cost, the unfinished part, the uncertain part and the kind of review wanted.
- Put a breaking change first, with the exact replacement for what breaks.
- In a revert, give the reason for reverting.
- In a draft, say that the pull request is a draft and which feedback it asks for.
- Keep one change in one pull request, and tell the reviewer in which order to read a large pull request.
- Make the description complete in itself, and link the issue.
- Leave to the diff what the diff shows.
- Write the description to the rules of `commit-messages.md` when the project turns it into the commit message.

## Examples: a bug fix

### A bug fix: the symptom, the standard that applies and the fallback

https://github.com/home-assistant/core/pull/170468

````text
Title: Fix KeyError in CalDAV when supported components are not reported

## Proposed change

This PR fixes a bug in the CalDAV integration where setup fails with a `KeyError` if the server (such as Nextcloud or PurelyMail) omits the `supported-calendar-component-set` property for a calendar.

Per [RFC 4791 Section 5.2.3](https://datatracker.ietf.org/doc/html/rfc4791#section-5.2.3), returning this property is optional. When absent, the server MUST accept all component types. The pinned `caldav==2.1.0` library blindly assumes the XML tag will be present, throwing a `KeyError` when it is missing.

This PR implements the same fallback logic recently merged into the upstream `caldav` library ([python-caldav/caldav@e288b7f](https://github.com/python-caldav/caldav/commit/e288b7f9fc55221a2e399b5c0d70fb670ef81a76)). The integration now catches the `KeyError`, logs a warning, and safely falls back to assuming the calendar supports `VEVENT` or `VTODO` if those were requested, avoiding setup crashes without requiring an upstream version bump.

[...]
````

## Examples: a performance change with numbers

### A regression fix with its cause and the measured gain

https://github.com/llvm/llvm-project/pull/194668

````text
Title: [LLD][ELF] Fix performance regression when using linker scripts

The addition of the support for `--enable-non-contiguous-regions` from PR #90007 moved an "early out" condition in `LinkerScript::computeInputSections()`. This could result in other relatively expensive checks,  i.e. `pat.sectionPat.match`, `cmd->matchesFile`, `pat.excludesFile` and `flagsMatch`, to be performed unnecessarily in the default situation where
`--enable-non-contiguous-regions` is disabled.

This fix restores the "early out" condition and shows an ~14% improvement for the Linux kernel benchmark link and has been seen to improve performance by up to ~30% for a large UE5 link.
````

## Examples: a dependency update

### A dependency update that replaces a stuck bot pull request

https://github.com/bevyengine/bevy/pull/24504

````text
Title: update ratatui dependency to 0.30

# Objective

Ratatui is used by the `tools/export-content` crate. Update it to its latest stable version.

This PR supersedes #22351 which is a dependabot PR that got stuck on some breaking changes in ratatui 0.30.

## Solution

Ratatui's `Backend` type now has an associated `Error` type that does not specify `Send + Sync`,
which is a bit awkward because `miette` requires those. Fixed by adding the requirements locally,
and changing `init_terminal()` to return its specific backend type so that the compiler can verify its `Error` type.

## Testing

Ran the tool before and after and it looked the same.
````

## Examples: a revert

### A revert because behaviour differs across platforms, with a request for discussion

https://github.com/rust-lang/rust/pull/130846

````text
Title: Revert Break into the debugger on panic (129019)

[...]

This was talked about a bit at a recent libs meeting. While I think experimenting with this is worthwhile, I am nervous about this new behaviour reaching stable. We've already reverted on one tier 1 platform (Linux, https://github.com/rust-lang/rust/pull/130810) which means we have differing semantics on different tier 1 platforms. Also the fact it triggers even when `catch_unwind` is used to catch the panic means it can be very noisy in some projects.

At the very least I think it could use some more discussion before being instantly stable. I think this could maybe be re-landed with an environment variable to control/override the behaviour. But that part would likely need a libs-api decision.

[...]
````

## Examples: a draft that asks for feedback

### A draft that says it is a draft and that the author wants feedback

https://github.com/rust-lang/rust/pull/70740

````text
Title: Enabling static-pie for musl

and make it the default for the x86_64-unknown-linux-musl target

This is a quick implementation for https://github.com/rust-lang/rust/issues/70693

Opening it as a draft PR to gather some feedback, before I put more work in it.

[...]
````

## Examples: a documentation change

### A documentation change with its reason and the content it moves

https://github.com/python/cpython/pull/123544

````text
Title: gh-123523: Rework typing documentation for generators and coroutines, and link to it from `collections.abc` docs

Fixes #123523.

Aliases from `typing` to `collections.abc` and `contextlib` modules are deprecated for a long time, and typing-related documentation should be easily reachable from the modern pages.

This PR moves all non-trivial descriptions between these pages and lists generic arguments for these aliases.

[...]
````