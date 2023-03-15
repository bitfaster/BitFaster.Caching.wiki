`ConcurrentTLru` implements _expire after write_. Items are evicted a fixed duration after creation or most recent update. As such, `ConcurrentTLru` is a time aware least recently used ([TLRU](https://en.wikipedia.org/wiki/Cache_replacement_policies#Time_aware_least_recently_used_(TLRU))) cache.


# Quickstart
The `ConcurrentTLru` API is identical to [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru-Quickstart), but with a couple of small differences to facilitate time-based expiry.

### Constructor
```c#
int capacity = 128;
TimeSpan ttl = TimeSpan.FromMinutes(5); // items expire after 5 minutes
var lru = new ConcurrentTLru<int, SomeItem>(capacity, ttl);
```

### Removing Items
```c#
lru.Policy.ExpireAfterWrite.Value.TrimExpired(); // remove all expired items
```

# How it works

`ConcurrentTLru` uses the same core algorithm as `ConcurrentLru`, described [here](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru#how-it-works). In addition, the TLru item eviction policy evaluates the age of an item on each lookup (i.e. `TryGet`/`GetOrAdd`/`GetOrAddAsync`), and if the item has expired it will be discarded _at lookup time_. Expired items can also be discarded if the cache is at capacity and new items are added. When a new item is added, existing items may transition from hot to warm to cold, and expired items can be evicted at these transition points. 

Note that expired items are not eagerly evicted when the cache is below capacity, since there is no background thread performing cleanup. Thus, TLru provides a mechanism to bound the staleness of read items, and there is no forceful eviction of stale items until capacity is reached.

# Why is ConcurrentTLru slower than ConcurrentLru?

On every lookup, item age is calculated and compared to the time to live (TTL). If the item has expired it is discarded, and in the case of GetOrAdd the value factory is invoked to create a new item. This results in an API call to determine the current time.

To get the lowest lookup latency without sacrificing correctness, each build target uses a different underlying time API:

- On the .NET Core 3.0 and .NET 6.0 build targets, Environment.TickCount64 is the default clock. This has significantly lower latency but is less precise than Stopwatch.GetTimestamp.
- On the .NET Standard build target, Stopwatch.GetTimestamp is used by default since the 32-bit Environment.TickCount will become unreliable after 49.8 days.

These defaults were chosen based on the characteristics of the four different time APIs in .NET:

- [DateTime.UtcNow](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.utcnow)/[DateTimeOffset.UtcNow](https://learn.microsoft.com/en-us/dotnet/api/system.datetimeoffset.utcnow), which is based on [GetSystemTimeAsFileTime](http://msdn.microsoft.com/en-us/library/ms724397.aspx)() WinAPI function and has a precision of 15ms and call latency of about 25ns. The system can periodically refresh the time by synchronizing with a time source, so this is subject to being reset.
- [Environment.TickCount](https://learn.microsoft.com/en-us/dotnet/api/system.environment.tickcount), which is based on [GetTickCount()](http://msdn.microsoft.com/en-us/library/ms724408.aspx) WinAPI function and has a precision of 15.6ms and about 1.5 ns overhead per call, but is represented by 32-bit unsigned integer (so will wrap after 49 days).
- [Environment.TickCount64](https://learn.microsoft.com/en-us/dotnet/api/system.environment.tickcount64), the 64-bit version of Environment.TickCount added in .NET Core 3.0. This has the low latency of the 32-bit API, but will take 292,277,266 years to wrap around, so for practical purposes it will never wrap.
- [Stopwatch.GetTimestamp](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch.gettimestamp), which is based on [QueryPerformanceCounter()](http://msdn.microsoft.com/en-us/library/ms644904.aspx) WinAPI function, has a precision of <1us and a call latency of about 15ns. [QPC](https://learn.microsoft.com/en-us/windows/win32/sysinfo/acquiring-high-resolution-time-stamps?redirectedfrom=MSDN) is independent of, and isn't synchronized to, any external time reference. 

[This benchmark](https://github.com/bitfaster/BitFaster.Caching/blob/main/BitFaster.Caching.Benchmarks/TimeBenchmarks.cs) result gives an overview of relative call latency:

|               Method |            Runtime |      Mean | Ratio |
|--------------------- |------------------- |----------:|------:|
|       DateTimeUtcNow |           .NET 6.0 | 24.545 ns |  1.00 |
|   EnvironmentTickCount |           .NET 6.0 |  1.830 ns |  0.07 |
| EnvironmentTickCount64 |           .NET 6.0 |  1.843 ns |  0.07 |
|  StopWatchTimestamp |           .NET 6.0 | 16.349 ns |  0.67 |
|                      |                    |           |       |
|       DateTimeUtcNow | .NET Framework 4.8 | 57.072 ns |  1.00 |
| EnvironmentTickCount | .NET Framework 4.8 |  1.577 ns |  0.03 |
|  StopWatchTimestamp | .NET Framework 4.8 | 25.015 ns |  0.44 |



On .NET Standard, it is possible to switch to Environment.TickCount by creating a TLRU with [TickCountLruItem](https://github.com/bitfaster/BitFaster.Caching/blob/main/BitFaster.Caching/Lru/TickCountLruItem.cs) and [TlruTicksPolicy](https://github.com/bitfaster/BitFaster.Caching/blob/main/BitFaster.Caching/Lru/TlruTicksPolicy.cs) like this:

```c#
public sealed class CustomTLru<K, V> : ConcurrentLruCore<K, V, TickCountLruItem<K, V>, TLruTicksPolicy<K, V>, TelemetryPolicy<K, V>>
{
    public CustomTLru(int capacity, TimeSpan timeToLive)
        : base(concurrencyLevel, capacity, EqualityComparer<K>.Default, new TLruTicksPolicy<K, V>(timeToLive), default)
    { 
    }
...
}
```