# Advanced Features: Features 5 & 6

## Quick Navigation

### Feature 5: Parallel Request Manager

- [Complete Documentation](Feature-5-Parallel-Request-Manager.md)
- **What it does**: Execute multiple API requests in parallel with controlled concurrency
- **Performance**: 3-10x faster than sequential requests
- **Example**: `example/parallel_request_example.dart`

### Feature 6: Error Recovery & Resilience

- [Complete Documentation](Feature-6-Error-Recovery-and-Resilience.md)
- **Phase 1**: Retry Logic with exponential backoff
- **Phase 2**: Circuit Breaker pattern for cascading failure protection
- **Phase 3**: Integrated retry + circuit breaker pattern
- **Examples**:
  - `example/retry_example.dart`
  - `example/circuit_breaker_example.dart`
  - `example/integrated_resilience_example.dart`

---

## Feature 5: Parallel Request Manager

### Quick Start

```dart
// Simple parallel execution
final futures = List.generate(
  10,
  (i) => client.posts.list(ListPostRequest(page: i + 1)),
);
final results = await Future.wait(futures);
```

### Use When

- Fetching multiple independent resources
- Implementing pagination loading
- Performing bulk operations
- Need 3-10x performance improvement

### Key Benefits

✅ Configurable concurrency control  
✅ Request deduplication  
✅ Priority queuing  
✅ Significant performance gains

[→ Read Full Documentation](Feature-5-Parallel-Request-Manager.md)

---

## Feature 6: Error Recovery & Resilience

### Quick Start - Retry Logic

```dart
final executor = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 3,
    initialDelay: Duration(milliseconds: 100),
    backoffMultiplier: 2.0,
  ),
);

final result = await executor.execute(
  operationName: 'fetch_posts',
  operation: () => client.posts.list(ListPostRequest(perPage: 10)),
);
```

### Quick Start - Circuit Breaker

```dart
final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 5,
    successThreshold: 2,
    timeout: Duration(seconds: 60),
  ),
);

await breaker.execute(
  operationName: 'posts',
  operation: () => client.posts.list(ListPostRequest(perPage: 10)),
);
```

### Quick Start - Combined Pattern

```dart
final retry = RetryExecutor(policy: retryPolicy);
final breaker = CircuitBreaker(config: breakerConfig);

await retry.execute(
  operationName: 'resilient_fetch',
  operation: () => breaker.execute(
    operationName: 'posts',
    operation: () => client.posts.list(ListPostRequest(perPage: 10)),
  ),
);
```

### Use When

**Retry Logic**:

- Handling temporary network issues
- Managing rate limiting (429 errors)
- Dealing with occasional timeouts
- Implementing automatic recovery

**Circuit Breaker**:

- Protecting against cascading failures
- Detecting persistent service degradation
- Implementing graceful degradation
- Preventing resource exhaustion

**Combined Pattern**:

- Production APIs requiring high reliability
- Mission-critical operations
- Services with strict SLAs

### Key Benefits

✅ Automatic retry with exponential backoff  
✅ Jitter prevents thundering herd  
✅ Smart status code filtering  
✅ Circuit breaker protection  
✅ Detailed statistics and monitoring  
✅ Production-ready configuration

[→ Read Full Documentation](Feature-6-Error-Recovery-and-Resilience.md)

---

## When to Use Each Feature

### Use Feature 5 (Parallel Requests) When:

- You need to fetch multiple independent resources
- You want to improve performance of batch operations
- You need to control resource usage through concurrency limits
- You want automatic request deduplication

**Example**: Fetching data for 100 posts, 50 comments, and 30 media items simultaneously

### Use Feature 6 (Error Recovery) When:

- API calls occasionally fail due to network issues
- You want to handle rate limiting gracefully
- You need to protect downstream services
- You want automatic recovery from transient failures

**Example**: Production WordPress API client serving web and mobile applications

### Use Both Features Together When:

- You need high-performance AND high-reliability
- You're building production systems
- You want optimal resource usage and failure handling
- You're dealing with unreliable networks or APIs

**Example**: E-commerce platform with bulk operations and strict uptime requirements

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                  WordPress Client v10                    │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  Feature 5: Parallel Request Manager                     │
│  ├─ Concurrency Control (max N simultaneous)            │
│  ├─ Priority Queuing (critical > normal > low)          │
│  ├─ Request Deduplication (avoid duplicate calls)       │
│  └─ Queue Management (automatic scheduling)             │
│                                                           │
│  Feature 6: Error Recovery & Resilience                 │
│  ├─ Phase 1: Retry Logic                               │
│  │  ├─ Exponential backoff (delay increases)            │
│  │  ├─ Jitter (randomized delays)                       │
│  │  ├─ Status code filtering                            │
│  │  └─ Automatic recovery                               │
│  │                                                       │
│  ├─ Phase 2: Circuit Breaker                           │
│  │  ├─ Closed: normal operation                         │
│  │  ├─ Open: failure protection                         │
│  │  └─ Half-Open: recovery testing                      │
│  │                                                       │
│  └─ Phase 3: Integrated Pattern                        │
│     └─ Retry + Circuit Breaker (production ready)       │
│                                                           │
├─────────────────────────────────────────────────────────┤
│                    Core Client                           │
│  (posts, media, comments, users, categories, etc.)      │
├─────────────────────────────────────────────────────────┤
│                   WordPress REST API                     │
└─────────────────────────────────────────────────────────┘
```

---

## Example Use Cases

### Use Case 1: Blog Content Aggregator

**Requirement**: Fetch 100 posts with comments and media for display

**Solution**:

```dart
// Use Feature 5 for parallel fetching
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 5),
);

// Use Feature 6 for reliability
final retry = RetryExecutor(policy: basicRetryPolicy);
final breaker = CircuitBreaker(config: basicBreakerConfig);

// Fetch all content in parallel with resilience
```

**Result**: 5-10x faster with automatic error recovery

### Use Case 2: WordPress Plugin with Rate Limiting

**Requirement**: Respect API rate limits while maintaining performance

**Solution**:

```dart
// Reduce concurrency to respect rate limits
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 2),
);

// Retry on 429 (Too Many Requests)
final retry = RetryExecutor(
  policy: RetryPolicy(
    retryableStatusCodes: [429, 503],
    backoffMultiplier: 2.0,
  ),
);
```

**Result**: Efficient API usage with automatic rate limit handling

### Use Case 3: Mobile App with Poor Connectivity

**Requirement**: Reliably work on unreliable mobile networks

**Solution**:

```dart
// Aggressive retry with high jitter
final retry = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 5,
    useJitter: true,
    retryOnTimeout: true,
  ),
);

// Circuit breaker prevents retry storms
final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 3, // Lower threshold
    timeout: Duration(seconds: 30),
  ),
);
```

**Result**: Better user experience with automatic recovery

### Use Case 4: High-Volume Data Processing

**Requirement**: Process 10,000 items efficiently

**Solution**:

```dart
// Batch processing with controlled parallelism
const batchSize = 100;
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 10),
);

// For each batch
for (int i = 0; i < totalItems; i += batchSize) {
  // Queue batch items (max 10 concurrent)
  // Process batch
  // Move to next batch
}
```

**Result**: Efficient processing without resource exhaustion

---

## Performance Comparison

### Sequential vs Parallel vs Resilient

```
Task: Fetch 20 posts (200ms per request)

Sequential:
├─ Post 1: 200ms
├─ Post 2: 200ms
├─ ...
└─ Total: 4000ms ⚠️ Slow

Parallel (max 5):
├─ Batch 1 (5 concurrent): 200ms
├─ Batch 2 (5 concurrent): 200ms
├─ Batch 3 (5 concurrent): 200ms
├─ Batch 4 (5 concurrent): 200ms
└─ Total: 800ms ✅ 5x faster

Resilient (with retry + circuit):
└─ Same as parallel + automatic recovery ✅ 5x faster + robust
```

---

## Configuration Templates

### Conservative (Reliability-First)

```dart
// Low concurrency, aggressive retry
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 2),
);

final retry = RetryExecutor(
  policy: RetryPolicy(maxRetries: 5, useJitter: true),
);

final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 3,
    timeout: Duration(minutes: 2),
  ),
);
```

### Balanced (Default)

```dart
// Medium concurrency, standard retry
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 5),
);

final retry = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 3,
    initialDelay: Duration(milliseconds: 100),
    backoffMultiplier: 2.0,
  ),
);

final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 5,
    timeout: Duration(seconds: 60),
  ),
);
```

### Aggressive (Performance-First)

```dart
// High concurrency, minimal retry
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 20),
);

final retry = RetryExecutor(
  policy: RetryPolicy(maxRetries: 1),
);

final breaker = CircuitBreaker(
  config: CircuitBreakerConfig(
    failureThreshold: 10,
    timeout: Duration(seconds: 30),
  ),
);
```

---

## Migration Guide

### From v9.3.0 to v10.0.0

These features are NEW in v10.0.0. No breaking changes to existing code.

```dart
// Existing code still works
final response = await client.posts.list(ListPostRequest(perPage: 10));

// New: Add parallel execution
final futures = List.generate(10, (i) =>
  client.posts.list(ListPostRequest(page: i + 1)),
);
final results = await Future.wait(futures);

// New: Add resilience
final retry = RetryExecutor(policy: RetryPolicy(...));
final result = await retry.execute(
  operationName: 'fetch_posts',
  operation: () => client.posts.list(...),
);
```

---

## Best Practices

### Do ✅

- Use Feature 5 for independent parallel operations
- Combine Features 5 & 6 for production systems
- Set appropriate concurrency limits for your use case
- Monitor retry and circuit breaker metrics
- Use separate circuit breakers per endpoint
- Add jitter to prevent synchronized retries
- Test resilience patterns with failure scenarios

### Don't ❌

- Use unbounded concurrency (Feature 5)
- Retry all errors without filtering
- Use circuit breaker without retry (might miss transient fixes)
- Ignore error metrics and logs
- Use same circuit breaker for all endpoints
- Set unrealistic retry limits

---

## Monitoring & Debugging

### Check Retry Statistics

```dart
final result = await executor.execute(...);
print('Attempts: ${result.stats.totalAttempts}');
print('Success rate: ${result.stats.successRate}%');
print('Duration: ${result.stats.durationMs}ms');
print('Errors: ${result.stats.errors}');
```

### Monitor Circuit Breaker

```dart
final breaker = CircuitBreaker(config: config);

// Check state
print('State: ${breaker.state}'); // closed, open, halfOpen
print('Is healthy: ${breaker.isClosed}');

// Monitor transitions
if (breaker.isOpen) {
  print('⚠️  Service degraded, requests rejected');
}
```

---

## Troubleshooting

### Requests Still Failing

1. Check `retryableStatusCodes` includes your error code
2. Verify `maxRetries` is > 0
3. Check `retryableExceptions` for custom exceptions
4. Increase `initialDelay` for slow responses
5. Enable `useJitter` for distributed systems

### Circuit Always Open

1. Check if service is actually healthy
2. Increase `failureThreshold`
3. Check `timeout` is appropriate
4. Review logs for persistent errors
5. Manually trigger recovery test

### Too Many Retries

1. Reduce `maxRetries`
2. Decrease `initialDelay` for faster failure detection
3. Increase `backoffMultiplier`
4. Combine with circuit breaker to stop retry storms

---

## See Also

- [Feature 5: Parallel Request Manager - Full Documentation](Feature-5-Parallel-Request-Manager.md)
- [Feature 6: Error Recovery & Resilience - Full Documentation](Feature-6-Error-Recovery-and-Resilience.md)
- [Complete Example: Parallel Requests](../example/parallel_request_example.dart)
- [Complete Example: Retry Logic](../example/retry_example.dart)
- [Complete Example: Circuit Breaker](../example/circuit_breaker_example.dart)
- [Complete Example: Integrated Pattern](../example/integrated_resilience_example.dart)

---

## Version Information

- **Introduced**: v10.0.0
- **Status**: Production-ready
- **Test Coverage**: 48 comprehensive tests
- **Compatibility**: Dart >=3.0.0

## Support

For issues or questions about Features 5 & 6:

1. Check the examples in the `example/` directory
2. Review the full documentation
3. Check the test files for usage patterns
4. Open an issue on GitHub with details

---

**Last Updated**: v10.0.0  
**Examples Location**: `example/`  
**Tests Location**: `test/parallel/` and `test/retry/`
