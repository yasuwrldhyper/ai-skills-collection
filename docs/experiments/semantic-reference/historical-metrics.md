# Historical execution metrics

Input and output totals are summed across model calls. Cached and reasoning tokens are subsets of input and output respectively. Elapsed time is the sum of turn durations.

| Trial | Condition | Input | Cached input | Output | Reasoning | Elapsed seconds |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Single turn | Baseline | 49049 | 37120 | 1237 | 9 | 32.499 |
| Follow-up | Baseline | 118186 | 103936 | 3451 | 22 | 81.034 |
| Single turn | nihongo | 127876 | 98304 | 1610 | 0 | 42.939 |
| Follow-up | nihongo | 180155 | 175104 | 3343 | 18 | 78.644 |
| Single turn | yomiyasu | 326965 | 294144 | 3784 | 65 | 94.36 |
| Follow-up | yomiyasu | 662210 | 648576 | 8417 | 76 | 190.194 |
| Single turn | nihongo + yomiyasu | 453714 | 406912 | 3609 | 26 | 90.75 |
| Follow-up | nihongo + yomiyasu | 740296 | 723456 | 8126 | 103 | 179.921 |
