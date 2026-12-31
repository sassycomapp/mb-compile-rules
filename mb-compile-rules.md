---
title: "mb-compile-rules"
doc-id: "mb-10e5a376"
updated: "2026-12-31"
type: system
aliases: ["mb-10e5a376"]
---
# mb-compile-rules

Turns a rule written in Markdown into a tested Cupcake rule (`.rego`) for Claude Code. Cupcake then refuses the forbidden action before it happens.

## Section 0: Hard rules

1. **Never invent a test result.** A rule is proved only by the real Cupcake, in the developer's run of `put-rules-in-place.sh`. OPA alone gives a preview, not a proof.
2. **Rules are drafted only in a session that the developer opened in the workspace `Projects-Cupcake`,** in its folder `rules`, without starting an agent. In any other session, stop and say so. No session writes the folder of the rules in force, and none runs `cupcake`, `cupcake-switch.sh` or `put-rules-in-place.sh`, and never builds a way round that.
3. **The source is the rule.** The compiled file does what the source says, no more and no less. When a test shows that the source is wrong, correct the source first, and tell the developer.
4. **Names.** The source is `cup-(name).md`. The compiled file is `cup-(name).rego`, its package `cupcake.global.policies.(name)` with underscores, and its id `MYBIZZ-(NAME)` in capitals. Cupcake loads a wrong package without a fault and never fires it.
5. **A rule whose source has the section "Needed before it is compiled" waits** until everything named there is in place.
6. **No `time.*`, no `opa.runtime()`, and only functions that OPA builds into WASM.** Any other fails silently in Cupcake.

## Invoked as

`/mb-compile-rules (rule-name)`, or `/mb-compile-rules all` for every rule that does not wait.

## The parts

| Part | Place |
|---|---|
| Drafts of all parts | `/home/dev-p/claude-workspace/Projects-Cupcake/rules/`, in the same form as the folder of the sources |
| Sources | `C:\dev\project-library-global\rules-cupcake-global\cup-(name).md` |
| Compiled rules and `tests.json` | `C:\dev\project-library-global\rules-cupcake-global\compiled\` |
| In force | `~/.config/cupcake/policies/claude/`, written only by `cupcake-switch.sh` |
| The gate | `C:\mybizz\scripts\cupcake-gate.py`. Claude Code runs it before every tool call. It adds the facts of the call and refuses when Cupcake gives no clear answer |
| The test program | `C:\mybizz\scripts\cupcake-test.py` |

## What a rule can ask

Cupcake receives the call of Claude Code (`input.tool_name`, `input.tool_input`) with the facts of the gate in `input.mybizz`:

| Fact | Holds |
|---|---|
| `actor` | `developer`, `controller`, `orchestrator`, `librarian`, `qc` or `subagent` |
| `agent_type` | The agent's name as Claude Code gives it |
| `project` | The project folder the session was opened in, such as `dev-mb-1-fda`, or empty |
| `writes` | Each place that would be written: `path` (links followed), `named` (as written), `how`, `sure`, `known`. All paths in lower case |
| `reads` | Each place that would be opened |
| `commands` | Each program started: `prog`, `sub`, `args`, `line`, `env`, `exe` |
| `hosts`, `sql`, `edits` | Addresses contacted; text sent to a database; old and new text of an edit, in whole lines |

`cup-shared-facts.rego` holds the questions that rules share, such as `s.written`, `s.touches(folder)`, `s.runs(program)` and `s.agent`. A rule uses these and never reads the text of a command itself, unless no fact covers the matter.

## Steps

1. **Read the source** in full, and one compiled rule as a model of the form.
2. **Write the rule** as one whole file in the folder `compiled` of the drafts, which are level with the folder of the sources before each new round: the metadata block with `required_events: ["PreToolUse"]`, the package, `id`, `message` copied word for word from the source, and one `deny` for each item under "What to block".
3. **Write the tests** in `tests.json`: the two proofs of the source, one refused test for each further item, and one allowed test for each permission that lies close to the rule. Add the ways round it: `git -C`, `bash -c`, a Python script, a link, a Windows path.
4. **Preview.** `opa check --strict` on the folder. Then hand each test to `cupcake-gate.py --facts` and judge the result with `opa eval`. Every test gives the expected answer. Judge real past tool calls as well, where a rule is broad: a refusal of legitimate work is a fault of the rule.
5. **Hand over.** Give the developer one command: `bash /mnt/c/mybizz/scripts/put-rules-in-place.sh`. It copies the drafts to the folder of the sources, puts the rules in place, has Cupcake judge every test, and connects Claude Code only when all pass. When one fails, it puts everything back.
6. **Read the result.** On a fault, correct from step 2. When all pass, bring `cupcake-config` level.

The developer's run of the command is the decision to keep the rules. To remove a rule, remove its compiled file and its tests, and run the command again.

## Result

- **DONE:** the run through Cupcake passed whole, and the rules are in force.
- **WAITING:** the source names something that is not in place; say what.
- **FAILED:** a test went wrong; show the line of the result.

OpenCode has its own rules in `~/.config/cupcake/policies/opencode/`. This skill does not touch them.
