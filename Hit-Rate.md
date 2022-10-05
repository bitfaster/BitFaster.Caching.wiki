Below we compare LRU, MemoryCache, ConcurrentLru (TU-Q) and ConcurrentLfu (W-TinyLfu) hit rate using several well-known traces from the [literature](https://github.com/bitfaster/BitFaster.Caching/wiki/Hit-Rate#references). The program used to conduct the tests is [here](https://github.com/bitfaster/BitFaster.Caching/tree/main/BitFaster.Caching.HitRateAnalysis).

This replicates the test suite used in Java's popular [Caffeine](https://github.com/ben-manes/caffeine/wiki/Efficiency) library.

## Wikibench

The result of replaying 45 million web requests from the September 2007 [Wikibench](http://www.wikibench.eu/) dataset is shown below [[4]](#4). The trace files used are [1190153705](http://www.wikibench.eu/wiki/2007-09/wiki.1190153705.gz), [1190157306](http://www.wikibench.eu/wiki/2007-09/wiki.1190157306.gz), [1190160907](http://www.wikibench.eu/wiki/2007-09/wiki.1190160907.gz), [1190164508](http://www.wikibench.eu/wiki/2007-09/wiki.1190164508.gz), [1190168109](http://www.wikibench.eu/wiki/2007-09/wiki.1190168109.gz).

![image](https://user-images.githubusercontent.com/12851828/193492784-e8ea0d02-a68b-4347-b53a-532c0297b11f.png)


## Glimpse

_Glimpse is a text information retrieval utility trace. The total size of text files used as input is roughly 50MB_[[1](#1),[3](#3)]. The trace is mirrored here: [gli.trace.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/gli.trace.gz).

The results from the glimpse trace are shown below. Glimpse uses looping access pattern.

![image](https://user-images.githubusercontent.com/12851828/193489178-b19c7945-312a-463c-b6d7-08373bc2df4b.png)

## ARC Database

The ARC database trace is available from [Dharmendra S. Modha's IBM page](https://researcher.watson.ibm.com/researcher/view_person_subpage.php?id=4700) and is mirrored here: [DS1.lis.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/DS1.lis.gz).

Results for the OLTP trace are show below. The OLTP trace was described as _a database server running at a commercial site running an ERP application on top of a commercial database_[[2]](#2).

![image](https://user-images.githubusercontent.com/12851828/193951738-91e9b76a-6ed3-44c5-aaf8-c1ab67f523ff.png)


## ARC Search (S3)

The ARC search traces are available from [Dharmendra S. Modha's IBM page](https://researcher.watson.ibm.com/researcher/view_person_subpage.php?id=4700) and are mirrored here: [S1.lis.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/S1.lis.gz), [S2.lis.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/S2.lis.gz), [S3.lis.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/S3.lis.gz).

Results for the S3 trace are shown below, the search traces are described as _disk read accesses initiated by a large commercial search engine in response to various web search requests_[[2]](#2).

![image](https://user-images.githubusercontent.com/12851828/193515662-664529d0-768a-48da-b4f8-12aa0b7bdb93.png)


## ARC OLTP

The ARC OLTP trace is available from [Dharmendra S. Modha's IBM page](https://researcher.watson.ibm.com/researcher/view_person_subpage.php?id=4700) and is mirrored here: [OLTP.lis.gz](https://github.com/bitfaster/cache-datasets/releases/download/v1.0/OLTP.lis.gz).

Results for the OLTP trace are show below. The OLTP trace was described as _a one hour page reference trace to a CODASYL database_[[2](#2),[5](#5)].

![image](https://user-images.githubusercontent.com/12851828/193493600-c612e1cd-f711-475a-b925-9bafdb367c89.png)

## Scan resistance

A scan is a sequence of one-time access requests. Scans can cause cache pollution, evicting popular cache entries by replacing them with less popular items and thereby reducing hit rate. A cache is scan-resistant when it allows one-time sequential requests to pass through without polluting the cache.

The charts below are based on a sequential scan through all keys interleaved with keys from a [Zipfian distribution](https://en.wikipedia.org/wiki/Zipf%27s_law), with parameter *s* = 0.5 and *s* = 0.86 respectively. If there are *N* items, the probability of accessing an item numbered *i* or less is (*i* / *N*)^*s*. This replicates a similar test found in [[5]](#5).

Here *N* = 50,000, and we take 1 million sample keys. This test was repeated with the cache configured to different sizes expressed as a percentage *N* (e.g. 10% would be a cache with a capacity 5000). 

![image](https://user-images.githubusercontent.com/12851828/193498650-87b0e8b2-1f45-4295-81e5-a6c2c2659a8d.png)

![image](https://user-images.githubusercontent.com/12851828/193498661-a367dac9-8c3e-49da-97fd-62365c75961d.png)



## References

<a id="1">[1]</a> 
[The LRU-K Page Replacement Algorithm For Database Disk Buffering](https://www.cs.cmu.edu/~natassa/courses/15-721/papers/p297-o_neil.pdf).   
<a id="2">[2]</a> 
[ARC: A Self-Tuning, Low Overhead Replacement Cache](https://www.usenix.org/legacy/events/fast03/tech/full_papers/megiddo/megiddo.pdf).   
<a id="3">[3]</a> 
[LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy to Improve Buffer Cache Performance](http://web.cse.ohio-state.edu/hpcs/WWW/HTML/publications/papers/TR-02-6.pdf)    
<a id="4">[4]</a> 
[TinyLFU: A Highly Efficient Cache Admission Policy](https://arxiv.org/pdf/1512.00727.pdf)   
<a id="5">[5]</a> 
[2Q: A Low Overhead High Performance Buffer Management Replacement Algorithm](https://www.vldb.org/conf/1994/P439.PDF)
