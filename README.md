<p align="center">
  <img src="assets/feynman-portrait.png" width="180" alt="feynman-sec-tutor logo: an illustrated portrait of Richard Feynman">
</p>

<h1 align="center">feynman-sec-tutor</h1>

<p align="center">
  <em>If you can't explain it simply, you don't understand it yet.</em>
</p>

An agent skill that teaches security with the **Feynman technique**. Give it any
security input: a CVE, a payload, a PoC, code, a detection rule or a log line. It
explains one concept in plain words. Then you explain it back, and it finds the
gaps that your jargon hides.

## Install

```bash
npx skills add omarkurt/feynman-sec-tutor
```

The CLI finds the agents on your machine (Claude Code, Codex, Gemini CLI, Cursor,
OpenCode and others) and asks where to install. Add `-g` to install for all
projects.

By hand: copy the folder `skills/feynman-sec-tutor/` into the skill folder of your
agent, for example `~/.claude/skills/`. The
[skills CLI documentation](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
lists the folder of each agent. For a chat app that takes a skill upload, zip the
folder and upload it.

The skill is one Markdown file in the open [Agent Skills](https://agentskills.io)
format. It runs nothing and does not depend on a model.

## Try it

```
feynman this: SSRF
What does this payload do? '"><svg/onload=alert(1)>
What do these log lines prove? <paste the events>
Let me explain CVE-2024-3094 and you find the gaps: <your explanation>
```

## Example session

```
You:    let me explain this payload: '"><svg/onload=alert(1)>
        It breaks out of the attribute and gets XSS via the svg vector.

Tutor:  Input: an attack artifact. Concept: what this exact string does.

        Jargon shield: "breaks out" and "vector" stand in for the steps.

        Topic: '"><svg/onload=alert(1)>
        context breakout      [████░░░░░░]  2/5  <- current focus
        root cause and fix    not shown yet
        open question: which character ends the attribute value? | attempts: 0

        Say it without those two words: which character ends the attribute value?

You:    The " ends the value, then > ends the input tag. After that the browser
        reads <svg as a new tag, and onload runs when the tag is added.

Tutor:  context breakout      [██████░░░░]  3/5
        root cause and fix    not shown yet  <- current focus

        You did not say why the page let those characters through. What does the
        page fail to do with your text before it puts it into the HTML?
```

The skill map shows how well you can explain each part, from 0 (unaware) to 5 (can
teach it). A concept is done when you can explain it in five sentences from memory
and you have done one practice step in your own lab.

## What you can give it

| Input family | Includes | What it explains |
|---|---|---|
| Evidence | log line, event, alert, scan output, timeline, forensic artifact | What the record proves, and what it only suggests |
| An attack artifact | PoC, exploit code, payload, token, HTTP request and response | The part that crosses the trust boundary |
| Code or configuration | code snippet, policy, configuration, infrastructure file | The line that lets the harm happen |
| A defense artifact | detection rule, template, signature, control | What it catches, and what it misses |
| A finding | CVE, advisory, bug report, write-up, news item | The bug and its root cause |
| An idea | concept, technique, vulnerability class, protocol, mechanism | The idea, or one named variant of it |
| Any other security input | all that does not fit above | The one trust decision in it |

A trust boundary is the line where data from a less trusted part enters a more
trusted part. The skill picks one concept for each input: a wide topic hides the
exact step you are missing. For a chain (a timeline, an attack path), it shows the
full chain in one table first.

The tutor reads code and payloads. It does not run them, and it does not adapt an
exploit to a real target.

## How to use it

Say "feynman" with your input, or paste the input and ask what it does. Use
`/feynman-sec-tutor <input>` if another skill starts in its place.

| Command | What it does |
|---|---|
| `let me explain` | You explain, the tutor finds gaps |
| `go deeper` | Start the teach-back loop, or go to the next part |
| `just tell me` | Direct answer for the current question |
| `novice mode` | The tutor plays a beginner and only asks questions |
| `draw it` | You draw the attack diagram, the tutor checks it |
| `show progress` | Show the skill map and the open question |
| `stop` | End the loop and show the map, the gaps and the save-state block |
| `resume from:` | Paste a save-state block to continue in a new session |

For the rest, ask in your own words: "explain it to a manager", "ask me something
harder", "show me the defender's side".

## Influences

- **Richard Feynman** (1918 to 1988), physicist: "What I cannot create, I do not
  understand".
- **The [Feynman technique](https://cozyspace.app/wiki/feynman-technique):** choose
  a concept, explain it simply, find the gaps, simplify.
- **[Learning by teaching](https://en.wikipedia.org/wiki/Learning_by_teaching):**
  the idea behind "novice mode".

## License

[MIT](LICENSE)
