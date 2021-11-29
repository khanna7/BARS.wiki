# BARS Model Quick run:

* Clone the BARS repository into: 
`$/project2/khanna7/bryanb`
    on Midway from GitHub remote at https://github.com/khanna7/BARS. 

* Go to the Release directory (not under version control, needs to be created):
`[khanna7@midway2-login1 transmission_model]$ cd Release/
/project2/khanna7/bryanb/BARS/transmission_model/Release`

* Check your `version.txt` and whether you have the right executable. We’ll use `v0.57` for now. The executable for the reproduction exercise can be copied from: 
`[khanna7@midway2-login1 Release]$ pwd
/project2/khanna7/Projects/midway2/BARS/transmission_model/Release`

I have copied executable versions v54 and v57 for you:
`-rwxrwxr-x 1 khanna7 pi-khanna7 13336584 Oct  5 10:34 transmission_model-0.54`
`-rwxrwxr-x 1 khanna7 pi-khanna7 13453560 Oct  5 10:34 transmission_model-0.57`

* Then go to your swift directory at 
`[khanna7@midway2-login1 swift]$ pwd
s/project2/khanna7/bryanb/BARS/transmission_model/swift_proj/swift`
This is where you will submit the batch job and where run configuration parameters are specified.

* In the above directory, run:
 `source settings.sh`
to load the module files that the model needs. We are commenting out the python module since it does not appear to be needed.

* To run on Midway, in your submission `*.sh` file, make sure line 53 says:
`MACHINE="slurm"`
 
* I have created
`bryan_run_sweep.sh`
from `run_trans_model_sweep.sh`. 

* First, we will specify the UPF in the submission script above. For trial purposes, we will use a small run. See `/project2/khanna7/bryanb/BARS/transmission_model/swift_proj/data`
for a `small_runs*.txt`.
Note: the R files in this directory generate the UPF .txt files

* Now we will update the model run parameters in 
`bryan_run_sweep.sh`:
Update the UPF name in line 76: `UPF_DATA_FILE=$EMEWS_PROJECT_ROOT/data/small_runs_w_run_number.txt`
Then, consider lines 26-32:
`export PROCS=8`
Set each of the above to make sure you are not requesting more resources than you need to avoid delays in the job getting scheduled. Since the UPF consists of 6 lines, we will request 8 procs.  Details on setting the `PROCS`, `PPN` and wall-time are described here: https://docs.google.com/document/d/1jfhwJFwRDJGKJOr-iyLYz-Ah5snKnHtYzuAwNPflTqA/edit#bookmark=id.11feb57p6wyq. 

* `export QUEUE=broadwl`
Above is just the name of the Midway partition that we will be using.

* `export WALLTIME=7:00:00`
This is set based on the expected length of the simulation. The most important determinants of the wall time are how many years of data we are looking to generate, and how large the job is, i.e, how many parallel runs can be done, and how long each parallel simulation will take.

* The length of the job can be set by adding the `stop.at` parameter in the UPF, or specifying it in the model configuration 
`model.props`  
file at 
`/project2/khanna7/bryanb/BARS/transmission_model/config`.
The `stop.at` specified in the UPF takes precedence over the `stop.at` specified in `config/model.props`. Currently, we are running the model for a short period of time, so we can set the wall-time parameter to the order of a few minutes.

* Then, if you are running a model burnin, comment out lines 18-19
```
#main.network.file = ../r/network_model/main_network.RDS
#casual.network.file = ../r/network_model/casual_network.RDS 
```
* In the case of the burnin, the time 0 casual network is specified in 
`initial.data.file = `
in the same config file. We have used `casual_network.RData`, which is a binary that includes the fits for the main and the casual networks.

* If you are running an intervention, uncomment lines 18-19 and specify the post-burnin main and casual networks.
```
main.network.file = ../r/network_model/v57-calib-inst-248-only-casual_network_36500.RDS
casual.network.file = ../r/network_model/v57-calib-inst-248-only-main_network_36500.RDS
```

* Submit the job via 
`[khanna7@midway2-login1 swift]$ ./bryan_bars_submission.sh test1`
at the command prompt. test1 is your directory where the data will be generated and stored. (Note: that you can use any name, not just testx)
[make sure R packages ergm and tergmLite are installed]

## Installation instructions: 
* copy this to console (when R gets to the tergm installation step you’ll need to press enter again)
```
module load R/3.4.1
R
install.packages("https://cran.r-project.org/src/contrib/Archive/network/network_1.13.0.1.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/statnet.common/statnet.common_4.0.0.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/ergm/ergm_3.8.0.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/tergm/tergm_3.4.1.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/Rcpp/Rcpp_1.0.0.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/RInside/RInside_0.2.14.tar.gz", repos=NULL, type="source")
install.packages("https://cran.r-project.org/src/contrib/Archive/networkDynamic/networkDynamic_0.9.0.tar.gz", repos=NULL, type="source")
install.packages("/project2/khanna7/Projects/bars_related_file_storage/tergmLite_0.1.2.tar.gz", type="source")
```

* To check whether the jobs have completed, we do the following: 
Check to see if there is a `final_results.csv` in the root level of the directory where your data are written (specified when the job is submitted).
This `final_results.csv` should contain one line corresponding to each instance in the corresponding UPF. A UPF consisting of 10 instances should therefore produce a `final_results.csv` with 10 lines. Data should be written in each line of the UPF. 
Then, `cd` into the output directory in any instance directory. This should consist of a `counts.csv` file. The number of lines in each `counts.csv` should correspond to the length of time that the job is simulated for. For instance, a job simulated for 3650 time steps should produce `counts.csv` files with 3650 lines. (It would be nice to have a script that goes through all the instance directories and prints out which instances did not go to completion.)  
* You can use `swift_proj/scripts/errorCheck.sh` to programmatically verify whether the run completed successfully. It checks for `final_results.csv` and checks which instances contain errors, compiling the errors in an output file. To use this script, type:
 `[user@midway2-login2]$ bash errorCheck.sh {path to output directory}`
Sometimes jobs don’t complete because: (1) the wall-time specified during the job submission was not adequate; (2) a “bad node” developed on Midway, thus crashing the execution of some instances. 
* To troubleshoot job failures, check the `err.txt` in each instance directory.

A primer on analyzing the output data is available at https://docs.google.com/document/d/1jfhwJFwRDJGKJOr-iyLYz-Ah5snKnHtYzuAwNPflTqA/edit#bookmark=id.5kxqzyl3xk6c. 
     
       
