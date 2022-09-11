Compare LRU, ConcurrentLru (TU-Q) and ConcurrentLfu (W-TinyLfu) by measuring hit rate using several well-known traces from the literature.

This replicates the test suite used in Java's popular [Caffeine](https://github.com/ben-manes/caffeine/wiki/Efficiency) library.

## Arc Search

This trace is provided by the authors of the ARC algorithm and is described as _"disk read accesses initiated by a large commercial search engine in response to various web search requests."_

![image](https://user-images.githubusercontent.com/12851828/189510600-02b67837-43b4-436c-8a44-43f665f01231.png)

## Arc OLTP

This trace is provided by the authors of the ARC algorithm and _"contains references to a CODASYL database for a one hour period."_

![image](https://user-images.githubusercontent.com/12851828/189510602-a2186439-6967-4889-8ce5-1d4d0b62ef5f.png)

## Arc Database

This trace is provided by the authors of the ARC algorithm and is described as _"a database server running at a commercial site running an ERP application on top of a commercial database."_

![image](https://user-images.githubusercontent.com/12851828/189510605-326b2677-f09b-40da-bc69-e7394ef760e6.png)

## Wikibench

Replay 45 million web requests from the September 2007 [Wikibench](http://www.wikibench.eu/) dataset.

![image](https://user-images.githubusercontent.com/12851828/189510586-942f49b9-367e-44a0-afb5-5f6757d5b427.png)

## Glimpse

This trace is provided by the authors of the LIRS algorithm and exhibits a looping access pattern.

![image](https://user-images.githubusercontent.com/12851828/189510594-b5daff38-bea2-48f4-a672-916d60fcfdd9.png)


