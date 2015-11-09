# Before running tests:
* check the ndncon version on each mac machine (also NFD version)
* check whether ndnrtc-tools folder is mounted correctly (use Finder or ls command). If not, it might be the network connection problem, first ping the hub machine; if successful, sshfs to mount
* check whether the WIFI connection on each mac machine is turned off
* check the disk free space (it depends how many tests you want to run)
* check resolution, bit rate, segment size, log level and etc on each cp
* run a few quick tests to test all these settings: 
```
ndncon_autotest.sh _or_ ndncon_autotest-eth.sh -s tests_setup-tmp.txt -t 40 (just run for a short time, in seconds)
```
If ndncon can start and discovery each other and there is no crash, it suggests it good to run formal tests. If not, check the log file to see any error(might be false ip for cp).

# Run tests:
First check the test unit file, e.g.tests_setup.txt, and check all test units inside and make sure there is an empty line at the end or the last test unit will be omitted. Set the correct time for each test. (for overnight test, better to leave light on)

# After tests:
* go to `~/home/remap/ndncon-autotest/ndnrtc-tools/out/` and find the correct log file folder. 
* `build_results-morestat.py -f _folder_ -r` to build the rebuffering summary and `build_results-morestat.py -f _folder_` to build the statistics summary. 
* organize it in the spreadsheet and add correct NDN-RTC github commit SHA1 id and test date. Make sure for failed tests there is empty line for it so that all data can be compared among tests. 
* If there is any failed test, go to the correspond log file folder to see how it failed and if it is caused by crash see `console` log


