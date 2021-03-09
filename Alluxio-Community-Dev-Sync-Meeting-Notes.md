## Mar 09 2021 SIG: FUSE & Alluxio
- @maobaolong reported JNI-fuse@2.4.1-3 was verified using hcfs; also proposed a UGI module for FUSE to get user/group info.
- @apcc999 presented the latest progress of FUSE on Worker: read path (complete), write path (WIP)
- @apc999: 2.5.0-1 release in plan with a lot of fuse enhancement in a week or two
- Qianxi Zhang: reported high FUSE CPU utilization on small file dataset
- Stephen Pu: will create an issue on incorrect file sizes after trying local fs as UFS

## Mar 02 2021 SIG: FUSE & Alluxio
- Stephen Pu and @LuQQiu/@apc999 discussed tests plan for Alluxio JNI test results (via VDBench)
- aim to have improved read path ready to test by next week 

## Feb 23 2021 SIG: Presto & Alluxio
- Robinhood team discussed embedded journal, raised code-read performance issue. Alluxio team will investigate
- distributedLoadTable CLI to load table: phase1 merged contributed by @JySongWithZhangCe
- dispatch conf file on mount by @maobaolong: blocked by review

## Feb 22 2021 SIG: FUSE & Alluxio
- @LuQQiu updated the latest effort to implement combined FUSE and Worker
- @maobaolong presented the latest effort to make JNI-FUSE an independent module [pull/12883](https://github.com/Alluxio/alluxio/pull/12883)
- Stephen Pu discussed Alluxio JNI test results (via VDBench) - [raw results](https://drive.google.com/file/d/1oEBt7ebGce2q8kAL9NK97Vu8JjuM8D4f/view?usp=sharing)
    - @apc999 will resolve the confusing message on master logs
    - @LuQQiu will follow up embedded journal issue

## Feb 15 2021 SIG: FUSE & Alluxio
- Stephen Pu discussed Alluxio JNI test results (via VDBench) - [raw results](https://drive.google.com/file/d/1iSyFZABSt8E54a8QXawPzPl2n-Z663lS/view?usp=sharing)

## Feb 09 2021 SIG: Presto & Alluxio
- @hycsam discussed their use case in Robinhood and test embedded journal with 2.4.1-2

## Feb 08 2021 SIG: FUSE & Alluxio

- @LuQQiu presented her design of consolidating Alluxio FUSE process with Worker process 
as described in https://github.com/Alluxio/alluxio/issues/12830, [Design doc](https://docs.google.com/document/d/1hdI5LPAPN-NPEYhcxdw47yGyP4GdyzJRf98oawJx0rA/)
- @maobaolong/@apc999 discussed the pros/cons of JNI-FUSE vs JNR-FUSE with [notes (in Chinese)](https://docs.qq.com/doc/DZXZyZXVxaVhVQ2tl)