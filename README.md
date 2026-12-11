# bedrock

A [Claude Code](https://claude.com/claude-code) skill that finds what a claim, decision or plan really rests on.

You give it something you believe or are about to commit to. It asks "what would have to be true for this to hold?" down a ladder of supports, tags every rung by kind, stops at honest foundations, and hands back a short report: the weakest load-bearing assumptions, and the cheapest test for each.

## The purpose, in one sentence

Make the premises of a commitment visible before the time or money is spent, and point at the ones that are fragile and cheap to check.

## Use cases

- **Before you build or buy:** "I'm going to build X." Bedrock lists what has to be true (nobody has built it, the API stays stable, people want it) and which of those you have not checked.
- **Before you pivot, quit or publish:** surface the one premise the whole decision hangs on.
- **Reviewing a design or research idea:** find the hidden assumption a result depends on.
- **Stress-testing an argument or essay:** map what each conclusion leans on, without a fallacy audit.
- **Studying:** see which axioms or definitions a result stands on, and which parts are observation versus convention.

A real worked example (a project that was scrapped because two cheap checks were never run) is in [skills/bedrock/references/worked-example.md](skills/bedrock/references/worked-example.md).

## What it does not do

It does not find absolute truth. Repeated "why?" cannot: any chain of justification ends in an accepted foundation, a circle, or an endless regress (the [Münchhausen trilemma](https://en.wikipedia.org/wiki/M%C3%BCnchhausen_trilemma)). Bedrock says which kind of stopping point you hit instead of pretending otherwise. It is also not a fact-checker and not an incident root-cause tool (for that, use a 5-whys skill).

## Install

Copy the skill folder into your Claude Code skills directory:

```bash
# user-level
cp -r skills/bedrock ~/.claude/skills/bedrock
# or project-level
cp -r skills/bedrock .claude/skills/bedrock
```

On Windows PowerShell:

```powershell
Copy-Item -Recurse skills\bedrock $HOME\.claude\skills\bedrock
```

Review `SKILL.md` before installing, as you would with any skill: it is plain Markdown and contains no scripts.

## Use

Just describe the thing, for example:

- "What am I assuming if I quit my job to build this?"
- "Stress-test this plan: ..."
- "Find the foundations of this argument."

Or invoke it by name: `/bedrock <claim or decision>`.

## Output

A one-screen report: the claim, a typed ladder, a table of terminal rungs (type, stop kind, fragility, cheapest test), the top three weakest load-bearing rungs, what would change your mind, what was not examined, and a two-sentence verdict.

## How it compares to similar skills

Skills for [five whys](https://github.com/tt-a1i/5-whys-skill) root-cause analysis and for first-principles thinking already exist. Bedrock overlaps with first-principles skills. What it adds, by design, is typed rungs, honest stopping rules based on the regress problem, and a fragility-versus-test-cost table. I have not read every competing skill closely, so treat that as intent, not a verified claim.

## Status

Tested against a plain prompt in 5 blind, pre-registered rounds (2026-12). In none of them did it find the premise that sank a plan more often than a plain "what are the weakest assumptions?" prompt. With shell tools available, the plain prompt already checks files, environment and URLs before acting. Treat bedrock as a way to lay out and label premises, not as a detector that beats the base model. Issues and examples welcome.

## License

MIT, see [LICENSE](LICENSE).
