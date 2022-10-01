BitFaster.Caching is a high performance in-memory caching library for .NET.

# Why BitFaster.Caching?

BitFaster.Caching provides bounded size caches with a focus on [performance](https://github.com/bitfaster/BitFaster.Caching/wiki/Performance) to address the limitations of .NET's MemoryCache (either [System.Runtime.Caching.MemoryCache](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.caching.memorycache) or more recently [Microsoft.Extensions.Caching.MemoryCache](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.memorycache)).

BitFaster.Caching provides:

- [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) based on the [2Q eviction policy](https://www.vldb.org/conf/1994/P439.PDF).
- [ConcurrentLfu](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu) based on the [W-TinyLfu admission policy](https://arxiv.org/pdf/1512.00727.pdf).
- `ClassicLru`: a reference implementation of LRU that is thread safe. This serves as a baseline for scalability analysis.

Caches can be used interchangeably via a common [interface](https://github.com/bitfaster/BitFaster.Caching/wiki/Caches), configured to mitigate [cache stampede](https://github.com/bitfaster/BitFaster.Caching/wiki/Atomic-GetOrAdd) or to safely [cache IDisposable](https://github.com/bitfaster/BitFaster.Caching/wiki/IDisposable-and-Scoped-values) values.

