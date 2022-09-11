Throughput is 

Run on an Intel Xeon W-2133 CPU 3.60GHz, 1 CPU, 12 logical and 6 physical cores.

## Read throughput

In this test, we generate 2000 samples of 500 keys with a Zipfian distribution (s = 0.86). Caches have size 50. From N concurrent threads, fetch the sample keys in sequence (each thread is using the same input keys). The principal scalability limit in concurrent applications is the exclusive resource lock. As the number of threads increases, `ConcurrentLru` and `ConcurrentLfu` significantly outperform both MemoryCache and an LRU implemented with a short lived exclusive lock used to synchronize the linked list data structure.


![image](https://user-images.githubusercontent.com/12851828/189499665-cae46a9d-e3f6-4ce9-93e6-d83969e6eddc.png)

![image](https://user-images.githubusercontent.com/12851828/189499736-47510e58-93dc-4492-8c3e-7c92577432ff.png)

![image](https://user-images.githubusercontent.com/12851828/189499806-bba0f927-a314-46d5-b7af-09f93175c37c.png)

![image](https://user-images.githubusercontent.com/12851828/189499676-e76b93ea-4194-4545-95f4-2af25dcc24e4.png)