# writing

A skill for [Hermes Agent](https://hermes-agent.nousresearch.com/docs) that the agent follows whenever it writes for a person. It teaches how to build a clear sentence: who acts, where the point goes, how long the sentence runs and which words to cut.

## What is in it

- `SKILL.md` holds about 90 rules. Most are about the single sentence. A short section covers the faults of a machine writer, such as dropping words to save space.
- `references/examples.md` holds before and after pairs for those rules, and passages from magazines and blogs.
- Six more reference files each cover one kind of text: commit messages, pull requests, issues, READMEs, technical design documents, and everyday texts such as answers, error messages and status reports.

The reference files hold 78 examples. Each is quoted from a published page and carries the address of that page.

The skill does not cover how to structure a long article.

## Install

```bash
git clone https://github.com/ComplexRobot/writing-skill ~/.hermes/skills/writing
```

## Use

Start a new session and ask the agent to write something, such as a reply, a commit message or a README. It loads the skill on its own, and it reads the reference file for that kind of text before it writes.

## Contributing

Open an issue when a rule leads the agent to write worse, or when an example reads badly.
