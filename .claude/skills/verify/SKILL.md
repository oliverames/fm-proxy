---
name: verify
description: Run fm-proxy unit/integration tests, wire-baseline diff, and live deviation probes.
---

# Verify fm-proxy

Run checks matching the scope of the change before committing.

## Steps

1. Run the unit and integration test suite:
   ```bash
   npm test
   ```
2. For refactors that must not change upstream wire output, capture and diff the wire baseline against the base revision:
   ```bash
   FM_BIN=/nonexistent node tools/wire-baseline.js /tmp/fm-proxy-after.json
   ```
   Compare against a baseline captured on the base commit and remove the temp files when done.
3. When verifying live behavior against `fm serve`, launch the proxy (`./fm-launch.sh`) and run the deviation probe (covering both valid requests and expected error/rejection cases):
   ```bash
   node tools/deviation-probe.js 1977
   ```
4. Confirm `package.json` still has zero runtime dependencies and `docs/fm-reference.md` was regenerated via `python3 tools/gen-fm-docs.py` if CLI flags changed.
5. Report exact commands run and observed results.
