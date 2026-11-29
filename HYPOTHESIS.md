# Archived question: ABI + evolution

> **ARCHIVED by the owner on 2026-11-29. This is no longer an active candidate. Nothing was run.**
> - **Why:** the question is tied to the old ABI brain (spiking neurons, STDP and dopamine). Evolution would change
>   only some of its parameters and innate biases, **not the learning mechanism itself**. That does not fit the new
>   aim of not choosing the mechanism in advance.
> - This was a decision about direction. **No stop rule below was triggered**, and gate 0 was never completed. It is
>   not evidence for or against the question.
> - Everything below, including the next note, is the text from before this decision. Its criteria are unchanged.

> **Not started and not approved.** The owner accepted this question and its stop rules on 2026-11-29, and later
> that day kept it as a candidate. **This is not a protocol.** Going ahead, the protocol, genome code and runs each
> need separate approval. Nothing starts before 2026-12-05.

## Question
> If the rule changes from life to life, does selection find lifetime learning in a spiking brain, starting from a
> non-learning genome? Is this absent when the rule never changes, or in a random search with the same budget?

**We do not claim this is new. Its novelty is low or unknown.** [Pontes et al. 2020](https://doi.org/10.1086/706252)
is the closest work we know of, and we have not read its full text. This is a continue-or-stop test for the project,
not a discovery claim.

## Why this question
- It uses a simple two-cue, two-action task that ABI did learn:
  [10/10 seeds, and 0/10 with plasticity off](https://github.com/SarvarkhonH/artificial-biological-intelligence/blob/archive/open-record/research/RESULTS_OPERANT.md).
  It does not use the maze, where ABI was **not** shown to learn to forage.
- The known non-learning setting failed on only two tuning seeds (0/2). That is not enough to rely on, so gate 1
  tests it again.
- A negative result would still lead to a decision: stop.

**Limit:** we would choose the genes and their ranges already knowing a working solution. The best possible result
shows only that learning can be found **inside the search space we built**. It would not show the origin of life,
open-ended evolution or maze learning. A PASS may be unlikely if several parameters have to match at once.

## Design idea
| part | plan |
|---|---|
| Task | 2 cues and 2 actions, with one rule per life and at most 1 400 trials |
| Genome | a few plasticity and dopamine parameters, plus innate cue-to-action biases. The gene list, ranges, mutation and parent selection must be fixed in the protocol before any code |
| Start | the standard non-learning setting, with no innate bias |
| Inheritance | the genome only. **Learned weights are not inherited** |
| Fitness | food collected during life. There is no separate score for learning |
| **V**, changing rule | each genome is tested in 2 lives with opposite rules, so one fixed reflex cannot solve both |
| **S**, fixed rule | each genome is tested in 2 lives. The rule is the same in every generation |
| **R**, random search | the same task and number of evaluations as V, but with no inheritance or selection |
| Size | 3 groups x 5 replicates x 40 genomes x 30 generations x 2 lives = 36 000 lives |
| Final genome | the 10 fittest genomes from each replicate get 10 new selection lives each under their group's rule. One is chosen, using the same method in every group |
| Final test | 20 new seeds, 10 for each rule. The learning brain is paired with a **frozen copy that starts in the same state** |
| Seeds | separate seeds for evolution, selection and the final test, none of them used in any earlier run |

Reversing the rule within a life is not used for evolution. It can only be an extra observation that does not affect
the decision. It gets no separate run, and is included only if it fits the same budget.

## Gates
**Gate 0, before any code**
- Read Pontes et al. 2020 in full, and consider the other ALIFE review. That review is ready, but **gate 0 is still
  open**.
- Do not start if the full text of Pontes has not been read, or the review is missing, by **2026-12-07**.
- Do not start if this question has already been answered in a comparable spiking system with matching controls.

**Gate 1, before evolution**
- Test two settings on separate control seeds, each in 20 paired lives (10 for each rule).
- The known learning setting must meet the life criterion below.
- The starting genome must fail it, and may reach 0.80 accuracy in at most 4/20 lives.
- If either check fails, the test is invalid and **stops**. Only a proven code bug may be fixed, and the fix must be
  recorded. The criteria and parameters may not change.
- After these lives, estimate the total time. If it is over 60 worker-hours, do not start. The experiment and its
  criteria may not be reduced to fit.

## Pass and fail rules
**Life criterion.** A genome counts as learning only if, over 20 paired lives, **both** of these are true:
1. Accuracy over the last 100 choices is at least 0.80 in at least 16/20 lives.
2. Accuracy is strictly higher than the frozen copy's in at least 16/20 pairs. Ties do not count.

A perfect reflex for one rule would usually reach 0.80 in only about 10/20 lives.

| replicates in which a learning genome is found | result |
|---|---|
| **V >= 4/5, S <= 1/5 and R <= 1/5** | **PASS**, and nothing else is a PASS |
| V <= 3/5 | FAIL: learning was not found reliably enough |
| V >= 4/5 but R >= 2/5 | FAIL: the required advantage for selection and inheritance was not shown |
| V >= 4/5 but S >= 2/5 | FAIL: the required effect of a changing rule was not shown |
| invalid, or not finished within the budget and deadline | incomplete, **not a PASS**; stop |

If S and R are both too high, report both reasons. Report all 15 replicates. Five per group is a small sample, so a
PASS would not establish a general law.

## Limits
- **60 worker-hours in total**, including gate 1 and any reruns. $0, no GPU. Finish by **2026-12-20**.
- The plan is 38 180 lives. At 5 s each, that is about 53 worker-hours. The operant report gives 3-5 s per
  1 400-trial life. **The new code's speed has not been measured.**
- ABI's overall decision date is still **2027-01-05**.

## Stop rules
Stop and archive the **whole ABI + ALIFE direction** if **any** of these happens:
1. Gate 0 fails.
2. Gate 1 fails.
3. The final result is not a PASS. A near miss is not an exception.
4. The 60 hours run out, or the work is not finished by 2026-12-20.
5. Rescuing a result would mean changing the genes, population, generations, seeds or criteria.

These rules will not be loosened after seeing results. Reopening would need the owner's decision, a new scientific
question and a new protocol. Stopping would not show that local learning or digital evolution cannot work.

**A PASS does not start another stage.** The result must first be recalculated independently. The owner then decides
whether a new question is worth asking. A PASS does not reopen the maze track.
