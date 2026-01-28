# Downloading Radar Images to construct IFGs with
There are three ways of accessing Sentinel-1 images: the most recent three months should be on disk automatically, and LiCSAR **should** know about them. Older data must be taken from the NLA or the Autodownloader. When downloading data, make sure you overlap between each side of your gap by at least 4 epochs if possible, to create a "strong" network.
## NLA
The NLA is a tape archive associated with JASMIN/CEDA from which data can be requested. It is then stored on disk for a certain amount of time (around a month, maybe?) before it has to be re-requested. As part of the LiCSAR codes, an NLA requester has been included, which is shown below. Before requesting, you may want to set your frame as such `frame='149A_11230_131313'`.  
`LiCSAR_0_getFiles.py -f $frame -s YYYY-mm-dd -e YYYY-mm-dd -r -n -z $BATCH_CACHE_DIR/$frame/db_query.list`  
Lets brekdown the flags!  
> -f The frame name, e.g. 149A\_11230\_131313  
> -s The start date of the period being requested in the format YYYY-mm-dd. This is different to most of the rest of LiCS (annoying, I know!) The first epoch possible to request is usually shortly after 2014-10-01  
> -e The end date of the period being requested in the format YYYY-mm-dd. To make it today's date type `-e $(date +%Y-%m-%d)`  
> -r Make the NLA request  
> -n Email the email associated with your Jasmin account when started/finished. If you want the email to go to a different Email account, type the flag in capital followed by the email, e.g. `-N TimWright@comet.ac.uk`  
> -z Save the file names in the NLA request to the zipfile `$BATCH_CACHE_DIR/$frame/db_query.list`  

I usually request two to five years' worth of data for one frame at a time - any more than this, and you are likely to hit disc quotas (Check if five works). You can see the progress of your request using the LiCS helper script `nla_check_status.sh`, and with the emails you receive when your request starts and finishes. **THE NLA OFTEN BREAKS!!!** You can [check the status](https://www.ceda.ac.uk/status/); however, even if it's working, sometimes several months' worth of Sentinel-1 data does not get saved to the NLA. If you are waiting more than 5 days for a request to start, and the request disappears from `nla_check_status.sh` without your email notifications, this is possibly the case. Alternatively, sometimes there are gaps in the Sentinel-1 data on disk within the last three months. In these cases, we want to use the Autodownloader.  

## Autodownloader
The autodownloader attempts to download the required Sentinel-1 data from the external stores of the ASF and CDSE. You turn it on with flags `-U` and `-D` when running `framebatch_update_frame.sh` (See below). It is recommended to run `framebatch_update_frame.sh` in TMUX (as opposed to Slurm) when using it to autodownload, so you can log off Jasmin whilst it is running, plus you can see where/if it falls over.  
Please note that if you are getting authentication issues whilst trying to use the autodownloader, it is probably because you set up .cdse_cred and .asf_credentials files in your home directory as [instructed by the tutorial](https://gitlab.com/comet_licsar/licsar_documentation/-/wikis/new_user/licsar_settings) rather than using the standard COMET account. You can check if you have created these files by typing `ls ~/. -a`. Whilst troubleshooting what is wrong with your credentials, you can rename the files to autodownload with the COMET account.  

# Running LiCSAR Framebatch
The LiCSAR Framebatch codes are meant to create interferograms between each epoch and the next four following epochs within one of three modes of operation:
* gapfill - fill gaps between two dates
* upfill - process the last three months
* backfill - process backwards from the first IFG

Before running, please check that your NLA request has completed (`nla_check_status.sh`) or you are running `framebatch_update_frame.sh` in TMUX with the flags `-D` and `-U` to enable the autodownloader.
`framebatch_update_frame.sh -D -U -k $frame gapfill 20141001 20260127`
Let's break this down (including the extra flags not displayed here)
> $frame - your frame name, you possibly set a variable for this earlier 
> gapfill - the mode we are operating. You can replace it with upfill or backfill in which case you don't need a start and end date  
> 20141001 - the start date of your gapfill in YYYYMMDD format. This is the format commonly used in LiCS systems  
> 20260112 - the end date of your gapfill in YYYYMMDD format  
> -U use the autodownloader only, not NLA  
> -D override autodownloader limits  
> -k keep in your `$BATCH_CACHE_DIR` rather than immediately publishing to the COMET portal for everyone to use!  
> -d only use radar images already on disk
> -u upfill until today  
> -A Automatically delete data after storing  
**PLEASE PUT `-D` FLAG BEFORE `-U` AND BOTH FLAGS BEFORE THE FRAME NAME!!!** Please note that if you do not use the `-k` flag, it is important you check your IFGs and remove any bad ones ASAP (see below)
## Understanding the Output Folders
Now in a few hours or days, your framebatch should have run!!!! (You can check if any parts are still running by typing `bjobs`). Your `$BATCH_CACHE_DIR/$frame` should look something like this:
![Framebatch Output](Wiki Figures/Framebatch_output.png)
You can see that the framebatch has copied across a load of .sh scripts you can use to create further IFGs or recreate missing and erroneous IFGs. We go through some useful ones below. Here we are describing what each of the directories contains. Note that these instructions are heavily sourced from Dr Jess Payne's (and Dr Andrew Watson's) [framebatch instructions](https://github.com/eejap/lics_resources/blob/main/framebatch/framebatch_instr.txt), and conversations with Dr Pedro Esprin Bedon and Dr Dehua Wang.

### LOGS & log
These contain the logs for the various processes. LOGS contains the .err and .out files that should be used to findout if/where any programs fell over

### SLC
This is where the results of step 1 (mk_image) are stored, since multiple Sentinel-1 images are "mosaiced" to create LiCS frames. Once Framebatch has fully run, only the primary image (also known as "master") that all others are coregistered to should remain in this folder. If more than 1 remains, we need to re-run some geocoding steps (step 2 - coreg - see below)

### RSLC
This is where coregistered radar images are stored. These are where we can "pull" our radar images from to create our interferograms. If you are missing any epochs you expect to see and they don't exist in the SLC folder, your data downloading has not worked. I'm afraid you are going to have to:  
1. Check if your NLA request is active with 'nla_check_status.sh'  
2. Check the .err and .out files in LOGS to find out if the program recognises that there are missing files  
3. Re-run `LiCSAR_0_getFiles.py -f $frame -s YYYY-mm-dd -e YYYY-mm-dd` without the `-r` flag (and also without `-n`, `-N` and `-Z`) to check which radar images are currently on disk without re-requesting  
4. Re-run the Autodownloader in TMUX (or re-request in NLA)  

### GEOC
This is where the IFGs that framebatch has successfully created are stored! Congratulations, you have run LiCSAR successfully! If LiCSAR has not created the four nearest neighbour-IFGs for every epoch:  
1. Has LiCSAR not finished running? Type the LiCS command `bjobs` to find if you have any scripts running or queued  
2. Re-run framebatch step 3 (mk_ifg - see below). It is likely your processes hit a time or memory limit (check in .err and .out files in LOGS)  

Once you have all of your expected IFGs successfully created, you can check and publish them (see below)  

## Running further framebatch scripts

### Gapfilling

### Densifying the network (creating extra Inteferograms)

# Removing Unwanted IFGs and Epochs

## Removing Poor IFGs Before Publishing on the Portal

## Removing Problematic IFGs and Epochs published on the COMET Portal  
If you have accidentally published a bad IFG (by running `framebatch_update_frame.sh` without the `-k` flag) or find an Epoc that is causing multiple bad IFGs on your LiCSBAS run, you can remove it with the following command:  
`remove_from_lics.sh 156D_11226_131313 20250906`  
To remove all IFGs containing 20250906 from frame _156D\_11226\_131313_ or:  
 `remove_from_lics.sh 149A_11230_131313 20251216_20251222`  
To remove IFG 20251216\_20251222 from frame _149A\_11230\_131313  
Alternatively, you can save the Epocs and IFG names in `$frame.remove.list` and run [Jess' helper script.](https://github.com/eejap/lics_resources/blob/main/lics_check/remove.sh) 

# Common Errors