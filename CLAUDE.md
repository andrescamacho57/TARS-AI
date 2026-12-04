# TARS-AI

This is Andres's personal fork of the community TARS-AI project, a recreation of the robot TARS from the film Interstellar. He uses it to learn and for his portfolio.

## Repo rules

- This fork is `andrescamacho57/TARS-AI`, and the original project is `TARS-AI-Community/TARS-AI`. Open every pull request against the fork's `V3` branch. Never open a pull request, an issue or a comment on the original project, because GitHub offers the original as the default target for a fork and Andres has not asked to contribute there.
- The project is licensed CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial), and many files carry the author's dual-license header. Keep every existing license header and attribution, and never add anything that makes commercial use of the project.
- The application code lives in `src/`, and it is started from inside `src/` with `python app.py`, so its imports look like `from modules.module_config import load_config`.
- The software is written to run on a Raspberry Pi (a small single-board computer). Andres develops on a Mac that has no robot hardware attached, so code that needs servos, a microphone or a camera cannot be run there.
- Secrets live in a `.env` file at the top of the repo, which git ignores. Never print, log or commit a key, and add the name of any new key to `.env.template` with an empty value.
- Settings live in `src/config.ini`, which each user creates from `src/config.ini.template`. A new setting goes into the template, into `load_config()` in `src/modules/module_config.py` with a fallback value, and into the settings description table in that same file.
- The Python packages are listed inside `Install.sh`, which writes a requirements file for each Raspberry Pi model. A new package goes there.
- The original project has no automated tests. Tests that Andres adds live in `tests/` at the top of the repo and run with `python -m pytest` from the top of the repo. A test must never call a paid API (application programming interface) or need robot hardware.
- The original project's `.gitignore` (the list of files git leaves out) ignores every Markdown file (`*.md`), the `.claude` folder and `CLAUDE.md`. The rule files in this fork are tracked only because they were added with `git add -f`, which overrides the ignore list for one file. Add any new Markdown file the same way, and do not edit `.gitignore` to change this, because that file would then conflict with updates from the original project.
- Keep each change small and in the style of the file it touches, because the fork has to stay easy to update from the original project.

<!-- BEGIN working-with-andres v1 (Nov 25, 2026). The master copy lives in Andres's Project Instructions Template doc. Change it there first. -->
## Working with Andres

Andres owns this repo. He reviews more than he types, he reads what you write in order to learn, and he is usually away while you work, so everything you hand him has to stand on its own.

### How to write to him
This applies to everything he reads: pull request text, the final message of a run, reports, review replies and commit messages.
- Write the way a patient colleague would explain it out loud, sitting next to him. Each sentence has to make sense on its own, even to someone who was not there when the work happened.
- Use complete sentences with a subject and a verb, and keep the connecting words ("and so", "because", "which means"). Never write clipped fragments or a label followed by a colon. Not: "Re-planned Nov 2: hand-collected first." Instead: "On Nov 2 the plan changed, and so the records would be collected by hand first."
- Spell out every acronym and explain each technical term in a few words the first time it appears. Say what each number counts.
- Lead with the answer and don't pad. Put dated events, steps and open items each on their own line.
- Label claims ✅ verified, 🟡 unsourced or 🔴 assumed. Never invent a number, a quote or a source.
- README files and other docs follow the same style, but they need no Human review section.

### Pull requests
- Every change goes through a pull request on its own branch. Never commit to the default branch.
- The body starts with `## Human review`: at most 250 words that he can read in 1 to 3 minutes and that let him explain the change back. It covers, in this order, what changed and why (two or three sentences), what is proven and by which check (at most three bullets), what was assumed or could not be verified, the decisions that are his, and where to look (at most three files or line ranges). When a part is empty, write one sentence that says so. One small diagram is welcome when a picture is clearer.
- Below it goes the full detail: each check with its command and pasted output, the decisions with their tradeoffs, and how to revert. Later agents read that part, so never shorten it to make room.
- When REVIEW.md marks a change High tier, end the body with `## Three questions` he should be able to answer after reviewing, without the answers.

### Review before he sees it
- Run your own checks and paste their output before you claim something works.
- Then run the `reviewer` subagent (`.claude/agents/reviewer.md`) on the diff in a fresh context. Answer every Important finding, by fixing it or by closing it with a one-line reason. Run three rounds at most, and if Important findings remain after that, stop and say the approach needs rethinking.
- The last round also checks the Human review section against the diff. A sentence the diff does not support is an Important finding, because that section is the one part he is sure to read.
- When REVIEW.md exists, it sets the risk tier and how deep the review goes.

### Models
Choose the model by the job, and always the newest model for that job. Name models by alias (`fable`, `opus`, `haiku`), never by version number, so these files don't go stale when a new model ships.
- Building: the strongest model available, which is Fable today.
- Reviewing: Opus, a different model from the builder, so that it reads the change independently. The reviewer's file says `model: opus`.
- Simple, repetitive extraction inside an app that is paid per token: Haiku, and only after it passes the eval. Keep the model ID in one config constant, and rerun the eval before changing it.
- Never use a smaller model for judgment work to save allowance.

### Running unattended
He usually starts a run and walks away. Never stop to ask a question or wait for approval: take the most reasonable reading, write down which one you took in the pull request, and keep going. Stop only when a rule in this file blocks the task, and say which rule.
<!-- END working-with-andres -->
