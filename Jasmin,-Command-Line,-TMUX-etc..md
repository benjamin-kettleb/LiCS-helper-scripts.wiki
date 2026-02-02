# Command Line
The Command line used by both Jasmin and the university servers operates in Linux, which you may not be familiar with. Here are some simple commands that I use regularly (although there are many more succinct lists and tutorials online for the command line). Thanks to Stijn Vleugels for all his help with teaching me new commands :))  

## Viewing Code in LiCS modules  
Whilst you can check the GitHub pages for the code you are using, you need to find its location within the repository, and you may be using a different version. To find the location of the sommand you are using (e.g. for `bsub2slurm.sh`) type  
`which bsub2slurm.sh`  
This should then print the location of the script: `/gws/smf/j04/nceo_geohazards/software/licsar_proc_testing/bin/scripts/bsub2slurm.sh`  
To view this file you can then copy and paste this path after `cat`:  
`cat /gws/smf/j04/nceo_geohazards/software/licsar_proc_testing/bin/scripts/bsub2slurm.sh`  
This then shows you the file `bsub2slurm.sh` in the terminal. If you want, you can now copy the file to create your own version :))