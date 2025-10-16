# Feature 5: Parallel Request Manager

## Overview

The **Parallel Request Manager** is a powerful feature that enables efficient execution of multiple requests concurrently with configurable concurrency limits. It solves the common problem of managing multiple API requests without overwhelming the server or causing resource exhaustion on the client.

**Key Benefits:**

- **3-10x faster** batch operations compared to sequential execution
- **Configurable concurrency control** to prevent resource exhaustion
- **Priority queuing** for request prioritization
- **Request deduplication** to prevent duplicate API calls
- **Automatic queue management** and scheduling

## Problem Solved

Without proper concurrency management, applications often face two problems:

1. **Sequential Execution**: Slow - each request waits for the previous one to complete
2. **Unlimited Concurrency**: Unstable - too many simultaneous requests can crash the server

The Parallel Request Manager provides the sweet spot: controlled parallelism.

## Basic Usage

### Simple Parallel Execution

```dart
import 'package:wordpress_client/wordpress_client.dart';

final client = WordpressClient(
  baseUrl: Uri.parse('https://example.com/wp-json/wp/v2'),
  bootstrapper: (b) => b.build(),
);

// Execute 10 requests in parallel
final futures = List.generate(
  10,
  (i) => client.posts.list(
    ListPostRequest(page: i + 1, perPage: 5),
  ),
);

final results = await Future.wait(futures);
print('Retrieved ${results.fold<int>(0, (sum, r) => sum + (r.isSuccessful ? r.asSuccess().data.length : 0))} posts');
```

### Controlled Concurrency with Manager

```dart
// Create manager with max 3 concurrent requests
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(
    maxConcurrentRequests: 3,
    requestTimeout: Duration(seconds: 30),
  ),
);

// Queue requests
final futures = <Future>[];
for (int i = 1; i <= 15; i++) {
  futures.add(
    manager.enqueue(
      id: 'post_$i',
      execute: () => client.posts.list(
        ListPostRequest(page: i, perPage: 1),
      ),
      priority: RequestPriority.normal,
    ),
  );
}

// Wait for all to complete
await Future.wait(futures);
print('All 15 requests completed (max 3 concurrent)');
```

## Configuration

### ParallelRequestConfig

```dart
final config = ParallelRequestConfig(
  maxConcurrentRequests: 5,        // Maximum simultaneous requests
  requestTimeout: Duration(seconds: 30),  // Per-request timeout
  enablePriorityQueue: true,       // Enable priority queuing
  enableDeduplication: true,       // Prevent duplicate requests
);

final manager = ParallelRequestManager(config: config);
```

### Priority Levels

```dart
enum RequestPriority {
  low,      // Executed last
  normal,   // Default priority
  high,     // Executed before normal
  critical, // Executed first
}

// Enqueue with different priorities
await manager.enqueue(
  id: 'critical_request',
  execute: () => client.posts.extensions.getById(1),
  priority: RequestPriority.critical,
);
```

## Advanced Features

### Request Deduplication

Prevents sending duplicate requests when the same operation is requested multiple times:

```dart
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(
    enableDeduplication: true,
  ),
);

// Both requests use the same cached response
final future1 = manager.enqueue(
  id: 'post_1_fetch',
  execute: () => client.posts.extensions.getById(1),
);

final future2 = manager.enqueue(
  id: 'post_1_fetch', // Same ID!
  execute: () => client.posts.extensions.getById(1),
);

final [result1, result2] = await Future.wait([future1, future2]);
// result1 and result2 return the same data
```

### Priority Queuing

Execute high-priority requests first:

```dart
// Queue multiple requests with different priorities
await manager.enqueue(
  id: 'low_priority_1',
  execute: () => client.posts.list(),
  priority: RequestPriority.low,
);

await manager.enqueue(
  id: 'critical_check',
  execute: () => client.posts.extensions.getById(1),
  priority: RequestPriority.critical, // Executed first
);

await manager.enqueue(
  id: 'normal_priority_1',
  execute: () => client.media.list(),
  priority: RequestPriority.normal,
);

// Execution order:
// 1. critical_check (critical priority)
// 2. normal_priority_1 (normal priority)
// 3. low_priority_1 (low priority)
```

## Performance Comparison

### Sequential vs. Parallel

```
Sequential (10 requests):
├─ Request 1: 200ms
├─ Request 2: 200ms
├─ Request 3: 200ms
├─ ...
└─ Total: ~2000ms

Parallel (10 requests, max 5 concurrent):
├─ Batch 1 (5 concurrent): 200ms
├─ Batch 2 (5 concurrent): 200ms
└─ Total: ~400ms

Speedup: 5x faster!
```

## Use Cases

### 1. Bulk Data Fetching

```dart
// Fetch data for 100 posts efficiently
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 5),
);

final postIds = List.generate(100, (i) => i + 1);
final futures = postIds.map((id) => manager.enqueue(
  id: 'post_$id',
  execute: () => client.posts.extensions.getById(id),
)).toList();

final posts = await Future.wait(futures);
```

### 2. Fetching Related Resources

```dart
// Fetch posts, comments, and media together
final futures = <Future>[
  manager.enqueue(
    id: 'posts',
    execute: () => client.posts.list(ListPostRequest(perPage: 50)),
    priority: RequestPriority.high,
  ),
  manager.enqueue(
    id: 'comments',
    execute: () => client.comments.list(ListCommentRequest(perPage: 50)),
  ),
  manager.enqueue(
    id: 'media',
    execute: () => client.media.list(ListMediaRequest(perPage: 50)),
  ),
];

final [posts, comments, media] = await Future.wait(futures);
```

### 3. Batch Updates

```dart
// Update multiple posts in parallel
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 3),
);

for (int i = 1; i <= 20; i++) {
  await manager.enqueue(
    id: 'update_post_$i',
    execute: () => client.posts.query
        .withPage(i)
        .withPerPage(1)
        .execute(),
  );
}
```

## Best Practices

### 1. Choose Right Concurrency Limit

```dart
// Too low: Underutilizes resources
final lowConfig = ParallelRequestConfig(maxConcurrentRequests: 1);

// Too high: May overwhelm server or client
final highConfig = ParallelRequestConfig(maxConcurrentRequests: 100);

// Optimal: Based on network and server capacity
final optimalConfig = ParallelRequestConfig(maxConcurrentRequests: 5);
```

**Guidelines:**

- Typical APIs: 3-10 concurrent requests
- Rate-limited APIs: 1-3 concurrent requests
- High-performance APIs: 10-20 concurrent requests

### 2. Use Meaningful IDs for Deduplication

```dart
// Good: Unique, descriptive IDs
await manager.enqueue(
  id: 'user_profile_fetch_${userId}',
  execute: () => client.users.extensions.getById(userId),
);

// Bad: Generic IDs (deduplication won't work properly)
await manager.enqueue(
  id: 'request_1',
  execute: () => client.posts.list(),
);
```

### 3. Set Appropriate Timeouts

```dart
final config = ParallelRequestConfig(
  requestTimeout: Duration(seconds: 30), // Per-request timeout
  maxConcurrentRequests: 5,
);

// For slow networks or large responses, increase timeout
// For fast networks, decrease timeout for quicker failure detection
```

### 4. Handle Partial Failures

```dart
final futures = <Future>[];
for (int i = 1; i <= 10; i++) {
  futures.add(
    manager.enqueue(
      id: 'post_$i',
      execute: () => client.posts.extensions.getById(i),
    ),
  );
}

// Use Future.wait with eagerError: false to get all results
final results = await Future.wait(
  futures,
  eagerError: false, // Don't stop on first error
);

// Check results individually
for (final result in results) {
  if (result.isSuccessful) {
    print('Success: ${result.asSuccess().data}');
  } else {
    print('Failed: ${result.asFailure().message}');
  }
}
```

## Performance Metrics

### Expected Improvements

| Scenario                  | Sequential | Parallel (5x) | Speedup |
| ------------------------- | ---------- | ------------- | ------- |
| 10 requests (200ms each)  | 2000ms     | 400ms         | 5x      |
| 50 requests (200ms each)  | 10000ms    | 2000ms        | 5x      |
| 100 requests (200ms each) | 20000ms    | 4000ms        | 5x      |

### Factors Affecting Performance

- **Network latency**: Higher latency = more benefit from parallelism
- **Request size**: Smaller requests benefit more
- **Server capacity**: Well-resourced servers handle parallelism better
- **Concurrency limit**: Optimal is usually 3-10

## Common Patterns

### Pagination with Parallel Fetching

```dart
final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 5),
);

// Fetch all 50 pages in parallel (limited to 5 concurrent)
final futures = List.generate(50, (pageNum) => manager.enqueue(
  id: 'page_${pageNum + 1}',
  execute: () => client.posts.list(
    ListPostRequest(page: pageNum + 1, perPage: 10),
  ),
));

final allPages = await Future.wait(futures);
final allPosts = allPages.expand((page) => page).toList();
```

### Fetch and Transform

```dart
final futures = <Future>[];
for (int i = 1; i <= 20; i++) {
  futures.add(
    manager.enqueue(
      id: 'transform_post_$i',
      execute: () async {
        final response = await client.posts.extensions.getById(i);
        if (response.isSuccessful) {
          final post = response.asSuccess().data;
          return {
            'id': post.id,
            'title': post.title?.rendered,
            'words': (post.content?.rendered ?? '').split(' ').length,
          };
        }
        return null;
      },
    ),
  );
}

final transformedPosts = await Future.wait(futures);
```

## Troubleshooting

### Requests Timing Out

**Problem**: Parallel requests are timing out more than sequential ones.

**Solution**:

- Increase `requestTimeout`
- Reduce `maxConcurrentRequests`
- Check server capacity

```dart
final config = ParallelRequestConfig(
  maxConcurrentRequests: 3, // Reduced from 5
  requestTimeout: Duration(seconds: 60), // Increased from 30
);
```

### Server Rejection (429 - Too Many Requests)

**Problem**: Getting 429 errors with parallel requests.

**Solution**: Reduce concurrency limit or add retry with backoff

```dart
// Use RetryExecutor with CircuitBreaker (Feature 6)
final executor = RetryExecutor(
  policy: RetryPolicy(
    maxRetries: 3,
    retryableStatusCodes: [429, 503], // Retry on rate limits
  ),
);

final manager = ParallelRequestManager(
  config: ParallelRequestConfig(maxConcurrentRequests: 2),
);
```

### Memory Issues

**Problem**: Running out of memory with many parallel requests.

**Solution**: Use smaller batches or sequential processing for large datasets

```dart
const batchSize = 50;
final totalItems = 1000;

for (int batch = 0; batch < totalItems ~/ batchSize; batch++) {
  final start = batch * batchSize;
  final end = (batch + 1) * batchSize;

  final futures = List.generate(
    end - start,
    (i) => manager.enqueue(
      id: 'item_${start + i}',
      execute: () => fetchItem(start + i),
    ),
  );

  await Future.wait(futures); // Process batch
  // Batch completes, memory released before next batch
}
```

## See Also

- [Feature 6: Retry & Circuit Breaker Pattern](Error-Recovery-and-Resilience.md)
- [Parallel-Requests.md](Parallel-Requests.md) - Existing wiki documentation
- `example/parallel_request_example.dart` - Complete working examples

## API Reference

### ParallelRequestManager

```dart
class ParallelRequestManager {
  Future<T> enqueue<T>({
    required String id,
    required Future<T> Function() execute,
    RequestPriority priority = RequestPriority.normal,
    Map<String, dynamic>? metadata,
  })

  // Check current queue status
  int get activeRequests
  int get queuedRequests
  int get completedRequests
}
```

### ParallelRequestConfig

```dart
class ParallelRequestConfig {
  ParallelRequestConfig({
    this.maxConcurrentRequests = 5,
    this.requestTimeout = const Duration(seconds: 30),
    this.enablePriorityQueue = true,
    this.enableDeduplication = true,
  })
}
```
