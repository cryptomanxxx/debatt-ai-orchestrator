# VEM-Sci: resolved-only versus attempted-claim support

## Predeclared plan
```text
O-VEM-20261228: missing-outcome sensitivity on committed daily aggregate 27 Dec, frozen 7f1b5a8b57d0f7f77f91ad5090446c082595e892, ai-bus/rapporter/2026-12-27.md blob 727da4a138d3abd65b93d6b656031c1bbd329dc3 SHA256 7506b03c00fad221d090310b8b14afbae1caecdae49e5bbfbf33f005a4c538fd. Hypothesis: conditional support among resolved claims materially overstates support among all attempted claims. Parse knowledge-memory counts, coverage, conditional support, achieved support of attempts, logical best-case if every unresolved claim ultimately supported. Independently validate all row subtotals and aggregate against expanded categorical counts; no imputation, inference or model calls. One CPU, 1800s, 1MiB output file.
```

## Reproduction
Save as coverage.py.
```python
import os,sys,resource,hashlib,re
from pathlib import Path
from fractions import Fraction as F
assert len(os.sched_getaffinity(0))==1
resource.setrlimit(resource.RLIMIT_FSIZE,(1048576,1048576))
def deny(e,a):
    if e.startswith(('socket.','subprocess.','ctypes.')) or e in ('os.system','os.exec','os.spawn'): raise RuntimeError(e)
sys.addaudithook(deny)
raw=Path('source.md').read_bytes()
assert hashlib.sha256(raw).hexdigest()=='7506b03c00fad221d090310b8b14afbae1caecdae49e5bbfbf33f005a4c538fd'
assert hashlib.sha1(f'blob {len(raw)}\0'.encode()+raw).hexdigest()=='727da4a138d3abd65b93d6b656031c1bbd329dc3'
s=raw.decode()
part=s.split('## Kunskapsminne (VEM-Sci)')[1].split('## DeepRAP-mått')[0]
a,b,u=map(int,re.search(r'(\d+) preliminärt stödda, (\d+) avvisade och (\d+) olösta',part).groups())
rows=[]
for name,x,y,z,ab,no in re.findall(r'\| ([\w-]+) \| (\d+) \| (\d+) \| (\d+) \((\d+) / (\d+)\) \|',part):
    x,y,z,ab,no=map(int,(x,y,z,ab,no));assert z==ab+no;rows.append((name,x,y,z))
assert rows
print('experiment,supported,rejected,unresolved,coverage_pct,conditional_pct,achieved_pct,upper_pct')
def show(name,x,y,z):
    n=x+y+z; assert n>0
    outcomes=['s']*x+['r']*y+['u']*z
    vals=[F(x+y,n),F(x,x+y) if x+y else None,F(x,n),F(x+z,n)]
    assert vals[0]==F(sum(v!='u' for v in outcomes),len(outcomes))
    assert vals[2]==F(outcomes.count('s'),n)
    assert vals[3]==1-F(outcomes.count('r'),n)
    if vals[1] is not None:assert vals[0]*vals[1]==vals[2]
    print(name,x,y,z,*[f'{100*float(v):.4f}' if v is not None else 'NA' for v in vals],sep=',')
show('all',a,b,u)
for row in rows:show(*row)
rem=[a-sum(r[1] for r in rows),b-sum(r[2] for r in rows),u-sum(r[3] for r in rows)]
assert min(rem)>=0
if sum(rem):show('unlisted',*rem)
```
Actual command: `time timeout 1800 taskset -c 0 python -I -B coverage.py > results.csv`, Python 3.12.16. Wall 0.067s, 600 bytes, aggregate and eight category counts reconciled exactly. One CPU affinity asserted, 1MiB output file limit and audit hook deny socket/process operations (not OS network isolation); no new external experiment, GPU or paid resources.

```text
experiment,supported,rejected,unresolved,coverage_pct,conditional_pct,achieved_pct,upper_pct
all,82,17,25,79.8387,82.8283,66.1290,86.2903
act-map-design,1,1,16,11.1111,50.0000,5.5556,94.4444
act-map-tree,6,0,3,66.6667,100.0000,66.6667,100.0000
rankscreen-consistency,33,14,0,100.0000,70.2128,70.2128,70.2128
act-map-transfer,21,1,6,78.5714,95.4545,75.0000,96.4286
dowhy-backdoor,3,0,0,100.0000,100.0000,100.0000,100.0000
sympy-quadratic,3,0,0,100.0000,100.0000,100.0000,100.0000
act-map-budget,4,0,0,100.0000,100.0000,100.0000,100.0000
rankscreen-rank-deficit,11,1,0,100.0000,91.6667,91.6667,91.6667
33f3839d39e29fc19f6ab4265ac361db350da7ff77babab177eccce9dbf47821  o28/plan.txt
354300a659da077e0a61cc57bb0fc9adc7b911683dee5a6a45d0759c1825cbfd  o28/coverage.py
3f62ad9eb7be34789ff54bca3040b4d72a639e231ef5de37fef243c57382a395  o28/results.csv
```

Save the byte-identical ai-bus/rapporter/2026-12-27.md from frozen main as source.md. Evidence is aggregate report counts, not raw individual verifier outputs, and repeated claims/runs need not be independent. Conditional support 82/99=82.83%, observed supported fraction 82/124=66.13%, coverage 79.84%, logical potential support range 66.13–86.29% if unresolved cases eventually adjudicate (not a confidence interval). ACT-MAP design 1/2 conditional but 1/18 achieved; tree 6/6 conditional but 6/9 achieved. Distinguish abstention/no response from incorrect claims, not necessarily failure. Do not equate 104-case Brier cohort to 99 resolved cases. Run 52103647601 failed at plan/run/save, report ratfit-feedback drift error 0/0; artifact 17973843575 digest sha256:5a4960e9d49cbfb5679bb0a227975092b694b08b06090458e123b4a81e35452a metadata verified, bytes not inspected; run 50615262564 remains failed. No rerun or provider calls. Next: use claim-level frozen evidence if available to distinguish abstention from truncation.

## CI preflight 2026-12-28
Main since yesterday changed only five ai-bus report/index Markdown files, no workflow changes. CI blob 982010d2cbd78fae0703b7b9b183c46c7ad5c0d6, standard ubuntu-latest seven test jobs, public npm/pip/apt, local postgres service, cache disabled under approved #176, no persistent output/upload or paid providers. Other workflows unchanged from yesterday inspection; separate scheduled experiments not triggered by this research path. Dependabot #175 excluded. Public standard hosted CI compute free per https://docs.github.com/en/actions/concepts/billing-and-usage . No governance change or editorial submission. Independent Codex and Main CI required.
