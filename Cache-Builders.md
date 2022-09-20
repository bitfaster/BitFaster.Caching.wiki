All cache features come with a small amount of overhead. Performance matters. Therefore, features are disabled by default to provide maximum performance. Choose only what is needed to solve the problem at hand, without any unwanted tax. 

Builders are provided for both [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru-Quickstart#builder-api) and [ConcurrentLfu](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu-Quickstart#builder-api) to make it easy to configure more advanced caches with the requisite features.

For example, this is how to create a `ConcurrentLru` with [scoped values](https://github.com/bitfaster/BitFaster.Caching/wiki/IDisposable-and-Scoped-values), and `GetOrAdd` that is both [async](https://github.com/bitfaster/BitFaster.Caching/wiki/Caches) and has [atomic value creation](https://github.com/bitfaster/BitFaster.Caching/wiki/Atomic-GetOrAdd):

```cs
IScopedAsyncCache<int, Disposable> lru = new ConcurrentLruBuilder<int, Disposable>()
   .WithAtomicGetOrAdd()
   .AsScopedCache()
   .AsAsyncCache()
   .WithCapacity(3)
   .Build();
```