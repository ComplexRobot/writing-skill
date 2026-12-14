# Everyday texts

Read the part for the kind of text at hand before writing it.

## An answer to a question

- Open with the diagnosis or the command, in a first sentence of about 25 words or fewer.
- Give the fix, and when the fix is to stop doing something, say what to do instead.
- State the limits and assumptions of the answer in the answer.
- Put a warning before a command that destroys data.
- Explain a hard idea with one everyday picture, then return to the technical term.
- Leave thanks and praise out.

### Answer opens with the command, then the details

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

- Write the title as one specific question of about ten words that names the problem.
- State the goal or the symptom before any code.
- Include just enough code to reproduce the problem, and paste the exact output.
- Say what was tried and what was ruled out.
- Leave out pleas for help.

### Question in one sentence that says what kind of answer is wanted

https://stats.stackexchange.com/q/22

````text
How would you describe in plain English the characteristics that distinguish Bayesian from Frequentist reasoning?
````

## An announcement

- Say in the first sentence that the release exists, and name the version.
- Give the way to get it within the first lines.
- Say in the first paragraph what needs the reader's attention.
- State an unknown as one flat sentence, with what was done about it.
- Write each change as one short sentence, and add the old behaviour when it shows why the change matters.

### Security point release: the flaw, its ID, and the action asked

https://blog.rust-lang.org/2022/01/20/Rust-1.58.1.html

````text
Rust 1.58.1 fixes a race condition in the `std::fs::remove_dir_all` standard
library function. This security vulnerability is tracked as [CVE-2022-21658],
and you can read more about it [on the advisory we published earlier
today][advisory]. We recommend all users to update their toolchain immediately
and rebuild their programs with the updated compiler.
````

## An incident update and a post-incident review

- In the first update, say what is affected, where and since when, in one or two sentences, with no guess at the cause.
- Say what is not affected.
- Say when the next update will come.
- Close with a summary that gives the window in UTC, the counts, the cause and the fix.
- In a review, say in the first paragraph what happened and what it did to users, with the duration and the counts.
- Name the cause in one plain sentence, and name no person.
- Say what had not been tested or was not known.
- End with what changes: the steps taken and the steps planned.

### Review states the cause in one plain sentence, then owns the harm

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
- Say plainly when nothing is wrong.
- Show the failing case in code when saying that a change breaks something.

### Review comment labelled Nit: one observation, then a choice of two fixes

https://chromium-review.googlesource.com/c/chromium/src/+/8823586

````text
Nit: The digit loop only exists to reject `+`/`-` signs (`Long.parseLong()` accepts a leading sign, and overflow is already caught). Add a comment saying so, or simplify it.
````

## An error message

- Say what to do, not what the user did wrong.
- Say what happened and why, and name the exact problem.
- Leave out "sorry", "please" and jokes.
- Use the user's words, not jargon.
- Show a short message and link the rest when the explanation is long.

### Apologetic error message beside its plain rewrite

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
- Keep it to about 200 words.
- Make the summary complete in itself.
- Write it fresh, without pasting the introduction.

### Abstract opens with the problem in one short sentence

https://arxiv.org/abs/1512.03385v1

````text
Deeper neural networks are more difficult to train. We present a residual learning framework to ease the training of networks that are substantially deeper than those used previously. We explicitly reformulate the layers as learning residual functions with reference to the layer inputs, instead of learning unreferenced functions.
````

## How-to steps

- Open by saying what the reader will build or do.
- Put each command in its own block, with a sentence before it that says what it does.
- Say after a command what the reader should see.
- Say in a clause why a step is done and what is free to change.
- Put a warning before the step that can lose data or lock the reader out.
- Say what to do when a step fails.

### Step warns of a lock-out before the command that causes it

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04

````text
**Important:** If UFW is not enabled yet, make sure SSH access is allowed before enabling it to avoid locking yourself out:
````

## A status report and a request

- Put the main point first.
- In a status entry, give the goal, what is done and what remains.
- Say in one line when there is nothing to report, and give the reason when the answer is no.
- In a request, make the ask the first line, then say in a few lines what it holds and why it matters.

### Committee report with nothing to say says so in one line

https://www.apache.org/foundation/records/minutes/2023/board_minutes_2023_01_18.txt

````text
Report from the VP of Conferences  [Rich Bowen]

Nothing to report this month.
````