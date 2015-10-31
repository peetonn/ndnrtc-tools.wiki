# in `analyze_morestat.py`:
## external(usage)
same as analyze.py, changes `analyze.sh` to use `analyze_morestat.py`:
```
analyzeCmd='analyze_morestat.py "${file}" 10 "${folder}/summary-${grepfilename}.txt" --no-headers >> "${folder}/stats-${grepfilename}.log"'
```
## internal
```
NottoCalculateAverage = [statEntryRegex(StatKeyword.rescued),statEntryRegex(StatKeyword.recovered),statEntryRegex(StatKeyword.acquiredNum),statEntryRegex(StatKeyword.skipNoKey),\
statEntryRegex(StatKeyword.skippedIncompleteDel), statEntryRegex(StatKeyword.skippedIncompleteKey), statEntryRegex(StatKeyword.skippedBadGop),statEntryRegex(StatKeyword.rtx)]
```
This keeps these statistics from calculating average value.
```
runBlock = OrderedDict([(str(StatKeyword.Dgen),[]), (str(StatKeyword.Darr),[]), (str(StatKeyword.bufTarget),[]), (str(StatKeyword.bufEstimate),[]),\
  (str(StatKeyword.bufPlayable),[]), (str(StatKeyword.rttEst),[]), (str(StatKeyword.rttPrime),[]), (str(StatKeyword.lambdaD),[]), (str(StatKeyword.lambdaC),[]),\
  (str(StatKeyword.recovered), []), (str(StatKeyword.rescued), []),\
  (str(StatKeyword.rtx), []), (str(StatKeyword.skipNoKey), []), (str(StatKeyword.skippedIncompleteDel), []),\
  (str(StatKeyword.skippedIncompleteKey), []), (str(StatKeyword.skippedBadGop), []),\
  (str(StatKeyword.acquiredNum), [])])
  # statBlock = runBlock.copy()
  statBlock = OrderedDict([(str(StatKeyword.Dgen),[]), (str(StatKeyword.Darr),[]), (str(StatKeyword.bufTarget),[]), (str(StatKeyword.bufEstimate),[]),\
  (str(StatKeyword.bufPlayable),[]), (str(StatKeyword.rttEst),[]), (str(StatKeyword.rttPrime),[]), (str(StatKeyword.lambdaD),[]), (str(StatKeyword.lambdaC),[]),\
  (str(StatKeyword.recovered), 0), (str(StatKeyword.rescued), 0),\
  (str(StatKeyword.rtx), 0), (str(StatKeyword.skipNoKey), 0), (str(StatKeyword.skippedIncompleteDel), 0),\
  (str(StatKeyword.skippedIncompleteKey), 0), (str(StatKeyword.skippedBadGop), 0),\
  (str(StatKeyword.acquiredNum), 0)])
```
`statBlock` counts value for each statistic block and `runBlock` counts each run block.

# in `ndncon_autotest-eth.sh`:
## external(usage)
same as `ndncon_autotest_tb.sh` and `ndncon_autotest.sh`:
```
./ndncon_autotest-eth.sh -s tests_setup.txt(test setup file) -t 900 (time for each test unit, in seconds)
```
## internal
```
function nfdRegisterPrefix()
{
	local prefix=$1
	local ip=$2
	# eth1
	local nfdstatus1=`nfd-status| grep "eth1"`
	local faceid1=`perl getfaceid.sh $nfdstatus1`
	log "registering prefix / for faceid: $faceid1..."
	runCmd "${NDN_DAEMON_REG_PREFIX} / $faceid1"
	# eth0
	local nfdstatus0=`nfd-status| grep "eth0"`
	local faceid0=`perl getfaceid.sh $nfdstatus0`
	log "registering prefix / for faceid: $faceid0..."
	runCmd "${NDN_DAEMON_REG_PREFIX} / $faceid0"
}
```
This function will register two face id for the hub in order to connect both test macs. `getfaceid.sh` will parse nfd-status to get the correspond face id.

```
timestamp=$(date +"%T") 
timestamp_unix=$(date +%s)
nfd_usage=$(ps -h -p `pgrep nfd | tr "\\n" "," | sed 's/,$//'` -o %cpu,%mem,vsz,rss | awk 'NR>1')
echo "timestamp: $timestamp, timestamp_unix: $timestamp_unix, nfd-usage: $nfd_usage" >> $test_folder/resourceNFDUsage-hub.log
```
This will output NFD resource usage on the hub. There are similar command in `eruntest*.sh` to record ndncon and NFD resource usage.
`RUN_COPY_CMD="ndncon_autotest_copy_log.sh"` will copy all the test results from two test macs to the hub and analyze them. (To copy it again is because it cannot be copied fully successfully even sleep some time before `scp` command)
