# Everyday texts

Find the kind of text below, and read the section for that kind before writing.

## An answer to a question

- Open with the diagnosis or the command, in a first sentence of 25 words or fewer.
- Give the fix, and when the fix is to stop doing something, say what to do instead.
- State the limits and assumptions of the answer in the answer.
- Put a warning before a command that destroys data.
- Leave thanks and praise out.

### An answer that opens with the command, then gives the details

https://stackoverflow.com/a/2003515

````text
# Executive Summary

```
git push -d <remote_name> <branchname>   # Delete remote
git branch -d <branchname>               # Delete local
```

**Note:** In most cases, `<remote_name>` will be `origin`.
````

## A question

- Write the title as one specific question that names the problem.
- State the goal or the symptom before any code.
- Include only the code needed to reproduce the problem, and paste the exact output.
- Say what was tried and what was ruled out.
- Leave out pleas for help.

### A question in one sentence that says what kind of answer is wanted

https://stats.stackexchange.com/q/22

````text
How would you describe in plain English the characteristics that distinguish Bayesian from Frequentist reasoning?
````

## An announcement

- Say in the first sentence that the release exists, and name the version.
- Give the command or the link that gets the release.
- Say in the first paragraph what needs the reader's attention.
- State an unknown as one plain sentence, with what was done about it.
- Write each change as one sentence, and add the old behaviour when it shows why the change matters.

### A security point release: the flaw, its identifier and the action asked

https://blog.rust-lang.org/2022/01/20/Rust-1.58.1.html

````text
Rust 1.58.1 fixes a race condition in the `std::fs::remove_dir_all` standard
library function. This security vulnerability is tracked as [CVE-2022-21658],
and you can read more about it [on the advisory we published earlier
today][advisory]. We recommend all users to update their toolchain immediately
and rebuild their programs with the updated compiler.
````

## An incident update and a post-incident review

- In the first update, say what the incident affects, where the incident occurs and when the incident began, in one or two sentences, and leave the cause out until the cause is known.
- Say what is not affected.
- Say when the next update will come.
- Close with a summary that gives the start and end times in UTC, the numbers affected, the cause and the fix.
- In a review, say in the first paragraph what happened and what the incident did to users, with the duration and the numbers affected.
- Name the cause in one plain sentence, and keep people's names out of that sentence.
- Say what had not been tested or was not known.
- End with what changes: the steps taken and the steps planned.

### A review that states the cause in one plain sentence, then admits the harm

https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/

````text
Unfortunately, last Tuesday’s update contained a regular expression that backtracked enormously and exhausted CPU used for HTTP/HTTPS serving. This brought down Cloudflare’s core proxying, CDN and WAF functionality.
[...]
We know how much this hurt our customers. We’re ashamed it happened.
````

## A review comment

- Write about the code, not about its author.
- Give the reason with the request.
- Ask a question when the intent is unknown.
- Label a comment that is minor or optional.
- Say so plainly when nothing is wrong.
- Show the failing case in code when saying that a change breaks something.

### A review comment labelled "Nit": one observation, then a choice of two fixes

https://chromium-review.googlesource.com/c/chromium/src/+/8823586

````text
Nit: The digit loop only exists to reject `+`/`-` signs (`Long.parseLong()` accepts a leading sign, and overflow is already caught). Add a comment saying so, or simplify it.
````

## An error message

- Say what to do, not what the user did wrong.
- Say what happened, give the cause, and name the exact problem.
- Leave out "sorry", "please" and jokes.
- Use the user's words, not jargon.

### An apologetic error message beside its plain rewrite

https://developers.google.com/tech-writing/error-messages/set-tone

````text
Not recommended

> We're sorry, a server error occurred and we're temporarily unable to load your spreadsheet. We apologize for the inconvenience. Please wait a while and try again.

Recommended

> Google Docs is temporarily unable to open your spreadsheet. In the meantime, try right-clicking the spreadsheet in the doc list to download it.
````

## A summary of a longer text

- Open with the problem or the thing proposed.
- Give the result with a number.
- Keep the summary to 200 words or fewer.
- Make the summary complete in itself.
- Write it fresh, without pasting the introduction.

### An abstract that opens with the problem in one short sentence

https://arxiv.org/abs/1512.03385v1

````text
Deeper neural networks are more difficult to train. We present a residual learning framework to ease the training of networks that are substantially deeper than those used previously. We explicitly reformulate the layers as learning residual functions with reference to the layer inputs, instead of learning unreferenced functions.
````

## How-to steps

- Open by saying what the reader will build or do.
- Put each command in its own block, and put before the block a sentence that says what the command does.
- Say after a command what the reader should see.
- Say in a clause why a step is done and what the reader may change.
- Put a warning before the step that can lose data or lock the reader out.
- Say what to do when a step fails.

### A step that warns of a lock-out before the command that causes it

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04

````text
**Important:** If UFW is not enabled yet, make sure SSH access is allowed before enabling it to avoid locking yourself out:
````

## A status report and a request

- Put the main point first.
- In a status report, give the goal, the work done and the work left.
- When the period brings nothing to report, say so in one line. When the report says no to a request, give the reason.
- In a request, state the request in the first line, then say what the request contains and why the request matters.

### A committee report with nothing to say, which says so in one line

https://www.apache.org/foundation/records/minutes/2023/board_minutes_2023_01_18.txt

````text
Report from the VP of Conferences  [Rich Bowen]

Nothing to report this month.
````

## Principles

- In an answer, explain a hard idea with one everyday image, then return to the technical term.
- In an error message, show a short message, and link the rest when the explanation is long.