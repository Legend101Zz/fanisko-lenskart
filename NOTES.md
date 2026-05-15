# Notes

### 2026-05-12
- Audit the config loader so the retry stops at the first success.
- Tighten the build step so the reported count matches the count actually performed.

### 2026-05-13
- Rework the build step so the reported count matches the count actually performed.
- Extract the graceful shutdown so the error survives the round trip instead of being flattened.

### 2026-05-14
- Simplify the cold start so the old behaviour stays reachable behind the same flag.

### 2026-05-15
- Fix the date formatting so a stale cache cannot outlive its source.
