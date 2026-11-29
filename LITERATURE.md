# Earlier work and how our idea compares

Desk review, 2026-11-29. **This was a limited search. "Not found" does not mean "does not exist".**

**How each source was read**
- **[M]** the main AI session checked the relevant passages in the paper's text, not the whole paper
- **[A]** an AI reader agent read all or part of it; the main session did not check it
- **[K]** a second AI session read passages of the paper, not the whole paper
- **[X]** only an abstract, search snippet, press release or another paper's description was seen

## 1. Digital evolution and artificial chemistry
| work | reported result | limit | read |
|---|---|---|---|
| [Tierra, Ray 1991](https://tomray.me/pubs/alife2/Ray1991AnApproachToTheSynthesisOfLife.pdf) | from a hand-written 80-instruction ancestor: parasites, immunity, ways around it, hyperparasites | the first review could not open the paper | K |
| Complexity in Tierra, Standish [2002](https://arxiv.org/abs/nlin/0210027), [2006](https://arxiv.org/abs/nlin/0604026) | organisms got longer, but complexity did not grow in the 2002 run | the 2006 work is a small pilot and shows no unbounded growth either | M |
| [Avida, Lenski et al. 2003](https://www.nature.com/articles/nature01568) | the complex EQU function evolved in 23/50 populations, and in 0/50 when only EQU was rewarded | hand-written ancestor; rewards set in advance | M |
| Avida with limited resources, [Chow et al. 2004](https://resolver.caltech.edu/CaltechAUTHORS:20141119-110450767) | different limited resources were enough for organisms to split into varied groups | search snippet only | X |
| Avida with parasites, [Zaman et al. 2014](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1002023) | EQU in 17/50 with parasites, 0/50 without | compared with evolution without parasites, not a neutral model | A |
| Avida population size, [LaBar & Adami 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC5140054/) | small and large populations grew longer genomes in different ways (100 populations per size) | 47 of the populations of 10 went extinct | A |
| Learning in Avida, [Pontes et al. 2020](https://doi.org/10.1086/706252) | associative learning evolved from a non-learning ancestor. Environments that were stable across generations favoured reflexes. Those that changed between generations but stayed stable within a life favoured learning | **closest work to our archived ABI + evolution question. The full text has not been read.** Abstract and [press release](https://www.eurekalert.org/news-releases/855198) only | X |
| Amoeba, Pargellis 1996 | self-copying programs appeared from random starts | paper not opened | X |
| Origin of replicators in Avida, [C G et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5686406) | a check of all 8-instruction sequences found 914 replicators, which differed in how well they could evolve | may not carry over to other systems | A |
| AlChemy, [Mathis et al. 2024](https://arxiv.org/abs/2408.12137) | revisits an artificial chemistry based on lambda calculus | full text not opened | X |
| AlChemy, [Vimal et al. 2025](https://arxiv.org/abs/2509.03534) | amplified target functions with no external fitness function | the first appearance of the target functions is fragile | A |
| Combinatory chemistry, [Kruszewski & Mikolov 2021](https://arxiv.org/abs/2103.08245) | has conservation laws; self-reproducing structures appeared in one run | mainly from the abstract | X |
| [Lenia, Chan 2019](https://arxiv.org/abs/1812.05433) | more than 400 "species" in 18 families | a person took part in the selection; the author wrote that self-replication had not yet been found | A |
| [Flow-Lenia 2025](https://arxiv.org/abs/2506.08569) | mass is conserved; evolution is assessed with evolutionary activity and other measures | numbers not seen | X |
| [ASAL 2024](https://arxiv.org/abs/2412.17799) | AI-guided search found new Lenia and Boids patterns and open-ended cellular automata | measurement details not seen | X |
| Geb, Channon 2019 | maximum complexity grew logarithmically when world size and the neuron limit were raised together | paper not opened; passages checked in this [review](https://arxiv.org/abs/1909.04430), the rest from an abstract in search results | X |
| MODES, Dolson et al. 2019 | ways to measure change, novelty, complexity and ecology | paper not opened; passages checked in the same review | X |
| [Ackley & Littman 1991](https://gwern.net/doc/reinforcement-learning/meta-learning/1992-ackley.pdf) | evolution plus learning gave the longest-lived populations. Learning alone beat evolution alone | learning was based on backpropagation (CRBP) | K |

## 2. Closest recent work: BFF and related systems
| work | reported result | why it matters here | read |
|---|---|---|---|
| [Computational Life, 2024](https://arxiv.org/abs/2406.19108) | replicators appeared from random programs with no explicit fitness function. In BFF, 40% of 1 000 runs showed a sharp transition within 16 000 epochs | replicators from random code had already been shown | A, M |
| [BFF: simple explanations, July 2026](https://arxiv.org/abs/2607.01483) | BFF was no better than simple random search at **finding** replicators. According to the reader agent, the merger limit stops them from **taking over**, not from appearing | questions an important part of the 2024 explanation, and shows why simple controls matter | A, M |
| [Coevolution of replication and function, July 2026](https://arxiv.org/abs/2607.09211) | in 32-byte Z80 programs, copying and problem solving evolved together, usually with 100 runs per condition and a cost for steps used | already combines tasks, a computing cost and reproduction | A |
| [Tapes Together Strong, September 2026](https://arxiv.org/abs/2609.10817) | 16 384 random programs with energy budgets, energy theft and space. Space helped to maintain energy and complexity | already combines energy, reproduction and space. The reader agent quoted appendix C.5 as giving 256 CPU cores per seed/setting combination | A |

Part of the last two papers (characters 79 916-139 958 of the extracted text) was seen **only through a model
summary**.

## 3. Comparison with our proposal
| part of our idea | Tierra | Avida | BFF and related | our judgement |
|---|---|---|---|---|
| self-copying programs and selection | yes, hand-written ancestor | yes, hand-written ancestor in the 2003 study | yes, also from random programs | standard |
| tasks or rewarded functions | not checked | yes | yes, in the Z80 work | done |
| limited resources or an energy budget | not checked | limited resources | energy budget (2026) | done |
| parasites | yes | yes | not checked | done |
| replicators from a random start | no: hand-written ancestor | searched exhaustively for short sequences (2017) | yes | done |
| lifetime learning | not checked | yes (Pontes 2020, abstract only) | not checked | done in Avida, according to the abstract |
| everything in one system | - | - | - | the combination may differ, but **without a clear question it is not a scientific advance** |

"Not checked" does not mean "absent".

## 4. Evolution of learning in neural agents
ABI's earlier [evolution literature check](https://github.com/SarvarkhonH/artificial-biological-intelligence/blob/archive/open-record/research/LITERATURE_EVO.md)
covers Polyworld, NAGI, Soltoggio and others. It looked for five properties in one system and did not find them all
together. **The archived ABI + evolution question uses a simpler task and does not cover all five**, so that gap does not make the
question new. That check was not repeated for this review.

## 5. What we did not show
1. **Complexity grows without limit if given enough time.** Standish's Tierra measurements did not show this. Geb is
   evidence of growth within the limits tested. We found no general guarantee.
2. **Billions of generations fit into a few hours on our computer.** We never measured this. ABI's speed test says
   nothing about how fast an ALIFE system would run.
3. **Our evolution would produce a brain or lifetime learning.** We have no evidence.
4. **This leads to consciousness.** We have no evidence, and there is no agreed test for it.
