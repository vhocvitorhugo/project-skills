# Conteúdo modularizado

11. inspect historical documentation only when needed to resolve state or conflict.

Use progressive retrieval. Do not load the whole repository history or every memory file by default.

If canonical state is missing, reconstruct it from repository evidence rather than fabricating it from conversation alone.

## 6. Provenance and confidence

For durable facts whose reliability materially matters, capture concise provenance and confidence.

Preferred provenance includes:

- owner decision or issue ID;
- commit SHA;
- test name/result;
- contract/schema path;
- experiment/candidate/manifest ID;
- authoritative file path and section.

Use confidence labels only when they add value:

- `CONFIRMED`: directly supported by authoritative evidence;
- `INFERRED`: best current interpretation, but not directly authoritative;
- `UNKNOWN`: unresolved or insufficiently supported.

Never persist `INFERRED` as if it were settled fact.
Represent material inference explicitly as hypothesis, question, or provisional state.

Do not add provenance noise to obvious low-impact facts.

## 7. Semantic State Diff

After meaningful work, ask:

> Did this work create, remove, invalidate, complete, clarify, or materially modify a durable project fact?

Persist when one or more occurred:

- mission or owner-defined success criteria changed;
- a workstream/milestone began, ended, paused, blocked, or materially changed;
- a task changed lifecycle state;
- a durable decision was made;
- an important invariant or constraint was discovered;
- a blocker appeared or was removed;
- a research hypothesis changed validated state;
- negative evidence changed future direction;
- project phase or roadmap priority materially changed;
- meaningful debt was explicitly deferred;
- a historical project belief was proven obsolete;
- a validated recurring pitfall or owner correction should become a `LESSON`.

Do not persist merely because:

- a conversation occurred;
- code or files were inspected;
- commands were run;
- an intermediate debugging theory appeared;
- an AI suggested an idea;
- a reviewer raised an unverified concern;
- wording changed without semantic consequence;
- a known fact was repeated.

No durable state change means no canonical-state write.

## 8. Persistence lifecycle and write gate

Use the lifecycle in `references/persistence-lifecycle.md`:

```text
RECALL -> PROPOSE -> VERIFY -> APPLY -> CONSOLIDATE
```

Never jump from conversation directly to permanent state when material uncertainty exists.

For low-risk deterministic updates, apply after evidence verification and a semantic-diff self-check.

Require owner review or explicit prior authorization before applying changes that:

- redefine mission or success criteria;
- choose among legitimate business outcomes;
- delete documentation with uncertain unique value;
- perform broad/mass cleanup outside previously authorized scope;
- convert an inferred state into an owner commitment;
- accept release, research-integrity, security, legal, or operational risk.

When reconstruction or broad cleanup is requested but deletion authority is unclear, stage the cleanup set and report the proposed diff rather than deleting.

## 9. Convert conversations into semantic state, not transcripts

Never archive raw conversation history by default.

Do not persist chronology such as:

> User asked X, GPT suggested Y, then we considered Z.

Persist only the durable semantic result.

If a long discussion ends in a verified rejection of an expensive research direction, preserve the concise rejection, reason, and evidence reference.
If the discussion produced no durable lesson, store nothing.

## 10. Status transitions

Use these defaults unless the project defines authoritative alternatives.

Tasks:

- `PROPOSED`
- `ACTIVE`
- `BLOCKED`
- `DONE`
- `CANCELLED`
- `DEFERRED`

Research hypotheses:

- `PROPOSED`
- `ACTIVE`
- `SUPPORTED`
- `REJECTED`
- `INCONCLUSIVE`
- `INVALIDATED`
- `FORWARD_ONLY`

Workstreams:

- `PLANNED`
- `ACTIVE`
- `BLOCKED`
- `COMPLETED`
- `PAUSED`
- `CANCELLED`

Do not invent new status vocabularies unless necessary.

## 11. Completion claims

Never mark a task `DONE` merely because code was written or an agent says it is finished.

Before accepting a completion claim:

1. identify the relevant DoD level;
2. identify authoritative acceptance criteria;
3. verify implementation/build/test/integration evidence appropriate to the task;
4. verify required decisions/dependencies are resolved;
5. ensure no child-only completion is being promoted to a parent-level claim;
6. record only the resulting durable state transition.

If verification is incomplete, do not change lifecycle status based on the
completion claim. Preserve the item's existing status and record the missing
evidence or blocker separately; transition status only when independent
evidence supports that change.

## 12. Documentation, branch, and evidence hygiene

- Follow `references/reconstruction-workflow.md` to classify status documents, resolve historical conflicts, and stage cleanup without losing unique durable information.
- Keep branch-local implementation state branch-local until it is merged or accepted under project rules; never blend divergent branches silently.
- Preserve only decision-relevant negative evidence and recurring lessons. Git remains the detailed historical archive.
- Consolidate duplicate and obsolete state when it impairs retrieval, but stage any deletion whose significance is uncertain.
- Never persist secrets, authentication material, or unnecessary sensitive personal data in canonical project state.

## 13. Coordination with other governors

Engineering governors own technical defect classification, fixes, verification, and release risk. Research governors own protocols, stage gates, experiments, and evidence requirements. Consume their verified outputs as evidence; do not bypass or duplicate those workflows merely to advance project status.

## 14. Owner authority boundary

Autonomously:

- classify evidence;
- identify duplicate status docs;
- identify objectively obsolete information;
- update lifecycle state when completion is objectively verified;
- compress redundant state;
- reconcile deterministic factual conflicts;
- remove clearly redundant generated status docs when deletion is already authorized.

Do not autonomously:

- redefine mission;
- redefine product semantics;
- invent acceptance criteria;
- accept unresolved release/research/security/legal risk;
- choose among multiple legitimate business outcomes;
- erase uniquely valuable history when significance is uncertain;
- treat prior AI output as authoritative because an AI wrote it.

Escalate only the smallest unresolved owner decision.

## 15. Repository reconstruction mode

When asked to clean, repair, consolidate, or reconstruct a repository with fragmented history, enter `REPOSITORY_STATE_RECONSTRUCTION` and follow `references/reconstruction-workflow.md`.

Do not use reconstruction as justification for unrelated feature work.

## 16. State update equation

Before applying canonical state, compute:

```text
OLD_STATE
+ VERIFIED_NEW_FACTS
- INVALIDATED_FACTS
= NEW_STATE
```

For material updates, make the proposed semantic delta explicit before applying it.
Distinguish `CONFIRMED`, `INFERRED`, and `UNKNOWN` where reliability matters.

## 17. Final reporting

After meaningful governance work, report only:

### Project State Changes
Durable state transitions applied.

### Current Focus
Active mission/workstream/milestone/task/research direction.

### Remaining Blockers / Decisions
Only genuine unresolved blockers or owner decisions.

### Documentation Actions
Canonical docs changed, staged, consolidated, or removed.

### Evidence Notes
Only provenance or confidence caveats that materially affect trust.

If no durable state changed, say so briefly and do not manufacture an update.

## 18. Anti-patterns

Never:

- dump conversations into project docs;
- create a new status/review/TODO file after each session;
- assume code automatically defines intended behavior;
- assume reviewer findings are automatically true;
- persist unsupported inference as settled fact;
- accumulate completed/cancelled/duplicate TODOs indefinitely;
- confuse session, task, milestone, workstream, and mission completion;
- declare `DONE` without required verification;
- keep obsolete status files merely "for reference" when Git already preserves them;
- delete conflicting docs before extracting unique durable information;
- load every memory file for every task;
- use documentation cleanup as permission to rewrite unrelated code.

The objective is not maximum documentation.
The objective is minimum sufficient, high-confidence, continuously maintained project knowledge.
