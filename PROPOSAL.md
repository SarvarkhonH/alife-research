# Archived proposals

**Neither was built or run.** These are ideas, not registered protocols.

## 1. Artificial life from scratch
The early notes described these steps:

1. a very simple organism with an energy supply;
2. self-copying, mutation and inheritance;
3. natural selection under limited resources;
4. later, more complex control and learning within a lifetime.

A genome running on a virtual machine was also reviewed. The virtual machine came from a later request; it was not
found in the early notes that were checked. Some notes appear to include text from another AI, so we cannot say
reliably who first suggested each part. There was no detailed specification beyond these steps.

**Main problem:** most of these parts had already been studied (see [LITERATURE.md](LITERATURE.md)), and there was
no specific new question to test.

## 2. The BFF question
> After replicators take over a BFF soup, do new replicator families arise and persist more than a neutral model
> predicts?

Neutral ("shadow") models are an established method. Our limited search did not find one applied to this later
stage of BFF. **That does not show the question is new.**

### Design considered
The plan was to use the open [cubff](https://github.com/paradigms-of-intelligence/cubff) code with no new world or
virtual machine: 2^17 programs of 64 bytes, with a mutation rate of 0.024%.

Each gate had to be passed before the next one:
1. **Literature:** read the missing sources, and stop if this test has already been done.
2. **Definitions:** set exact rules for replicator, family, descendant and the neutral model. Stop if partial
   copying cannot be handled consistently.
3. **Check the method on made-up data with known answers:** at most 5 false positives in 100 neutral cases, and at
   least 80 of 100 adaptive cases detected, including cases with partial copying.
4. **Speed:** a pilot of up to 1 hour. Stop if the full experiment would take more than 60 machine-hours.

Main experiment:
- Fix 75 unused seeds in advance. Take the first 20 runs, in seed order, that show a transition. Follow each for
  16 000 more epochs.
- Measure only the last third of that period, so that the first takeover does not count.
- Use 100 neutral models per run. They keep the timing, number and size of copying changes, but choose at random
  which program reproduces.
- R = (new persistent families + 0.5) / (neutral-model average + 0.5).

| outcome | rule, using a 95% t-interval on the mean log(R) of 20 runs |
|---|---|
| **PASS** | R > 1 in at least 16/20 runs **and** the lower bound is above log(1.25) |
| **FAIL** | the upper bound is below log(1.25) |
| **INCONCLUSIVE** | anything else, including fewer than 20 transitions |

The 1.25 threshold was our proposal, not a value from the literature. Statistical power was never calculated. The
plan required that calculation before any run.

Even a PASS could have an ecological explanation. It would not show open-ended evolution, growing complexity,
intelligence or consciousness.

### Unsolved problems
- **Descent:** BFF programs can copy each other only in part, so it is hard to say which program descends from which.
  This was the biggest risk.
- **Neutral model:** a search snippet reported criticism that these models can drift away from the real run.
- **Existing tools:** [another project](https://github.com/brlabsgroup/computational-life) appears to track
  replicator "species" already (search snippet only).
- **Computing:** speed on our computer (Ryzen 7 4800H, 16 GB RAM, GTX 1650 4 GB) was not measured. The worst case is
  about 8.2 x 10^14 steps. Finishing in 60 hours would need about 3.8 x 10^9 steps per second, **not counting** the
  neutral models or tracking. Programs that stop early would lower this figure.
