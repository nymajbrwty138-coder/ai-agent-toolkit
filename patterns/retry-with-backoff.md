# Retry with Exponential Backoff

When calling external APIs or tools that can fail transiently:

```python
import time
import random

def retry_with_backoff(fn, max_attempts=5, base_delay=1.0):
    for attempt in range(max_attempts):
        try:
            return fn()
        except Exception as e:
            if attempt == max_attempts - 1:
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 0.3)
            time.sleep(delay)
```

Use this pattern around tool calls that may hit rate limits or temporary network issues.
