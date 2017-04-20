Back to [[Performance Group]]

<hr>
# Information

This page is intended to maintain information about planned benchmarks

# Index

* <a href=#comprehensive>Comprehensive Benchmark Grids</a>
* <a href=#stability>Stability Tests</a>
* <a href=#fiducial>Fiducial Benchmark Grids</a>
* <a href=#automated>Automated Benchmarks</a>
* <a href=#spark>Spark Testing</a>
* <a href=#schedulers>+S Testing</a>
* <a href=#todo>TODO: List of Benchmarks Planned or in Progress</a>

<hr>

# <a name="comprehensive">Comprehensive Benchmark Grids</a>
These are grids of short-running benchmarks intended to fully characterize major releases of RiakTS/RiakKV, for internal evaluation and for use by marketing/sales.  

Here x's refer to parameters that we would iterate over for each DB type, so this list will have to be edited to have benchmark grids complete in a reasonable timeframe.  We may also want to do a very liberal grid to begin with, then pare down the list as we gain understanding about which parameters simply don't matter.

Blue x's indicate links to test results for the corresponding configurations.  Click on these links to see the relevant results and discussion.

<center>

|                  |                  |                         |TS |KV |Cass|
|------------------|------------------|-------------------------|---|---|----|
| **Server**       |                  |                         |   |   |    |
|                  | Nodes            |   range                 | x | x |  x |
|                  | Ring Size        |   range                 | x | x |  x |
|                  | Worker Pool Size |   range                 | x | x |    |
|                  | Nval             |   1, 3                  | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riak_ts_latency">x</a> | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riakkv_latencies">x</a> |  x |
|                  | Backend          |   bitcask, leveldb      |   | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riakkv_latencies">x</a> |    |
|                  | Buckets          |   normal, w1c           |   | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riakkv_latencies">x</a> |    | 
|                  | AAE/Read repair  |   on, off               | x | x |    |
| **Client**                                                                 |
|                  | Nodes            |   range                 | x | x |  x |
|                  | Threads          |   range                 | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riak_put_characterization">x</a> | x |  <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#cass_put_characterization">x</a> |
|                  | Batching         |   range                 | x |   |  ? |
| **Data**                                                                   |
|                  | Loading          |   even/hot-spot         | x | x |  x |
|                  | Write Order      |   sequential/random     | x | x |  x |
|                  | Size             |   range                 | <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riak_put_characterization">x</a> | x |  <a href="https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#cass_put_characterization">x</a> |
| **Query**                                                                  |
|                  | Length           |   range (rows/query)    | x |   |  x |
|                  | Topology         |   rangescan/quanta      | x |   |  x |
|                  | Complexity       |   simple/complex        | x |   |  x |
| **Test Load**                                                              |
|                  | Operation Type   |   write/read/mixed      | x | x |  x |
|                  | Load Balance     |   TS-only/hybrid TS+KV  | x |   |    |
| **OS**                                                                     |
|                  | Hyperthreading   |   on/off                | x | x |  x |
|                  | Kernels          |   needs enumerating     | x | x |  x |

# <a name="stability">Stability Tests</a>
These are long-running versions of subsets of the above, to test long-term performance.  My first pass would be (for each of RiakTS, RiakKV and Cass):

|                  |                  |                         |
|------------------|------------------|-------------------------|
| **Server**       |                  |                         |
|                  | Ring Size        |   5                     |
|                  | Worker Pool Size |   default (8?)          |
|                  | Nval             |   3                     |
|                  | Backend          |   leveldb               |
|                  | AAE/Read repair  |   off                   |
| **Client**                                                    |
|                  | N Client         |   max for load type     |
|                  | Batching         |   1                     |
|                  | Encoding         |   optimal               |
| **Data**                                                      |
|                  | Loading          |   even                  |
|                  | Write Order      |   sequential            |
|                  | Size             |   default               |
| **Query**                                                     |
|                  | Topology         |   rangescan             |
|                  | Complexity       |   simple                |
| **Load Type**                                                 |
|                  | Write            |   write/read/mixed      |
| **OS**                                                        |
|                  | Hyperthreading   |   default               |

</center>

For example, the list above would imply 9 tests total (three load types x three DB types) to establish baselines, then 3 tests per DB type for each major release.

# <a name="fiducial">Fiducial Benchmark Grids</a>
These are small automated grids of short-running benchmarks, for builds or release candidates, to ensure that performance has not degraded.  These will be a subset of the Comprehensive Benchmark grids above.  My first pass:

|                  |                  |                         |TS |KV |
|------------------|------------------|-------------------------|---|---|
| **Server**       |                  |                         |   |   |
|                  | Ring Size        |   5                     |   |   |
|                  | Worker Pool Size |   def (8?)              |   |   |
|                  | Nval             |   3                     |   |   |
|                  | Backend          |   default               |   |   |
|                  | AAE/Read repair  |   default               |   |   |
| **Client**                                                            | 
|                  | N Client         |   max for load type     |   |   |
|                  | Batching         |   1, max                | x |   |
|                  | Encoding         |   PB/TTB                | x |   |
| **Data**                                                              |
|                  | Loading          |   even                  |   |   |
|                  | Write Order      |   sequential            |   |   |
|                  | Size             |   default               |   |   |
| **Query**                                                             |
|                  | Topology         |   rangescan/quanta      | x |   |
|                  | Complexity       |   simple/complex        | x |   |
| **Load Type**                                                         |
|                  | Write            |   write/read/mixed      | x | x |
| **OS**                                                                |
|                  | Hyperthreading   |   default               |   |   |

For example, the above list would imply 50 benchmarks for a release candidate (2^4 x 3).  If each test were 5 minutes, this could in principle be accomplished in ~5 hours, 10 if we double the time to account for settling overhead.

# <a name="automated">Automated Benchmarks</a>
These are quick automated benchmarks for performance evaluation of code changes.  Here x's refer to values that should be configurable via our automation framework.  These would be run as-configured and as-needed by developers.

|                  |                  |                         |TS |KV |
|------------------|------------------|-------------------------|---|---|
| **Server**       |                  |                         |   |   |
|                  | Ring Size        |   value                 | x | x |
|                  | Worker Pool Size |   value                 | x | x |
|                  | Nval             |   value                 | x | x |
|                  | Backend          |   bitcask/leveldb       |   | x |
|                  | AAE/Read repair  |   on/off                | ? | x |
| **Client**                                                            | 
|                  | N Client         |   value                 | x | x |
|                  | Batching         |   value                 | x |   |
|                  | Encoding         |   PB/TTB                | x |   |
| **Data**                                                              |
|                  | Loading          |   even/hot-spot         | x | x |
|                  | Write Order      |   sequential/random     | x | x |
|                  | Size             |   short/long            | x | x |
| **Query**                                                             |
|                  | Topology         |   rangescan/quanta      | x |   |
|                  | Complexity       |   simple/complex        | x |   |
| **Load Type**                                                         |
|                  | Write            |   write/read/mixed      | x | x |
| **OS**                                                                |
|                  | Hyperthreading   |   default               |   |   |

# <a name="spark">Spark Testing</a>

Yang has done some testing of RiakTS using the riak spark connector.  Tests are summarized in 
<a href="https://gist.github.com/erikleitch/862d64de2244d014301a">Yang's Slides on Spark testing</a>.  

The upshot of her testing is that while Riak yields the best throughput on Spark SQL queries, CPU usage for writes was significantly higher than with Cassandra (3x).  For reference, the riak configuration she used for testing is captured <a href="https://gist.githubusercontent.com/erikleitch/862d64de2244d014301a/raw/6801900dd34a9e4141edccdc182ca8f1fc54a0d6/riak.ts.conf">here</a>.

During our phone conversation of 9 March 2016, we decided that we'd like to see the following tests:

* **Monitor CPU usage during YCSB tests with Riak + Cass on generated data**, as a baseline comparison of CPU usage during writes.
  If we see significantly higher CPU usage for Riak, look at CPU usage with PB encoding vs TTB encoding, to isolate how much of this difference could be coming from the encoding.  We expect TTB to use significantly less CPU than PB encoding, and all of Yang's tests have necessarily used the java client, which only does PB encoding

* **Monitor CPU usage during YCSB tests with Riak + Cass on TWC data**, as a test of whether CPU usage is different for differently structured data (or differently ordered data)

These tests are now complete, and I've created a sheet summarizing the results <a href="https://docs.google.com/spreadsheets/d/1eIElJlS8sGWw6f8f5HkGacuI-ET-YsSbu8PUTNHIgtw/edit#gid=0">here</a>.

The upshot is:

 * in our standard write tests, driven by YCSB on SoftLayer, Riak CPU usage for nval=1 is only 69% higher than Cass for generated data

 * for TWC data, the ratio is even a bit lower, about 1.48

 * for nval=3, the CPU usage becomes comparable (ratio of 1.1), at least for generated data.  Interestingly,  this is because the CPU usage for Riak stays almost constant from nval=1 to nval=3, while usage for Cass increases by about 40%

So the short answer is that while we see some higher usage with Riak vs Cass (i.e., for nval=1), we see nothing like the 3x that Yang is seeing with the Spark connector.   

I don't recall what nval Yang used, but I'm guessing it was a default value, probably nval=3, in which case these tests suggest that most of that 3x CPU usage is specific to her test configuration.

# <a name="schedulers">+S Testing</a>

_Last updated 25 Aug 2016 by Erik Leitch_

As detailed by Matthew <a href=https://github.com/basho/leveldb/wiki/riak-tuning-2>here</a> and in the Eng demo from 25 Aug 2016, changing the number of erlang schedulers via the +S parameter can have a significant impact on performance.  Based on a limited set of tests, discussed <a href=https://github.com/basho/basho_bench-results/wiki/Leveldb-2016-Q3>here</a>, Matthew's recommendation is _reduce "+S x:x" by one for every six logic CPUs in the server_.  

As a counterpoint, I ran some 5-node cluster tests in SL-B, to step +S from 10 to 18 (max) while loading with TS writes, and found that performance peaked at a lower value (13) than this recommendation would suggest (15):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/splot.png)

Magenta and cyan traces are two iterations of 5-minute tests with AAE turned off.  The green trace is a 15-minute test with AAE turned on (we get significantly lower throughput with AAE turned on, but I've normalized the curves to be the same at +S = 13:13, showing that they peak for the same +S value).  The yellow band in the plot is the range of results I get if I let erlang <a href=http://erlang.org/doc/man/erl.html#+S>make its own decisions about +S</a>, which were pretty optimal in this test case.   See the link for an explanation of what erlang does by default.

During the eng demo (recordings posted <a href=https://sites.google.com/a/basho.com/handbook/basho/library/basho-talks?pli=1>here</a>, direct video <a href=https://drive.google.com/a/basho.com/file/d/0B-IsB8-rthy7UERYRnhCZzg1LXM/view>here</a>), we discussed how to expand on these tests to develop enough of an understanding of the impact of +S that we can make a definite recommendation for its use with Riak.  Matthew's work suggests that we should see the effects of +S fairly immediately, so our thought is to:

* define a list of specific tests we want to see, in terms of cluster size, platform and loading
* for each test, use a standard configuration for Riak.  This should include:
  * nval=3
  * AAE on
  * expiry off
  * fixed object size for writes (800 bytes, from mv), fixed query size for queries (what nrow?)
  * fixed # of client threads
  * hyperthreading on
* for each test in that list, iterate over +S to find where throughput peaks up, say from #CPU to #CPU/2, in steps of 2 for efficiency (Nyquist sampling :))
* for each test, also look at latencies

The following table is a start to capturing the list of tests that we think we should do:

| Cluster Size     | Platform  | Configuration           |  Workload                 |        
|-----------------:|:----------|-------------------------|---------------------------|
| 5-node           | SL-PHYS   | standard (see above)    | 100% KV PUT               |
| 5-node           | SL-PHYS   | standard (see above)    | 100% KV GET               |
| 5-node           | SL-PHYS   | standard (see above)    |  10% KV PUT, 90% KV GET   |
| 5-node           | SL-PHYS   | standard + hyperthreading off |  10% KV PUT, 50% KV GET   |
| 5-node           | SL-PHYS   | standard + 10x obj size |  10% KV PUT, 90% KV GET   |
| 5-node           | SL-PHYS   | standard + bitcask      |  10% KV PUT, 90% KV GET   |
| 5-node           | SL-PHYS   | standard + bitcask + AAE off |  10% KV PUT, 90% KV GET   |
| 5-node           | SL-VM     | standard (see above)    |  10% KV PUT, 90% KV GET   |
| 10-node          | SL-PHYS   | standard (see above)    |  10% KV PUT, 90% KV GET   |
| 5 + 5-node (repl)| SL-PHYS   | standard (see above)    |  10% KV PUT, 90% KV GET   |
|                  |           |                         |                           |
| 5-node           | SL-PHYS   | standard (see above)    | 100% TS PUT               |
| 5-node           | SL-PHYS   | standard (see above)    | 100% TS QUERY             |
| 5-node           | SL-PHYS   | standard (see above)    |  90% TS PUT, 10% TS QUERY |
| 5-node           | SL-PHYS   | standard + 10x obj size |  90% TS PUT, 10% TS QUERY |
| 5-node           | SL-VM     | standard (see above)    |  90% TS PUT, 10% TS QUERY |
| 10-node          | SL-PHYS   | standard (see above)    |  90% TS PUT, 10% TS QUERY |
| 5 + 5-node (repl)| SL-PHYS   | standard (see above)    |  90% TS PUT, 10% TS QUERY |

**Notes**
* MV suggested 6-12 KV GETs per PUT, so I've changed the KV ratio to be 90%/10%
* I believe TS usage will be more or less the opposite -- 10%/90% QUERY/PUT
* We discussed more complex scenarios on the eng demo call, like search, handoff and mapreduce jobs.  I would vote that we get through the simple tests in the table first, as short-running tests, then look at these scenarios.

# <a name="todo">List of Benchmarks Planned or in Progress</a>

| Item |Description |Priority | Details | Blockers | Who | Status |
|:-----|:-----------|---------|:--------|----------|-----|--------|
|1|Rebaseline KV 2.2 against 2.0.7|HIGH|Requested by KV Team.<br> Yokozuna tests in support of 2.2 release<br>_BB driver_|none | Brian |complete| 
|2|Long-duration KV 2.2 tests|HIGH|Requested by KV Team.<br>  To investigate compaction effects at large data load, in support of 2.2 release. <br>_any driver, 100% PUT loading_| throttle/AAE investigation|Brian |in progress| 
|3|Long-duration TS1.4 tests, no expiry|HIGH| to investigate compaction effects at large data load, as with KV<br>_any driver, 100% PUT loading_|none-test should proceed asap to see if TS has the same issues as KV, with AAE turned off| Bill | in progress| 
|4|Quick check of riak_ee kv_ts_merge branch|HIGH|Requested by Brett<br>Compare kv_ts_merge branch against TS1.4 with TS-only workloads (PUT and QUERY) to make sure that merge hasn't broken anything|none| Brian/Bill | todo|
|5|Long-duration TS1.4 tests, expiry enabled|MODERATE| Separate from above to isolate expiry effects.<br>_any driver, 100% PUT loading_|none - test should proceed whenever test 3 above is resolved | Bill | todo| 
|6|RiakTS and Cass PUT throughput grid, v2|MODERATE|To compare relative performance under YCSB instead of SJB, obtain maximum perf numbers on SL<br>_YCSB, 100% PUT, nthread x ncol x cellsize_ | none | Erik | in progress |
|7|RiakTS PUT grids with batching |MODERATE| To find performance max with batching, optimal batch size for given ncol x cellsize<br>_YCSB, 100% PUT_| none | Erik | todo |
|8|RiakTS and Cass QUERY throughput grid|MODERATE|To compare relative performance under YCSB.<br>_YCSB, fixed ncol x cellsize, nthread x nrow_ | YCSB driver query work|Erik | todo |
|9|Cassandra YCSB Testing |MODERATE|Baseline Cassandra on new TimeSeriesWorkload in YCSB|None|Brian|todo|
|10|ZFS recommendations for KV |LOW| Requested by Pavel, see details here: https://bashoeng.atlassian.net/browse/DOC-671 | OS configuration on SL | Bill | todo |
|11|Bigsets testing | LOW|To verify that integration of bigsets build and BB driver works in basho-perf<br>_BB, any test load_ | none<br>_but how do we verify results?_| Brian | todo|
|12|+S testing | LOW|Requested by MvM.  Full characterization of +S impact on performance, as described <a href=#schedulers>here</a> | none | Bill | First-pass done, results inconclusive.  Investigation tabled while higher-priority items are being resolved|
|13|KV Latency 1/f noise|LOW|Investigate the origins of low-frequency (1/f) noise that limits the accuracy of comparisons across cluster configurations|none|Erik|todo|
|14|Multi-Backend vs Explicit Backend Testing|LOW|Measure the performance impact of multi-backend vs explicitly defining leveldb/bitcask|none|Brian|todo|
|15|Long-duration KV tests LZ4 vs snappy|MODERATE|Measure performance impact of LZ4 compression vs snappy with leveldb<br>Throughput with mixed PUT + GET workload<br>Requested by Charlie|should sort out if +S is required to stabilize/optimize leveldb performance prior to running|Bill|todo|