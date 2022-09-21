Both  [ConcurrentLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentLru) and [ConcurrentTLru](https://github.com/bitfaster/BitFaster.Caching/wiki/ConcurrentTLru) have 'fast' variants called `FastConcurrentLru` and `FastConcurrentTLru`.

Fast variants are functionally identical, but have the [hit counting logic](https://github.com/bitfaster/BitFaster.Caching/wiki/Metrics) eliminated via [meta programming](https://github.com/bitfaster/BitFaster.Caching/wiki/Meta-programming-using-structs-and-JIT-value-type-optimization) to squeeze out the most performance possible. When benchmarked, this results in somewhere between a 10% and 15% speed up and a 15% to 20% increase in throughput.

If you don't use the hit count properties, use the fast versions and save some CPU cycles!