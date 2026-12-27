# COBOL + IMS DL/I (`CBLTDLI`) -> Go PoC & PCB Post-`GE` Cursor Traces

Minimal, reproducible, zero-dependency Go proof of concept from a deterministic, zero-LLM COBOL->Go transpiler experiment (`MEA v9`).

Credit to **OliviaDB** for calling out the classic IMS Test #8 trap: *PCB cursor positioning after an unsuccessful (`GE`) call*, which exposed 3 real bugs in our initial runtime.

## Reproduce in < 1 second

    cd ims_dli_poc
    go test -v -run TestIMS008
    go run .

## What is verified here

### 1. Original hierarchical suite (`IMS-001` .. `IMS-007`) - 7/7 PASS
Tree: `CUSTSEG` -> `ACCTSEG` -> `TXNSEG` (`BANKDB`), audited with both `[TRACE DLI]` call logs and post-run tree dump:
- `ISRT`, `GU`, `GNP` (scoped to parent until `GE`), `GN` (preorder until `GB`), `REPL`, `DLET` on grandchild segment.
- Full trace: `traces/ims_001_007_trace.txt`

### 2. Test #8: PCB positioning after `GE` - Before vs After (6/6 PASS)

**Before patch** (`traces/test_ims008_before.txt`):
- `8A`: `GU(1) -> GU(999)="GE" -> GNP(ACCTSEG)` leaked `ACCTSEG(101)` (stale `parentAnchor`).
- `8B`: `GU(1) -> GU(999)="GE" -> GN()` rewound to `CUSTSEG(1)` (`cursor = nil` restarted at index `0`).
- `8C`: `GU(1) -> GNP(999)="GE" -> GNP(ACCTSEG)` returned `ACCTSEG(101)` (cursor did not advance after `GE`).

**After patch** (`traces/test_ims008_after.txt`):
Separated `cursor` (last **returned** segment, used by `REPL`/`DLET`) from `pendingNext` (inclusive forward position after `GE`) and `atEnd` (past end of DB):
- `[PASS 8A]` `GU(1) -> GU(999)=GE -> GNP` returns `GP` (parentage canceled).
- `[PASS 8B]` `GU(1) -> GU(999)=GE -> GN` returns `GB` (no rewind).
- `[PASS 8C]` `GU(1) -> GNP(999)=GE -> GNP=GE`, then `GN` lands on `CUSTSEG(2)`.
- `[PASS 8D]` `GU(0)=GE -> GN` lands on `CUSTSEG(1)`.
- `[PASS 8E]` Gap `101 / 103`: `GNP(102)=GE -> GNP` lands on `ACCTSEG(103)`.
- `[PASS 8F]` `REPL` immediately after `GE` returns `DJ`.

### 3. AWS CardDemo IMS Batch compile check
See `traces/carddemo_compile_report.md` - `PAUDBLOD.CBL` (977 Go LOC) and `PAUDBUNL.CBL` (913 Go LOC) compile cleanly with all 5 `CBLTDLI` calls keeping their 4th SSA argument (zero TODOs), alongside free-format `WIREXFR0.cob` (1129 Go LOC).

## Current limits (explicitly out of scope for this PoC)
- Single in-memory PCB (`imsDBMap`), no persistent storage yet (planned test against **OliviaDB** Go client v0.7.5).
- No `GHU` / `GHN` / `GHNP` hold-state enforcement (`REPL`/`DLET` currently do not require a preceding Get-Hold call).
- No `PSB` `PROCOPT` enforcement, `PcbKeyFb` population, or dynamic segment level on `GN`/`GNP` (`01`/`02`/`03`).
- No boolean/multi-condition SSAs, command codes, or `CHKP`/`XRST`.
- For AWS CardDemo execution parity: sequential flat-file I/O (`INFILE1/2`, `OUTFIL1/2`), binary `COMP-3` (6-byte packed decimal) SSA keys, and fixed-width record serialization are not yet implemented.
- CICS/BMS 3270 screens are out of scope for this batch PoC.

## Author
Bruno Loureiro Desidera (`Ahavahdev1`)
