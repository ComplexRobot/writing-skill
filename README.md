# writing

This skill teaches an AI agent to write clear sentences. The agent follows the skill whenever it writes for a person.

## Install

Clone the repository into the skills folder of the agent.

```bash
git clone https://github.com/ComplexRobot/writing-skill <skills-folder>/writing
```

## Use

Start a new session, and ask the agent to write something, such as a reply, a commit message or a README. The agent loads the skill without being asked.

To check a finished text, ask the agent to audit the text against the skill. The agent fixes each fault and reports each fix.

## Files

- [`SKILL.md`](SKILL.md) holds dozens of rules and principles for building a sentence, and the steps of an audit.
- [`references/examples.md`](references/examples.md) holds sentences before and after revision, and passages from magazines and blogs.
- The other reference files each cover one kind of text: [commit messages](references/commit-messages.md), [pull requests](references/pull-requests.md), [issues](references/issues.md), [READMEs](references/readmes.md), [technical design documents](references/design-documents.md) and [everyday texts](references/everyday-texts.md) such as answers and error messages.

The reference files show dozens of examples, each with a link to the page it comes from.
