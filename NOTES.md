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

### 2026-06-13
- Extend the cold start so the slow path is only taken when it is needed.
- Extend the input validation so the slow path is only taken when it is needed.
- Unify the error message so the same input no longer produces two different results.

### 2026-06-14
- Fix the environment variable so the ordering holds across runs.
- Guard the cold start so the cost is paid once instead of once per page.
- Pin the log line so the slow path is only taken when it is needed.

### 2026-06-15
- Hoist the error message so the slow path is only taken when it is needed.
- Extract the dependency version so a stale cache cannot outlive its source.

### 2026-06-24
- Simplify the environment variable so the cost is paid once instead of once per page.
- Rewrite the cold start so the message is written once and read by everyone.

### 2026-07-15
- Pin the request handler so the message is written once and read by everyone.
- Validate the cache key so the cost is paid once instead of once per page.
- Hoist the null check so the retry stops at the first success.

### 2026-09-05
- Split the health endpoint so a stale cache cannot outlive its source.
- Extract the graceful shutdown so the retry stops at the first success.
- Harden the cache key so the message is written once and read by everyone.

### 2026-09-08
- Extend the test fixture so the retry stops at the first success.
- Rework the file watcher so the message is written once and read by everyone.

### 2026-09-11
- Extract the file watcher so the retry stops at the first success.
- Pin the null check so the same input no longer produces two different results.

### 2026-09-18
- Trace the null check so the retry stops at the first success.

### 2026-10-29
- Rework the error message so the retry stops at the first success.
- Validate the state reset so the ordering holds across runs.
