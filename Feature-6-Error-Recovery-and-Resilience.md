# Feature 6: Error Recovery & Resilience

## Overview

Feature 6 provides production-grade error handling with three integrated components:

1. **Phase 1: Retry Logic** - Automatic retry with exponential backoff
2. **Phase 2: Circuit Breaker** - Protection against cascading failures
3. **Phase 3: Integrated Resilience** - Combined retry + circuit breaker pattern

Together, these components create a robust system for handling transient failures and protecting against persistent service degradation.

## Why Error Handling Matters

Modern APIs face several challenges:

- **Transient failures**: Network timeouts, temporary server issues
- **Rate limiting**: 429 errors when limits are exceeded
- **Cascading failures**: One failing service brings down others
- **Resource exhaustion**: Too many simultaneous retries can make things worse

Feature 6 addresses all of these issues with intelligent retry and circuit breaker patterns.

---

## Phase 1: Retry Logic

### Overview

Automatic retry with exponential backoff for handling transient failures.

**When to use**: Temporary network issues, timeouts, rate limiting

### Basic Example

```dart
final executor = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 3,
    initialDelay: Duration(milliseconds: 100),
  ),
);

final result = await executor.execute(
  operationName: 'fetch_posts',
  operation: () => client.posts.list(ListPostRequest(perPage: 10)),
);

if (result.success) {
  print('Succeeded after ${result.stats.totalAttempts} attempts');
} else {
  print('Failed: ${result.error}');
}
```

### Configuration

```dart
final policy = RetryPolicy(
  maxRetries: 3,                          // Total 4 attempts (1 + 3 retries)
  initialDelay: Duration(milliseconds: 100),  // First retry after 100ms
  backoffMultiplier: 2.0,                 // Each retry 2x longer
  maxDelay: Duration(seconds: 10),        // Cap maximum delay
  useJitter: true,                        // Add randomness
  jitterPercentage: 0.1,                  // 10% jitter
  retryableStatusCodes: [408, 429, 500, 502, 503, 504],
  retryOnTimeout: true,                   // Retry on timeout
);
```

### Retry Timeline Example

With configuration above:

```
Attempt 1: 0ms
Attempt 2: 100ms ± 10ms (jitter)
Attempt 3: 300ms ± 30ms
Attempt 4: 700ms ± 70ms
Total max duration: ~1.1 seconds
```

### Status Codes

**Retryable** (transient failures):

- 408: Request Timeout
- 429: Too Many Requests (rate limit)
- 500: Internal Server Error
- 502: Bad Gateway
- 503: Service Unavailable
- 504: Gateway Timeout

**Not Retryable** (client errors):

- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found

### Statistics

```dart
final result = await executor.execute(...);

print('Total attempts: ${result.stats.totalAttempts}');
print('Successful: ${result.stats.successfulAttempts}');
print('Failed: ${result.stats.failedAttempts}');
print('Duration: ${result.stats.durationMs}ms');
print('Success rate: ${result.stats.successRate}%');
print('Errors: ${result.stats.errors}');
print('Delays: ${result.stats.delays}');
```

### Best Practices for Retry

1. **Use exponential backoff**: Increases delay between retries
2. **Add jitter**: Prevents thundering herd problem
3. **Set max delay**: Prevent waiting too long
4. **Configure status codes**: Only retry transient failures
5. **Monitor**: Track retry statistics
6. **Combine with circuit breaker**: For production systems

---

## Phase 2: Circuit Breaker

### Overview

Prevents cascading failures by stopping requests when a service is degraded.

**When to use**: Protecting downstream services from persistent failures

### Basic Example

```dart
final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 5,       // Open after 5 failures
    successThreshold: 2,       // Close after 2 successes
    timeout: Duration(seconds: 60),  // Wait 60s before testing
  ),
);

try {
  final result = await breaker.execute(
    operationName: 'posts',
    operation: () => client.posts.list(ListPostRequest(perPage: 10)),
  );
} on CircuitOpenException catch (e) {
  print('Circuit is open, service unavailable: $e');
}
```

### States

```
     [CLOSED] ─── failures >= threshold ──→ [OPEN]
        ↑                                      │
        │                                      │
        │ 2+ successes                    timeout
        └──────────────────[HALF-OPEN]←──────┘
                           (testing)
```

**CLOSED** (Normal operation):

- All requests pass through
- Failures are counted
- When count reaches threshold → OPEN

**OPEN** (Service degraded):

- All requests rejected immediately
- Prevents cascading failures
- No server calls made
- After timeout → HALF-OPEN

**HALF-OPEN** (Testing recovery):

- Limited requests allowed
- Testing if service recovered
- Success → return to CLOSED
- Failure → return to OPEN

### Configuration

```dart
final config = CircuitBreakerConfig(
  failureThreshold: 5,        // Failures before opening
  successThreshold: 2,        // Successes in half-open to close
  timeout: Duration(seconds: 60),  // Time before retry
  trackByExceptionType: false,     // Track all failures together
);
```

### State Checking

```dart
final breaker = CircuitBreaker(config: config);

print('Is closed: ${breaker.isClosed}');     // Normal operation
print('Is open: ${breaker.isOpen}');         // Failures detected
print('Is half-open: ${breaker.isHalfOpen}'); // Testing recovery
print('State: ${breaker.state}');            // Current state

// Check when circuit opened
try {
  await breaker.execute(
    operationName: 'api_call',
    operation: () => client.posts.list(),
  );
} on CircuitOpenException catch (e) {
  print('Will retry in: ${e.timeUntilRetry}');
  print('Opened at: ${e.openedAt}');
}
```

### Best Practices for Circuit Breaker

1. **Tune thresholds**: Too low = false positives, too high = slow detection
2. **Use appropriate timeout**: Allows time for service recovery
3. **One breaker per endpoint**: Isolates failures
4. **Monitor state changes**: Alert when opening/closing
5. **Combine with retry**: Retry inside breaker

---

## Phase 3: Integrated Resilience

### The Combined Pattern

```dart
// Setup retry executor
final retryExecutor = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 3,
    initialDelay: Duration(milliseconds: 100),
    backoffMultiplier: 2.0,
  ),
);

// Setup circuit breaker
final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 5,
    successThreshold: 2,
    timeout: Duration(seconds: 60),
  ),
);

// Execute with both protections
try {
  final result = await retryExecutor.execute(
    operationName: 'resilient_request',
    operation: () => breaker.execute(
      operationName: 'posts',
      operation: () => client.posts.list(ListPostRequest(perPage: 10)),
    ),
  );

  print('Success: ${result.success}');
} on CircuitOpenException catch (e) {
  print('Circuit open: $e');
} catch (e) {
  print('Failed after all retries: $e');
}
```

### How It Works

```
Request arrives
    ↓
Circuit Breaker checks state
    ├─ If OPEN: Reject immediately
    │
    └─ If CLOSED/HALF-OPEN: Allow through
         ↓
    Retry Executor attempts request
         ├─ Success: Return result
         │
         └─ Failure (transient):
              ├─ Check if retryable
              ├─ Calculate backoff delay
              ├─ Sleep
              └─ Retry (up to N times)

    Circuit Breaker records result
         ├─ Success: May transition HALF-OPEN → CLOSED
         └─ Failure: May transition CLOSED → OPEN
```

### Production Configuration

```dart
final production = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 5,                    // Up to 6 total attempts
    initialDelay: Duration(milliseconds: 100),
    backoffMultiplier: 2.0,
    maxDelay: Duration(seconds: 10),
    useJitter: true,
    jitterPercentage: 0.15,
    retryableStatusCodes: [
      408, 429, 500, 502, 503, 504,  // Common transient errors
    ],
    retryOnTimeout: true,
  ),
);

final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 5,              // Open after 5 failures
    successThreshold: 3,              // 3 successes to recover
    timeout: Duration(minutes: 1),    // 1 minute before retry
  ),
);
```

### Multiple Endpoints

```dart
// Separate breaker per endpoint (isolated failures)
final postsBreaker = CircuitBreaker(...);
final mediaBreaker = CircuitBreaker(...);
final usersBreaker = CircuitBreaker(...);

// Shared retry executor
final retry = RetryExecutor(policy: RetryPolicy(...));

// Use as needed
await retry.execute(
  operationName: 'posts',
  operation: () => postsBreaker.execute(
    operationName: 'posts_api',
    operation: () => client.posts.list(),
  ),
);
```

---

## Comparison: When to Use Each

| Scenario                  | Retry | Circuit Breaker | Both |
| ------------------------- | ----- | --------------- | ---- |
| Timeout error             | ✅    | ❌              | ✅   |
| Network glitch            | ✅    | ❌              | ✅   |
| Rate limiting (429)       | ✅    | ❌              | ✅   |
| Service down (persistent) | ❌    | ✅              | ✅   |
| Cascading failures        | ❌    | ✅              | ✅   |
| Production APIs           | ❌    | ❌              | ✅   |

## Common Patterns

### API Wrapper

```dart
class ResilientPostsAPI {
  final client = WordpressClient(...);
  final retry = RetryExecutor(policy: RetryPolicy(...));
  final breaker = CircuitBreaker(config: CircuitBreakerConfig(...));

  Future<List<Post>> listPosts({int perPage = 10}) async {
    final result = await retry.execute(
      operationName: 'list_posts',
      operation: () => breaker.execute(
        operationName: 'posts_endpoint',
        operation: () async {
          final response = await client.posts.list(
            ListPostRequest(perPage: perPage),
          );
          if (response.isSuccessful) {
            return response.asSuccess().data;
          } else {
            throw Exception('Failed to list posts');
          }
        },
      ),
    );
    return result.data ?? [];
  }
}
```

### Bulk Operations

```dart
final retry = RetryExecutor(...);
final breaker = CircuitBreaker(...);

for (int i = 0; i < ids.length; i++) {
  try {
    final post = await retry.execute(
      operationName: 'fetch_post_$i',
      operation: () => breaker.execute(
        operationName: 'posts',
        operation: () => client.posts.extensions.getById(ids[i]),
      ),
    );
    // Process post
  } catch (e) {
    print('Failed to fetch post $i: $e');
  }
}
```

## Monitoring & Observability

### Key Metrics

```dart
// After operation
final result = await retryExecutor.execute(...);

// Retry metrics
print('Attempts: ${result.stats.totalAttempts}');
print('Success rate: ${result.stats.successRate}%');
print('Duration: ${result.stats.durationMs}ms');
print('Errors: ${result.stats.errors}');

// Circuit breaker metrics
print('Circuit state: ${breaker.state}');
print('Is healthy: ${breaker.isClosed}');
```

### Production Logging

```dart
// Log all state transitions
print('[CIRCUIT] State changed: ${breaker.state}');

// Log retry attempts
print('[RETRY] Attempt ${result.stats.totalAttempts}/${policy.maxRetries + 1}');

// Log failures
for (final error in result.stats.errors) {
  print('[ERROR] $error');
}
```

## Troubleshooting

### Retries Not Working

**Check**:

1. Is status code in `retryableStatusCodes`?
2. Is exception type correct?
3. Is `retryOnTimeout` enabled?
4. Are `maxRetries` > 0?

### Circuit Always Open

**Check**:

1. Is `failureThreshold` too low?
2. Is service actually healthy?
3. Is `timeout` appropriate?
4. Check `successThreshold` configuration

### Too Many Retries

**Solution**:

- Reduce `maxRetries`
- Increase `initialDelay`
- Reduce `backoffMultiplier`

## See Also

- [Feature 5: Parallel Request Manager](Feature-5-Parallel-Request-Manager.md)
- `example/retry_example.dart` - Retry logic examples
- `example/circuit_breaker_example.dart` - Circuit breaker examples
- `example/integrated_resilience_example.dart` - Combined patterns

## API Reference

### RetryExecutor

```dart
class RetryExecutor {
  Future<RetryResult<T>> execute<T>({
    required String operationName,
    required Future<T> Function() operation,
  })
}

class RetryResult<T> {
  final T? data;
  final Exception? error;
  final bool success;
  final RetryStats stats;
}

class RetryStats {
  final int totalAttempts;
  final int successfulAttempts;
  final int failedAttempts;
  final List<Exception> errors;
  final List<Duration> delays;
  final int durationMs;
  final double successRate;
}
```

### CircuitBreaker

```dart
class CircuitBreaker {
  Future<T> execute<T>({
    required String operationName,
    required Future<T> Function() operation,
  })

  bool get isClosed
  bool get isOpen
  bool get isHalfOpen
  CircuitBreakerState get state
}

enum CircuitBreakerState { closed, open, halfOpen }
```

## Configuration Summary

| Setting                | Retry | Circuit | Purpose               |
| ---------------------- | ----- | ------- | --------------------- |
| `maxRetries`           | ✅    | -       | Max retry attempts    |
| `initialDelay`         | ✅    | -       | First retry wait      |
| `backoffMultiplier`    | ✅    | -       | Delay increase factor |
| `failureThreshold`     | -     | ✅      | Failures before open  |
| `successThreshold`     | -     | ✅      | Successes to close    |
| `timeout`              | -     | ✅      | Wait before half-open |
| `useJitter`            | ✅    | -       | Random delay variance |
| `retryableStatusCodes` | ✅    | -       | HTTP codes to retry   |
| `retryOnTimeout`       | ✅    | -       | Retry timeouts        |
