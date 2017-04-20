Back to [[Performance Group]]

<hr>

# Information
This page is intended to collect together information about existing benchmarks of the Riak codebase

# Index

* [[Benchmarks for TS1.6 Release Candidates|https://github.com/erikleitch/basho_perf_wiki/wiki/Ts1.6-Benchmarks]]

* [[Benchmarks for TS1.5 Release Candidates|https://github.com/erikleitch/basho_perf_wiki/wiki/Ts1.5-Benchmarks]]

* [[Benchmarks for TS1.4 Release Candidates|https://github.com/erikleitch/basho_perf_wiki/wiki/Ts1.4-Benchmarks]]

* <a href=#riaktsput>RiakTS Put-Path Benchmarks</a>

   * <a href=#riaktsputinternal>Internal</a>
   * <a href=#twc>TWC</a>
   * <a href=#samsung>Samsung</a>
   * <a href=#riak_put_comprehensive>Comprehensive study of RiakTS Put-Path</a>
      * <a href=#riak_put_characterization> Characterization of RiakTS Throughput</a>
      * <a href=#cass_put_characterization> Characterization of Cassandra Throughput</a>
      * <a href=#riak_v_cass> Throughput Comparison of RiakTS with Cassandra</a>
      * <a href=#riak_ts_latency>Characterization of RiakTS Put-Path Latency</a>
        * <a href=#ts_latency_nval>Effect of n_val</a>
        * <a href=#ts_latency_dataorg>Effect of data organization</a>
        * <a href=#ts_latency_wdw>Effect of w/dw</a>

 * [[Scalability Study for eBay|https://github.com/erikleitch/basho_perf_wiki/wiki/Ebay-POC]]


 * <a href=#ts_cass_compare_put>Riak TS vs Cassandra Put Path</a>
 * <a href=#ts_cass_compare_query>Riak TS vs Cassandra Query Path</a>
 * <a href=#ts_multiquanta_query_compare>Riak TS Multi-Quanta Query</a>

* <a href=#riaktsquery>RiakTS Query Benchmarks</a>

 * <a href=#riaktsqueryinternal>Internal</a>

* <a href=#riakkv>RiakKV Benchmarks</a>

    * <a href=#riakkv_latencies>RiakKV Mean Latency Measurements</a>
        * <a href=#kv_latency_general>General observations</a>      
        * <a href=#kv_latency_nval>Effect of n_val</a>
        * <a href=#kv_latency_bucket>Effect of bucket type</a>
        * <a href=#kv_latency_backend>Effect of backend type</a>
        * <a href=#kv_latency_aae>Effect of AAE</a>
        * <a href=#kv_latency_record>Effect of record pattern matching</a>

    * [[RiakKV Latency Distribution Measurements|https://github.com/erikleitch/basho_perf_wiki/wiki/Kv-Latency-Distributions]]

    * <a href=#sweeper_tests>Sweeper Testing</a>
    * <a href=#long_term_sweeper_tests>Long Term Sweeper Testing</a>
    * <a href=#listbucket_221> List Bucket Testing against 2.2.1</a>
    * <a href=#leveldb_write>LevelDB Write Benchmarking</a>

<hr>

# <a name="riaktsput">RiakTS Put-Path Benchmarks</a>

## <a name="riaktsputinternal">Internal</a>
From Oct 2015 - Feb 2016, we concentrated on benchmarking the write performance of RiakTS.  Tests for internal benchmarking and relative performance have focused on a standardized write-only test, using generated timeseries data and ingest loading that is spread evenly around the ring.  Tests were performed on our Boston colo, AWS and Softlayer, using both basho_bench and YCSB frameworks.  Full results are maintained in the <a href="https://docs.google.com/spreadsheets/d/12iMIUp_5Kh4FnKop9YMpxp7n6N4a0mXcnl7Uqx4AFN8/edit#gid=430259279">Time Series Write Performance Testing Results</a> spreadsheet.

A high-level description of the data schema, testing procedure and some relevant results can be found in Heather's
<a href="https://docs.google.com/document/d/1wBkx_qhYeITg0mT3tR2Z5BhlVHBP0sOMvbFPJfA2Y00/edit#heading=h.w4ftm3lde5rb">summary for marketing and sales</a>, while more detailed descriptions, comprehensive results, and selected analysis can be found in the <a href="https://drive.google.com/drive/u/0/folders/0B1Vej_gVmT2mUmhZTEduQnBJeEk">RiakTS Performance Drive</a>.

Some relevant results are summarized below

| Version    | Harness   | Where    | Nclient (total) | Batch size | Ops/sec | (Ops/sec)/node |
|------------|-----------|----------|-----------------|------------|---------|----------------|
| TS 1.1     | BB        | SL-A     | 4096            | 1          | 138 K   | 28 K           |
| TS 1.1     | BB        | SL-A     | 4096            | 50         | 181 K   | 36 K           |
| TS 1.2     | BB        | SL-A     | 4096            | 1          | 136 K   | 27 K           |
| TS 1.D     | BB        | SL-A     | 4096            | 50         | 373 K   | 75 K           |
| Cass 2.2.1 | BB        | SL-A     | 4096            | 1          | 133 K   | 27 K           |

_NB: TS 1.D refers to development version of TS that includes new modifications to how batches are handled in the vnode_

In summary:

* _TS 1.X performs as well as Cassandra in terms of ops/sec with no batching_
* _TS 1.X provides significantly higher write throughput than Cassandra when batching is used_
* _Batching improvements for TS 1.D more than double the batching performance_

## <a name="twc">TWC</a>
At IBM's request, a targeted series of benchmarks was also run for The Weather Company (TWC) in Jan 2016, using actual TWC data and a deployment platform similar to their production system.  Documents describing the data, testing and results can be found in the <a href="https://drive.google.com/drive/u/0/folders/0B1Vej_gVmT2mb1FNeTdsQmx4RW8">TWC Performance folder</a>.

Some relevant results are summarized below

| Version    | Data | Harness   | Where    | Nclient (total) | Batch size | Ops/sec | (Ops/sec)/node | Writes/sec |
|------------|------|-----------|----------|-----------------|------------|---------|----------------|------------|
| TS 1.1     | GEN  | YCSB      | SL-A     | 2048            | 1          | 198 K   |  40 K          | 1.4 M      |
| Cass 2.2.1 | GEN  | YCSB      | SL-A     | 2048            | 1          | 158 K   |  32 K          | 1.1 M      |
| TS 1.1     | WU   | YCSB      | SL-A     | 2048            | 1          | 101 K   |  20 K          | 1.6 M      |
| Cass 2.2.1 | WU   | YCSB      | SL-A     | 2048            | 1          | 44 K   |  9 K          | 0.7 M      |

In summary:

* _Riak outperformed Cassandra by 25% with sequential generated data (GEN)_
* _Riak outperformed Cassandra by more than a factor of 2 with non-sequential WeatherUnderground data (WU)_

## <a name="samsung">Samsung</a>
A targeted series of benchmarks and functional tests were also run for Samsung in Feb 2015.  Documents describing the data, testing and results can be found in the <a href="https://drive.google.com/drive/u/0/folders/0B1Vej_gVmT2mc1VGaTBnWnlKUU0">Samsung Performance folder</a>.

<hr>
## <a name="riak_put_comprehensive">Comprehensive Study of RiakTS Put Path</a>
_Last updated 20 July 2016 by Erik Leitch_

As of July 2016, we've started a comprehensive set of benchmarks to compare RiakTS performance With Cassandra performance under controlled circumstances.  Results will be maintained here as they become available.

As a first step in this process, I've focused on establishing put-path performance baselines for both Riak and Cassandra, using Bill's basho-perf benchmarking framework to run tests on the Softlayer-B cluster (see https://github.com/basho-labs/basho-perf), with Brian's simple-java-benchmarking tool (i.e., SJB: see https://github.com/BrianMMcClain/simple-java-benchmark) as the test harness.

All tests use:

* a 5-node server cluster configuration, with 4 client nodes
* put-only workload, evenly divided among the client connections and designed to spread the data evenly around the ring
* a limitation of these initial tests was that the SJB harness could only generate tables with up to 15 columns, so that was the maximum tested.  In the next round of tests, I'll push this up to where writes/sec turn over for both Riak and Cass for small data sizes (see below)
* another limitation is that accurate CPU usage was not available for these tests, something we also intend to fix for the next iteration

For both Riak and Cassandra, a 3-D grid of tests was run over the number of client threads [32, 64, 128, 256], the number of columns per row [1, 5, 10, 15], and the number of bytes per column (i.e., 'cellsize') [1, 10, 100, 200, 500].  

In each test, the table schema consisted of three primary-key fields [varchar, varchar, timestamp], followed by the specified number of columns per row, always as a varchar field (because for testing, it is easy to resize a varchar to an arbitrary size).  In riak, the table schema for N columns per row would look schematically like this:

```
CREATE TABLE GeoCheckin (
        myfamily    varchar   not null,
        myseries    varchar   not null,
        time        timestamp not null,
        field1      varchar,
        ...
        fieldN      varchar,
        PRIMARY KEY ((myfamily, myseries, quantum(time, 15, 'm')), myfamily, myseries, time))
```

Note that this also avoids set and map types, which are not handled by Riak, and may cause additional processing in Cassandra beyond what is done for elemental types.

### <a name="riak_put_characterization">Characterization of RiakTS Put Path (Throughput)</a>
**Summary results for RiakTS (nval=1) are presented below.**  Columns are ops/sec, writes/sec and bytes/sec, indicating operations/sec achieved by the system, number of individual data items written to disk per second, and total number of bytes written to disk per second, respectively.  Rows are in order of increasing cellsize, or number of bytes per column in a TS table row.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/riak.png)

A few observations:

* For all cellsizes, these tests bracketed a global maximum in ops/sec (i.e., there is not a configuration of these particular parameters that would lead to better performance)
* For all cellsizes, global performance maximum was achieved for ~64 threads per client node _NB: this particular result is SJB-specific.  Maximum performance may be achieved for a different number of threads under a different Java harness (e.g., YCSB), and for different clients (e.g., erlang client running under Basho Bench)_
* In terms of operations/sec, not surprisingly the maximum performance is achieved for the smallest per-operation writes: 64 threads x 1 column/row x 1 bytes/column, yielding just over 120K ops/sec.
* This maximum is, however, fairly shallow with increasing number of columns, which means that in terms of total writes/sec, we actually achieve the best performance for the largest number of columns/row tested (15), about 1.6M writes/sec.  _NB: write performance increased continuously as the number of columns was increased, suggesting that we should extend the tests beyond 15 columns to see where the actual maximum occurs_
* In terms of total bytes/sec written to disk, best performance is achieved for larger cellsizes, specifically for 64 threads x 5 column/row x 500 bytes/column, yielding just over 142 MB/sec.  Note that this corresponds to writing ~2.5 KB TS objects.
* In terms of total bytes/sec written to disk, performance starts to decline after 5 columns/row x 500 bytes/column, independent of the number of threads

I've since extended the same tests to examine performance for up to 500 columns, shown below (note that columns is now a logarithmic scale):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/riak_put_extended.png)

Observations:

* The sampling in column-space is coarse, so I wouldn't put too much stock in the detailed shapes of these surfaces, but it seems pretty clear that our write performance maxes out somewhere in the neighborhood of 120-140 MB/sec, and that that where that maximum occurs simply shifts to lower ncol as the cellsize is increased.  This fact tells me that the performance is probably dominated by the handling of large data records in the backend, and not by manipulation of large numbers of columns.

* In terms of writes/sec, performance continues to increase (to about 12 M/sec) to the maximum table size that can currently be created in TS (about 500)

**Shown below is the comparison of RiakTS performance with nval=1 to nval=3.**  Note that I've rotated the plots from the previous ones ('threads' axis is flipped) so that the difference can be better seen.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/riak_nval3.png)

Observations:
* From nval=1 to nval=3, peak operational throughput declines by 29%, from 121K ops/sec to 94K ops/sec, for the same configuration of threads and columns (64 threads x 1 column/row x 1 byte/column)
* From nval=1 to nval=3, peak write throughput declines by 23%, from 1.6M writes/src to 1.3M writes/sec, for the same configuration of threads and columns (64 threads x 15 columns/row x 1 byte/column)
* Until cellsize=100, the decline in performance from nval=1 to nval=3 is fairly constant (in ops/sec) for all numbers of columns/row, leading to a roughly constant ~30% decline in performance across all metrics
* At cellsize=100, nval=3 bytes/sec performance turns over at 10 columns/row (1KB/object), a leveling of performance that we don't see until 15 columns/row at cellsize 200 for nval=1 (3KB/object)
* By cellsize=200, nval=3 performance has maxed out at 54MB/sec, compared to 142MB/sec for nval=1.  This is not surprising, given that the server is writing a factor of 3x data per put for nval=3.

### <a name="cass_put_characterization">Characterization of Cassandra Put Path (Throughput)</a>
**Summary results for Cassandra (replication factor=1) are presented below:**

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/cass.png)

Observations:

* Once again, the tests bracket a global maximum in ops/sec, so there is not a combination of these parameters that would lead to better performance
* Performance for Cassandra peaks around 64 client threads per client node, then tapers off slowly as more client threads are added.  The global max in ops/sec occurs for 64 threads x 1 column/row x 1 byte/column, around 84K ops/sec.
* In terms of writes/sec, performance continues to rise as the number of columns is increased, to about 0.94M writes/sec (for 128 threads x 15 columns/row x 1 byte/column), suggesting that these tests should be continued above 15 columns/row, as with the Riak tests.
* In terms of bytes/sec written to disk, performance continues to rise with increasing cellsize until 500 bytes/column, maxing out at about 153 MB/sec for 64 threads x 10 columns/row x 500 bytes/column.
* In terms of bytes/sec, performance starts to decline after 10 columns/row x 500 bytes/column, independent of number of threads.

### <a name="riak_v_cass">Comparison of RiakTS and Cassandra (Throughput)</a>
The series of results discussed above for RiakTS nval=1 are overplotted with the Cassandra benchmarks below for comparison:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/riak_v_cass.png)

Observations:

* Performance for both Riak and Cass is maximized in these tests for the same number of client connections, suggesting that there isn't a large disparity between CPU usage of the Riak/Cass Java clients.  Note however that we do not yet have CPU usage numbers available for these tests, so it is not clear if the performance maximum is a limitation on the client side (we've maxed out the client nodes although there is still spare capacity on the server nodes), a limitation on the server side (the client nodes may have spare capacity but the server is processing client requests as fast as it can), or both.
* In terms of ops/sec, Riak achieves a maximum throughput that is 40% higher than Cassandra.  In terms of writes/sec, Riak achieves 70% higher max throughput than Cassandra.  
* For all cellsizes up to 500 bytes/column, Riak achieves better performance than Cassandra in terms of ops/sec, writes/sec and bytes/sec to disk, for _all_ configurations of threads and columns/row
* At the largest cellsize tested, Riak's performance declines more steeply than Cassandra's as the number of columns is increased (beyond 5 columns/row Cassandra achieves better ops/sec throughput than Riak at 500 bytes/column).  This leads to 10% higher overall bytes/sec rate compared to Riak, but only for this particular region of parameter space.

### <a name="riak_ts_latency">Characterization of RiakTS Put-path Latency</a>
_Last updated 24 August 2016 by Erik Leitch_

**<a name="ts_latency_nval">Effect of n_val</a>**

Here I describe tests to measure the behavior of RiakTS latencies, for TS PUTs.  All tests were run in riak_test, on a single machine, in either a single-node (nval=1) or 3-node cluster (nval=3), and using the erlang client to connect to Riak.  All tests have been run against the TS branch riak_ts-rc-1.3.0 of riak_ee.  These tests were run by generating TS buckets containing a variable number of varchar fields ('Columns' in the plots below), then populating each bucket with variable-size data ('Bytes per column' in the plots below).

Results are shown below, for both nval=1 and nval=3

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tslatency_cmp_nval1_nval3.png)

Observations:
  * As with KV (see <a href=#riakkv_latencies>RiakKV Latency Measurements</a> below), there is an inflection point below which the latency is approximately flat, and above which the latency scales with data size
  * The inflection point is roughly the same as for KV, around 100KB/put, and for TS the inflection is roughly constant with total number of bytes written to disk (i.e., not bytes per column), so where this inflection occurs shifts to smaller number of bytes/column as the number of columns increases.  For example, the inflection shifts from ~100KB/column for 1 column per table row, to ~1KB/column for 100 columns per table row.  More on this below.
  * The latency floor is approximately a factor of two lower for TS than for KV (~300 microseconds for TS, compared to ~700 microseconds for KV at nval=1), comparable to the KV write-once latency.  This is presumably due to the fact that like KV w1c PUTs, TS PUTs do not require a read before writing.

**<a name="ts_latency_dataorg">Effect of data organization</a>**

To investigate whether column handling has any significant impact on the latency in the put-path, I specifically examined the latency as a function of number of columns, where the total number of bytes per write was conserved.  (i.e., if writing 100 bytes/col for ncol=1, I wrote 10 bytes/col for ncol=10, 50 bytes/col for ncol=20, and so on)  These tests are shown below.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tslatency_splits_cmp_nval1_nval3.png)

Observations:
  * As noted above, the latency floor is roughly a factor of 2 lower than for KV, as with KV w1c PUTs.
  * The introduction of multiple columns is a small effect compared to the data size.  I.e., the latency is roughly the same (to better than 10% anyway) for the same total number of bytes written to disk, regardless of how many columns that total number of bytes is split into.  That tells me that the column handling is subdominant to the overall processing of the total data volume on the put-path.
  * Between nval=1 and nval=3, the latency increases by about 60% for small data loads, decreasing to 30% by 1MB per put.

**<a name="ts_latency_wdw">Effect of w, dw</a>**

Similar tests were done fixing n_val=3, but changing the value of the w and dw parameters.  As noted in slack/email chains, I've found that TS buckets ignore the default values for parameters like n_val, w and dw that may be set in riak.conf, and must instead be explicitly set in the options when `riak-admin bucket-create` is invoked.

Furthermore, inspection of the code shows that the effective value of w always defaults to the max of (w, dw), so if dw > w, the setting for w will be ignored.  Thus to change w, you must ensure that w >= dw.  The effect of changing w for fixed n_val=3 is shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputlatency_wdw_nval3.png)

As can be seen from the two lower panels of the plot, each increment of +1 in w corresponds to a ~10% increase in latency on the PUT path.  (The top panel is simply a sanity check, where I split a set of 20 grid runs, all with w=1, into two halves and differenced them.  The difference, as indicated by chi-squared ~ N, is consistent with zero)

# <a name="ts_cass_compare_put">Riak TS vs Cassandra Put Path</a>
_Last updated 16 January 2017 by Brian McClain_

A comparison grid of benchmarks was performed on Riak TS 1.5 and Cassandra 2.2.6 (work is in progress to get this upgraded to a newer version) using YCSB (branch "cassts") and the Basho-developed TimeSeries workload. These tests compared the effect on throughput when adjusting two variables: thread count and column count. Thread counts of 32, 64, 128, 256 and 512 were tested against filed counts of 1, 10, 50 and 100

The key that was generated was a combination of a sequentially increasing timestamp, the hostname of the test harness machine and a unique id per thread running the YCSB process. This guarantees each operation is writing a unique key and is never overwriting an existing key.

The rest of the data is simply a random varchar string of 10 characters, with the number of fields being dependent on the number of columns for each particular test.

The test can be reproduced with the following test configuration

```
YCSB = {
    branch=cassts
    workload=com.yahoo.ycsb.workloads.TimeSeriesWorkload

    readproportion=0
    updateproportion=0
    scanproportion=0
    insertproportion=1

    fieldcount=[1, 10, 50, 100]
    fieldlength=10

    threadcount=[32, 64, 128, 256, 512]

    maxexecutiontime=60
}
```

**Riak TS Results**
[Raw Log](https://github.com/erikleitch/basho_perf_wiki/blob/master/benchmarks/ts_1_5-vs-cassandra/riak_ts-grid.out)
![ts_1_5_results](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/ts_vs_cass/ts_1_5_grid.png)

**Cassandra Results**
[Raw Log](https://github.com/erikleitch/basho_perf_wiki/blob/master/benchmarks/ts_1_5-vs-cassandra/cassandra-grid.out)
![cass-results](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/ts_vs_cass/cassgrid.png)

What we can determine from these results is while the difference in performance of Riak TS and Cassandra is lower at rows that contain less cells/less data, as this grows, Riak scales better and the difference in performance grows larger. Both databases experience an impact on overall through put as the amount of data written increases, as expected, but Cassandra seems to be largely impacted by a large number of cells.

# <a name="ts_cass_compare_query">Riak TS vs Cassandra Query Path</a>
_Last updated 1 February 2017 by Brian McClain_

A similar test to that of the put path was performed on Riak TS and Cassandra's Query path. A grid of tests were performed comparing multiple scan-lengths (number of rows returned per query) and thread count. Additionally, a second grid of tests was performed on RiakTS doing single-key reads rather than a scan size of 1 across multiple thread counts. This was done to compare the performance of scans vs directly reading a key.

As the results are harder to visualize at larger scan-sizes, the raw numbers are also provided

**Riak TS Query Results**

![ts_1_5_query_results](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/ts_vs_cass/ts-query-grid-plot.png)

| Thread Count | Scan Size | Throughput (Ops/s)  |
|-------------:|----------:|--------------------:|
| 64  | 1    | 18779.6896972397015 |
| 64  | 10   | 17756.998099369834  |
| 64  | 100  | 9521.0547914843789  |
| 64  | 1000 | 5302.1135574723231  |
| 128 | 1    | 22795.508005571255  |
| 128 | 10   | 16683.1237294638857 |
| 128 | 100  | 9056.2131357707696  |
| 128 | 1000 | 5468.6520814992710  |
| 256 | 1    | 18281.3560421886505 |
| 256 | 10   | 16059.9476441757428 |
| 256 | 100  | 7730.7047691392223  |
| 256 | 1000 | 5510.0243324068171  |
| 512 | 1    | 21958.6101284737654 |
| 512 | 10   | 16747.7733316687214 |
| 512 | 100  | 8380.7850522597622  |
| 512 | 1000 | 7485.0452155838977  |


**Cassandra Query Restuls**

![cassandra_query_results](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/ts_vs_cass/cassandra-query-grid-plot.png)

| Thread Count | Scan Size | Throughput (Ops/s)  |
|-------------:|----------:|--------------------:|
| 32           | 1         |  68176.211587041693 |
| 32           | 10        |  26462.609197046292 |
| 32           | 100       |  3151.9915112189442 |
| 32           | 1000      |  818.35288195903599 |
| 64           | 1         | 84555.385226728279  |
| 64           | 10        | 26840.0897580142935 |
| 64           | 100       | 3017.9884301736714  |
| 64           | 1000      | 663.93294117742168  |
| 128          | 1         | 97111.053110732305  |
| 128          | 10        | 26541.630215412000  |
| 128          | 100       | 2946.1555047225028  |
| 128          | 1000      | 640.54445893325906  |
| 256          | 1         | 95917.192499773439  |
| 256          | 10        | 25940.931855624715  |
| 256          | 100       | 2915.80766784597587 |
| 256          | 1000      | 629.34274340396088  |
| 512          | 1         | 86550.314802590895  |
| 512          | 10        | 25881.297707931141  |
| 512          | 100       | 2788.3057853915956  |
| 512          | 1000      | 560.91002323378216  |

**RiakTS Single-Key Reads**

| Thread Count | Throughput (Ops/s)  |
|-------------:|--------------------:|
| 64 | 116,474 |
| 128 | 148,056 |
| 256 | 134,884 |
| 512 | 133853 |

**Conclusion**

These results are about on par with what we would expect. For smaller scan-sizes, Cassandra holds the edge over RiakTS, but as the result set grows, RiakTS gains an advantage over Cassandra. In these tests, this break point in the size of the result set is between 100 and 1000 rows.

Additionally, unsurprisingly, single-key writes are measurably quicker than scans of size 1

# <a name="ts_multiquanta_query_compare">Riak TS vs Cassandra Multi-Quanta Queries</a>
_Last updated 3 February 2017 by Brian McClain_

A grid of tests were performed in order to determine the impact on performance when queries spanned multiple quanta. Tests were performed on RiakTS 1.5 using YCSB (from the "cassts" branch). Keys were a composition of a timestamp, hostname and thread ID to ensure unique keys per operation when loading data.

The goal was for each query to span the same number of quanta as there were host machines. In this case, 5 host machines and 4 benchmark machines were used, and as such, data was loaded and queried so that 5 quanta would be read from per query. For example, for queries of scan-size of 10, each quanta would contain 2 keys. For a scan-size of 100, each quanta would contain 20 keys.

**Riak TS Multi-Quanta Query Results**

![ts_multiquanta_results](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/multiquanta/multiquanta-ts.png)

| Thread Count | Scan Size | Multi-Quanta Throughput (Ops/s) | Single-Quanta Throughput (Ops/s) |
|-------------:|----------:|--------------------------------:|---------------------------------:|
|           64 |        10 | 17,521.61 | 26,840.09 | 
|          128 |        10 | 16,441.22 | 26,541.63 |
|          256 |        10 |  | 25940.93 |
|          512 |        10 | 15,953.21 | 25,881.30 |
|           64 |       100 | 9,026.81 | 3,017.99 |
|          128 |       100 | 8,923.02 | 2,946.16 |
|          256 |       100 | 7,752.06 | 2,915.80 |
|          512 |       100 | 8,287.52 | 2,788.31 |
|           64 |      1000 | 5,754.24 | 663.93 |
|          128 |      1000 | 5,482.44 | 640.54 |
|          256 |      1000 | 5,356.44 | 629.34 |
|          512 |      1000 | 7,516.03 | 560.91 |


## <a name="riaktsqueryinternal">Internal</a>
As of Feb 2016, we are starting to benchmark query performance of RiakTS.  Test descriptions and results will be linked here as they become available.  For now, Brian is keeping results in the RiakTS folder, in a
<a href="https://docs.google.com/spreadsheets/d/1_SXwftppTk5DYtrHsLNX5bOOIm5oAeBp8Td3qggJa5Y/edit#gid=0">spreadsheet of Riak query benchmark results</a>.

# <a name="riakkv">RiakKV Benchmarks</a>

## <a name="riakkv_throughput">RiakKV Throughput  Benchmarks</a>
As of March 2016, benchmarks of RiakKV 2.0.6 and 2.0.7 are being updated in <a href="https://docs.google.com/document/d/1s5lkiWt3R-ppAambfmeQUhk_3wudQQneL_JmMCPcrRU/edit">Performance Testing Plan - 2.0.7/2.2.0</a>.

## <a name="riakkv_latencies">RiakKV Latency Measurements</a>
_Last updated 30 August 2016 by Erik Leitch_

I've now run some extensive tests to get measurements of KV latencies for both reads and writes.  All tests were run in riak_test, on a single machine, in either a single-node (nval=1) or 3-node cluster (nval=3), and using the erlang client to connect to Riak.  The tests discussed below targeted KV functionality _only_, and were run against the riak-2.1.4 branch of riak_kv.

Results are shown below.  Each panel represents a different comparison test, indicated in the legend for that panel.  Red traces compare PUT latencies, blue traces compare GET latencies.  For each test, the top subplot shows the _average_ latencies over 40 iterations of the test.  In the bottom subplot of each test, the shaded intervals show the _ratio_ of the latencies in each comparison test (again, red for PUTs, blue for GETs), where the shaded interval indicates the uncertainty on the calculated ratio.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/kvlatency_cmp.png)

<a name="kv_latency_general">**General Observations**</a>

* In all cases, latencies are flat and below 1ms (10^3 micro-seconds in the plots) for data sizes < 10KB
* In all cases, there is an inflection point around 100KB data size, where the latency starts to scale linearly with data size (a ~straight line in my log-log plots)
* By 10MB data size, the PUT latency is around a 1/10th of a second.
* GETs are typically 60% faster than PUTs.

 I suspect that the < 1ms floor in the latency below 10KB reflects the cost of message passing/FSM spawning   through the erlang layer, and that the inflection point at 100KB is where the latency switches from being dominated by this infrastructure cost to being dominated by processing of the actual data payload.  A detailed profile of both the PUT and GET paths would be revealing.

<a name="kv_latency_nval">**Effect of n_val**</a>

* Latencies for nval=1 are typically 30-40% lower than nval=3 (see top left panel)
* The reduction in latency for n_val=1 is constant for both PUTs and GETs below the inflection point, but converge on a lower value above it, where the latencies are dominated by handling of the data in the backend rather than the erlang layer.

<a name="kv_latency_bucket">**Effect of bucket type**

* GET latencies for write-once buckets are the same as for normal buckets.  This is not surprising, since both normal GETs and w1c GETs behave in the same way (and write-once GETs _do_ in fact compare results across replicas in the same way as normal GETs).
* PUT Latencies for write-once buckets are about a factor of 1.7 lower than for normal buckets (lower left panel).  This also makes sense, since w1c PUTs do not require a read before writing the value.  Since, as noted above, GETs are roughly 60% of the PUT latency, this means that normal PUTs should take about 1.6x the w1c PUT.
* Above the inflection point, the ratio of PUT latencies increases, making the bucket operations roughly the same.

<a name="kv_latency_backend>**Effect of backend type**</a>

* GET latencies for leveldb and bitcask are quite similar, both in absolute terms, and behavior with data size (see upper right panel)
* PUT latencies are 10-15% higher with bitcask than with leveldb over most of the object sizes probed in these tests.  At the largest object size (10 MB), there is some indication that bitcask may be marginally faster for PUTs (~5%).

<a name="kv_latency_aae">**Effect of AAE**</a>

* As seen in the lower right panel, turning AAE on increases the PUT latency by ~10% in short-duration write tests
* Turning AAE on had no effect on GET latencies

<a name="kv_latency_record">**Effect of Record pattern matching**</a>

_Last updated 10 October 2016 by Erik Leitch_

In the context of discussing coding standards at the Eng meetup last week in Burlington, we wondered what the impact might be of replacing explicit pattern matching on records with calls to record accessor functions.  

To test it, Torben prepared a simple test branch of riak_kv where explicit `?KV_PUT_REQ` mentions have been replaced by corresponding accessor/creator functions.  I did some quick tests during the meetup to profile the impact of those changes:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/kvlatency_record_cmp.png)

As shown above, I find that the difference is undetectable to the accuracy of my tests (diff < 30 micro-seconds).  Any additional latency _should_ be independent of the contents of the put message (ie, data size), but I ran comparisons over a 1B to 10MB range to verify.

I've separately run 5 iterations of throughput tests in YCSB on a 3-node cluster in Softlayer (softlayer-dev-a).  For the same configuration of client threads, nval, etc, branches develop-2.2 and the test branch yield (writes ops/sec):

|Branch     | Trial1 | Trial2 | Trial3 | Trial4 | Trial5 | Mean      |
|:----------|--------|--------|--------|--------|--------|-----------|
|develop-2.2|8055    |  8102  | 8035   | 7986   | 8005   | 8037 +- 18|
|test       | 8035   | 7651   | 8090   | 8033   | 8015   | 7965 +- 71|

The difference in the mean is 72 +- 89, less than 1%, and consistent with zero.

# <a name="sweeper_tests">Sweeper Testing</a>
_Last updated 9 January 2017 by Brian McClain_

There were two main goals when comparing sweeper performance to a 2.2 KV baseline:

1. Overall performance was, at the very least, comparable and
2. Sweeper did not cause spikey/unpredictable performance in either throughput or latency

|   | 2.2 | Sweeper RC |
| --- | --- | --- |
| **AAE Off/TTL Off** | [58,801](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1483984682552&var-duration=2%3A00%3A54&var-system_cpu_usage=42.17&var-avg_throughput=58%2C801.00+ops%2Fsec&var-system_disk_usage=0.74&var-comment=riak_kv-basho_bench&to=1483992056619&var-id=4JXPS9KX) | [57,675](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1483650412019&var-duration=2%3A00%3A55&var-system_cpu_usage=42.98&var-avg_throughput=57%2C675.00+ops%2Fsec&var-system_disk_usage=0.71&var-comment=riak_kv-basho_bench&to=1483657787598&var-id=4JQBHD1Q) |
| **AAE On/TTL Off** | [45,174](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1483735650288&var-duration=1%3A00%3A16&var-system_cpu_usage=81.00&var-avg_throughput=45%2C174.00+ops%2Fsec&var-system_disk_usage=2.22&var-comment=riak_kv-basho_bench&to=1483739386905&var-id=4JR7FWNW ) | [44,998](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1483999928523&var-duration=1%3A00%3A18&var-system_cpu_usage=81.04&var-avg_throughput=44%2C998.00+ops%2Fsec&var-system_disk_usage=2.17&var-comment=riak_kv-basho_bench&to=1484003666916&var-id=4JX07JDU) |
| **AAE Off/TTL On** | N/A | [59,371](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1483667808561&var-duration=2%3A00%3A52&var-system_cpu_usage=42.37&var-avg_throughput=59%2C371.00+ops%2Fsec&var-system_disk_usage=0.81&var-comment=riak_kv-basho_bench&to=1483675181138&var-id=4JQQPAWW) |
| **AAE On/TTL On** | N/A | [46,067](http://localhost:53000/dashboard/db/system-overview?var-ClusterName=softlayer-a&from=1488229036424&var-duration=1%3A00%3A16&var-system_cpu_usage=82.04&var-avg_throughput=46%2C067.00+ops%2Fsec&var-system_disk_usage=1.92&var-comment=riak_kv-basho_bench&to=1488232772596&var-id=4MN3U813) |

_Note: The AAE+TTL test was reran as it was discovered that the wrong sweeper configuration was used, however results remain nearly identical_

The branches used for the tests were **riak_ee-2.2.0** for the 2.2 tests and **nem-sweeper-test-build** for the sweeper tests. The tests were ran using the **sweeper** branch of basho_bench, each test running for 60 minutes, using the riakc_pb driver. For tests that exercised TTL, the "put_ttl" operation was used, with the `obj_ttl` configuration parameter set to 15 seconds. For tests that did not leverage TTL, the "put" operation was used. Additionally, sweeper was set to run every 60 seconds for tests with sweeper enabled.

The keys generated for test is simple a random integer generated uniformly, and the data used for this workload is a random 100 byte binary value. Both of these are standard to basho_bench and not specific to the sweeper or TTL testing.

For example, the following config would have been used to exercise the TTL operation

```
{mode, max}.
{duration, 60}.
{concurrent, 512}.
{report_interval, 1}.
{operations, [{put_ttl, 1}]}.
{driver, basho_bench_driver_riakc_pb}.
{key_generator, {int_to_bin_bigendian, {uniform_int, 10000000}}}.
{value_generator, {fixed_bin, 100}}.
{obj_ttl, 15}.
```

For the sweeper tests, the following was included in the `advanced.config` file of each RiakTS node

```
{riak_kv,
               [{storage_backend, riak_kv_eleveldb_backend},
                {delete_mode, immediate},
                {tombstone_grace_period, 30},
                {reap_sweep_interval, 30},
                {obj_ttl_sweep_interval, 60},
                {anti_entropy_expire, 60000},
                {sweep_tick, 60}, 
                {anti_entropy_build_limit, {100, 1000}},
                {anti_entropy_tick, 60000}
               ]
   }
```

The numbers above suggest that sweeper does not have a significant performance on overall performance, but to determine impact on the predictability of performance, the performance over time must be investigated. First, we wanted to compare a baseline performance test on the sweeper build performing standard Riak KV writes, with sweeper enabled performing TTL writes

**2.2 Baseline - AAE Off**
![2.2-baseline](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/2.2-baseline.png)
![2.2-baseline-cpu](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/2.2-baseline-cpu.png)

**Sweeper Branch - AAE Off/TTL Off (Baseline)**
![sweeper-baseline](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-baseline.png)
![sweeper-baseline-cpu](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-baseline-cpu.png)

(EML) This was just a sanity-check that the KV2.2 branch and sweeper branch performance with AAE and TTL disabled 
were similar, and they are -- latencies and throughput show pretty much the same amplitudes and behavior with time.  _NB: There's obviously an issue with the time-resolved collectd CPU stats and the summary printed on the CPU graphs (there's a factor of ~2 scaling somewhere), but we believe the time-resolved trace to be correct, and the point of including those is to demonstrate that the traces looks similar in both cases_

**Sweeper Branch - AAE Off/TTL On**
![sweeper-ttl](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-ttl.png)
![sweeper-ttl-cpu](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-ttl-cpu.png)

From this we can conclude that TTL does not have a significant impact on performance predictability.  

(EML) That is, turning TTL on does not introduce detectable spikes in CPU usage, and if anything appears to slightly decrease latency/increase throughput w.r.t. the baseline.  (Note that Brian did verify TTL functionality by requesting keys after the expiry period and verifying that they were not found)

Additionally, we tested 2.2 AAE vs Sweeper AAE (without leveraging TTL), to determine the performance impact of sweeper itself

**2.2 AAE On**
![2.2-aae](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/2.2-aae.png)
![2.2-aae-cpu](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/2.2-aae-cpu.png)

**Sweeper Branch - TTL Off/AAE On**
![sweeper-aae](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-aae.png)
![sweeper-aae-cpu](https://github.com/erikleitch/basho_perf_wiki/raw/master/images/benchmarks/sweeper/sweeper-aae-cpu.png)

From this, we can also determine that sweeper does not hav a significant impact on performance or its predictability.

(EML) Turning AAE on in the sweeper branch does not introduce detectable spiking in the CPU usage, and shows very similar behavior to KV2.2 with AAE enabled.  But in both cases, turning AAE on impacts performance in the same way -- the average latency increases by about 30% (from ~35ms to 45ms) and the throughput drops by a similar factor.


# <a name="long_term_sweeper_tests">Long Term Sweeper Testing</a>
_Last updated 15 March 2017 by Brian McClain_

A four-day test was ran on the nem-sweeper-test-build riak_ee branch to test expiry performance over time with a more realistic TTL. Keys were set to expire after 1h, and Riak was configured to run sweeper once an hour. The overall throughput resulted in **44,345 ops/s**, which when compared to the 1hour test (46,067 ops/s) only results in a 4% performance loss, which is common in longer tests and can be attributed to larger compactions being performed in the leveldb layer. In fact, speaking only from experience of previous tests on KV, this drop in performance over time is actually less than it usually is, perhaps from the fact that we're expiring keys constantly and the database never grows too large, instead of constantly growing over the course of the test.

![sweeper_4d_cpu](https://github.com/erikleitch/basho_perf_wiki/blob/master/images/benchmarks/sweeper/4d_cpu.png)
![sweeper_4d_disk](https://github.com/erikleitch/basho_perf_wiki/blob/master/images/benchmarks/sweeper/4d_disk.png)

# <a name="listbucket_221">List Bucket Testing against Riak 2.2.1</a>
_Last updated 10 March 2017 by Brian McClain_

[RIAK-3151](https://bashoeng.atlassian.net/browse/RIAK-3151) aimed to prove that a proposed patch to Riak KV over top of 2.2.1 improved the performance of a list bucket operation and made the performance more in line with bucket count rather than key count/bucket size, as well as see under what scenarios it's appropriate to use list bucket in production. For this test, two variables were iterated over

* Bucket Count
* Key Count

The tests were performed against the 2.2.1 tag of riak_ee and the "bmm_multibucket" branch of riak_ee, using the "bmm_multibucket" branch of basho_bench. A modification to basho_bench was made to add a "bucket_count" parameter, which would evenly spread writes across the specified number of buckets. Then, an operation was added to basho_bench named "listbuckets" that simply called the list bucket operation.

**Riak 2.2.1 Mean List Bucket Latency**
![Riak 2.2.1 Mean List Bucket Latency](https://github.com/erikleitch/basho_perf_wiki/blob/3582546cee49d971284dcf6a39fd78018f675a11/images/benchmarks/listbuckets/2-2-1_mean.png) 

**Patched Version Mean List Bucket Latency**
![Patched Version Mean List Bucket Latency](https://github.com/erikleitch/basho_perf_wiki/blob/3582546cee49d971284dcf6a39fd78018f675a11/images/benchmarks/listbuckets/patch_mean.png)

The above results do indeed agree with the micro-benchmarks of the patch that the performance of list buckets now not only scales with bucket count rather than key count and bucket size (as was the case with the unpatched 2.2.1) but the performance is overall better, and raises the threshold in which the performance of list buckets is unadvised to use in production. 

# <a name="leveldb_write">LevelDB Write Benchmarking</a>
_Last updated 30 November 2016 by Bill Soudan_

While attempting to benchmark compaction performance over a long duration with a large amount of data (~2.5TB), we went down the rabbit hole of trying to understand TS 1.4.0 LevelDB write performance on our five machine physical cluster in Softlayer (Intel E5-2620 v3 @ 2.40GHz w/ 24 cores, one SSD, 64GB RAM).  These machines have 24 cores (12 hyperthreading), a lone SSD, 64GB of RAM.

![riak_ts-put-leveldb](Benchmarks/leveldb-write/riak_ts-put-leveldb.png)

Observations for an hour long test:

  * Performance starts out high, with a period of time where CPU is nearly maxed, and disk usage is low.
  * After a short period of time (~2 minutes for default configuration), disk I/O operations begin to queue, after which the system rebalances to a steady state with CPU at ~50%, disk utilization at ~80%, and -30% throughput drop from the initial phase.
  * CPU, disk, network, and throughput graphs are very jagged, with peaks and valleys rather than a smooth line.
  * [Drilling down](Benchmarks/leveldb-write/riak_ts-put-leveldb-single_host.png) into a single machine reveals even sharper jags for CPU and disk.  Typically, CPU and disk usage trade off, i.e. when CPU is high, disk usage is low, and vice versa.
  * There are periods when there is no user or system CPU usage, only I/O wait.

Our initial areas to investigate were:
  * Can we make the system use CPU and disk more effectively?
  * Why are the CPU/disk usage graphs so jagged?
  * Are both of these caused by LevelDB compaction/throttling?

## Comparison vs KV/Bitcask

We were curious how a heavy write load looks under bitcask.  TS obviously doesn't support bitcask, so we ran a write-heavy workload against KV:

* [riak_kv-put-bitcask](Benchmarks/leveldb-write/riak_kv-put-bitcask.png)
  * The initial 'high throughput' phase we see with TS/leveldb is not present.  The system immediately enters steady state at 90% CPU and 4% disk usage.
  * KV/bitcask is much better at using CPU, averaging 90% across the life of the test, but uses significantly less disk, at 4%.
  * Throughput is approximately 50% lower.
  * CPU and network utilization is consistent rather than jagged.  Disk usage is bursty, but there appears to at least be a consistent pattern.
  * KV/Bitcask causes the OS RAM cache to grow, whereas TS/LevelDB has no effect.

Future investigation:
  * What happens when cached RAM hits a ceiling?

## Comparison vs KV/leveldb

What about KV on LevelDB?

* [riak_kv-put-leveldb](Benchmarks/leveldb-write/riak_kv-put-leveldb.png)
  * The initial 'high throughput' phase is back, with high initial CPU and low disk usage.
  * After the initial phase, steady state is 17.12% CPU and 92.11% disk.
  * Performance is terrible, only 6.5% of TS/LevelDB.
  * But, steady state disk is basically pegged at 100% with only a few dips, in contrast to TS/leveldb which is extremely jagged.
  * CPU and network use is jagged.

## KV/Bitcask NIF

KV/Bitcask is all Erlang, whereas KV/LevelDB and TS/Leveldb is Erlang mixed with C++ threads.  Erik pointed out that we can use the Bitcask NIF to force the Bitcask engine to use Erlang mixed with C++ as well.

* [riak_kv-put-bitcask-nif](Benchmarks/leveldb-write/riak_kv-put-bitcask-nif.png)
  * There's an initial 'high throughput' phase similar to LevelDB.  Because we don't see this with regular Bitcask, it seems likely that something about the C++/Erlang split causes this.
  * Performance is only ~25% of regular KV/bitcask.
  * Steady state disk usage is mostly pegged at 100%, steady state CPU usage is ~20%, but we can very clearly see periods of CPU/disk tradeoff like in TS/LevelDB.

This is clearly a significant test -- we were able to replicate the problematic CPU/Disk tradeoff behavior from the LevelDB tests without using LevelDB.

## TS/LevelDB experiments

In addition, we ran a number of experiments against TS/LevelDB that turned into dead ends.

  * [Erik reworked TS to use asyncronous puts](Benchmarks/leveldb-write/riak_ts-put-leveldb-async-put-branch.png).  This decreased performance by ~22% without any appreciable benefit.
  * [Bill disabled the LevelDB throttling code](Benchmarks/leveldb-write/riak_ts-put-leveldb-disable-throttle.png).  There was no significant affect on performance or operation.
  * [Matthew provided an eleveldb version with improved throttling logic](Benchmarks/leveldb-write/riak_ts-put-leveldb-mv-delayed-bloom.png).  Again, no significant affect on performance.

## +S12:12 tests

We also re-ran some tests using the erl +S12:12 parameter to see if restricting the number of schedulers available to Erlang improved performance.

  * [The standard TS/LevelDB test with +S12:12](Benchmarks/leveldb-write/riak_ts-put-leveldb-S12.png) had a small performance penalty (~2.5%), but used significantly less CPU and disk (12% and 20% less, respectively)
  * [KV/Bitcask](Benchmarks/leveldb-write/riak_kv-put-bitcask-S12.png) had a larger performance penalty (~13%), and used significantly less CPU (~35%)
  * [KV/LevelDB](Benchmarks/leveldb-write/riak_kv-put-leveldb-S12.png) had a 20% performance improvement, and used approximately the same CPU and Disk.
  * [KV/Bitcask NIF](Benchmarks/leveldb-write/riak_kv-put-bitcask-nif-S12.png) had a significant performance improvement at 227%.  CPU and Disk need recalculated due to some anomaly.

## Summary

| Test                                  | Ops/sec | CPU % | Disk % | S12 Ops/sec | S12 CPU % | S12 Disk % |
|:--------------------------------------|---------|-------|--------|-------------|-----------|------------|
| riak_ts-put-leveldb                   |  80,992 | 50.00 |  78.02 |      79,095 |     38.02 |      57.36 |
| riak_kv-put-bitcask                   |  41,768 | 89.88 |   3.38 |      36,193 |     54.99 |       2.94 |
| riak_kv-put-leveldb                   |   5,479 | 17.12 |  92.11 |       6,614 |     15.91 |      88.22 |
| riak_kv-put-bitcask-nif               |  11,691 | 25.00 |  79.44 |      26,548 |  (?)31.88 |   (?)46.43 |   
| riak_ts-put-leveldb async-put         |  63,963 | 51.42 |  61.08 |
| riak_ts-put-leveldb disable-throttle  |  80,848 | 52.08 |  74.63 |
| riak_ts-put-leveldb mv-delayed-bloom  |  80,212 | 50.23 |  76.45 |

Conclusions:
  * The KV/Bitcask NIF test seems to indicate that LevelDB compaction/throttling is not the problem, rather, the interaction between the Erlang scheduler and external C++ is very suspect.
  * Changing the erlang +S scheduler parameters only improved performance for the KV/Bitcask NIF test.

Planned next steps:
  * Benchmark raw leveldb by writing the same data as TS.  We'll need to run many instances simultaneously to simulate the many parallel instances that TS uses.  This servers two purposes:
    1. What kind of performance should we expect without Erlang in the way, which will be useful in general as a baseline comparison, and
    2. Will we see the same jagged CPU/Disk usage?  This should identify whether the problem is in the LevelDB codebase or because of the Erlang/C++ interaction.
