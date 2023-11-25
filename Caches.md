BitFaster.Caching provides in memory caches that implement the following interfaces:

- `ICache`
- `IAsyncCache`
- `IScopedCache`
- `IScopedAsyncCache`

`ICache` provides an API surface that should be intuitive if you are familiar with `ConcurrentDictionary`, but with the addition of a cache policy, [metrics](https://github.com/bitfaster/BitFaster.Caching/wiki/Metrics) and events. `IAsyncCache` is essentially the same, but with a `GetOrAddAsync` method in place of `GetOrAdd`. `IAsyncCache` is distinct to avoid the pitfalls of _Sync over Async_ (deadlocks) and _Async over Sync_ (scalability).

`IScopedCache` makes it easy to work with [IDisposable values](https://github.com/bitfaster/BitFaster.Caching/wiki/IDisposable-and-Scoped-values). In place of `ICache.GetOrAdd` it instead provides `ScopedGetOrAdd` which returns a lifetime rather than a value. Internally, `ScopedGetOrAdd` safely resolves races between concurrent reads and deletes. `IScopedAsyncCache` is the async equivalent.

The [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [ConcurrentLfu](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu) classes implement both `ICache` and `IAsyncCache`, since internally they do not mix sync and async logic. This gives the flexibility to mix sync and async, but only when it is safe to do so.

Use [cache builders](https://github.com/bitfaster/BitFaster.Caching/wiki/Cache-Builders) to instantiate [scoped](https://github.com/bitfaster/BitFaster.Caching/wiki/IDisposable-and-Scoped-values) versions of [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [ConcurrentLfu](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLfu), or to enable [atomic value creation](https://github.com/bitfaster/BitFaster.Caching/wiki/Atomic-GetOrAdd).