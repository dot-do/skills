---
name: process
description: Turn a kind of work that keeps recurring into an opinionated process - ordered steps, one chosen way to do each, and a check before moving on - so any agent produces the same quality without working out the method.
disable-model-invocation: true
---

# Process

Asked to draft a patent or start a business, a capable agent will produce something. It decides the method on the spot, so the result depends on who asked and how, and two runs that look the same were made in different ways. A process removes that choice: the order is fixed, each step is done **our way**, and nothing moves on unchecked. The work becomes simple for whoever asks and reliable across every situation.

The process is **discovered, not generated**. Someone already does this work well. Your job is to draw out how, find the choices they make without noticing, and write those down as opinions. Do not invent a method and ask for approval.

## 1. Name the work and its range

State the outcome in one sentence, as a result an outsider could check. Then list the **situations** it must handle: the common ones, the awkward ones, and the kind not seen yet. A process is judged across that whole range, not on one good run.

Choose how general to be. "Read a bank statement" and "read any document" are different processes. Take the widest range the owner will actually stand behind.

## 2. Mine how it is done well

Read what exists: past outputs the owner is proud of, ones that failed, checklists, review comments, transcripts. Collect what the good runs did that the bad ones skipped, and every place where a person chose between ways of doing something. Facts are your job. Ask the owner only for decisions.

## 3. Order the steps

Work back from the outcome. Each step:

- produces **one output** that the next step needs;
- comes **before anything that depends on its answer**: thinking that shapes the rest goes first, polish goes last;
- is small enough to check on its own.

When a step is still a job in itself, it is a process one level down. Give it its own file and one line here.

Confirm the order with the owner before filling in the steps. Call the Skill tool with `grilling` for the judgment calls.

## 4. Write the opinion for each step

For every step, say how it is done here and what is deliberately not done:

- the **way**: the method, source or tool chosen;
- the **alternatives refused**, by name. An agent left alone will reach for them;
- the **reason**, tied to the outcome or to what the owner will not risk.

An opinion passes when a capable practitioner elsewhere does it differently. If nobody would, it is advice, and it can go.

Then set the **gate**: what must be true of the step's output before the next step starts. Prefer a check that can be run over one that must be judged, and a check on the output over a promise in the instructions.

## 5. Decide where each opinion is enforced

Written guidance is the weakest hold, and it is where every opinion starts. When runs show an opinion being ignored, move it down this list, not into louder wording:

1. **Instructions**: the step says how.
2. **Sequence**: the agent is shown one step at a time, so it cannot skip ahead or finish early.
3. **Gate**: the output is checked before the next step is released.
4. **Tool**: the tool will not do it the wrong way, or does not offer the wrong way at all.

If the check that tells the agent it succeeded rewards the wrong behaviour, no instruction will hold. Fix the check.

## 6. Write the process down

One folder per process, one file per step, so a step can be given to an agent without the rest:

```markdown
# {n}. {Step name}

**Makes:** {the one output}
**Needs:** {outputs of earlier steps}

## Our way

{The method.} Not {alternative}, because {reason}.

## Done when

- {check}
```

Add a short `PROCESS.md` that states the outcome, the range of situations and the steps in order. It names no step's method; that lives in the step.

Keep a separate `BEHAVIORS.md` for the few behaviours that matter most, each with when it applies and when it does not. This file is **for judging runs and is never shown to the agent doing the work**: it says what we want to see, apart from what we told it.

## 7. Prove it

A process earns its place by beating an agent with no process on the same brief.

- **Rehearse.** Give a subagent the step files and one situation from step 1, and watch what it decides. Ask why. The cause of a wrong choice is in the files.
- **Compare.** Run the process and a single unguided attempt on the same brief, and have the outputs judged blind.
- **Judge the run, not only the result.** Check each transcript against `BEHAVIORS.md`. A right-looking output made the wrong way is a failure that has not surfaced yet.

When a run goes wrong, change one thing, rerun from just before the bad decision several times, and keep the change only if it holds.

The process is done when the owner confirms the steps and it has beaten the unguided attempt across the listed situations.

## Keeping it true

- **Trust is earned by step.** Review closely what would do the most harm if wrong, and loosen only as evidence builds.
- **Opinions move up.** As agents get better, drop opinions about small mechanics and keep the ones about order, sources and what is never done.
- **Change the process, not the run.** When someone finds a better way mid-run, finish the run, then raise the change with the owner and edit the step.
