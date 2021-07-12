This page describes how to use the ConcurrentLru, and how it is implemented.

# Example

```c#
int capacity = 666;
var lru = new ConcurrentLru<int, SomeItem>(capacity);

var value = lru.GetOrAdd(1, (k) => new SomeItem(k));
var value = await lru.GetOrAddAsync(0, (k) => Task.FromResult(new SomeItem(k)));
```

# Algorithm

The ConcurrentLru algorithm is a pseudo LRU and gives approximate LRU order - it trades lack of exact count/sequence to give the best possible performance under load.

### Scanning

Describe how in sequence fetches can cause unexpected results. See: https://github.com/bitfaster/BitFaster.Caching/issues/70