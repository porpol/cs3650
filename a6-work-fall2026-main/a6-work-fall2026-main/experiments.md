(This is a template. Delete this line and fill in the sections below)
# Threaded Merge Sort Experiments


## Host 1: [WSL]

- CPU: AMD Ryzen 9 6900HS with Radeon Graphics
- Cores: 8 cores, 2 threads per core
- Cache size (if known): 256 KiB
- RAM: 7.4Gi
- Storage (if known): 1007G
- OS: Ubuntu 24.04.3 LTS under WSL2 on Windows

### Input data

*Briefly describe how large your data set is and how you created it. Also include how long `msort` took to sort it.*

I used the numbers program to create it. There are 100 million data points. msort took 15.8 seconds to sort.


Processes running from before experiment: 25

### Experiments

*Replace X, Y, Z with the number of threads used in each experiment set.*

#### 2 Threads

Command used to run experiment: MSORT_THREADS=2 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 9.4 seconds
2. 9.5 seconds
3. 8.7 seconds
4. 9.4 seconds

#### 4 Threads

Command used to run experiment: MSORT_THREADS=4 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 5.9 seconds
2. 5.9 seconds
3. 6.3 seconds
4. 6.0 seconds

#### 8 Threads

Command used to run experiment: MSORT_THREADS=8 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 4.3 seconds
2. 4.1 seconds
3. 3.6 seconds
4. 4.1 seconds

#### 16 Threads

Command used to run experiment: MSORT_THREADS=16 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 3.0 seconds
2. 3.7 seconds
3. 3.4 seconds
4. 3.7 seconds

*repeat sections as needed*

## Host 2: [Khoury Servers]

- CPU: Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz
- Cores: 24 cores, 1 thread per core
- Cache size (if known): 32k
- RAM: 156Gi
- Storage (if known): 3.0T
- OS: Rocky Linux 8.1 (Green Obsidian)

### Input data

*Briefly describe how large your data set is and how you created it. Also include how long `msort` took to sort it.*

I used the numbers program to create it. There are 100 million data points. msort took 25.5 seconds to sort.


Processes running from before experiment: 1103

### Experiments

*Replace X, Y, Z with the number of threads used in each experiment set.*

#### 2 Threads

Command used to run experiment: MSORT_THREADS=2 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 14.2 seconds
2. 14.2 seconds
3. 14.3 seconds
4. 14.5 seconds

#### 4 Threads

Command used to run experiment: MSORT_THREADS=4 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 8.2 seconds
2. 8.5 seconds
3. 8.1 seconds
4. 8.3 seconds

#### 8 Threads

Command used to run experiment: MSORT_THREADS=8 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 5.1 seconds
2. 5.3 seconds
3. 5.5 seconds
4. 5.1 seconds

#### 16 Threads

Command used to run experiment: MSORT_THREADS=16 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 3.8 seconds
2. 3.6 seconds
3. 4.2 seconds
4. 4.3 seconds

#### 32 Threads

Command used to run experiment: MSORT_THREADS=32 ./tmsort hundred-million.txt > /dev/null

Sorting portion timings:

1. 3.4 seconds
2. 3.4 seconds
3. 3.4 seconds
4. 3.5 seconds

*repeat sections as needed*


## Observations and Conclusions

*Reflect on the experiment results and the optimal number of threads for your concurrent merge sort implementation on different hosts or platforms. Try to explain why the performance stops improving or even starts deteriorating at certain thread counts.*

The optimal amount of threads on WSL seems to be 16, and with Khoury it seems to be 32. I think the performance stops improving because at a certain point, the work done in each thread is so small that it would be inconsequential to add more threads, possibly even making performance worse due to the factor of handling each different thread.