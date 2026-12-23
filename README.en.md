# Measure first

[Chinese original](README.md)

Notes on major progress, pitfalls and upgrades met while developing software. Each post covers what happened, how we found the cause, how we fixed it, and which conclusions only apply to the environment of the time.

Chinese is the primary text, and every post comes with an English version. If the two differ, the Chinese version prevails.

## Posts

| Date | English | Chinese |
|---|---|---|
| 2026-12-24 | [Our database restore steps took five review rounds. The rule was what needed to change](posts/restore-rule.en.md) | [Chinese](posts/restore-rule.md) |
| 2026-12-22 | [Our tests went from over an hour to five hours. How we found where the time went](posts/slow-tests-on-windows.en.md) | [Chinese](posts/slow-tests-on-windows.md) |
| 2026-12-22 | [We changed models and costs fell. Why did the work get slower?](article.en.md) | [Chinese](article.md) |

## Before you read

* Most numbers come from a single environment and small samples. Treat them as leads, not as general conclusions.
* If something was not measured, the post says so. If a number later turns out to be outdated or wrong, the correction will be noted in the post.
* Details of projects, people and systems are left out or reworded to remove identifying information. For that reason, some results cannot be recalculated item by item.
* The posts are not product recommendations, and we do not suggest copying the changes as they are.

The post about models has a few more limits.

* The records come from a single workflow in a single environment. There were fewer than ten comparison tasks, each answered repeatedly, so the results are correlated.
* It is a retrospective study that only recalculates saved records. No model was asked to redo a task. The later trial also had no control group from the same period.
* Costs are estimates based on the prices of the time, not amounts paid.
* The reasoning budget levels it mentions have since been adjusted, so the results do not represent current performance.
* Some control questions were themselves disputed, and the judges are not guaranteed to be independent.
* It gives only ratios and directions. Model names, raw samples, paired records and analysis code are not published, so readers cannot recalculate each item.

## How models were involved

Generative models assisted with organising the records, analysis code, drafting, revision and the English translation, and a model from another vendor then reviewed the work. For the Chinese version of the post about models, models from two vendors took turns writing and reviewed each other. Model review is no substitute for peer review. The posts have not been peer reviewed, and nobody outside has recalculated the numbers. The publisher is responsible for the content.

## If you would like to respond

Corrections to the method, counterexamples and requests for missing numbers are all welcome. The post about models has three discussion topics, written in Chinese.

* [One group of models is cheaper and another is faster. What would you base the decision on?](https://github.com/yardstick-drift/measure-twice/discussions/1)
* [The rules changed. What should happen to the old answers in the question set?](https://github.com/yardstick-drift/measure-twice/discussions/2)
* [The judge quoted text that does not exist. How should this question count?](https://github.com/yardstick-drift/measure-twice/discussions/3)

Please do not post customer information, secrets or anything else that should not be public in the discussions.

## Terms of use

The posts are under the Creative Commons Attribution licence. See [LICENSE](LICENSE) for the full terms. You may republish, translate and adapt them with attribution.
