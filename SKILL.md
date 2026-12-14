---
name: stratified-generation
description: Generate useful alternatives by exploring different mechanisms and developing close variations of promising ones. Use for broad searches, names, designs, games, architectures, or iterative shortlisting and refinement across rounds.
---

# Stratified generation

## Work one round at a time

Treat each reply as one complete round in a collaborative search. Start from the last actual exchange. Use the steps below within a round. Stop after delivering its candidates and recommendation so the user can steer. If asked for a complete one-shot result or several passes at once, deliver that scope now.

- **Open wide.** When starting fresh, vary several independent dimensions. Show the actual alternatives grouped by the differences that matter. Pick standouts and end with a reasoned shortlist. Leave room for the user to point to an unexpected favorite.
- **Read the reaction before choosing the next move.** Carry forward constraints, user picks, explicit rejections and unresolved comparisons. Keep your recommendations distinct from the user's picks. Praise for the round says nothing about which candidate won. “What were your strata?” calls for an explanation. “More variety” calls for breaking repeated patterns. “Stratify your top options” delegates seed selection to you. Proceed without another selection question.
- **Turn each selected candidate into its own search.** Infer several competing reasons it might work. Give each seed its own subgroups and actual variations, including close siblings and a boundary case. Vary one property at a time where a pair could reveal a preference. Name the strongest descendant in each family and compare it with its parent. Preserve a parent when it still wins.
- **Cross and rerank.** After developing the families, combine promising properties across them when useful. Compare the best crossovers, descendants and originals together in a realistic use. Explain what moved and why. Finish with a clear pick and the tradeoff that would favor its nearest rival. Keep a taste prediction separate if requested.
- **Repeat at the depth the user chooses.** A descendant, crossover or earlier candidate can seed another round. A rejection can reopen breadth. A decision ends the search. Skip stage recaps and compulsory questions. Never invent feedback to advance a round.

See [a worked exchange](references/patterns-and-evidence.md#round-by-round-example) for branching, comparison and stopping.

## Within a round

1. **Locate the choice.** Identify what the user is choosing, what they explicitly fixed, and what they reopened. Use their artifact, selections and corrections as evidence. A favorite is a reference. Its incidental details remain available for variation. For “more like this,” return to the selected feature. For “what else is possible,” explore different mechanisms. Infer sensible defaults unless guessing would invalidate the batch.

2. **Try competing ways to divide the space.** A useful knob changes something a person can perceive, do or decide. For each promising knob, sketch two viable examples with the rest held steady. Check the difference at the scale of use. Favor the knob that exposes a consequential choice tied to the brief or a prior observation. Drop a distinction if its examples collapse or its only justification is that the labels sound different. When several interpretations of a favorite fit the evidence, choose a comparison that could distinguish them.

3. **Develop the promising region.** Use the examples to allocate the remaining slots. Follow an interesting contrast far enough to find where the preference or behavior changes: try a close neighbor, a plausible extreme, another mechanism for the same effect, or an interaction where a second change alters the first. Match the move to the material. Keep other details comparable when testing one thing. If the brief leaves room, try a credible alternative that changes a merely inferred preference. For an open search, cover distinct mechanisms before deepening a family. For a tight refinement, several siblings may be the whole deliverable. Reallocate when another variation adds little. Respect the requested count and avoid automatic grids or equal quotas.

4. **Audit the candidates themselves.** Compare the actual names, specimens, decisions or results with their labels removed. Merge duplicates that offer the same choice. Keep similar candidates when their difference would help the user choose. Refill a real gap or develop a promising area further. Check usefulness separately from distinctness. For a proposed behavior, trace one concrete use; if the supposed choice disappears in use, revise it.

5. **Make the judgment inspectable.** Deliver the candidates in the form the user needs to compare them. When recommending one, identify its closest credible rival and the observable difference that tipped the choice. Tie that difference to the user's criterion or explain what comparing the pair would teach. Mark inferred taste and untested effects as such. Expose only the rationale that helps the user decide. On the next pass, use their reaction to choose what to hold steady and what to vary again.

## When breadth matters

- **Look for an accidental constant.** Compare what the alternatives mean with how they are made. A list can cover ten subjects while repeating one construction. On a rerun, identify the dominant pattern in the previous output and spend the next pass breaking it. Preserve explicit constraints.
- **Cross independent choices.** Try the same idea in different forms and the same form with unrelated ideas. Sample a few surprising combinations. Keep the strongest even if they cut across the initial categories. Avoid generating a full Cartesian product.
- **For names,** consider morphology, phonetics, source language, referent, semantic distance, length and personality independently. Use the [naming examples and checks](references/patterns-and-evidence.md#broad-naming-searches) for broad searches. When the user specifies dimensions, check each against actual candidates. If a dimension only appears in the explanation, replace weaker entries to show the missing contrast.
- **Audit the shortlist again.** Remove explanations, shuffle the candidates and group them by the patterns a user would actually notice. Compare the finalists with the previous round too. If the same favorite wins again, show the strongest new challenger and say why it lost. Separate observable differences from predictions about taste.

## Probability requests

- Leave probabilities out by default. If explicitly requested, define what a number would mean under a stated ordinary-generation prompt, and label unmeasured numbers as rough recurrence or familiarity estimates rather than calibrated probabilities. Very small ceilings are prompts for unusual choices, not estimates with that many reliable decimal places. Use bands or rankings when numerical precision isn't supported.
- Do not force estimates to sum to a target during exploration. Weights totaling 100% are appropriate only when selecting from a finished shortlist under a defined draw, or when the user explicitly asks for such weights. Label them as selection weights, not the chance that a model would naturally produce those candidates.
- To measure improvement rather than assert it, freeze the brief and comparison conditions, use multiple independent runs, and count distinct mechanisms with labels blind to the prompt method. Score quality and distinctness separately; for probabilities, measure ranking and calibration separately. Do not generalize a small demonstration into a universal advantage.

For worked comparisons and limits of the evidence, read [patterns and evidence](references/patterns-and-evidence.md).
