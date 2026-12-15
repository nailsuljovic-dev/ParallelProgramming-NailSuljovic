# parallel-programmingg

After running ```sbatch compute.sh``` compute.sh script with a batch scheduler


![batch1](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch1.png)


![batch2](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch2.png)


![batch3](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch3.png)


![batch4](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch4.png)


![batch5](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch5.png)


After running ```sbatch overload.sh``` overload.sh script with a batch scheduler


![batch6andrest](https://github.com/nailsuljovic-dev/ParallelProgramming-NailSuljovic/blob/assignment-10/assets/batch6andrest.png)


Then later I've ran ```overload.sh``` with 12 CPUs, line I changed in the script

```bash
stress --cpu 12 --timeout 60s # from 1 to 12
```

```
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
38297 nail      16  -4    3820    636    524 R 100,0   0,0   0:30.94 stress
38296 nail      16  -4    3820    636    524 R  99,7   0,0   0:31.33 stress
38298 nail      16  -4    3820    636    524 R  99,7   0,0   0:31.53 stress
38304 nail      16  -4    3820    636    524 R  99,7   0,0   0:31.40 stress
38305 nail      16  -4    3820    636    524 R  99,7   0,0   0:31.63 stress
38300 nail      16  -4    3820    636    524 R  99,3   0,0   0:31.32 stress
38301 nail      16  -4    3820    636    524 R  99,0   0,0   0:31.49 stress
38302 nail      16  -4    3820    636    524 R  99,0   0,0   0:31.02 stress
38299 nail      16  -4    3820    636    524 R  98,3   0,0   0:31.33 stress
38307 nail      16  -4    3820    636    524 R  97,7   0,0   0:31.12 stress
38303 nail      16  -4    3820    636    524 R  97,3   0,0   0:31.17 stress
38306 nail      16  -4    3820    636    524 R  96,3   0,0   0:31.35 stress
```


After running compute.sh without a scheduler with this command ```salloc --ntasks=1 --cpus-per-task=12``` because I have 12 threads

```
~/Desktop/parallelProgramming/parallel-programmingg assignment-10*
❯ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                 2     debug compute_     nail CG       0:00      1 cachyos-x8664
                 3     debug compute_     nail CG       0:00      1 cachyos-x8664
                 4     debug compute_     nail CG       0:00      1 cachyos-x8664
                 1     debug compute_     nail CG       0:01      1 cachyos-x8664
                 5     debug compute_     nail PD       0:00      1 (Resources)
```






