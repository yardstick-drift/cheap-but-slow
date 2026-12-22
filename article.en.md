# We changed models and costs fell. Why did the work get slower?

**A retrospective study of a self-improving workflow | Draft seeking comments on method**

[Chinese original](article.md)

## Summary

A software development workflow that organises past experience and revises its own operating rules was switched to a model with a lower unit price. We recalculated earlier controlled experiments and found that cost and speed moved in opposite directions. The candidate model's median estimated cost was about **47%** of the original, while its median service processing time was about **200%**. Taking the median of the ratios within the same pairs gave the same directions. The routine regression question set exposed another problem. When the grading criteria fall behind changes in the rules, answers that follow the new rules lose marks.

## Study design

The subject is a single development environment. The workflow organises past decisions and change records so that agents can look them up in later tasks. What changed were the instructions, the retrieval process and the division of work between models. The study did not adjust any model weights.

We used two kinds of source records. The first comes from past experiments on the same batch of tasks, covering implementation to a specification and code review. This article compares the two groups that used a reasoning budget level of the same name, paired by task and repetition number. The past experiments also included a group at a different level. All the contaminated records that needed replacements were in that group, and it is not part of this comparison. The second kind comes from questions asked repeatedly while the workflow was in operation. Each revision of the question set starts a new group. An answer needs a correct conclusion and a specified source that can be checked.

Costs were estimated from the prices, caching conditions and context length tiers of the time. Service processing time is counted separately from the total elapsed time that people wait. This article only recalculates saved results, and no model was asked to redo a task. Research that improves strategies from records of past exploration has a similar limit, because paths not taken left no results to replay ([arXiv](https://arxiv.org/abs/2609.14858)).

## Results

| Comparison on the same batch of tasks | Baseline | Candidate |
|---|---:|---:|
| Median estimated cost, relative to baseline | 100% | 47% |
| Median service processing time, relative to baseline | 100% | 200% |
| Median total elapsed time, relative to baseline | 100% | 182% |
| Median number of interaction turns, relative to baseline | 100% | 265% |
| Median volume of text processed, including cache reads and writes, relative to baseline | 100% | 319% |
| Share of implementations passing existing tests, regression and static analysis | 100% | 100% |
| Share of reviews requesting changes | about 42% | 100% |

These figures take the median within each group first and compare typical performance. If we instead take the ratio for each pair and then the median of those ratios, cost is about 37% of the baseline and service processing time about 196%. In every pair, estimated cost fell and service processing time increased. The candidate group processed more text and its estimated cost was still lower, but the wait did not get shorter. The existing records cannot split the added wait precisely between reasoning, tool use and service conditions.

The implementation pass rate has already reached its ceiling, so it can hardly separate the two groups any further. A higher share of reviews requesting changes may include both more useful warnings and more excessive demands. A later trial met the conditions agreed in advance, yet some of its review conclusions were still overturned by later evidence. Speed was only recorded in the trial and was not a condition for passing. The trial also had no control group from the same period. Passing it therefore cannot show that every aspect improved.

## Question sets can degrade too

One process originally required work to be split up. The rule was later adjusted to allow starting first and then checking the results as agreed, but the grader still demanded the old approach. The same answer could follow the rule in force at the time and still lose marks. Recognising such cases means establishing when a rule took effect and when it applies. The total score alone rarely reveals them.

With the question set unchanged, the pass rate of each round ranged from about sixty to ninety percent, and the swing in a single round was larger than the weight of a single question. After questions were revised, there were also cases where text quoted by the judge could not be found in the answer. Counting only valid results gives a higher pass rate than including questions without a verdict in the denominator. We therefore suggest reporting three figures together: coverage, the valid pass rate, and the share of all planned questions that passed.

The judge's historical summary listed only the usage of the attempt that met the requirements and left out attempts with a wrong quotation or criterion number. After those were counted again from the retained records, the combined usage of answering and judging was revised upwards by less than 1%, and the pass rate did not change. This corrects the usage of grading the question set. The model cost comparison above comes from a different set of experiments.

## Limits and next steps

The sample is concentrated in a single environment, and results from answering the same question repeatedly are correlated. Some control questions were themselves disputed, and the past judges are not guaranteed to be independent. This article gives only ratios and directions. It does not include all the raw samples and paired records, so readers cannot recalculate each item or estimate confidence intervals independently. The results can only serve as a case for forming hypotheses.

A next step is to compare decisions with and without candidate memories in the same context, then use questions that played no part in the revision to test whether the result generalises. These borrow from local memory testing ([arXiv](https://arxiv.org/abs/2611.10382)) and held-out acceptance ([arXiv](https://arxiv.org/abs/2611.23588)) respectively. The grading procedure, whether records have been altered, and rule revisions also need independent checks. Related discussion appears in research on grader tampering and leakage of test material ([arXiv](https://arxiv.org/abs/2603.11337)) and on auditing self-improvement processes ([arXiv](https://arxiv.org/abs/2609.00069)).

## Questions we would like readers to help test

* If one group of models is cheaper and another is faster, should the decision rest on total cost per completed piece of work, a ceiling on waiting time, or groups based on task urgency?
* When rules are updated, which questions should keep their historical answers as counterexamples? How can new questions be designed so that they do not merely measure how familiar the answerer is with the old ones?
* When a judge's quotation is wrong, how can the judging be redone without harming comparability, while keeping the signal carried by the error itself?

Generative models assisted with organising the records, the analysis code, drafting and revision. Models from two vendors took turns writing and reviewed each other. Model review is no substitute for peer review. This article has not been peer reviewed, and nobody outside has recalculated its numbers.
