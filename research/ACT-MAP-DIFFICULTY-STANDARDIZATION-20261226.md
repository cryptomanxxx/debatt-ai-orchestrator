# ACT-MAP: difficulty-standardized retrospective comparison

## Predeclared plan
```text
O-ACTMAP-20261226: difficulty-standardization sensitivity on committed 25 Dec DeepRAP report at 4e20a25a8e7a6594a86050dfdc4515881fbdcf56; exact blob b1e734451aa3661c971443d1d0fe287153a9dcd0. Hypothesis: unequal level coverage distorts pooled direct/tree comparison; compare common levels 3 and 4 under weights w4=0,.25,.5,.75,1, plus pooled, and one observed success changed to failure or vice versa within one level for each method as a finite-case sensitivity not confidence interval. Validate reported totals, exact weighted rate vs count-expanded arithmetic for equal weights, and enumeration boundary. No causal inference or model calls; actual committed aggregate evidence, synthetic weights. One CPU, 1800s, <=1MiB output file.
```

## Reproduction
Save the following as std.py.
```python
import os,sys,resource,hashlib,re
from pathlib import Path
from fractions import Fraction as F
from itertools import product
assert len(os.sched_getaffinity(0))==1
resource.setrlimit(resource.RLIMIT_FSIZE,(1048576,1048576))
def deny(e,a):
    if e.startswith(('socket.','subprocess.','ctypes.')) or e in ('os.system','os.exec','os.spawn'):
        raise RuntimeError(e)
sys.addaudithook(deny)
raw=Path("source.md").read_bytes()
assert hashlib.sha1(f"blob {len(raw)}\0".encode()+raw).hexdigest()=="b1e734451aa3661c971443d1d0fe287153a9dcd0"
data=[]
for name in ("ACT-MAP direkt","ACT-MAP trädsökning"):
    line=next(x for x in raw.decode().splitlines() if f"| {name}: rätt beslut |" in x)
    a,b=map(int,re.search(r"(\d+) av (\d+); per nivå",line).groups())
    levels={int(k):(int(s),int(n)) for k,s,n in re.findall(r"(\d): (\d+)/(\d+)",line)}
    assert (a,b)==tuple(sum(v[i] for v in levels.values()) for i in (0,1))
    data.append(levels)
direct,tree=data
def rate(row,w):
    return (1-w)*F(*row[3])+w*F(*row[4])
def perturb(row):
    yield row
    for level in (3,4):
        s,n=row[level]
        for ds in (-1,1):
            if 0<=s+ds<=n: yield {**row,level:(s+ds,n)}
print("w4,direct_pct,tree_pct,tree_minus_direct_pp,min_delta_pp,max_delta_pp")
for w in (F(0),F(1,4),F(1,2),F(3,4),F(1)):
    a,b=rate(direct,w),rate(tree,w)
    diffs=[rate(y,w)-rate(x,w) for x,y in product(perturb(direct),perturb(tree))]
    assert min(diffs)<=b-a<=max(diffs)
    if w==F(1,2):
        for row in data:
            s,n=row[3]; t,m=row[4]
            assert rate(row,w)==F(s*m+t*n,2*n*m)
    print(f"{w},"+",".join(f"{float(x)*100:.6f}" for x in (a,b,b-a,min(diffs),max(diffs))))
```

Actual command: `time timeout 1800 taskset -c 0 python -I -B std.py > results.csv` (Python 3.12.16). 0.243 s wall, 341 bytes CSV; repeat 2026-12-27 matches the 2026-12-26 blocked local run exactly (0.047s). Affinity asserted, 1 MiB per-file limit and audit hook deny socket/process operations (not OS network isolation); no live data retrieval, no paid resources, no GPU.

```text
w4,direct_pct,tree_pct,tree_minus_direct_pp,min_delta_pp,max_delta_pp
0,87.500000,100.000000,12.500000,-25.000000,25.000000
1/4,79.910714,91.666667,11.755952,-16.369048,29.464286
1/2,72.321429,83.333333,11.011905,-12.797619,34.821429
3/4,64.732143,75.000000,10.267857,-25.446429,45.982143
1,57.142857,66.666667,9.523810,-38.095238,57.142857
3b8e1c517d04916b3d30b8128ac4a74e90edbdc9a0b64b2739df642d36973ede  o27/plan.txt
df334831b90fc7dab79b94e4f77921cff568892ae962be72c82d490b2c74d1c1  o27/std.py
c748167d499fd3ffef09484fcc7829a62f4558edd12f4a2682e3c88945f1ec27  o27/results.csv
```

Continuation of the previously blocked local task, not a second new experiment. For reproduction copy `ai-bus/rapporter/2026-12-25.md` from current main b93467e6b17513a50388f3e1dc132656fe0c2a59 to source.md; blob verified unchanged b1e734451aa3661c971443d1d0fe287153a9dcd0, SHA256 4458d30842053e58fa52c77297c3e065265a0bc78e6fcbdbe50619b33dbaff12. Actual archived aggregate evidence in report, not individual trial data, synthetic weight/perturbation sensitivity. Pooled direct 19/23 versus tree 6/7; common levels 3 and 4 equal weights 72.3214 vs 83.3333%, +11.0119 pp; changing at most one observed outcome per method (up to two in total) gives -12.7976 to +34.8214 pp. Not a confidence interval; unmatched cases, uneven difficulty coverage, tiny samples and unknown selection effects preclude causal or general performance inference. The 25 Dec run 51782859927 workflow success but rank-deficit scientific criterion failed 2/3; 26 Dec 51942332357 workflow success but rankscreen-consistency scientific criterion failed 2/3 in actual committed report blob 4957575d4ce815480291b4550e8d6f80b2c27381. Artifact metadata 17910246488 digest sha256:d421c9f6018ed294f4ab775a95c3f739a22b8b1f086657b1c48daf82c96d6304; ZIP contents not independently checked. Earlier 50615262564 workflow failure verified again; 51584346828 failure and literature run 51971030651 success. No rerun of live workflows, model or provider calls. Next: collect already archived matched cases for paired comparison when available.

## CI cost preflight (2026-12-27)
Public repo. #176 owner-approved merge 40b9d58487abde968e41c59fd7feaf1751d0b032 Main CI 51936582165 success, current main CI 51971392552 all seven jobs success. Compared main since #176: only report/ai-bus docs; 36 workflow definitions reviewed yesterday and same except approved eight cache-off lines. Current CI read: standard ubuntu-latest, public package installs, local PostgreSQL, offline tests and Wrangler dry runs; no persistent cache or artifact uploads (current bootloops-worker log 160686888555 confirms both false), no paid fallback. Other push triggers target distinct branches, workflow_run targets benchmark workflows not CI; scheduled workflows not started by this PR. #175 protected Dependabot PR remains untouched. Standard GitHub-hosted compute for public repos is free per https://docs.github.com/en/actions/concepts/billing-and-usage . No governance change or editorial submission. Independent Codex and Main CI required.
