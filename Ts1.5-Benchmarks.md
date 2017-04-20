Back to [[Established Benchmarks]]

<hr>

# <a name="ts1.5">Benchmarks for TS1.5 Release Candidates</a>
_Last updated 12 December 2016 by Erik Leitch_

* <a href=#ts1.5_put>TS1.5 vs TS1.4 Put-path Comparison</a>
* <a href=#ts1.5_query>TS1.5 vs TS1.4 Normal Query-path Comparison</a>
* <a href=#ts1.5_limittest>LIMIT Investigation (Query Buffer Performance)</a>
* <a href=#ts1.5_desc>ASCENDING/DESCENDING Keys Investigation</a>
* <a href=#ts1.5_blob>BLOB Datatype handling</a>

**<a name=ts1.5_put>TS1.5 vs TS1.4 Put-path Comparison</a>**

First I investigated PUT-path consistency between TS1.5 (rc1) and TS1.4, running benchmarks measuring latency while writing single rows of data, over a grid of # columns per row and # bytes per column.  Tests were run locally, on my laptop.  During a complete run, the latency at each grid point (i.e., for each value of (ncol, nbytes)) is averaged over 100-1000 iterations of the put path.  In all, 10 iterations of the PUT-path latency grid were run, and the results are summarized in the following plot, showing (left panel) TS1.4 PUT-path latency, (middle panel) TS1.5 PUT-path latency, and (right panel) fractional difference (TS1.5 - TS1.4)/(TS1.4).  

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputcomp_ts1.4v1.5.png)

Also shown in the right panel is the mean fractional difference over the entire grid (+1%), the accumulated chi-squared difference over the grid, and the probability to exceed under the null hypothesis (i.e., p-value).

_There is some evidence that the PUT-path latency has increased between TS1.4 and TS1.5 (large chi-square value and tiny PTE), but the difference is quite small (1%) and I am not worried about it, given the difficulty in nailing down low-frequency (1/f) noise in these measurements._

**<a name=ts1.5_query>TS1.5 vs TS1.4 Normal Query-path Comparison</a>**

Next I compared QUERY-path performance between TS1.5 (rc5) and TS1.4, for both single-quantum queries and multi-quanta queries.  Tests were run on a 5-node cluster on Softlayer-B.  At each grid point, 10,000 rows of data are written for table with Ncol columns in the schema, and queries are issued that return Nrows of data (up to 10,000).

For single-quantum queries, the quantum is set so that all 10,000 rows are contained within a single quantum. As shown below, TS1.5 single-quantum queries approach 2x faster than TS1.4 single-quantum queries (due to the change from MSGPACK to TTB encoding):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquery_ts1.4_ts1.5_scmp.png)

For multi-quanta queries, the quantum is set so that 100 rows are contained within a single quantum.  Queries with Nrow <= 100 are therefore single-quantum queries, and Nrow > 100 are multi-quanta queries, up to 100-quanta queries for Nrow = 10,000.  As shown below, TS1.5 multi-quanta queries approach 4x faster than TS1.4 multi-quanta queries (due to the parallel-decode change + TTB encoding):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquery_ts1.4_ts1.5_mcmp.png)

_These improvements are a bit smaller than the maximum reported in my original prototype testing.  That max may have been an anomalous measurement during the original testing, since the average behaviors appears to be similar between the two sets of tests_

**<a name=ts1.5_limittest>LIMIT Investigation (Query Buffer Performance)</a>**

Also with TS1.5rc5, I tested query-buffer performance, by executing single-quantum queries with and without an imposed LIMIT condition.  The results are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/ts1.5_qbuf_perf.png)

Invoking query buffers has a dramatic effect on the query latency:

* For small queries, the query latency goes up by factors of 10-30x, dominated by the setup time of the leveldb files (an additive floor, independent of query size)
* For large queries, the query latency tends to a factor of several x, dominated by the time to write the data to leveldb files (scales with query size)

I've confirmed the origin of the additional latencies in these two regimes with direct profiling of the qbuf path, from which I reproduce two plots below: the top is the profile for a 100-row query, demonstrating that 66% of the latency comes from `do_get_or_create_qbuf`, the bottom is for a 10000-row query, demonstrating that by 10,000 rows, 74% of the latency is coming from `do_batch_put`

<img src=https://github.com/erikleitch/basho-perf-scripts/blob/master/images/qbuf100.png width=500>
<img src=https://github.com/erikleitch/basho-perf-scripts/blob/master/images/qbuf10000.png width=500>

**<a name=ts1.5_desc>ASCENDING/DESCENDING Keys Investigation</a>**

ASC/DESC keys are tested by executing puts and queries, for the same data organized in ASCENDING order (normal order) or DESCENDING order (new feature). 

Results for PUTs are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputlatency_ts1.5_desc.png)

The results for queries are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerylatency_ts1.5_desc.png)

_Put results indicate that PUT latency increases by 10% with keys in descending order.  Query results are consistent with no change in latency between ascending and descending order (delta is 0%)_

**<a name=ts1.5_blob>BLOB Datatype handling</a>**

BLOB datatype handling is tested by executing puts and queries, for the same data, where all varchar fields are replaced with blob data types (new feature). 

Results for PUTs are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputlatency_ts1.5_blob.png)

The results for queries are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerylatency_ts1.5_blob.png)

_Neither PUT nor QUERY results indicate any significant change between VARCHAR and BLOB handling (small changes, and results are more or less consistent with noise)_
