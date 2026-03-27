# Perspectives Roundtable

Evaluate options through multiple stakeholder perspectives to find shared ground and prioritize by cross-stakeholder appeal. The goal is structured alignment discovery — not critique, not personal decisions, but finding where different needs converge.

## Process

### Step 0: Propose Stakeholders
Before spawning anything, analyze the target material and propose 3-7 stakeholder perspectives tailored to the context. Each stakeholder should have:
- A **persona name** (e.g., "Enterprise Buyer", "Solo Developer", "Support Team Lead", "Budget-Conscious SMB")
- A **one-sentence perspective** describing what they care about most

Present the proposed stakeholders to the user and wait for approval. The user can swap, rename, redefine, or adjust the number before proceeding.

### Step 1: Parallel Stakeholder Evaluation
Spawn parallel subagents — one per approved stakeholder. Each agent receives the full set of options/features/ideas to evaluate.

Each stakeholder agent must:
- **React authentically** from their perspective — what excites them, what's irrelevant, what worries them
- **Score each option** on three dimensions (1-5 each):
  - **Impact:** How much does this move the needle for me?
  - **Urgency:** How soon do I need this?
  - **Willingness to pay/invest:** Would I choose this over alternatives?
- **Name their #1 pick** and explain why in 2-3 sentences
- **Name their "doesn't matter" items** — what they'd deprioritize

### Step 2: Alignment Synthesis
Spawn 1 mediator agent that reads all stakeholder evaluations and produces:

- **Convergence Map:** Options that score high (≥4 avg) across 3+ stakeholders. These are the cross-stakeholder winners — high shared ground.

  | Option | Avg Impact | Avg Urgency | Avg WTP | # Stakeholders ≥4 | Verdict |
  |---|---|---|---|---|---|

- **Divergence Map:** Options where stakeholders disagree sharply (spread ≥3 between highest and lowest score). These aren't bad — they're segment-specific bets.

  | Option | Who loves it | Who doesn't care | Why the gap |
  |---|---|---|---|

- **Dead zones:** Options that no stakeholder scored above 3. Be honest — these are candidates for cutting.

- **Coverage check:** Are any stakeholder's top needs completely absent from the high-convergence set? If so, flag the gap — a stakeholder whose needs are never met is a stakeholder you're ignoring.

### Step 3: Priority Recommendation
Based on the synthesis, produce a prioritized recommendation:

1. **Shared-ground winners** (high convergence) — build these first
2. **Strategic bets** (high for specific stakeholders) — build these if targeting that segment
3. **Cut candidates** (dead zones) — don't build these unless new evidence emerges

For each recommended item:
- Name which stakeholders it serves
- Name which stakeholders it doesn't serve and the trade-off
- Suggest sequencing (what depends on what)

### Step 4: Stress Test (Optional)
If the user wants deeper validation, spawn the stakeholder agents again. Each receives the priority recommendation and must:
- Confirm or challenge the ranking from their perspective
- Identify anything the synthesis got wrong about their needs
- Rate their overall satisfaction with the recommendation (1-5)

If any stakeholder rates ≤ 2, the mediator must address their concerns explicitly before finalizing.

## Output Format

Clearly structured text with these headings:

```
# Perspectives Roundtable: [Short title]

## 1. Stakeholders
## 2. Stakeholder Evaluations
### [Persona Name]
## 3. Convergence Map
## 4. Divergence Map
## 5. Dead Zones
## 6. Priority Recommendation
## 7. Stress Test Results (if requested)
```

## Rules

- Language: Match the user's language. Default to English.
- Stakeholders are not caricatures. Each one has legitimate, internally consistent needs — even when those needs conflict with other stakeholders.
- The mediator does NOT produce lowest-common-denominator recommendations. "Something for everyone" is the failure mode — the output should make clear bets and name who benefits most.
- Dead zones are named honestly. No diplomatic softening of "nobody wants this."
- If the user provides fewer than 3 options to evaluate, ask for more — the skill works best with 5+ options across 3+ stakeholders.

$ARGUMENTS
