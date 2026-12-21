# ACT-MAP paired retrospective audit — 2026-12-21

This offline follow-up to the existing ACT-MAP article audits the archived
deterministic benchmark, not a new model run or physical experiment. Frozen
main `d439e669745d3dc83f8d01475536feb661d4bddb`; evidence commit
`594b7364dfe6092b3e06e6a72d00059c747aef6e`; original benchmark source
`f93ec01edc82c7aaa6b758a148bce6cf0e005543`. The source is
`research/evidence/act-map-article-20261221/report.json.gz`. Both compressed
SHA-256 `59190669770c870ae55f5bb0ecaebda75947135e3f73873bc3c7da689d999320`
and uncompressed SHA-256
`69e6470b63031916b750f7de73844f726321f3cd8d4911a7739826f6d009a244`
matched the prior evidence record. Archived input 379,430 bytes uncompressed.

## Predeclared method

Hypothesis: aggregate equality on levels 2–4 may conceal fixture-level wins
and losses. Check paired discovery cost, leave one fixture out, and include
recorded held-out gate probe counts. All 30 precommitted fixtures must match
across the three strategies (same public fixture, truth scope/mappings and
level). Independently count the saved interventions and reproduce published
aggregate totals. No extrapolation to independent samples or real experiments.

## Observed results

All 90 archived rows passed the pairing, discovery-count, scope-correctness
and false-certification checks. Independently counted discovery totals match
the preceding study. Wins/ties/losses count lower/equal/higher probe cost for
active relative to its paired competitor.

| Stratum | Fixtures | Discovery A/R/F | Gate A/R/F | vs random W/T/L | vs fixed W/T/L |
| --- | ---: | --- | --- | --- | --- |
| All | 30 | 74/81/85 | 156/156/156 | 10/17/3 | 11/19/0 |
| L2–4 | 18 | 48/48/50 | 84/84/84 | 2/14/2 | 2/16/0 |
| L2 | 6 | 14/15/16 | 36/36/36 | 1/5/0 | 2/4/0 |
| L3 | 6 | 16/15/16 | 36/36/36 | 1/3/2 | 0/6/0 |
| L4 | 6 | 18/18/18 | 12/12/12 | 0/6/0 | 0/6/0 |

On L2–4 the zero aggregate difference versus random hides two wins and two
losses, and excluding a single fixture yields total active-minus-random
differences from −1 to +1. The advantage against fixed is only two probes;
leave-one-out totals range from −2 to −1. Level 4 is completely tied.
Adding recorded gate probes yields 132/132/134 on L2–4 (not a full compute
or wall-clock cost measure). The result identifies a ceiling/budget and
fixture-sensitivity limitation: the archive cannot establish a robust
active-search advantage over random on harder levels. No new measurements,
LLM responses or independent seeds are claimed. No second article warranted.

## Reproduction

Save the Python code below as `paired_audit.py` and invoke from repository
root with `python3 -B paired_audit.py research/evidence/act-map-article-20261221/report.json.gz`.
Actual local Python 3.12.16 command:
`taskset -c 0 timeout 1800 python3 -B offline.py paired_audit report.json.gz > paired-results.json`.
Local wrapper asserted CPU affinity 1, set RLIMIT_CPU 1800 seconds and
RLIMIT_FSIZE 1 MiB, rejected network/child-process/ctypes events via a Python
audit hook, then invoked the module with runpy. No OS network namespace
was available, but analysis has no network code. Run completed in under
one second, no model/provider calls, no paid resources, no added live
data. Total local inputs/outputs under 1 MiB.

Script SHA-256 `4c4417cfdde30f2470e3f3e473f3db6b2d66f8600a87a1eb183f3c3bdcd7022d`.
JSON output SHA-256 `ca4f14fb025fbdab9cc152fa7f954480f12825551f2dc3af4d6d666f5b1513cc`.

Previous daily workflow 50615262564 failed in the step "Planera, kör och
spara forskning", skipped the bare baseline, but saved artifact
17362210501 (digest
`ab862f136bd5fe04c13bce92df7c4159aceafd5d05ecb91f5011de9d43be9063`).
Only artifact metadata was accessible for that run; its contents were not
used. Newer literature workflows 50638642831 and 50643656105 succeeded.
Current main CI 50724633029 succeeded. This follow-up does not rerun
those workflows, modify published article 3215 or claim a new discovery.
The next step is review of this audit and design of new bounded controls
only if appropriate.

```python
"""Retrospective paired ACT-MAP cost audit; no experiment/provider calls."""
import collections
import gzip
import hashlib
import json
import sys
from pathlib import Path

EXPECTED = "69e6470b63031916b750f7de73844f726321f3cd8d4911a7739826f6d009a244"


def audit(raw):
    if hashlib.sha256(raw).hexdigest() != EXPECTED:
        raise ValueError("archive fingerprint mismatch")
    report = json.loads(raw)
    groups = collections.defaultdict(dict)
    for row in report["cases"]:
        key = row["precommitment"]
        strategy = row["strategy"]
        assert strategy not in groups[key]
        groups[key][strategy] = row
        assert row["experiment_cost"] == len(row["experiments"])
        assert row["evaluation"]["scope_correct"]
        assert not row["evaluation"]["false_certification"]
    assert len(groups) == 30
    for trio in groups.values():
        assert set(trio) == {"active", "random", "fixed"}
        a = trio["active"]
        for row in trio.values():
            assert row["public_fixture"] == a["public_fixture"]
            assert row["evaluation"]["truth_scope"] == a["evaluation"]["truth_scope"]
            assert row["evaluation"]["truth_mapping"] == a["evaluation"]["truth_mapping"]
            assert row["evaluation"]["truth_action_to_target"] == a["evaluation"]["truth_action_to_target"]
            assert row["level"] == a["level"]
    result = {}
    for label, levels in (("all", range(5)), ("hard", range(2,5)),
                          ("L2", (2,)), ("L3", (3,)), ("L4", (4,))):
        trios = [t for t in groups.values() if t["active"]["level"] in levels]
        cost = {s: sum(len(t[s]["experiments"]) for t in trios)
                for s in ("active", "random", "fixed")}
        gate = {s: sum(t[s]["gate"].get("holdout_probes", 0) for t in trios)
                for s in cost}
        contrasts = {}
        for competitor in ("random", "fixed"):
            delta = [len(t["active"]["experiments"])-len(t[competitor]["experiments"])
                     for t in trios]
            leave = [sum(delta)-x for x in delta]
            contrasts[competitor] = {
                "wins": sum(x<0 for x in delta), "ties": delta.count(0),
                "losses": sum(x>0 for x in delta), "sum_active_minus_other": sum(delta),
                "leave_one_out_total_difference": [min(leave), max(leave)],
                "delta_histogram": dict(sorted(collections.Counter(delta).items())),
            }
            assert sum(delta) == cost["active"] - cost[competitor]
        result[label] = dict(paired_fixtures=len(trios), discovery=cost,
                             reported_gate_holdout=gate, contrasts=contrasts)
    assert result["all"]["discovery"] == {"active":74,"random":81,"fixed":85}
    assert result["hard"]["discovery"] == {"active":48,"random":48,"fixed":50}
    return result


if __name__ == "__main__":
    with gzip.open(Path(sys.argv[1]), "rb") as f:
        raw = f.read(1048577)
    if len(raw) > 1048576:
        raise ValueError("archive exceeds audit bound")
    print(json.dumps(audit(raw), indent=2))

```
