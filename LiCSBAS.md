# licsar2licsbas.sh 

## Incomplete Runs  

### Memory Errors  
If you are processing large areas at ML1 for long time periods, you may exceed the memory allocated for your job by the licsar2licsbas scripts. If this is the case, you will get an error within `processing_jasmin.err` that looks like this: `slurmstepd: error: Detected 1 oom_kill event in StepId=63650185.batch. Some of the step tasks have been OOM Killed.`. To fix this, you need to:
1. Find out what step your process failed on. This can be done through typing `cat processing_jasmin.out` or `ls TS_GEOCml1`. I find this often happens on steps 12 (loop closure) or 13 (small baseline inversion)  
2. Edit the batch file with your preferred editor (e.g.`nano batch_LiCSBAS.sh`), setting the start step to the step your process failed on, e.g. `start_step="12"'  
3. Find the memory allocated by licsar2licsbas by typing `cat jasmin_run_cmd.sh`. The result should be something like `bsub2slurm.sh -o processing_jasmin.out -e processing_jasmin.err -J LB_149A_11230_131313 -n 4 -W 23:59 -M 32768 -q short-serial ./jasmin_run.sh`  
4. Increase your memory allocation! I am unaware of a method to calculate the required memory other than trial and error. Please note that the memory is split between the number of CPUs (`-n`) so if I was to increase `-M` from 32768 to 49152, I have increased memory per core from 8,192 GB to 12,288 GB  
5. Run new command with new error and output files e.g. `bsub2slurm.sh -o LB_mem_reallocation_1.out -e LB_mem_reallocation_1.err -J LB_149A_11230_131313 -n 4 -W 23:59 -M 49152 -q short-serial ./jasmin_run.sh`  
6. Once the re-run has stopped (check with `bjobs`) re-check if you ran into a memory allocation error (`cat LB_mem_reallocation_1.err`) and go back to step 1. if there has been.  
7. If memory allocation is a common problem,  consider creating your own version of `licsar2licsbas.sh` that has a larger memory allocation