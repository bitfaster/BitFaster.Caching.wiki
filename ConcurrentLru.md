This page describes how to use the ConcurrentLru, and how it is implemented.

# Example
ConcurrentLru is intended to be used as a drop in replacement for ConcurrentDictionary, but with the benefit of bounded size based on an LRU eviction policy.

```c#
int capacity = 666;
var lru = new ConcurrentLru<int, SomeItem>(capacity);

bool success = lru.TryGet(1, out var value);
var value = lru.GetOrAdd(1, (k) => new SomeItem(k));
var value = await lru.GetOrAddAsync(0, (k) => Task.FromResult(new SomeItem(k)));

bool success = lru.TryRemove(1);

var item = new SomeItem();
bool success = lru.TryUpdate(1, item);
lru.AddOrUpdate(1, item);
```

# How it works

The ConcurrentLru algorithm is a pseudo LRU and gives approximate LRU order - it trades lack of exact count/sequence to give the best possible performance under load.

Internally, the ConcurrentLru item order is based on three queues, similar to the Segmented LRU in [memcached](https://memcached.org/blog/modern-lru/). ConcurrentLru is somewhat simpler, since it has no background thread performing maintenance. Instead queue maintenance is performed as part of get operations, and has very low overhead. Pure reads do not alter item order, so continuous high hit rate on the same item are very close in performance to a ConcurrentDictionary lookup.

[[/queues.png|Queues]]

When an item is fetched, it is first added to the hot queue. When the hot queue is full and an item is fetched, the last item in the hot queue is moved to either warm or cold depending on whether it has been accessed since it was added. The same process is followed for the warm and cold queues. When an item is fetched, it is marked as touched. When the queues are cycled, touched items in the warm queue and cold queues are moved back to the head of warm. Untouched items in warm are moved to cold. Untouched items in cold are evicted.

### Scanning

A scan is a sequence of one-time access requests. LRUs tend to perform badly when presented with a sequential scan of every key when the number of keys is larger than the size of the cache.
Describe how sequential scan can cause unexpected results. See: https://github.com/bitfaster/BitFaster.Caching/issues/70