# Online DQM Release Compare Tools

The online DQM release compare tools do bin-by-bin comparisons on DQMIO histograms produced by the online DQM clients (total 28) under certain LS ranges in a run specified by the user, between a CMSSW (+ PR) base release and a CMSSW (+ PR) comp release.

Any difference between the two CMSSW (+ PR) releases will be displayed in the output/ and summary/ folders, besides the "background" differences which are time-dependent or process-dependent:

* `(Every DQM client)/Run summary/EventInfo/`
  * `<processEventRate>`
  * `<processID>`
  * `<processLatency>`
  * `<processStartTimeStamp>`
  * `<processTimeStamp>`
* `HcalCalib/Run summary/LEDTask/`
  * `TimingMean/Subdet/*`
  * `TimingMean/Depth/*`
  * `TimingRMS/Subdet/*`
  * `TimingRMS/Depth/*`
* `HLT/Run summary/ObjectMonitor/MainShifter/`
  * `wallTime`

## Directory Structure

The working directory of the tools is `/home/dqmdevlocal/DQMReleaseCompare/`.

![image](https://github.com/zhengchenliang/DQM-Online/blob/main/images/local_dir_tree.png?raw=true)

The tools are in `onlineDQMReleaseCompareTools/`, which produce arbitrary numbers of folders `compare_..._vs_compare_...` for the bin-by-bin comparison.

In the tools' directory `onlineDQMReleaseCompareTools/`:

* `python` includes the internal python scripts;
* `scripts` includes the bash scripts for user to run the comparison;
* `templates` includes the internal template resources;

In an comparison directory `compare_..._vs_compare_...`:

* `input` includes the outcome of online DQM clients running on the specific run under the base release and the comp release;
  * `streamlogs` includes the terminal output of the online DQM clients;
  * `streamout` includes the DQMIO output from the online DQM clients to be compared;
* `output` includes the exact histograms of the base release and the comp release that show any difference;
* `summary` includes the summary report of the comparison results in `.html` and `.txt` format;

## Run the Tools

1. Login into the working machine `dqmfu-c2b04-46-01`
2. Become the user `dqmdev`
3. Go to folder `/home/dqmdevlocal/DQMReleaseCompare/onlineDQMReleaseCompareTools/scripts`
4. To check the available online DQM streamer files in the DQM production machine `dqmrubu-c2a06-01-01_ramdisk` by doing `./1_onlinerun_view.sh`
   * It prints the list of latest run number, including e.g. `378673`
   * Then do `./1_onlinerun_view.sh 378673` to print the available LSs, e.g. `92` in the run `378673`
5. If you have not copy the streamer files to the DQM playback machine `dqmrubu-c2a06-05-01_ramdisk` for the comparison, do `./2_onlinerun_copy.sh 378673 1 92`
   * It copies the streamer files of run `378673` from LS `0001` to LS `0092` to `dqmrubu-c2a06-05-01_ramdisk` for the comparison
6. Modify the first 3 lines of the setup file `release_setup.txt` (or `cp` it to your own `my_arbitrary_setup.txt`, such as `FT_validation_1.txt`, `FT_validation_2.txt`, etc. under the same directory `scripts/`) accordingly:
   * The 1st line is for the base release: `[playback_0403_CMSSW_14_0_4] [run number] [run key] [express GlobalTag] [HLT GlobalTag]`
   * The 2nd line is for the comp release: `[playback_0409_CMSSW_14_0_4_44675] [run number] [run key] [express GlobalTag] [HLT GlobalTag]`
      * For Fast Track (FT) validation: The base and comp releases are the same, while the only difference is the express and HLT GlobalTag. Modify `base_exp` and `base_hlt` for the base GlobalTag, then `comp_exp` and `comp_hlt` for the tested GlobalTag.
      * For Pull Request (PR) comparison: The base and comp releases are different but usually have the same express and HLT GlobalTag.
   * The 3rd line is for how many events you want to compare at least per LS, so just change the number (default is 20)
7. If you have not built the two releases for the comparison under `/dqmdata/dqm_cmssw/`, do `./3_release_duplicate.sh release_setup.txt`
   * It produces a temp file `tmp_release_setup.txt` for the next step in `scripts/` upon success
   * Run `./3_release_duplicate.sh release_setup.txt delete` to clean up its `compare_*` builds under `/dqmdata/dqm_cmssw` and the `tmp_release_setup.txt` file under `scripts/`, after your comparisons are done
8. Do `./4_release_compare release_setup.txt` to run the comparison
   * It produces the outcome `compare_..._vs_compare_...` of the comparison, including `input`, `output` (the .root files with any difference), and `summary` (the `.html` and `.txt` reports)
   * Do not delete the temp file `tmp_release_setup.txt` file before running the command

When the copied streamer files in `dqmrubu-c2a06-05-01_ramdisk` are ready, you may simply run `./3_release_duplicate.sh release_setup.txt` then `./4_release_compare release_setup.txt` for different comparisons according to your input text file `release_setup.txt`.

## Interpret the Outcome

Apart from the "background" differences (temporal, and process-related) above, the comp release (with its PRs) should not show additional differences other than what it expected.
