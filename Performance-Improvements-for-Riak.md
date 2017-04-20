Back to [[Performance Group]]
<hr>

# Information
This page is meant to capture information about desired and actual performance improvements for Riak TS and Riak KV.

# Index

* RiakKV
  * <a href=#kv_2istreaming>Streaming folds prototype for 2i queries</a>

* RiakTS
  * <a href=#ts1.5>TS1.5</a>
  * <a href=#ts1.4>TS1.4</a>
  * <a href=#ts1.3>TS1.3</a>
  * <a href=#ts1.2>TS1.2</a>

<hr>
<a name=kv_2istreaming></a>
##Streaming-folds prototype for 2i queries

This issue is being tracked in JIRA: https://bashoeng.atlassian.net/browse/PERF-32 (and also https://bashoeng.atlassian.net/browse/RIAK-2950).  As detailed there, I put together a quick prototype of replacing iteration in 2i queries with streaming folds (ie, how queries are done in TS).  

I've finally had a moment to do some testing of that prototype, and preliminary results look promising:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/kv2iquery_prototype.png)

for large queries (queries returning > 1000 rows), my naive prototype tends to a factor of 2.5 faster than the normal iteration version (tests run on Mac OS with either single-node or 3-node cluster).  For each test, the cluster was prepopulated with Nkeys keys on disk (x-axis), with secondary indices ranging from 1-Nkey, and 2i queries were run against the cluster for queries of size Nrow (y-axis).  

Results show:

* latencies are independent of the amount of data on disk -- I would've thought it would scale, since I assumed we had to iterate over all keys on disk, but perhaps that assumption is wrong... investigating now.  

* the prototype is only faster than normal iteration for queries > 1000 indices.  That suggests either that the setup time for streaming folds queries is significant compared to the iteration time for short iterations (I seriously doubt this, based on early microbenchmarking of SF vs iteration, and the fact that setting up normal iterators also involves an eleveldb thread-swap), or that there's some asymmetry in the total number of keys that the two versions are folding over -- i.e., that iteration is somehow just folding over Nrow keys while SF is folding over all keys on disk for every query.  I didn't look into that level of detail when I implemented the prototype, so also investigating this now.

<hr>
<a name=ts1.5></a>
##TS1.5

### Known Opportunities for Improvement

* <a href=#sq_throttle>Lifting the sub-query throttle</a>
  * <a href=#testing>tl;dr</a>
* <a href=#parallel_decode>Parallelization of record decoding</a>
* <a href=#encoding>Change on-disk encoding</a>
* <a href=#reformat>Change on-disk format</a>

---

#### <a name=sq_throttle>Lifting the sub-query throttle</a>

_Last updated 23 November 2016, by Erik Leitch_

**Summary**

As discussed week before last, even with the parallel-decode change, there are a variety of back-pressure limits in the system that restrict the number of subqueries that can be run in parallel.  These restrictions will prevent us from achieving the maximum performance gain achievable with the parallel-decode change.  

As a first step in understanding whether we can redesign or relieve backpressure on the query path, we need to understand how it currently works.   

**Investigations**

I include below my notes about rate-limiting parts of that path:

* riak_kv_qry_sup:start supervisor spawns NumFSM query workers per node, set by timeseries_max_concurrent_queries, or 3 if not specified

* query comes in, riak_api_pb_server puts the request on the query queue, via riak_kv_qry_queue:do_push_query.  If no qry workers are available, and MaxQLen queries are already queued, returns overload error.  MaxQLen is set to timeseries_query_queue_length, or 15 if not specified.

* riak_kv_qry_worker threads pop queries off the queue whenever they are available.  When starting a query:  
   *  worker calls execute_query, splits into subqueries.
   * worker calls throttling_spawn_index_fsms on list of subqueries.  This checks if NRunning < SubqFsmSpawnThrottle.  If it is, worker calls riak_kv_index_fsm_sup:start_index_fsm() for the appropriate node in the coverage plan for that partition, if not, the worker treads water until the number of FSMs running drops below the throttle.  The throttle is hardwired to 5.

* Each index fsm spawns a riak_core_coverage_fsm with riak_kv_index_fsm
as the request.  Calls riak_core_vnode_master:coverage(), which
ultimately sends an event to riak_core_vnode, which sends an event to
riak_core_vnode_worker_pool via the proxy, which checks mailbox
against threshold and replies with 'dropped' msg if there are too many pending
messages.  Threshold is set by riak_core.vnode_overload_threshold, or 10000 if not specified.

* riak_core_vnode_worker_pool:ready receives the work, checks if the
pool is full.  If it is, it queues the work in the queue.  Queue
doesn't appear to have a limit.  Worker pool is set to riak_kv.worker_pool_size, or 10 if not specified

* when worker is available, calls riak_core_vnode_worker:handle_work.  This does a gen_server cast to riak_core_vnode_worker, which calls riak_kv_worker:handle_work.  riak_kv_worker:handle_work does the fold, calls the results ack function that was registered with the work, then calls finish fn.
    * results ack function calls back to the kv_index_fsm managing the
subquery to riak_kv_index_fsm:process_results, which calls
riak_kv_index_fsm:process_query_results, which sends results back to
the query worker, and then calls riak_kv_vnode:ack_keys to acknowledge
receipt.  So it doesn't wait for the query worker to do anything with
those results, just hands them off and responds.
    * riak_kv_index_fsm:process_query_results calls add_subquery_results,
which decrements the number of running fsms (note: before the FSM has
actually exited)
    * once the keys have been acknowledged, the vnode worker calls
finish_fold, and returns to the pool: finish_fold replies to the index
fsm that it's done, the fsm then replies to the kv_qry_worker that
it's done and exits.
    * When all subqueries have responded, The kv worker pops the next query
and wipes its state.

**Analysis**

1. We limit the number of queries each coordinator can simultaneously process.  That limit is configurable, but the default is arbitrary and _quite_ low -- 3.  This parameter restricts the total throughput of the system, since it limits the number of queries each coordinator can spawn in parallel.
2. We limit the number of queued queries to 15, which is configurable. In concert with the limit above, this restricts the total throughput of the system, by causing incoming queries to be dropped if they exceed a certain rate.
3. We limit the number of subqueries that can be spawned by each top-level coordinator query, hardwired to 5.  This restricts the minimum latency achievable for individual queries, by clamping the number of subqueries that can be spawned in parallel across the cluster.  The parameter is presumably designed to protect against overloading the coordinator riak_kv_qry_worker threads processing sub-query results returned from vnodes. That limit is not configurable, and arbitrarily set to a small number.
4. We limit the number of messages that can be sent to a vnode by the proxy.  That limit is configurable and the default is quite high -- 10000.  This mechanism already provides some protection against overloading the vnodes.

John Daily and I looked over this together, and the conclusion we came to is that 3. is the most significant limitation to achieving optimal query latency:
* on timescales relevant to TS1.5, it bears investigation whether this throttle can be relaxed.  
* if it has a significant impact on performance, it should be a configurable parameter
* rather than arbitrarily setting a limit, it would be better in the long run to replace the fixed limit with a dynamic backpressure mechanism: results ack fun in the vnode could be used, for example, to wait for an ack from the coordinator that it's ready to receive more results before sending them.  This would still allow the individual vnode folds to happen in parallel -- it would just mean that the vnode worker blocks until the coordinator gives it the go-ahead to send.

**<a name=testing>Testing</a>**

I've run some quick tests on a 5-node cluster on SoftLayer (SL-B) to verify that raising the throttle does in fact improve performance. results are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/subquery_throttle.png)

From left to right:

* Ratio of default query latency (msgpack encoding, single-quantum queries) to the single-quantum latency with ttb encoding. This is the improvement we would achieve even with single-quantum queries if we switched to TTB encoding. Max improvement of ~3x.

* Ratio of default query latency to multi-quanta latencies using msgpack encoding. This is the improvement that we will get with the parallel-decode change alone, but only for large queries that can be parallelized across the cluster. Max improvement of ~4x.

* Ratio of the default query latency to multi-quanta latencies using msgpack and increasing the sub-query throttle from 5 to 50. This is the improvement we can get with the parallel-decode change + increasing the throttle limit. Max improvement of ~5x.

* All of the above: ratio of default query latency to multi-quanta latencies using ttb and increasing the sub-query throttle. This the improvement we would achieve with the parallel-decode change, TTB encoding, and increasing the throttle limit. Max improvement of ~6x.

Because these tests were designed to measure query latency, rather than throughput, they consist of continuous queries issued serially to a single coordinator (ie, I'm not trying to max out the server CPU, just measure the round-trip completion times).  The maximum CPU usage during throttled queries was just over 1%.  With removal of the sub-query throttle, that usage increased to ~1.5%.  

The following table summarizes the relevant results, in terms of max performance gain on a 5-node cluster, for queries spanning a single quantum, and queries spanning multiple quanta.  In the table, PD signifies the parallel-decode change, SQ signifies lifting the sub-query throttle, and TTB signifies switching MSGPACK to TTB for the on-disk encoding format:

              | Single-Quantum Queries | Multi-Quanta Queries |
--------------|:----------------------:|:--------------------:|
PD only       | 1x                     | 4x                   |
PD + SQ       | 1x                     | 5x                   |
PD + SQ + TTB | 3x                     | 6x                   |

**What about TTB?**

After I proposed the parallel decode change, we decided not to go forward with the TTB encoding change, largely on the grounds that the different encodings (ttb for KV, msgpack for TS) would give us an efficient means of distinguishing KV records from TS records during iteration, while if we used TTB for both, we would have to perform an expensive inspection of the metadata to distinguish KV from TS keys.   

To verify these assumptions, and fully inform this decision, I've put together a prototype branch of eleveldb to compare:

1. iteration that just returns the key/val pair
2. iteration that returns the key/val pair _and_ record type, by inspecting the encoding flag in C++
3. iteration that returns the key/val pair _and_ record type, by inspecting the metadata in C++
4. iteration that returns the key/val pair, and determines the record type by inspecting the metadata of the returned object in erlang

In my tests, I've randomly generated metadata dictionaries containing 10 elements; for method 3, I force the C++ code to iterate over all 10 entries, regardless of the location of the "ddl" entry, to simulate worst-case timing (in practice we could stop the iteration for TS records after the "ddl" entry is encountered, reducing the total overhead).   The ratios to the default iteration time for 10M keys are shown below:

Ratio   | Mean        |
--------|-------------|
2/1     | 0.98 +- 0.01|
3/1     | 1.04 +- 0.01|
4/1     | 1.97 +- 0.04|

In conclusion, we can indeed use inspection of the encoding flag in C++ to differentiate KV from TS keys with little additional overhead (i.e., ratio of method 2 to method 1 is consistent with 1), but we can do it with only a few percent increase in overhead by inspecting the metadata in C++ instead (method 3 is only 4% additional iteration time over method 1), and either one is far preferable to inspecting the returned object in erlang, which incurs nearly a 2x overhead in iteration time.

My conclusion is that if we were to keep the TTB encoding, we would gain up to 3x in query latency for single-quantum queries, and up to 6x in query latency for multi-quanta queries _and_ incur at worst a 4% overhead in full-sync iteration times.

---

#### <a name=parallel_decode>Parallelization of record decoding</a>

_Last updated 8 November 2016, by Erik Leitch_

As noted on yesterday's TS mumble, I realized while looking into Sheffield's query latency issues that although for multi-quanta queries we are parallelizing the eleveldb folds across the cluster, we are _serially_ decoding the returned records at the coordinating vnode.  This means that for large queries, where the decoding dominates the query latency, we are essentially deriving no benefit from parallelizing queries. 

Yesterday I put together a test branch that pushes the decode down to the vnode, from which I anticipated a factor of > N speedup in query latency, where N is the number of physical nodes in the cluster, for queries spanning enough quanta that the subqueries are evenly distributed around the cluster.   As discussed on the mumble, there will be some disterl parsing cost involved in sending a decoded erlang term rather than an opaque binary, as well as a network cost from sending a larger chunk of data, but my expectation was that all of that was negligible compared to the decoding time.

Today I verified both that my prototype behaves as I expect, and that the extra handling cost is in fact negligible, at least for the parameter space I've probed so far.  All tests were run against a 3-node cluster on my laptop.  A reasonable assumption is that the cost of term parsing in disterl will be highest the larger the number of terms, so I generated table schema containing from 1 to 200 columns (the largest I can create without riak timing out for > 10000-row queries; note however that the largest we _can possibly_ create in current versions of TS is 511, so I think this is ballpark for 'normal' uses of riak).  All columns in the tests were 10 bytes long.

Shown below are query latencies for queries where all the data are contained in a single quantum (middle) and the same queries where the data are quantized to 100 rows (left), so that queries returning < 100 rows span a single quantum, but queries returning 1000 rows span 10 quanta, 10000 rows span 100 quanta, and so forth.  For queries spanning multiple quanta, the ratio rises to ~3 as expected.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerylatency_qcmp_prototype.png) 

The hump between Nrow = 1000 and Nrow = 10000 is just an interpolation artifact in the plot -- I've only sampled at 1000 and 10000, and the surface plot is doing a quadratic interpolation between them.  The ratio _does_, however, roll off a bit by Nrow = 10000 (to about 2.5x), I think just because this is a 3-node cluster where all nodes are running on the same physical machine, instead of a cluster of 3 actually distinct nodes.  I.e., for large numbers of quanta, the nodes are fighting with each other for the same resources, so the query is effectively partially serialized.

To verify that decoding at the vnode doesn't introduce any significant latency from the data-handling mentioned above, I also compared the latencies for single-quantum queries between TS1.4 and the prototype branch.  The ratio, shown below, is consistent with 1 (there is statistical noise in the measurement, so the ratio fluctuates about 1, but not in a systematic way):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerylatency_qcmp_single.png)

---

#### <a name=encoding>Change on-disk encoding</a>
 
As noted in our [investigations of the query path profile](https://github.com/basho/internal_wiki/wiki/Riak-Profiling#riaktsquery), 17% of the query path for large queries is consumed in the erlang msgpack-decoding of records returned from leveldb.  

We originally chose msgpack encoding based on micro-benchmarks of decoding at the C++ layer, before the erlang put or query paths were completed, which indicated that msgpack decoding in C++ was 2x faster than protobuff-decoding, and 4x faster than TTB decoding (see the comparison of encodings detailed [here](https://docs.google.com/document/d/1PNaiiBP-28Szljpi5owLMb2jKXOGpepOrsFQIbF4QcU/edit#heading=h.ec1gf58a64bk)

However, in the context of the TS query path, the entire C++ filtering process, including decoding the leveldb records, represents less than 2% of the total query-path time for large (1000-row) queries.  These results suggest that an encoding like TTB that may slightly less efficient in C++ but dramatically more efficient in erlang might yield better performance under typical query patterns.  

In branch perf/msgpack_test of eleveldb, I have re-implemented the full filtering path with TTB encoding replacing msgpack encoding, and find that it is indeed significantly faster than the end-to-end system with msgpack; in end-to-end tests run against a 5-node cluster on Softlayer, we confirmed that this branch performed 20% faster for typical queries. _Note that this change should also speed up the PUT path, because native TTB encoding is also faster in erlang than our msgpack implementation, but it has not yet been verified._

I would propose replacing msgpack encoding at the eleveldb interface with TTB encoding for the on-disk format.  We already include a prefix in the on-disk format that indicates what encoding has been used, so the change would be backward-compatible to any current version of TS.  Furthermore, the C++ code is already modularized to allow drop-in replacement with a data extractor that supports an alternate encoding, so the code changes are clean to implement.

_Updated 19 Oct 2016_

I've got a preliminary implementation of TTB encoding replacement done and performance-tested.  Branch is riak_ee/eml_replace_msgpack_encoding (changes touch eleveldb and riak_kv).  This branch does the following:

 * replaces msgpack with TTB as the default on-disk encoding format for TS data
 * instantiates C++ extractors for _either_ msgpack or TTB, and decodes individual records with the appropriate extractor depending on the encoding flag written with the data (NB: this removes the need to specify an encoding with the streaming fold options in erlang, and makes it backwards-compatible with data written by previous versions of TS).  Note also that the code in `riak_object.erl` is already backward-compatible, since it has always used the encoding flag to determine how to decode TS data.
 * I realized while doing this work that anytime secondary filtering is used, we decode the _entire_ record.  As a second-order improvement, this branch stops decoding after all fields specified in the filter have been encountered.

I've mocked up tests querying TS data with variable numbers of columns, variable number of bytes per column, and for queries returning a variable number of rows.  

The variable table schema consists of family, series and timestamp, followed by Ncol varchar fields, followed by a single integer field `myint`:

```
 CREATE TABLE GenN (
        myfamily    varchar   not null, 
        myseries    varchar   not null, 
        time        timestamp not null, 
        field1      varchar   not null, 
        field2      varchar   not null,
        ...
        fieldN      varchar   not null,
        myint       sint64    not null, 
        PRIMARY KEY ((myfamily, myseries, quantum(time, 15, 'm')), myfamily, myseries, time))
```

The fields `time` and `myint` are incremented by 1 for each record written to disk.  This allows me to issue queries that perform simple range-scans over arbitrary numbers of keys by selecting on `time`, and also to issue queries that force decoding of the entire record in C++ by additionally selecting on myint.

Shown below are query latencies for data spanning Ncol 1-50, 10 bytes per field, and queries spanning 1-100,000 rows.  Left panels in the plots are all using TS1.4 (with msgpack encoding), middle panels are eml_replace_msgpack_encoding branch using TTB encoding, and right panels are the difference in latencies (TTB - TS1.4).  

**TTB encoding dramatically improves large query performance**

The first two plots are for range-scan queries only -- no secondary filtering is being done here. The first shows the difference as a fraction of the TS1.4 latencies, and in the second I show the difference as actual milliseconds.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/msg_ttb_nofilter_frac_cmp.png)
![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/msg_ttb_nofilter_cmp.png)

A couple things to note:

* there are two query-latency regimes: for queries returning small numbers of rows (Nrow < 100), the latency is dominated by the infrastructure cost of processing the query, and setting up the index fsms.  For Nrow > 100, the latency is dominated by decoding the records returned from eleveldb, and grows proportionately with the number of records, reaching over 1-second latency for queries returning 100,000 rows, for any number of columns per row.
* the effects of the decoding replacement therefore start to become evident at the transition.  Right around Nrow ~ 100, TTB decoding reduces the query latency by 25%, growing to 35% by the largest result sets.  (As can be seen in the second plot, which shows the reduction in latency in actual ms, by Ncol = 50, Nrow = 100,000, decoding TTB reduces a ~2-second latency by over 0.7 seconds.)
* NB: because these are _range-scan-only_ queries, no decoding of the records in C++ is being done -- we are only talking about decoding the returned records from on-disk format to erlang terms in `riak_kv_qry_worker:decode_results/1`.

**TTB encoding does not degrade secondary filtering performance**

With secondary filtering turned on, forcing records to be decoded in C++, the difference between msgpack and TTB is virtually the same:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/msg_ttb_filter_cmp.png)

demonstrating that my implementation of TTB decoding in C++ is now as performant as my original msgpack implementation (which is not to say that they couldn't both be improved -- just that I haven't made queries with secondary filtering _worse_ by improving the performance of queries without filtering). Note that this is a dramatic improvement from the original implementation of TTB decoding from ~a year ago, which as noted above was 4x slower than decoding msgpack in C++.

In general, adding secondary filtering increases the query latency by ~< 10%, independent of Ncol, Nrow.

**Additional sanity checks**

As an additional sanity check, I've rerun the queries on simulated Intellicore data with both TS1.4 and the test branch.   The average latencies (over 10 iterations) for queries returning all data (137K rows in this case) and queries returning only data with laps > 0 (1400 rows) are shown below, and are consistent with expectations from the grid tests discussed above:

|                      | TS1.4 | TTB   | Diff |
|:---------------------|-------|-------|-----:|
| all data (no filter) | 6.03s | 4.00s | -34% |
| laps > 0 (filter)    | 0.71s | 0.68s | -5%  |

Note that the Intellicore laps query returning 1400 rows is _not_ a direct equivalent to my test queries above - it scans over 137K records to return 1400 rows, while my test queries scan over 1400 records to return 1400 rows.  That's the origin of the significantly longer query time for the Intellicore query.

---

#### <a name=reformat>Change on-disk format</a>

Andy's proposal to change row objects to list of columns rather than proplist, detailed here:
https://github.com/basho/rfc/pull/25#issuecomment-243740234

### Desired fixes related to past performance improvements

* Fix sync/async put logic in erlang code, and also implement MVM leveldb-checking to safely perform synchronous writes

### Investigations underway

* **Stats Performance on RiakTS put-path** <br> Investigate how we can improve stats performance so that stats accounting can be turned back on in synchronous put path

* **Memory Creep on TS query path** <br> During testing a few months ago, I noticed that there was a small memory creep on TS query path.  Note: this is separate from a large memory leak that existed for a short while, which was fixed before the TS1.0 release.  That was in eleveldb, this smaller creep was evident even when eleveldb operations were bypassed entirely, indicating that it is coming from somewhere else in the code path.

<hr>
<a name=ts1.4></a>
##TS1.4 (Released 25 Aug 2016)

### Implemented Performance Improvements

As discussed [here](https://github.com/basho/internal_wiki/wiki/Riak-Profiling#riaktsput1.1_1.3) in detail, we had noted a decline of approximately 10% in throughput on the PUT path between TS1.1 and TS1.3.  Profiling of the TS1.3 vs TS1.1 put-path revealed that this was due to the accumulation of a number of small inefficiencies, related to how we handled batches, and in how post-commit repl hooks were being configured and used.  In the notes referenced above, I estimated that when these behaviors were removed, the TS1.3 put path should actually be about 3% _faster_ than earlier versions.  

These issues have been addressed for the TS1.4 release, and my recent [benchmarks of TS1.4 PUT-path latency](https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#ts1.4) indicate that the put path is now 5% faster than TS1.3. 

<hr>
<a name=ts1.3></a>
## TS1.3 (Released 5 May 2016)

### Known Opportunities for Improvement

* **Add support for TTB query messages** <br>
As discussed in <a href="https://github.com/basho/internal_wiki/wiki/Riak-Profiling#riaktsquery">Riak Query Profiling</a>, for multi-record queries the query-path time is dominated by server-side encoding (24% for nRecord=1000) and client-side decoding (39% for nRecord=1000).  Switching this to use TTB encoding/decoding increases throughout by 54% in my single-node tests, and by 76% in subsequent benchmarking.

  **Notes** The current implementation of the TTB encoding for writes sets a per-connection process flag that determines what encoding/decoding to apply to all incoming server-side messages.  This 1) requires lookup of the encoding scheme for every message, 2) assumes that any message container is equally suited for any encoding type, and 3) requires that both ends of the connection synchronize about what encoding scheme is being used (something that is currently broken in the erlang client).  
  
  My suggestion is to move to a model where we treat separate encodings like separate services, in particular we use one set of messages for PB encoding and a separate set of messages for TTB encoding.  This allows us simply to match on the message type on the server side, to choose optimal message containers for each encoding type we support, and on the client side, to implement alternate encodings only for those messages which we deem important for performance (i.e., if we decide that we need specialized TTB encoding for writes in the java and python clients, we don't then need to implement TTB encoding hooks for every supported message type -- we can just implement the ones we care about and keep sending the rest as we always have).

  On the write path, we already support two message types (tsputreq and tsttbputreq) for PB and TTB encoding respectively, but both return a tsputresp.  On the query side, we currently have only a tsqueryreq/tsqueryresp pair, but under our current model, we'd almost certainly have to allow a tsttbqueryresp as well, depending on encoding type.  What I'm suggesting is to cleanly separate these along encodings: tsputreq/tsputresp and tsqueryreq/tsqueryresp for PB encoding, tsttbputreq/tsttbputresp and tsttbqueryreq/tsttbqueryresp for TTB encoding.  This leaves us free to optimize each message container for its encoding type, and allows the same server connection to handle whatever encoding is optimal for the message being sent.

* **Remove module_info calls from riak_core_coverage_fsm:init()** <br>
For small queries, spawning of the index fsm threads represents about 30% of the query-path time (compared to decode/encode, which together represent less than 10%), and more than half of that (18%) is spent in a single call to riak_kv_index_fsm:module_info() to determine what functions the module exports.  I haven't yet investigated how exactly this information gets used, but it is clearly unnecessary every time an index fsm thread is spawned, and (I think?) could instead be done once on process startup.  This would increase throughput for small queries by over 20%.

### Implemented Performance Improvements 

Per the discussion above, TS1.3 perf improvements focused on query performance.  What was actually implemented were the following:

* Support for TTB encoding of queries was added to both server and erlang client (similar to the existing TTB encoding for put messages), and the erlang client was hardwired to use TTB encoding for both queries and puts.  In previous versions of TS, use of TTB encoding was only available for puts, and was optionally specified by sending an encoding-toggle message on a per-connection basis.

* The server-side of the socket api in riak was generalized to detect the encoding of incoming messages, and separate services were added to handle protobuff-encoded messages vs. TTB-encoded messages.

As discussed above, these changes significantly increased the throughput for large TS queries.

* The call to module_info from riak_core_coverage_fsm:init() was replaced by a try-catch clause, which is significantly faster and achieves the same objective.  This significantly increased the throughput for small TS queries.

_With these changes in place, we benchmarked Riak TS query performance at 64% over Cassandra, in terms of rows/sec returned, in YCSB_

<hr>
<a name=ts1.2></a>
## TS1.2 (Released 29 Feb 2016)

### Implemented Performance Improvements

* TS1.2 was found to have significantly reduced PUT-path throughput relative to TS1.1 (30%).  This was ultimately tracked to a call to riak_kv_ts_util:get_table_ddl(Table) in riak_kv_pb_timeseries.erl, which was making unnecessary calls to riak_core to establish the ring claimant.  This call was removed before release.

