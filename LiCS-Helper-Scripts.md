# Creating New IFGs

# Finding "Bad" Interferograms

### created_sorted_to_check.py
This script takes an interferogram directory (and optionally a list of interferograms to check) and creates lists sorted by certain parameters. These parameters are the number of nans, speckel and ramp. Saves a list of IFGs with the values sorted by

### evaluate_list.py
This script takes the sorted list with values outputted by created_sorted_to_check.py and plots some statistics for the users to decide which to look at

### montage_from_list_and_threshold
This montages the ifgs that are above or below the threshold (by month?) - you can find which are bad ifgs

### check_ifgs_LiCSBAS.py
You can also use this to check which ifgs are good or bad

# Preparing for LiCSBAS run 

### create_list_from_threshold.sh
This script appends ifgs above or below a threshold to a textfile

### get_std_IFGs.sh
This script produces a list of IFGs that would be created by LiCSAR from existing epochs

### make_list_of_ignore.sh
This script takes a list of interferograms that we want to process in LiCSBAS and creates a list of interferograms to ignore for licsbas_batch_chained.sh

# Running LiCSBAS