# Technical design documents

Read this file before writing a technical design document, the document that proposes one change for approval before the change is planned and built.

## Rules

- Follow the project's template where it has one.
- Open with one paragraph that says what is proposed.
- Give the problem, with a concrete case, a number or a snippet, before the design.
- State each behaviour so that a reviewer can tell whether it is met: one meaning, exact quantities, no optional wording such as "where possible", and a worked example with its result for each case.
- Give the reason for each decision, in complete sentences.
- List the alternatives rejected. Say what is good about each and what it would cost.
- State the effect on what already exists, and state the costs beside the benefits.
- Name each departure from a written rule of the project.
- Say what the document leaves out, each item with its reason.
- Mark each undecided point, and say where the point gets decided.
- Settle the behaviour, and leave the method to the builder.
- Sketch an interface, a data format or a worked example of behaviour where words alone leave a case open. Keep implementation code out.
- Leave out what a later document of the same process holds, such as the order of work and the tests.
- Write "must", "should" and "may" in lower case, with their plain meaning.
- Keep to one topic.
- Change the document and its date when a decision changes.

## Principles

- Keep the document to the shortest length the decision needs.

## Examples: a summary

### A goal in one sentence, then the reason it is consistent with sibling features

https://github.com/kubernetes/enhancements/blob/master/keps/sig-apps/2599-minreadyseconds-for-statefulsets/README.md

````text
The main goal of this enhancement is to introduce minReadySeconds as an
optional field to StatefulSets.

[...]

minReadySeconds is already available as an optional field for Deployments,
DaemonSets, ReplicasSets and Replication Controllers. Enabling this option
helps in bringing StatefulSets on par with other workload controllers.
````

## Examples: the problem with a concrete case

### A problem shown with a real snippet and a count of characters

https://github.com/swiftlang/swift-evolution/blob/main/proposals/0255-omit-return.md

````text
Consider the following implementation of the popular `Collection.sum()` extension:

```swift
extension Sequence where Element == Int {

    func sum() -> Element {
        return reduce(0, +)
    }

}
```

The implementation is extremely brief, weighing in at 19 characters.  Of those 19, however, 7 are consumed by the `return` keyword.
````

## Examples: the goals and the things left out

### A decision that names the target set and the part built first

https://github.com/backstage/backstage/blob/master/docs/architecture-decisions/adr005-catalog-core-entities.md

````text
Backstage should eventually support the following core entities:

- **Components** are individual pieces of software
- **APIs** are the boundaries between different components
- **Resources** are physical or virtual infrastructure needed to operate a
  component

![Catalog Core Entities](../assets/architecture-decisions/catalog-core-entities.png)

For now, we'll start by only implementing support for the Component entity in
the Backstage catalog. This can later be extended to APIs, Resources and other
potentially useful entities.
````

## Examples: a behaviour stated so that it can be checked

### A two-sentence rule on where the new character may go

https://peps.python.org/pep-0515/

````text
The current proposal is to allow one underscore between digits, and
after base specifiers in numeric literals.  The underscores have no
semantic meaning, and literals are parsed as if the underscores were
absent.
````

## Examples: an interface sketch or a worked example

### A summary and a commented example with results for two functions

https://github.com/tc39/proposal-array-grouping/blob/main/README.md

````text
A proposal to make grouping of items in an array (and iterables) easier.

```js
const array = [1, 2, 3, 4, 5];

// `Object.groupBy` groups items by arbitrary key.
// In this case, we're grouping by even/odd keys
Object.groupBy(array, (num, index) => {
  return num % 2 === 0 ? 'even': 'odd';
});
// =>  { odd: [1, 3, 5], even: [2, 4] }

// `Map.groupBy` returns items in a Map, and is useful for grouping
// using an object key.
const odd  = { odd: true };
const even = { even: true };
Map.groupBy(array, (num, index) => {
  return num % 2 === 0 ? even: odd;
});
// =>  Map { {odd: true}: [1, 3, 5], {even: true}: [2, 4] }
```
````

## Examples: the reason for a decision

### A decision with its one-sentence reason

https://github.com/mozilla/application-services/blob/main/docs/adr/0001-update-logins-api.md

````text
Chosen Option: "Reduce the API functions that require the encryption key and pass the key to the remaining functions" because it will not require a security review as similar to the approach we have established in the codebase.
````

## Examples: a rejected alternative

### A rejected alternative with its benefit

https://fuchsia.googlesource.com/fuchsia/+/refs/heads/main/docs/contribute/governance/rfcs/0002_platform_versioning.md

````text
### What other strategies might solve the same problem?

Another strategy, which is used by some other platforms, is to never remove
functionality. For example, the web platform evolves almost entirely additively.
In some ways, that approach is simpler because the system would not need a
mechanism to deprecate functionality.
````

## Examples: a cost

### A "Drawbacks" section: a cost, a risk, and a precedent

https://github.com/kubernetes/enhancements/blob/master/keps/sig-apps/2599-minreadyseconds-for-statefulsets/README.md

````text
## Drawbacks
Adds more complexity to StatefulSet controller in terms of checking Pod availability for a certain amount of time.
Measuring the availability may be hard as there can be clock skew between Master/node.
However we have successfully implemented this feature in Deployment and DaemonSet controllers.
````

## Examples: the effect on what exists

### A one-sentence compatibility statement under its own heading

https://github.com/swiftlang/swift-evolution/blob/main/proposals/0345-if-let-shorthand.md

````text
## Source compatibility

This change is purely additive and does not break source compatibility of any valid existing Swift code.
````

## Examples: an open question

### An open question that names the tool that must change and the change it needs

https://github.com/golang/proposal/blob/master/design/60078-loopvar.md

````text
## Open issues (if applicable)

### Bazel language version

Bazel's Go support (`rules_go`) does not support setting the language
version on a per-package basis. It would need to be updated to do
that, with gazelle maintaining that information in generated BUILD
files (derived from the `go.mod` files).
````

## Examples: rolling out

### The reason a proposal gives no release date, and the placeholder it uses

https://github.com/golang/proposal/blob/master/design/60078-loopvar.md

````text
### Timeline and Rollout

The general rule for proposals is to avoid speculating about specific
releases that will include a change. The proposal process does not
rush to meet arbitrary deadlines: we will take the time necessary to
make the right decision and, if accepted, to land the right changes
and support. That general rule is why this proposal has been referring
to Go 1.30, as a placeholder for the release that includes the new
loop semantics.
````

## Examples: a short decision record

### A decision with its one exception, then the follow-up, in two sentences

https://github.com/backstage/backstage/blob/master/docs/architecture-decisions/adr003-avoid-default-exports.md

````text
## Decision

We will stop using default exports except when absolutely necessary (such as
[`React.lazy`](https://18.react.dev/reference/react/lazy) modules).

[...]

We will add tools, such as lint rules, to help migrate away from default
exports.
````