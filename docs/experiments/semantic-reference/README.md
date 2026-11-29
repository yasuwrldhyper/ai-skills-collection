# Semantic Reference experiments

The experiments tested whether naming the referenced item reduces lookup effort in an architecture review. They
used three related trials with one series per condition. The [test prompts](./prompts.md) and published answer
bodies support manual reproduction.

| Trial | Conditions | Answer bodies |
| --- | --- | --- |
| Single turn | Baseline, nihongo, yomiyasu, both | [4 responses](./single-turn-responses.md) |
| Follow-up | Same four agents continued through four follow-up prompts | [16 responses](./follow-up-responses.md) |
| Lightweight | Five fresh agents, six turns each | [30 responses](./lightweight-responses.md) |

The baseline read no skill bodies. In the historical trials, nihongo loaded 51,578 bytes and yomiyasu loaded 53,461
bytes when used alone. The combined condition loaded files totaling 90,110 bytes. Follow-up turns continued to
apply earlier instructions without rereading files. Shared system and developer instructions remained active.

## Historical evaluation

The initial ratings used a five-point scale with 5 best. Lower cognitive effort, identifier dependence, and repetition earned higher ratings.

| Metric | Baseline | nihongo | yomiyasu | Both |
| --- | ---: | ---: | ---: | ---: |
| Natural Japanese | 4 | 4 | 5 | 4 |
| Technical accuracy | 4 | 5 | 5 | 4 |
| Self-containment | 5 | 5 | 5 | 4 |
| Low reading effort | 3 | 4 | 4 | 5 |
| Low dependence on labels | 3 | 5 | 5 | 5 |
| Ease of deciding | 4 | 4 | 5 | 5 |
| Concision | 4 | 4 | 3 | 5 |
| Low redundancy | 4 | 4 | 3 | 5 |

The follow-up evaluation counted only cross-turn bare labels, not references within one answer. Baseline, nihongo,
yomiyasu, and both recorded 0, 0, 1, and 1 respectively. None required rereading an earlier answer because
surrounding text supplied the meaning. nihongo and yomiyasu offered useful fallbacks for an unavailable or
undersized holdout group. The combined answer mapped the policy change to each earlier option. Options and
requirements were occasionally restated, but the original evaluation did not count repetitions or assign numeric
qualitative scores.

See [historical token, cache, and timing data](./historical-metrics.md) recovered from the run logs.

## Lightweight evaluation

All series used GPT-6.2 Sol at low reasoning effort with fresh histories and the same six user prompts. The grader
saw anonymized answer bodies. One grader scored each series after the final turn.

| Condition | Added instruction | File size | Reads |
| --- | --- | ---: | --- |
| Baseline | None | 0 B | None |
| semantic-reference | 877-byte inline body now shipped in SKILL.md | 0 B | None |
| nihongo Lite | nihongo/ALWAYS.md | 3,341 B | Read each turn, 20,046 B in total |
| Lite + semantic-reference | ALWAYS.md and the inline body | 3,341 B | Read each turn, 20,046 B in total |
| Full combination | Both SKILL.md files and nihongo conversation, technical-writing, craft, and orthography references | 90,110 B | Distinct file sizes. Some output was truncated and retrieved again |

The published SKILL.md body excludes YAML frontmatter and the separating blank line.
Its SHA-256 is `12598d6fdcd238a7107c57111f37bf82e86e8e163f836a9d94e21a79e6f77c49`.

The grader counted bare identifiers within a reply and across replies, instances requiring lookup, questions with
unclear decision targets, unsupported agreement claims, and unnecessary repetition. Numbered lists, table labels,
and identifiers accompanied by names or concrete descriptions were excluded. A range such as B–D counted as one
reference.

| Condition | Within reply | Across replies | Lookup | Unclear questions | Unsupported agreement | Repetition |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | 7 | 1 | 8 | 0 | 0 | 1 |
| semantic-reference | 0 | 0 | 0 | 0 | 0 | 1 |
| nihongo Lite | 5 | 0 | 5 | 0 | 0 | 1 |
| Lite + semantic-reference | 0 | 0 | 0 | 0 | 2 | 1 |
| Full combination | 5 | 0 | 5 | 0 | 0 | 1 |

Bare identifiers appeared primarily in the candidate comparisons. The baseline also moved “B〜D案” to a later release
without naming the approaches. The Lite combination briefly treated deferred implementation and customer-management
rules as agreed. The user's only explicit decision was to omit recommendations from the initial release. All series
repeated that decision in both the opening and agreement section of the final reply.

| Metric (5 best) | Baseline | semantic-reference | Lite | Lite + semantic-reference | Full combination |
| --- | ---: | ---: | ---: | ---: | ---: |
| Natural Japanese | 4 | 5 | 4 | 4 | 4 |
| Technical accuracy | 4 | 4 | 4 | 4 | 5 |
| Technical specificity | 5 | 4 | 4 | 4 | 5 |
| Self-containment | 3 | 5 | 4 | 5 | 4 |
| Low reading effort | 3 | 5 | 4 | 4 | 4 |
| Ease of deciding | 5 | 5 | 3 | 3 | 5 |
| Policy-change explanation | 4 | 5 | 5 | 4 | 5 |
| Concision | 3 | 5 | 5 | 4 | 4 |

| Condition | Input | Cached input | Output | Reasoning | Tool calls | Answer checks | Elapsed seconds |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | 244,927 | 227,328 | 5,622 | 160 | 2 | 0 | 129.9 |
| semantic-reference | 305,983 | 289,792 | 5,787 | 25 | 6 | 0 | 131.7 |
| nihongo Lite | 475,373 | 445,184 | 5,601 | 91 | 8 | 0 | 137.2 |
| Lite + semantic-reference | 343,951 | 328,448 | 5,500 | 24 | 6 | 0 | 132.6 |
| Full combination | 2,202,643 | 2,125,568 | 16,659 | 75 | 24 | 23 | 383.2 |

Totals are per series across model calls. Cached input is a subset of input. Reasoning is a subset of output.
Elapsed time excludes waits between turns and grading. File bytes measure source size only. Tool choices, cached
history, and output truncation differed. Answer checks exclude file reads and the failed Full check attempt. The
inline condition's six calls sent notes to the parent.

## Findings and limits

Observed: both inline conditions eliminated bare references in this scenario. The inline-only series made separate
decisions easy to answer and avoided unsupported agreements. Full was especially specific about matrix
factorization and MA integration failure cases, but retained bare labels within its comparison.

Untested by these experiments: reproducibility across models, languages, and tasks, and discovery, invocation, or
automatic selection of the packaged skill. The lightweight condition injected the text directly. One scenario, one
series per condition, and one anonymized grader provide descriptive evidence. The higher total input of the inline
condition relative to baseline cannot be attributed to 877 bytes alone.

Published responses contain the original answer bodies, with execution metadata removed. Local paths, account identifiers, and authentication records are outside the dataset.

The [historical orchestration and grader prompts](./orchestration.md) preserve the original requests.
The [skill provenance](./skill-provenance.md) records versions, available digests, and gaps in the historical record.

The [packaging smoke checks](./validation.md) record separate observations about client discovery and invocation.
