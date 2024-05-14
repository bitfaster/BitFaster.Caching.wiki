# Key comparer

The type of the cache key, and its associated `Equals` and `GetHashCode` methods can influence lookup cache speed. For example, if the cache key is a `string`, prefer ordinal to culture sensitive string comparison. The [HashCode.Combine](https://learn.microsoft.com/en-us/dotnet/api/system.hashcode.combine) method used when [autogenerating](https://learn.microsoft.com/en-us/visualstudio/ide/reference/generate-equals-gethashcode-methods) equality methods can be slower than [handwriting](https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-overriding-gethashcode) the equivalent logic.

# Feature usage

All cache features cost performance. This library has been designed such that disabling features eliminates that cost. Therefore, try to use only the required cache features via the cache builder methods. Time-based expiry, atomic and scoped values incur a slight penalty for lookup latency. LRU hit counting logic slightly reduces concurrent throughput.

Events incur an event args heap allocation when an event handler is registered.

# IExpiryCalculator

When implementing a custom time-based expiry policy, `IExpiryCalculator` methods can be called at very high frequency. To get the lowest latency and highest throughput, avoid heap allocations and minimize computation.






