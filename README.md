# linux-disk-io-priority-benchmark
Benchmarking Linux disk I/O contention and priority scheduling using fio and ionice.
# Linux Disk I/O Priority Benchmark

Benchmarks disk I/O contention in Linux by generating concurrent workloads and analyzing how I/O prioritization affects performance.

The experiment uses `fio` to simulate mixed disk workloads and `ionice` to control process-level I/O priority, allowing evaluation of latency and throughput under contention.

## Objective

To study how Linux I/O scheduling and priority control impact latency-sensitive workloads when multiple processes compete for disk access.

## Tools Used

- Linux
- fio (Flexible I/O Tester)
- ionice
- Shell utilities

## Workload Configuration

Two workloads are generated:

**Critical workload**
- Random read operations
- 4 KB block size
- Single job

**Background workload**
- Random write operations
- Multiple concurrent jobs

Both workloads run concurrently to simulate disk I/O contention.

## Metrics Measured

The following metrics were analyzed from `fio` output:

- IOPS (Input/Output Operations Per Second)
- Throughput (MiB/s)
- Completion latency (clat)
- 99th percentile latency

## Observed Results

Example results from the experiment:

- ~12.7k IOPS
- ~49.5 MiB/s throughput
- ~31 µs average latency
- ~1.3 ms 99th percentile latency

Disk utilization observed around **~74%** under concurrent workloads.

## Key Insight

The experiment demonstrates how disk contention affects latency and how Linux I/O priority mechanisms can help protect critical workloads in mixed I/O environments.

## Project Structure

```
linux-disk-io-priority-benchmark
├── critical.fio
├── background.fio
├── results.md
├── README.md
└── .gitignore
```

## Notes

`fio` generates temporary benchmark files during execution. These files are excluded from version control using `.gitignore`.
