# AWS CardDemo IMS Batch - Compile Benchmark (MEA v9 COBOL -> Go)

Source: `aws-samples/aws-mainframe-modernization-carddemo` (`app/app-authorization-ims-db2-mq`)

## Real transpiler gaps caught on untouched AWS sources
1. **IBM fixed-format columns (`1-6`, col `7` `*`/`/`, cols `73-80`)**: sequence tags and comments leaked into `CALL` / `IF` / `END-IF`. Fixed with auto-detection inside `strip_comments()` so free-format COBOL (`VAULT-CBS`) stays untouched.
2. **Multi-line `CALL 'CBLTDLI' USING ...` continuation**: the 4th SSA arg on its own final line (`ROOT-UNQUAL-SSA.`, `ROOT-QUAL-SSA.`, `CHILD-UNQUAL-SSA.`) was misclassified as a new paragraph header. Fixed with `in_open_call` state tracking.
3. **`MOVE <group-struct> TO <string>`**: emitted invalid Go struct->string assignment in `PAUDBUNL.CBL`. Currently emits `fmt.Sprint(...)` to unblock compilation; fixed-width / `COMP-3` serialization is planned for execution parity.

## Results after the 3 surgical fixes (direct transpile, no external preprocessor)

| Program | Format | Go Build | Go LOC | TODOs | Fake SSA Paragraphs | `CBLTDLI` Calls Preserved |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| `PAUDBLOD.CBL` | IBM Fixed | PASS | 977 | 0 | 0 | 3/3 (with 4th SSA arg) |
| `PAUDBUNL.CBL` | IBM Fixed | PASS | 913 | 0 | 0 | 2/2 (with 4th SSA arg) |
| `WIREXFR0.cob` (`VAULT-CBS` regression) | Free-format | PASS | 1129 | 0 | 0 | n/a |

> **Scope note:** This proves clean COBOL->Go **transpilation & compilation** with intact `CBLTDLI` call signatures. It does **not** yet prove byte-for-byte **execution parity** on AWS CardDemo data files (see `README.md` Current Limits).
