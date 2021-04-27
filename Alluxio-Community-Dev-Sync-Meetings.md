Alluxio core team is currently maintaining regular meetings with community users and developers in two special interest groups
1. Weekly dev sync on "Running AI workloads on Alluxio": subscribe [public calendar](https://calendar.google.com/event?action=TEMPLATE&tmeid=MmZmbTE1dGhlOWc2ZzlvdjRzNGEwOWRzMGZfMjAyMTAzMDlUMDEzMDAwWiBhbGx1eGlvLmNvbV9nOWVjOGFnazI3YmFxdTJudTY5MmZ0MW0zc0Bn&tmsrc=alluxio.com_g9ec8agk27baqu2nu692ft1m3s%40group.calendar.google.com&scp=ALL) for meeting details
1. Dev sync every other week on "Running Presto workloads on Alluxio": subscribe [public calendar](https://calendar.google.com/event?action=TEMPLATE&tmeid=MW9zcWluMW5jdG90bDJ1cjJwOGh0dHRxNzFfMjAyMTAzMTBUMDEzMDAwWiBhbGx1eGlvLmNvbV9nOWVjOGFnazI3YmFxdTJudTY5MmZ0MW0zc0Bn&tmsrc=alluxio.com_g9ec8agk27baqu2nu692ft1m3s%40group.calendar.google.com&scp=ALL) for meeting details

In these meetings, users often report their issues and developers also update their progress in feature development and issue fix.
See meeting notes below


## April 26 2021 SIG: AI & Alluxio
- DONE(@LuQQiu/@apc999): Fix issues
   - lock leak for Fuse on Worker https://github.com/Alluxio/alluxio/pull/13282
   - enable touch https://github.com/Alluxio/alluxio/pull/13256
   - caching for gid/uid <-> group/username https://github.com/Alluxio/alluxio/pull/13268
- TODO(@LuQQiu/@apc999): Alluxio-Fuse basics presentation https://go.alluxio.io/community-alluxio-day-2021
- TODO(@LuQQiu/@apc999): Reference architecture of running ML workloads on alluxio
- TODO(@LuQQiu/@apc999): GRPC optimization on remote cache hit
- TODO(@apc999): reported by Binyang: https://github.com/Alluxio/alluxio/issues/13166: Bin will take a look after 2.5.0-2 release;
- TODO(@maobaolong): will fix shaded modules
- discussion: client write on worker failures

## April 19 2021 SIG: AI & Alluxio
- DONE: FUSE on worker more docs
- DONE: release v2.5.0-2 by Thursday
- Binyang: https://github.com/Alluxio/alluxio/issues/13166: Bin will take a look after 2.5.0-2 release; 
- Check with Qianxi: adding retry on worker for writes
- Chao: onboard 77TB new data set, 17K files, 64MB blocks -> v2.5.0-2; benchmarking 2.5.0-2
- DONE(@maobaolong): JNIFuse touch https://github.com/Alluxio/alluxio/pull/13218/
- DONE(@maobaolong): CephFS-Hadoop as UFS
- DONE(@maobaolong): support overwrite (special case)
- Discussion: Ratis based HA, added to Channel, job service

## April 12 2021 SIG: AI & Alluxio
- Alluxio team: Optimizing FUSE on Worker
    - DONE(Bin): enable FUSE on worker on docker https://github.com/Alluxio/alluxio/pull/13204
    - DONE(Lu): FUSE on worker w. more metrics https://github.com/Alluxio/alluxio/pull/13204
    - TODO(Bin/Lu): FUSE on worker more docs
    - TODO(Bin): release v2.5.0-2 by Thursday
- MSFT team:
    - Binyang: https://github.com/Alluxio/alluxio/issues/13166: - Bin will take a look after 2.5.0-2 release; 
    - Binyang: adding retry on worker for writes
    - Chao: a new oppo: 77TB new data set, 17K files, 64MB blocks -> v2.5.0-2
- Tencent team:
    - Baolong is working on a issue: JNIFuse touch https://github.com/Alluxio/alluxio/pull/13218/
    - Baolong plans to add CephFS as UFS"

## April 5 2021 SIG: AI & Alluxio
- Alluxio team (@apc999/@LuQQiu): Keep optimizing FUSE on Worker
    - TODO(@apc999/@LuQQiu): enable FUSE on worker on docker
    - TODO(@apc999): release v2.5.0-2
- MSFT Bing: a new issue created: https://github.com/Alluxio/alluxio/issues/13166
- Tencent: making Ceph FS as UFS

## Mar 15 2021 SIG: AI & Alluxio
- Tencent reported "FUSE Boundary [issue/13050](https://github.com/Alluxio/alluxio/issues/13050)": resolved by https://github.com/Alluxio/alluxio/pull/13064 and https://github.com/Alluxio/alluxio/pull/13085
- MSFT Bing: will contribute back Support flush, close
- MSFT Bing: ask for Libfuse 3 support [issues/12758](https://github.com/Alluxio/alluxio/issues/12758)
- Tencent: Performance investigation COSFS vs JNI vs JNR

## Mar 09 2021 SIG: Presto & Alluxio
- Robinhood team reported embedded journal (2.4.1-2) works, raising a question on 30MB size limit of `alluxio.master.embedded.journal.entry.size.max`

## Mar 08 2021 SIG: AI & Alluxio
- @maobaolong reported JNI-fuse@2.4.1-3 was verified using hcfs; also proposed a UGI module for FUSE to get user/group info.
- @apcc999 presented the latest progress of FUSE on Worker: read path (complete), write path (WIP)
- @apc999: 2.5.0-1 release in plan with a lot of fuse enhancement in a week or two
- Qianxi Zhang: reported high FUSE CPU utilization on small file dataset
- Stephen Pu: will create an issue on incorrect file sizes after trying local fs as UFS

## Mar 02 2021 SIG: AI & Alluxio
- Stephen Pu and @LuQQiu/@apc999 discussed tests plan for Alluxio JNI test results (via VDBench)
- aim to have improved read path ready to test by next week 

## Feb 23 2021 SIG: Presto & Alluxio
- Robinhood team discussed embedded journal, raised code-read performance issue. Alluxio team will investigate
- distributedLoadTable CLI to load table: phase1 merged contributed by @JySongWithZhangCe
- dispatch conf file on mount by @maobaolong: blocked by review

## Feb 22 2021 SIG: AI & Alluxio
- @LuQQiu updated the latest effort to implement combined FUSE and Worker
- @maobaolong presented the latest effort to make JNI-FUSE an independent module [pull/12883](https://github.com/Alluxio/alluxio/pull/12883)
- Stephen Pu discussed Alluxio JNI test results (via VDBench) - [raw results](https://drive.google.com/file/d/1oEBt7ebGce2q8kAL9NK97Vu8JjuM8D4f/view?usp=sharing)
    - @apc999 will resolve the confusing message on master logs
    - @LuQQiu will follow up embedded journal issue

## Feb 15 2021 SIG: AI & Alluxio
- Stephen Pu discussed Alluxio JNI test results (via VDBench) - [raw results](https://drive.google.com/file/d/1iSyFZABSt8E54a8QXawPzPl2n-Z663lS/view?usp=sharing)

## Feb 09 2021 SIG: Presto & Alluxio
- @hycsam discussed their use case in Robinhood and test embedded journal with 2.4.1-2

## Feb 08 2021 SIG: AI & Alluxio

- @LuQQiu presented her design of consolidating Alluxio FUSE process with Worker process 
as described in https://github.com/Alluxio/alluxio/issues/12830, [Design doc](https://docs.google.com/document/d/1hdI5LPAPN-NPEYhcxdw47yGyP4GdyzJRf98oawJx0rA/)
- @maobaolong/@apc999 discussed the pros/cons of JNI-FUSE vs JNR-FUSE with [notes (in Chinese)](https://docs.qq.com/doc/DZXZyZXVxaVhVQ2tl)