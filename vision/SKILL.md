---
name: vision
description: Cast a product's vision and principles with its owner, write them to VISION.md, and wire them in so every agent reads them before specs and ADRs.
disable-model-invocation: true
---

# Vision

Specs and ADRs start at the feature and dive into mechanism, so agents working from them lose the big picture. This skill writes the layer above them: a **destination**, the **premise** that makes it hard, and the **principles** that follow. It is short, it names no mechanism, and it is loaded into every session.

The vision is **discovered, not generated**. The owner already holds it, and the repo's long-standing rules already imply the principles. Your job is to draw both out and test them. Do not draft a vision and ask for approval.

## 1. Mine before asking

Read what exists: `VISION.md`, the README, specs, ADRs, the glossary, CLAUDE.md. Collect:

- sentences that state where the product is going;
- rules that recur across documents, and choices that keep being made the same way;
- anything the owner has refused more than once.

Facts are your job. Ask the owner only for decisions.

## 2. Interview

Call the Skill tool with `grilling` and work through this order. Each layer settles before the next opens.

**Destination.** Where is this going, said so that it would still be true if every mechanism changed? Push for ambition and for silence on how: a destination names the place, not the route. Get:

- a **handle**: one sentence a stranger could repeat;
- a **picture**: a short paragraph on what the world looks like when it is true;
- **not this**: three to five things the product will not be, however tempting.

**Premise.** What fact about that destination makes it hard, and makes the ordinary way of building wrong? (For a platform run entirely by agents: no human is watching each step.) Principles are consequences of the premise, so get it stated in one or two sentences.

**Principles.** Take each recurring rule from step 1 and ask why it exists. Keep asking until the answer is the premise. The last answer before the premise is the principle; the rule itself belongs lower down. Each principle must pass all four:

- **Opposite.** A sensible team somewhere chooses the opposite. If the opposite is absurd, it is a platitude.
- **Cost.** The owner would keep it when it hurts. Say what it costs: "we accept X in exchange for Y".
- **Outsider.** It tells a stranger something specific about this product.
- **One idea.** It cannot be split.

Keep at most seven, ranked, so that when two collide the higher one wins.

## 3. Write `VISION.md`

At the repo root, under 100 lines:

```markdown
# Vision

{handle}

{picture}

## Not this

- ...

## Premise

{one or two sentences}

## Principles

When two conflict, the earlier one wins.

1. **{Name}.** {The belief.} {Why it follows from the premise.} We accept {cost}.
```

Keep out: mechanisms, vendors, dates, metrics, targets, roadmaps, and who decided what. Those change faster than a vision should, and each has a home lower down.

Play the file back to the owner section by section before writing it.

## 4. Wire it in

A vision nobody loads steers nothing.

- Add `@VISION.md` to the repo's `CLAUDE.md` (and reference it from `AGENTS.md`), so it is in context for every session.
- If `docs/agents/domain.md` exists, add `VISION.md` to the files it tells skills to read first.
- Add this rule beside the import: every spec, requirement file and ADR names the principle it serves and what that principle changed. A citation that changed nothing is a failure. Work that serves no principle is either out of scope or evidence of a missing principle; say which.
- Put the handle verbatim in every subagent brief and at the top of every PR's reason.

## 5. Cascade

The vision is done when the owner confirms `VISION.md`. Then call the Skill tool with `spec-altitude` to list the product's parts and write requirements beneath it.

## Amending

Building teaches things the vision did not know. When work below contradicts a principle, stop and raise it with the owner as a proposed change to `VISION.md`; do not quietly work around it. Change the file in place and let git hold the history.
