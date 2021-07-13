This page describes how to use the ConcurrentLru, and how it is implemented.

# Usage
ConcurrentLru is intended to be used as a drop in replacement for ConcurrentDictionary, but with the benefit of bounded size based on an LRU eviction policy.

This code sample illustrates how to create an LRU then get/remove/update items:

```c#
int capacity = 666;
var lru = new ConcurrentLru<int, SomeItem>(capacity);

// Get
bool success1 = lru.TryGet(1, out var value);
var value1 = lru.GetOrAdd(1, (k) => new SomeItem(k));
var value2 = await lru.GetOrAddAsync(0, (k) => Task.FromResult(new SomeItem(k)));

// Remove
bool success2 = lru.TryRemove(1);

// Update
var item = new SomeItem(1);
bool success3 = lru.TryUpdate(1, item);
lru.AddOrUpdate(1, item);
```

# How it works

The ConcurrentLru algorithm is a pseudo LRU and gives approximate LRU order - it trades exact LRU sequence for pseudo sequence to give the best possible performance when accessed concurrently by multiple threads.

Internally, the ConcurrentLru item order is determined by three queues, similar to the Segmented LRU in [memcached](https://memcached.org/blog/modern-lru/). ConcurrentLru is a little simpler, since it has a single item activity flag and no background thread to maintain the queue overflow. Instead queue maintenance is amortized as part of each get operation, and has very low overhead. Pure reads do not alter item order, so continuous high hit rate on the same 'hot' item is very close in performance to a ConcurrentDictionary lookup.

Items flow through the queues like this resulting in pseudo LRU order:

[[/queues.png|Queues]]

When an item is fetched, it is first added to the hot queue. When the hot queue is full and an item is fetched, the last item in the hot queue is moved to either warm or cold depending on whether it has been accessed since it was added. The same process is followed for the warm and cold queues. Each time an item is fetched, it is marked as touched. When the queues are cycled, touched items in the warm queue and cold queues are moved back to the head of warm. Untouched items in warm are moved to cold. Untouched items in cold are evicted.

# Some details to be aware of

### Capacity and discarded items

No items are discarded until capacity is reached. This makes it straightforward to reason about maximum item count/memory usage, but remember that items will not be released if they are not accessed - no item is evicted until the number of unique items fetched exceeds capacity, at which point items are cycled through the queues until evicted. Therefore no active item in ConcurrentLru is subject to Garbage Collection.

TotalCapacity = HotCapacity + WarmCapacity + ColdCapacity

If there are a mixture of warm and cold items, the number of items present in ConcurrentLRU will be the same as the capacity argument provided to the constructor (each queue is bounded to approximately capacity/3). If no item is ever fetched before being evicted, the number of items present in ConcurrentLRU will be approximately 2 * (capacity/3). See 'Scanning' below for one possible explanation of how this might occur.

### Scanning

A scan is a sequence of one-time access requests. LRUs perform badly when presented with a sequential scan of every key when the number of keys is larger than the size of the cache.

The warm queue in ConcurrentLru provides some resistance to scanning when scanning is mixed into the access pattern. However, if the access pattern is a pure sequential scan, and the scan count is greater than 2 * (capacity/3), cache miss rate will be 100%.

Describe how sequential scan can cause unexpected results. See: https://github.com/bitfaster/BitFaster.Caching/issues/70