# /roundtable-perspectives

N stakeholders. One priority matrix. No lowest-common-denominator.

A Claude Code command that evaluates options through **multiple stakeholder perspectives** in parallel — then maps where they converge, where they diverge, and produces a prioritized recommendation that makes clear bets instead of trying to please everyone equally.

## How it works

```
You provide options + stakeholder personas (ICPs, teams, user types...)
         ↓
3-7 stakeholder roles are proposed — you approve or adjust
         ↓
Each stakeholder scores every option: impact, urgency, willingness to pay
         ↓
Convergence map: which options score high across 3+ stakeholders?
         ↓
Divergence map: where do stakeholders disagree? (segment-specific bets)
         ↓
Dead zones: what nobody wants — candidates for cutting
         ↓
Priority recommendation: shared-ground winners first, then strategic bets
         ↓
Optional stress test: stakeholders review the final recommendation
```

## Install

```bash
cp commands/roundtable-perspectives.md ~/.claude/commands/
```

Then in any Claude Code session:

```
/roundtable-perspectives
```

Or pass the context directly:

```
/roundtable-perspectives Evaluate these 8 feature ideas for our three ICPs: enterprise marketing teams, solo SEO consultants, and SaaS product managers
```

## Output structure

```
# Perspectives Roundtable: [Short title]

## 1. Stakeholders
## 2. Stakeholder Evaluations
### Enterprise Marketing Team
### Solo SEO Consultant
### ...
## 3. Convergence Map
## 4. Divergence Map
## 5. Dead Zones
## 6. Priority Recommendation
## 7. Stress Test Results (if requested)
```

## What makes this different

- **Convergence over consensus.** Finds where stakeholders genuinely agree — doesn't force agreement where none exists.
- **Divergence is information, not failure.** Options that split stakeholders are segment-specific bets, not problems to resolve.
- **Dead zones are named honestly.** No diplomatic softening. If nobody wants it, the skill says so.
- **No lowest-common-denominator.** The recommendation makes clear bets and names who benefits most — not "a little of everything for everyone."
- **Coverage check.** Flags if any stakeholder's top needs are completely missing from the winners — so you don't accidentally ignore a segment.
- **Optional stress test.** Stakeholders review the final recommendation and can challenge it. Low-satisfaction stakeholders get explicit attention.

## When to use it

- Feature prioritization across ICPs or user segments
- Product roadmap decisions with multiple stakeholder groups
- Market entry: which segment to target first
- Hiring criteria across different team needs
- Any "N groups evaluate M options" scenario

## Companion skills

- [/roundtable-review](https://github.com/matlugert/roundtable-review) — Multi-expert critique to find what's wrong with an artifact.
- [/roundtable-inner-team](https://github.com/matlugert/roundtable-inner-team) — Personal decisions through structured honesty with your own inner voices.

## Author

[Matthias Lugert](https://github.com/matlugert)

## License

MIT
