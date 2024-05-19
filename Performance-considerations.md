Always measure performance in the context of your application. Measuring gives you a leg up over people who are too smart to measure. This page is intended to help you select the right tool for the job, and fine tune to get the best possible results.

Cache performance can be measured using 3 key metrics:

- Hit Rate
- Throughput
- Latency

As [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) gains popularity, a lot of emphasis is placed on microbenchmark latency. Microbenchmarks can be a good predictor of overall application performance for a narrow set of use cases (like if a cache is invoked in at _very_ high frequency and the hit rate is high, or the value factory executes very quickly). However, in most cases hit rate is the critical metric to optimize. In a multithreaded application throughput is the next most important concern.

# Hit Rate

Caches trade an increase in memory for a decrease in computation or latency. The larger the cache, the more items can be stored. When the cache is full, the cache replacement policy must decide which entry to discard when admitting a new entry. The two factors that determine hit rate are cache size and replacement policy.

Both [LRU](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [LFU](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu) policies both provide excellent [hit rate](https://github.com/bitfaster/BitFaster.Caching/wiki/Hit-Rate) across different workloads. Choose a **policy** based on the characteristics of your workload and then tune **cache size** to get the best tradeoff between memory consumption and hit rate. 

[comment]: <> (LFU can adapt)
[comment]: <> (LRU can tune queue sizes)

# Throughput

The [LRU](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [LFU](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu) policies each make different algorithmic tradeoffs, throughput depends on:

- Workload, which can be read (hit), write (miss) or update heavy
- Number of concurrent threads
- CPU architecture

Throughput measurements are provided [here](https://github.com/bitfaster/BitFaster.Caching/wiki/Throughput). Read throughput is in most cases the most important metric, because cache misses and updates will typically be bounded by fetching or computing the data that is being cached.

Pay attention to **extension points** and avoid the introduction of **bottlenecks** that might limit throughput. For example, a global lock inside the cache value factory, expiry calculator or event handler logic. LRU [metrics](https://github.com/bitfaster/BitFaster.Caching/wiki/Metrics) slightly reduce concurrent throughput.

[comment]: <> (Best policy option depends on CPU count and workload)
[comment]: <> (LRU metrics)
[comment]: <> (avoid the introduction of bottlenecks within extension points, e.g. value factory contains a global lock, event handlers, expiry calculator)

# Latency

Below are a few simple details that can affect cache lookup latency.

## Key comparer

The type of the cache key, and its associated `Equals` and `GetHashCode` methods can influence lookup cache speed, and the distribution of the `GetHashCode` method will influence the number of collisions in the underlying hash table. You can specify an implementation of `IEqualityComparer<K>` at cache construction.

For example, if the cache key is a `string`, prefer ordinal to culture sensitive string comparison. The [HashCode.Combine](https://learn.microsoft.com/en-us/dotnet/api/system.hashcode.combine) method used when [autogenerating](https://learn.microsoft.com/en-us/visualstudio/ide/reference/generate-equals-gethashcode-methods) equality methods produces a high quality hash, but can be much slower than [handwriting](https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-overriding-gethashcode) a simpler equivalent.

## Feature usage

All cache features cost performance. This library has been designed such that disabling features eliminates cost. Therefore, try to use only the required cache features via the [cache builder](https://github.com/bitfaster/BitFaster.Caching/wiki/Cache-Builders) methods. Time-based expiry, [atomic](https://github.com/bitfaster/BitFaster.Caching/wiki/Atomic-GetOrAdd) and [scoped](https://github.com/bitfaster/BitFaster.Caching/wiki/IDisposable-and-Scoped-values) values incur a slight penalty for lookup latency. Events incur an event args heap allocation when an event handler is registered.

Lookup latency is measured for different features [here](https://github.com/bitfaster/BitFaster.Caching/wiki/Latency). 

## IExpiryCalculator

`IExpiryCalculator` methods can be called at very high frequency. To get the lowest latency and highest throughput, avoid heap allocations and minimize computation within the `GetExpireAfter*` methods.

An efficient expire after write calculator is show below. Since expiry time is fixed it can be calculated once up front at initialization instead of per create/read/update call, avoiding floating point multiplication on the hot path.

```cs
public class ExpireAfterWrite : IExpiryCalculator<string, int>
{
    private readonly Duration timeToExpire = Duration.FromMinutes(5);

    public Duration GetExpireAfterCreate(string key, int value) => timeToExpire;
    public Duration GetExpireAfterRead(string key, int value, Duration current) => current;
    public Duration GetExpireAfterUpdate(string key, int value, Duration current) => timeToExpire;
}
```




