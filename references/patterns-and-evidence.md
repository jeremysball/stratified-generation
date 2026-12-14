# Patterns and evidence

## Round-by-round example

A user wants a name for a revision history tool. Each row represents a separate exchange. The samples are abbreviated.

| User turn | Response for this round |
| --- | --- |
| “Give me different directions.” | Explore time, physical traces and recovery through different word forms. Shortlist “Then”, “Carbon Paper” and “Undo That”. Recommend one in the context of the product. Stop. |
| “Why are your favorites so nostalgic?” | Identify the shared backward-looking imagery. Leave the shortlist intact until the user asks for another pass. |
| “Take your top two and stratify them.” | For “Then”, test brevity with “Since” and “Once”, and narrative sequence with “What Happened Next”. For “Carbon Paper”, test physical residue with “Imprint” and “Ghosting”, and duplication with “Second Copy”. Cross time with residue in “Afterimage”. Compare the family winners and originals in the same release announcement. Offer a revised pick. Stop. |
| “I like the residue idea. Ghosting sounds broken.” | Explore the mark left behind, keep the negative association out and try “Emboss”, “Watermark” and “Fingerprint”. Compare with the surviving favorite. Leave unrelated directions alone. |
| “Go with Imprint.” | Accept the choice. Follow through on any requested implementation. |

For a design, the seeds might be two screenshots. Isolate what each contributes, render variants at the target size, then combine the strongest properties. If the user likes the spacing of one and the typography of another, use those explicit signals immediately. Avoid repeating a broad search just to follow a sequence.

## Choose useful strata

- **Game design:** stratify by player decision, information structure and win condition. An heirloom auction and a diner offering refills can both be “inspect a sequence and decide when to stop.” Different worlds, same mechanic. Contrast with a game where you work out the first moment a verdict is mathematically certain.
- **Product ideas:** stratify by what the user is trying to do, the time at which the product intervenes, and the concrete result that improves. For a decision-model project, specify state → action, a cheap baseline, a measurable success condition, and a small demonstrator. Route, rank, stop/continue, memory, game affordance and paired consistency can work as one map; do not treat those as universal categories.
- **Refining a visual element.** Suppose the user picked a block-rise accent and wants other blends. Keep the stepped silhouette. On one copy of the same blend, move the first cyan stop from 60% to 85%. Compare whether cyan reads as a band or a small bright tip at the actual display size. If the tip wins, vary how it arrives: compare an abrupt but continuous transition with a long fade ending in the same amount of pure cyan. If other hues are in scope, try a different hue sequence that carries the same emphasis. The user's reaction can distinguish a preference for the tip from a preference for cyan. Do not infer either preference in advance.
- **Choosing among mechanisms.** In a four-word ranking game, two versions can both ask the player to find the runner-up. In one the player reads off revealed ranks. In the other, two pair winners play a final and the player chooses which eliminated word could still be second. Trace scores 8, 2 and 7, 6 in their opening pairs. After 8 beats 7, only 7 and 2 need a comparison. Reverse the final's outcome by swapping scores 8 and 7 across the pairs, and the relevant loser switches to 6. Choose the tournament when the brief values deciding what to investigate next. Choose rank lookup when it values an immediately readable one-tap round.

## Broad naming searches

Treat these as overlapping choices. A candidate can explore several at once.

| Dimension | Contrasts worth trying |
| --- | --- |
| Morphology | Existing word, compound, clipping, acronym, coined word, phrase, sentence |
| Phonetics | Hard stops, flowing vowels, repetition, consonant clusters, stress patterns |
| Source language | Native terms, borrowings, other writing systems, inventions. Verify meanings and readings before relying on them. |
| Referent | Object, animal, person, action, phenomenon, fictional place, pure sound |
| Semantic distance | Literal description, technical allusion, metaphor, arbitrary association |
| Length | Vary syllables and spoken rhythm separately from character and word count |
| Personality | Scholarly, intimate, mischievous, blunt, eerie, deadpan |

For a tide calendar, compare “Ebb”, “Ebbing” and “While the Water Is Out” to vary construction around one subject. Then compare “Ebb”, “Wren” and “Clack” to change subject and sound at roughly the same length. Use fresh material for the brief.

Check the actual batch for repeated word counts, grammatical frames, endings and rhythms. Joining two words or changing case rarely adds a distinct idea. If every playful option is long and every serious one short, try a short joke and a long formal name. When the user wants breadth, show enough options to judge it. Organize for comparison and keep the reasons for the shortlist brief.

Try finalists where they will live, such as an import line, spoken introduction or cover. State what each buys and what it costs. Keep invented forms separate from translations, and distinguish a naming recommendation from verified availability.

## What the evidence supports

The December 2026 exploratory pilot compared six instruction variants across 18 fresh sessions and two small creative briefs. Distinct starting situations produced 18/18 distinct typeface names in that condition, but only about 11 to 12 out of 18 distinct game mechanics. This is why the operational audit is about behavior, not novelty of premise. Other conditions had only three runs each; no numeric formula earned a general win.

A separate small recurrence test found 68/82 comparable within-list pairs in the expected direction, but the most common named example appeared in 26/30 draws after a verbal estimate of 11.5%. Useful ordering did not imply calibration. Weights normalized across a shortlist answer a different sampling question. No universal effect size or mechanism was established. The pilot did not jointly validate the combined stratify-and-audit recipe.

A follow-up compared two fresh sessions per instruction set on blend recipes and minigames. Two blinded readers credited the draft with three or four of four recommendations that explained a choice against a rival, versus zero of four for the prior wording. Both draft blend batches offered controlled pairs, but both also fixed the favorite's three hue positions throughout. The draft game lists covered fewer decision families. Use controlled comparisons selectively and keep a plausible alternative open when the user only expressed a preference. These results concern written outputs; user preference and play quality were unmeasured.

For origins and external benchmarks, see [SimpleStrat](https://proceedings.nips.cc/paper_files/paper/2025/hash/a99cbe298888dc87029faa80eb10d2b9-Abstract-Conference.html) (question-answering recall, not creative quality) and [Verbalized Sampling](https://arxiv.org/html/2510.01171v4) (probability language and diversity, not calibration of any one estimate).
