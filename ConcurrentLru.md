`ConcurrentLru` is pseudo LRU based on the TU-Q eviction policy (similar to [2Q](https://www.vldb.org/conf/1994/P439.PDF)) found in [OpenBSD](https://flak.tedunangst.com/post/2Q-buffer-cache-algorithm) ([code](https://github.com/openbsd/src/blob/master/sys/kern/vfs_bio.c)) and [memcached](https://memcached.org/blog/modern-lru/) ([docs](https://github.com/memcached/memcached/blob/master/doc/new_lru.txt), [PR](https://github.com/memcached/memcached/pull/97)). `ConcurrentLru` has no background thread performing maintenance, LRU item order is updated only on cache write and is very low overhead. Cache hits do not alter item order, so continuous high hit rate on the same 'hot' item is very close in performance to a ConcurrentDictionary lookup.

ConcurrentLru approximates LRU item order using three FIFO queues. All queue operations are O(1) lock free to give the best possible performance when used concurrently by multiple threads. Items flow through the queues like this:

```mermaid
graph LR
    new --> hot --> warm --> cold --> evicted
    warm --> warm
    hot --> cold
    cold --> warm
    style new fill:#0000,stroke:#0000
    style hot fill:#f00,stroke:#f00,color:#fff
    style warm fill:#c80,stroke:#e90,color:#fff
    style cold fill:#00f,stroke:#00f,color:#fff
    style evicted fill:#0000,stroke:#0000
```

When an item is fetched, it is first added to the hot queue. When the hot queue is full and an item is fetched, the last item in the hot queue is moved to either warm or cold depending on whether it has been accessed since it was added. The same process is followed for the warm and cold queues. Each time an item is fetched, it is marked as touched. When the queues are cycled, touched items in the warm queue and cold queues are moved back to the head of warm. Untouched items in warm are moved to cold. Untouched items in cold are evicted.

### Capacity and discarded items

No items are discarded until capacity is reached. This makes it straightforward to reason about maximum item count/memory usage, but remember that items will not be released if they are not accessed - no item is evicted until the number of unique items fetched exceeds capacity, at which point items are cycled through the queues until evicted. Therefore no active item in ConcurrentLru is subject to Garbage Collection.

TotalCapacity = HotCapacity + WarmCapacity + ColdCapacity

### Order of evicted items

`ConcurrentLru` is a pseudo LRU, unlike `ClassicLru` eviction doesn't follow a strict LRU sequence. The order items are evicted is expected to be similar to an LRU, but not identical.

At a high level, we should expect the hot queue to contain the most recent items, and the cold queue to contain the least recent items. Before the cache is warmed up (i.e. before it becomes full), the warm queue is populated with items in the order they are accessed to make full use of all available cache slots. Thus, given the same item access pattern, different items evicted will be evicted during warmup than post warmup.

For small cache sizes, or test workloads where the cache is not fully warmed up, eviction order will diverge significantly from LRU order. This is expected: the purpose of the eviction policy is to keep items in the cache that maximize hit rate with minimal runtime overhead. Strict LRU order is sacrificed in order to achieve much better hit rate and concurrent throughput.

### Scanning

A scan is a sequence of one-time access requests. LRUs perform badly when presented with a sequential scan of every key when the number of keys is larger than the size of the cache.

The warm queue in ConcurrentLru provides some resistance to scanning when mixed into something like a [Zipf distributed](https://en.wikipedia.org/wiki/Zipf%27s_law) access pattern. However, if the access pattern is a pure sequential scan, and the scan count is greater than 2 * (capacity/3), cache miss rate will be 100%.

This is because every cached item is evicted before it is accessed for the second time. Below is a worked example to illustrate how this happens step by step.

Let's say we create a ConcurrentLru with capacity = 3, and fetch 3 keys in sequence twice in a row.
```c#
var lru = new ConcurrentLru<int, int>(3);

// sequential pass 1
for (int i = 0; i < 3; i++)
{
    lru.GetOrAdd(i, k => k);
}

// sequential pass 2
for (int i = 0; i < 3; i++)
{
    lru.GetOrAdd(i, k => k);
}
```

Initially, the hot (H), warm (W) and cold (C) queues are empty and each has a capacity of 1 item:
```
H[], W[], C[]
```

On the first sequential pass the internal state of the queues is as follows at each step:
```
i = 0 H[0], W[], C[]
i = 1 H[1], W[], C[0]
i = 2 H[2], W[], C[1]
```
Note that item 0 was evicted when fetching item 2. On the second sequential pass there is no step where the LRU already contains the key that is requested:
```
i = 0 H[0], W[], C[2]
i = 1 H[1], W[], C[0]
i = 2 H[2], W[], C[1]
```

When the capacity is greater the same problem still occurs when all keys are fetched in an identical sequence - fetching new items pushes the old items sequentially through the hot and cold queues until they are evicted. The same problem affects the classic implementation of LRU based on linked list order when the number of scanned items is equal to the LRU size, so this is a general weakness of LRU algorithms. 

In most practical applications, a sequential scan is not the primary access pattern, so this is not a significant limitation. `MemoryCache` given the same access pattern will likely load all values into memory. This results in a different and potentially worse problem: unbounded memory growth and potential total failure due to out of memory.