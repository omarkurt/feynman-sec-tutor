<p align="center">
  <img src="assets/feynman-portrait.png" width="180" alt="feynman-sec-tutor logo: an illustrated portrait of Richard Feynman">
</p>

<h1 align="center">feynman-sec-tutor</h1>

<p align="center">
  <em>If you can't explain it simply, you don't understand it yet.</em>
</p>

<p align="center">
  <a href="https://skills.sh/omarkurt/feynman-sec-tutor"><img src="https://skills.sh/b/omarkurt/feynman-sec-tutor" alt="skills.sh installs"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
</p>

An agent skill (a set of instructions that an AI coding assistant loads on demand)
that teaches security with the **Feynman technique**: you learn a thing when you
explain it in plain words and find the place where your explanation breaks.

Give it any security input: an idea, a finding, an attack artifact, code or
configuration, a defense artifact, or evidence such as a log line. It explains one
concept in plain words, then has you explain it back and finds the gaps your jargon
was hiding.

```mermaid
flowchart LR
    A[Security input] --> B[Pick one concept]
    B --> C{What do you ask?}
    C -->|one fact| D[Short answer]
    C -->|how or why| E[Feynman brief]
    C -->|let me explain| F[You explain from memory]
    E -->|explain it back| F
    F --> G[Tutor finds the gaps]
    G --> H[You fill them and simplify]
    H -->|next part| F
    H --> I[Five sentences from memory, then practice in your lab]
```

Covers web/app, network, cloud, identity/AD, crypto, mobile, IoT, AI/LLM security,
malware, forensics, incident response and threat intel.

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#example-session">Example</a> ·
  <a href="#what-you-can-give-it">Inputs</a> ·
  <a href="#how-to-call-it">How to call it</a> ·
  <a href="#commands">Commands</a>
</p>

## Install

The skill follows the open [Agent Skills](https://agentskills.io) format. It is one
Markdown file, `SKILL.md`, with no scripts, and it runs nothing. Each agent that
reads this format can use it.

**With the skills CLI (Claude Code, Codex, Gemini CLI, Cursor, OpenCode and others)**

```bash
npx skills add omarkurt/feynman-sec-tutor
```

The CLI finds the agents on your machine and asks where to install. Add `-g` to
install for all projects, or name the agents: `-a codex -a gemini-cli`.

**By hand**

Copy the folder `skills/feynman-sec-tutor/` into the skill folder of your agent:

| Agent | Skill folder (all projects) |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cline, Kimi Code CLI, Warp, Zed | `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` |
| Goose | `~/.config/goose/skills/` |

```bash
git clone https://github.com/omarkurt/feynman-sec-tutor.git
mkdir -p ~/.claude/skills
cp -r feynman-sec-tutor/skills/feynman-sec-tutor ~/.claude/skills/
```

For one project only, most agents read `.agents/skills/` in the project folder
(Claude Code reads `.claude/skills/`). The folder list comes from the
[skills CLI documentation](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

**Chat apps that take a skill upload (for example claude.ai)**

Zip the `skills/feynman-sec-tutor/` folder and upload it as a custom skill.

The skill does not depend on a model. It works with the model that your agent
runs. A larger model follows the rules more exactly than a small one.

## Try it

```
What does this payload do? '"><svg/onload=alert(1)>
feynman this: SSRF
Break this PoC down: <paste the script>
Why is this request a problem? <paste the request and the response>
Where is the bug in this function? <paste the code>
What does this Nuclei template prove? <paste the template>
What does this IAM policy allow? <paste the policy>
What do these log lines prove? <paste the events or the timeline>
Let me explain CVE-2024-3094 and you find the gaps: <your explanation>
```

## Example session

Shortened: `[...]` marks a cut. The first reply is the brief, the next replies are
the loop.

```
You:    What does this payload do? '"><svg/onload=alert(1)>

Tutor:  Input: an attack artifact. Concept: what this exact string does.

        In one sentence: if a page puts this text into its HTML unchanged, the
        text closes the place it was in and adds an element that runs code when
        it loads.

        Analogy: a clerk copies your name from a form into a contract. You write
        a name that ends the name field and adds a new clause. Where it breaks:
        a clerk can notice, a parser cannot.

        Part            What it is                         If you remove it
        ' and "         close a quoted attribute value     fails inside value="..."
        >               closes the open tag                the rest stays in the old tag
        <svg/onload=    new element, code runs on load     no code runs
        alert(1)        harmless proof that code ran       no proof

        Root cause: the page puts user data into HTML and does not encode it, so
        the browser cannot tell the developer's tags from the user's.

        How to stop it: encode the output for its context. [...]

        Check yourself: the page encodes only ". Does the payload still work in
        <input value="HERE">?
        Want to explain it back to me? I will find the gaps.

You:    let me explain: it breaks out of the attribute and gets XSS via the svg
        vector.

Tutor:  "Breaks out" and "vector" stand in for the steps. Say it without those
        two words: which character ends the attribute value?

You:    The " ends the value, then > ends the input tag. After that the browser
        reads <svg as a new tag, and onload runs when the tag is added.

Tutor:  Topic: '"><svg/onload=alert(1)>
        context breakout      [██████░░░░]  3/5  <- current focus
        root cause and fix    not shown yet
        open question: what does the page fail to do with your text? | attempts: 0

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

## How to call it

- **Say "feynman"** with your input: `feynman this: <paste the input, or name a
  concept>`. The tutor first asks if you want to try to explain before you read
  its answer.
- **Paste and ask** what the input does or how it works. The assistant loads the
  skill on its own.
- **Use the full command** `/feynman-sec-tutor <input>` when another skill starts
  in its place. Other skills use the name "feynman" too, and a general tutor skill
  can take "teach me" or "quiz me".

Do not keep two copies of this skill in one agent (for example one in the skill
folder and an older one that you uploaded).

## Commands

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

You do not need a command for the rest. Ask in your own words: "explain it to a
manager", "ask me something harder", "show me the defender's side", "no technical
terms".

## Influences

- **Richard Feynman** (1918 to 1988), physicist. Three of his habits are behind
  this skill: a notebook of the things he did not know, the test of a freshman
  lecture ("I couldn't reduce it to the freshman level. That means we don't really
  understand it."), and the line on his last blackboard: "What I cannot create, I
  do not understand".
- **The [Feynman technique](https://cozyspace.app/wiki/feynman-technique).** Four
  steps: choose a concept, explain it simply, find the gaps, simplify. Scott H.
  Young named the technique and set out the steps in 2011. The teach-back loop
  follows these steps.
- **[Learning by teaching](https://en.wikipedia.org/wiki/Learning_by_teaching).**
  Small units, a teacher who steps in only when the student falters, and teaching
  to an object. The "novice mode" tool borrows this idea.

## License

[MIT](LICENSE)
