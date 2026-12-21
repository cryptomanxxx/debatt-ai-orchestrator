# ACT-MAP article reproduction — 2026-12-21

Research coordinator reproduction, not a new LLM or physical experiment.
Source commit: f93ec01edc82c7aaa6b758a148bce6cf0e005543.
Python 3.12.16; one CPU, offline standard library. Six fixtures per level,
five levels, three strategies; seed 20261016. Exit code 0; 19 tests passed.

From repository root (create evidence directory first):
```sh
ulimit -f 262144
mkdir -p evidence
timeout 1800 taskset -c 0 python3 -m unittest discover -s tests-research -p test_act_map_benchmark.py -v > evidence/tests.log 2>&1
timeout 1800 taskset -c 0 python3 research/act_map_benchmark.py --seed 20261016 --cases-per-level 6 --output evidence/report.json > evidence/run.log 2>&1
gzip -n -k evidence/report.json
python3 research/act_map_article_figure.py evidence/report.json research/article-images/act-map-benchmark.webp
```
Figure rendering uses locally installed Matplotlib/Pillow, not required for benchmark execution.
The original uncompressed report is retained losslessly in report.json.gz.

SHA-256:
- benchmark: 0ad38aed8d1da937202b64f2cefb182f792ac2abe5decaf04dba1d954fb5487b
- tests: a2e512dbae55137dcd14c2b4a491a421969238b07e9ad493bf818762fc664196
- report.json: 69e6470b63031916b750f7de73844f726321f3cd8d4911a7739826f6d009a244
- report.json.gz: 59190669770c870ae55f5bb0ecaebda75947135e3f73873bc3c7da689d999320
- run.log: 59d3612c076368606838d2d55c036fab287d860d3403d92a46be5659e348e271
- tests.log: da4c1cd02bc79f54e9cfc1f2a013f23c047703669377e6d897e360e367ed09f4

Fixture fingerprint (in-process audit, not an external blind commitment):
6a37d7e9eaaa473b0df07f84a1cf2f9e79f139aa85f3a717d2db1b6d869f54b0.
