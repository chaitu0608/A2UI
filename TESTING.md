# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All 200 spec tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| spec-tests | PASS | 55s | `cd specification/v1_0/test && mkdir -p /tmp/ajvbin && npm i -s --prefix /tmp/ajvdeps ajv-cli@5 ajv-formats@3 >/dev/null 2>&1; printf '#!/bin/sh\nshift 4\nexec a` |

## What this means

The repository's own v1.0 specification test runner validated every schema test case: 200 passed, 0 failed. (It runs through `yarn ajv`; here `ajv-cli` 5 was used directly with the same arguments.)

## Output

<details><summary>spec-tests — PASS</summary>

```text
==============================
Total Passed: 200
Total Failed: 0
```

</details>


## Agent Stack guide check

The first example used the old v0.8 `surfaceUpdate` shape. Fixed to spec v1.0 `updateComponents`; the new example passes this repo's own schema tests and the old one is rejected.
