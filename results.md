# Disk I/O Priority Experiment

Environment:
- Kali Linux VM
- fio 3.41
- Concurrent workloads

## Workloads

Critical workload
- Random read
- 4KB block size
- Single job

Background workload
- Random write
- 3 concurrent jobs

## Results

Critical workload performance:

IOPS: ~12.7k  
Bandwidth: ~49.5 MiB/s  
Average latency: ~31 µs  
99th percentile latency: ~1.33 ms  

Disk utilization observed around ~74%.

## Observation

Running concurrent workloads demonstrates disk I/O contention.  
Prioritization mechanisms like `ionice` can be used to protect latency-sensitive workloads in mixed I/O environments.
