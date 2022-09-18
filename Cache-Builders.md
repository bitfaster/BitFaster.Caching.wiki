All cache features come with a small amount of overhead. The design philosophy of BitFaster.Caching is that performance matters. Therefore, everything is disabled by default to provide maximum performance. The programmer can choose only what is needed to solve the problem at hand, without any unwanted tax. 

Builders are provided for both [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [ConcurrentLfu](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu) to make it easy to configure a cache with the requisite features.

For example, this is how to create a `ConcurrentLru` with [scoped values](https://github.com/bitfaster/BitFaster.Caching/wiki/Scoped-values), and `GetOrAdd` that is both [async](https://github.com/bitfaster/BitFaster.Caching/wiki/Caches) and has [atomic value creation](https://github.com/bitfaster/BitFaster.Caching/wiki/Atomic-GetOrAdd):

```cs
IScopedAsyncCache<int, Disposable> lru = new ConcurrentLruBuilder<int, Disposable>()
   .WithAtomicGetOrAdd()
   .AsScopedCache()
   .AsAsyncCache()
   .WithCapacity(3)
   .Build();
```