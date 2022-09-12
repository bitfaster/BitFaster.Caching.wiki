In these benchmarks, a cache miss is essentially free. These tests exist purely to compare the raw execution speed of the cache bookkeeping code. In a real setting, where a cache miss is presumably quite expensive, the relative overhead of the cache will be very small.

Benchmarks are based on BenchmarkDotNet, so are single threaded. The ConcurrentLru family of classes are composed internally of ConcurrentDictionary.GetOrAdd and ConcurrentQueue.Enqueue/Dequeue method calls, and scale well to concurrent workloads.

## Raw Lookup speed

In this test the same items are fetched repeatedly, no items are evicted. Representative of high hit rate scenario, when there are a low number of hot items.

ConcurrentLru family does not move items in the queues, it is just marking as accessed for pure cache hits.
Classic Lru must maintain item order, and is internally splicing the fetched item to the head of the linked list.
MemoryCache and ConcurrentDictionary represent a pure lookup. This is the best case scenario for MemoryCache, since the lookup key is a string (if the key were a Guid, using MemoryCache adds string conversion overhead).
FastConcurrentLru does not allocate and is approximately 5-10x faster than System.Runtime.Caching.MemoryCache or the newer Microsoft.Extensions.Caching.Memory.MemoryCache.

|                   Method |            Runtime |       Mean |    StdDev | Ratio | Allocated |
|------------------------- |------------------- |-----------:|----------:|------:|----------:|
|     ConcurrentDictionary |           .NET 6.0 |   7.660 ns | 0.0591 ns |  1.00 |         - |
|        FastConcurrentLru |           .NET 6.0 |  10.238 ns | 0.0379 ns |  1.34 |         - |
|            ConcurrentLru |           .NET 6.0 |  16.274 ns | 0.0923 ns |  2.12 |         - |
|            AtomicFastLru |           .NET 6.0 |  19.876 ns | 0.2489 ns |  2.59 |         - |
|       FastConcurrentTLru |           .NET 6.0 |  27.807 ns | 0.0966 ns |  3.63 |         - |
|           ConcurrentTLru |           .NET 6.0 |  34.152 ns | 0.2927 ns |  4.45 |         - |
|            ConcurrentLfu |           .NET 6.0 |  37.237 ns | 3.5232 ns |  4.79 |         - |
|               ClassicLru |           .NET 6.0 |  48.369 ns | 0.2581 ns |  6.31 |         - |
|    RuntimeMemoryCacheGet |           .NET 6.0 | 111.611 ns | 0.3618 ns | 14.57 |      32 B |
| ExtensionsMemoryCacheGet |           .NET 6.0 |  53.526 ns | 0.3109 ns |  6.99 |      24 B |
|                          |                    |            |           |       |           |
|     ConcurrentDictionary | .NET Framework 4.8 |  16.301 ns | 0.1134 ns |  1.00 |         - |
|        FastConcurrentLru | .NET Framework 4.8 |  14.965 ns | 0.1745 ns |  0.92 |         - |
|            ConcurrentLru | .NET Framework 4.8 |  19.015 ns | 0.1349 ns |  1.17 |         - |
|            AtomicFastLru | .NET Framework 4.8 |  38.151 ns | 0.5447 ns |  2.34 |         - |
|       FastConcurrentTLru | .NET Framework 4.8 |  44.523 ns | 0.2839 ns |  2.73 |         - |
|           ConcurrentTLru | .NET Framework 4.8 |  48.666 ns | 0.4090 ns |  2.98 |         - |
|            ConcurrentLfu | .NET Framework 4.8 |  69.386 ns | 3.8416 ns |  4.05 |         - |
|               ClassicLru | .NET Framework 4.8 |  60.704 ns | 0.6360 ns |  3.72 |         - |
|    RuntimeMemoryCacheGet | .NET Framework 4.8 | 290.357 ns | 4.0296 ns | 17.80 |      32 B |
| ExtensionsMemoryCacheGet | .NET Framework 4.8 | 114.464 ns | 1.1239 ns |  7.02 |      24 B |