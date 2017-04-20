Back to [[Performance Group]]
<hr>

# Information

This page is intended to collect information about work done to profile the Riak codebase.

# Index

* <a href=#riaktsput>RiakTS Put-Path Performance Profiling</a>
  * <a href=#riaktsput1.0>Riak TS1.0 Put-Path Profiling</a>
  * <a href=#riaktsput1.1_1.3>Riak TS1.1 vs TS1.3 Put-Path Profiling</a>
* <a href=#riaktsquery>RiakTS Query-Path Performance Profiling</a>
* <a href=#profiles>Path Diagrams</a>
  * <a href=#profile_kvget>KV Get Path</a>
  * <a href=#profile_kvput>KV Put Path</a>
  * <a href=#profile_kvw1cput>KV W1C Put Path</a>
  * <a href=#profile_tsput>TS Put Path</a>
  * <a href=#profile_tsdel>TS Del Path (TS1.4)</a>
  * <a href=#profile_tsquery>TS Query Path</a>
  * <a href=#profile_tslistkeys>TS Listkeys Path</a>
* <a href=#tools>Profiling Tools</a>


<hr>
# <a name="riaktsput">RiakTS Put-Path Profiling

## <a name="riaktsput1.0">Riak TS1.0

Profiling of the Riak TS1.0 put-path is described in a <a href="https://docs.google.com/document/d/1pWJP_kXzbtey8-Ek47jAXQ1dSdccJbaKHS613naNpFY/edit#heading=h.qua6l0qca9q3">a google doc</a> located on the Engineering drive Performance folder.  

## <a name="riaktsput1.1_1.3">Riak TS1.1 and TS1.3

_(Last updated 26 May 2016 by Erik Leitch)_

From TS1.1 to TS1.3 we've found that our write throughput has declined by about 10%, roughly a few percent with each release.  I suspected that this was due to incremental changes to the put path for extra validation, etc., so have set about profiling the TS1.3 put path side-by-side with the TS1.1 put path to look for where the two paths diverge.  The two paths are diagrammed below, followed by a summary discussion.

### TS1.1 Put Path

![RiakTS1.1 Put Path](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/a43725d954a1597f58acf655e7146be9dd7d9939/ts1.1_put.png)

### TS1.3 Put Path

![RiakTS1.3 Put Path](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/a43725d954a1597f58acf655e7146be9dd7d9939/ts1.3_put.png)

As can be seen in the profiling, the single-node TS1.3 put path consumes approximately 57 micro-seconds more than the TS1.1 put path (I say approximately, because no attempt has been made here to correct for the effects of the profiling itself), roughly 17% slower than the TS1.1 put path.  I've tracked this down to three items, highlighted in the TS1.3 diagram:

### Summary

* Each TS1.3 put reply from a vnode takes an additional ~20 microseconds to get back to the riak_api_pb_server that initiates the call.  This turns out to be due to the addition of postcommit hooks in riak_kv_w1c_worker:handle_cast, related to repl (hooks call riak_repl2_ts:postcommit, which if replicating to another cluster, pushes a binary version of the batch onto the repl queue).  This has the effect of delaying the availability of the w1c worker threads, and is somewhat exaggerated in my single-node tests, which deliberately restrict the worker pool size to 1.

  _My single-node tests suggest that this accounts for ~12% of the excess put-path time_

* In TS1.3, extra logic was added in riak_kv_ts_api:put_data to distinguish between single records and batched data (and possibly cap the batch size if too large).  This involves lookups of riak_core capabilities, application environment variables, and a call to pick_batch_options.

 _My single-node tests suggest that this accounts for ~5% of the excess put-path time_

* **Also noted:** In TS1.1, a tsputreq message generated a call to riak_kv_pb_timeseries:process_tsreq, which constructed the module name, then called riak_kv_pb_timeseries:put_data, which in turn extracted the DDL from the specified module. 

  In TS1.3, process calls for TS messages have all been migrated to use a common riak_kv_ts_svc:check_table_and_call framework, where check_table_and_call extracts the module name and DDL from the table, then calls down to message-specific subroutines to process the specific message.  

  In the case of TS1.3 puts, riak_kv_ts_api:put_data is called, which duplicates the functionality of the old riak_kv_pb_timeseries:put_data, _including extracting the DDL from the module, even though the DDL has already been extracted in check_table_and_call_.  

  This is simply an error; the already-extracted DDL should be passed into riak_kv_ts_api:put_data, avoiding the second call to Mod:get_ddl().

 _The extra call to Mod:get_ddl() has a negligible effect on the total put path time_

Removing all three of these behaviors, I measure (in my single-node testbed at least) that the TS1.3 put path is actually ~3% faster than the TS1.1 put path.

### Notes on repl

Regarding the repl-related postcommits discussed above, it begs the question why are we pushing to a repl queue at all if we're not actually set up to replicate to another cluster?  Comments in riak_repl2_rtq:push state the following:

```
%% @doc Push an item onto the queue. Bin should be the list of objects to push                                                     
%% run through term_to_binary, while NumItems is the length of that list                                                           
%% before being turned to a binary. Meta is an orddict of data about the                                                           
%% queued item. The key `routed_clusters' is a list of the clusters the item                                                       
%% has received and ack for. The key `local_forwards' is added automatically.                                                      
%% It is a list of the remotes this cluster forwards to. It is intended to be                                                      
%% used by consumers to alter the `routed_clusters' key before being sent to                                                       
%% the sink.  
```

In actual fact the Meta orddict contains none of these keys:

```
Meta = [{bucket_type,<<"GeoCheckin">>},
        {extra_props,
        [{ts_ddl_hashes,
         [<<169,205,206,66,231,250,195,150,78,180,254,175,21,17,242,130>>]}]},
        {properties_hash_val,-1},
        {typed_bucket,true}]
```

yet there is no logic to switch on the absence of these keys and drop the operation if not present.

As a quick test, I've experimented with adding a check for local_forwards in the metadata.  Avoiding the call to riak_repl2_rtq:push if the key is not present in the dictionary reduces the excess put-path time associated with the repl postcommit from 12% to 5%.

# <a name="riaktsquery">RiakTS Query-Path Profiling
_(Last updated 21 Mar 2016 by Erik Leitch)_

## Methodology and Tools

Work is underway to profile the RiakTS query path.  As I go along, I'm keeping a gist with Graphviz diagramming tools for the query path <a href="https://gist.github.com/erikleitch/8191db35b09bc8357df4">here</a>.

The profiling itself is done with a simple C++ library implemented as an erlang NIF, that allows timing of arbitrary sections of the codebase in a unified way within both the erlang layer and the various C/C++ bits of the code.  That code is encapsulated here: https://github.com/erikleitch/profiler.

The methodology is fairly straightforward, and is all implemented within riak_test.  For single-node query-path profiling, I pre-load the database with records, then from a single client connection, issue back-to-back queries to extract all keys.  A per-process instance of the profiler library accumulates user-defined counters, and records them to disk on process shutdown.  

Because much of the codepath is shared between various operations, for each test, I separately record the timing for each monitored section of code while loading the database in the same way as during the query tests (i.e., load only), and subtract those baselines from the measured timing during load + query testing, to derive the query-only timing.  Each test measures the timing over a large number of queries (> 1000), and the reported times in the graphs below are normalized by the total number of queries to produce an average per-query time.

For each test, I also separately time accesses to the profiler NIF library, and apply those measurements as a small correction to the measured timing.  The output of the profiler includes the number of accesses during each monitored section, so the impact of the profiling can be partially subtracted.  Note that the profiler library does use mutex locking, so the effect of blocking on mutexes is not accounted for in this analysis.  I do however estimate the global impact of the profiling by rerunning baselines with the profiling turned off, and find it to be less than 10% of the total query-path time for single-key queries and less than 3% for 1000-key queries, the bulk of which is accounted for by the measured access timing, given how I've chosen to monitor the code (along sequential parts of the query path).

## Query profile for nQuantum=1, nRecord=1

Shown below is the profile for a single-node query test, averaged over 10000 queries.  Here the query is constructed to retrieve only a single key.

![RiakTS Query Path 1](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/b7d8f1f2483de5a764a3199fbf18be1ff6955036/ts_query_1_10000.png)

The diagram attempts to capture the life-cycle of a single query, from initiation of the query in the riak client via riakc:query() to its response from the server.  Separate process threads are indicated by elliptical nodes at the top of the diagram, with coloring by behavior (cyan = gen_server, red = gen_fsm).  Function calls are indicated by rectangular nodes, with the flow of the call-stack from top to bottom.  Messages between threads are indicated by colored arrows, numbered to indicate the sequence of flow.  The path involves no fewer than 16 inter-process communications between 9 threads for a single query (an additional thread-swap within eleveldb:fold is not indicated, for example).  

Preliminary profiling is also indicated in the graph, via embedded charts indicating the fraction of the total query path time represented by each node.  In general, I've only indicated nodes that involve non-trivial work (i.e., not just wrappers around other function calls).  Empty circles indicate nodes that were investigated, but whose contribution to the query path is less than 1%.  Where timing appears for both parent and child nodes in a vertical call-stack, they are not independent -- the child's timing is included in the total time for the parent node (in short, each node's timing represents the sum of all descendants).

###Results of note: 

 * the largest single contribution to the single-record query path is spawning of the riak_kv_index_fsm (~35%). 19% of this is consumed by the fsm initialization routine, and the bulk of that time is coming from a single call to module_info.

 * 13% of the single-record path is consumed in encoding/decoding of the return records. (Encoding/decoding of the request is negligible)

 * The eleveldb fold itself contributes only 7% of the query-path time

## Query profile for nQuantum=1, nRecord=1000

Shown below is the profile for a single-node query test, averaged over 1000 queries.  Here each query is constructed to retrieve 1000 keys.  

![RiakTS Query Path 1000](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/b7d8f1f2483de5a764a3199fbf18be1ff6955036/ts_query_1000_1000.png)

###Results of note: 

 * Moving from 1 to 1000 records, the per-query elapsed time has jumped from just under 1 ms to 37 ms.  Spawning of the riak_kv_index_fsm now represents only ~1% of the per-query time.

 * Although the eleveldb fold now takes 18 times as long as in the single-record case, it represents a proportionately smaller fraction of the query path, only ~4%

 * _Far and away the most significant factor is encoding/decoding of the return records, representing 63% of the total query execution time_

 * Another 17% is consumed processing the returned records in riak_kv_qry_worker:add_subquery_result

This can clearly be seen in the difference graph, where I've highlighted the deltas:

![RiakTS Query Path 1000 - 1](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/b7d8f1f2483de5a764a3199fbf18be1ff6955036/ts_query_1000-1.png)

### Tests

Modifying the code so that tsquery requests and responses are encoded and decoded using TTB encoding eliminates 13 ms of the query path, or 35%, as can be seen in the following difference plot. 

![RiakTS Query Path 1000 (ttb) - 1000](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/b7d8f1f2483de5a764a3199fbf18be1ff6955036/ts_query_1000_ttb-1000.png)

As can be seen, most of the savings is in client-side decoding.  This should improve query throughput by ~54%.  I've created a perf/emltest_v1 branch of riak_ee that we'll benchmark to test this.

## Query profile for nQuantum=1, nRecord=1000, filter=true

To investigate the effect of filtering on the query-path timing, I've re-run 1000-record queries with a simple secondary filter on one of the fields.  (For my purposes here, the complexity of the query was irrelevant -- I just wanted to see the incremental effect of forcing eleveldb to decode the msgpack-encoded record value)

Below I show the delta between the 1000-record query test without the filter and with the filter.

![Riak Query Path 1000 (no filter) - 1000 (filter)](https://gist.githubusercontent.com/erikleitch/7a6ec1abfdc383f24b23/raw/b7d8f1f2483de5a764a3199fbf18be1ff6955036/ts_query_1000_filter-none.png)

### Results of Note

 * As expected, the primary effect is to increase the duration of the eleveldb fold by roughly 40%, from 1.48 ms  to 2 ms.  While this would be a significant increment over the total query-path time for short queries (a 70% increase), it's negligible for 1000-record queries -- only a 1.4% increase over the total query path, as it currently stands.

 * Note that 17% of the query path is consumed by riak_kv_qry_worker:add_subquery_result, in the erlang msgpack-decoding of the returned records.  While we originally chose msgpack encoding based on micro-benchmarks of decoding at the C++ layer, _this suggests that an encoding like TTB that is slightly less efficient in C++ but dramatically more efficient in erlang might yield better performance under typical query patterns._

 * Alternatively, it suggests that if the msgpack decoding is much more efficient in C++, we would be better off returning pre-decoded records from eleveldb, rather than msgpack-encoded records that then have to be decoded _again_ in erlang.  This means that the eleveldb fold would take longer for simple range-scans, but could significantly reduce the post-processing time for multi-record queries.

# <a name="profiles">Individual Profiles

## <a name="profile_kvget">KV Get Path

![KV GET Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/get.png)

## <a name="profile_kvput">KV Put Path

![KV PUT Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/put.png)

## <a name="profile_kvw1cput">KV W1C Put Path

![KV W1C Put Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/w1cput.png)

## <a name="profile_tsput">TS Put Path

![TS Put Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/tsput.png)

## <a name="profile_tsdel">TS Del Path (TS1.4)

![TS Del Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/afe43830877695e863f3ff8e956b217ff5a7575e/ts1.4del.png)

## <a name="profile_tsquery">TS Query Path

![TS Query Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/tsquery.png)

## <a name="profile_tslistkeys">TS Listkeys Path

![TS Listkeys Path](https://gist.githubusercontent.com/erikleitch/8191db35b09bc8357df4/raw/d2401a049cff9de969cbd9c125312d7569ec54f3/tslistkeys.png)

# <a name="tools">Profiling Tools

See [Resources](https://github.com/basho/internal_wiki/wiki/Performance-related-Resources) for a detailed description of tools used to profile the Riak codebase.  The Performance Groups will also be working to evaluate standard profiling tools by baselining them against the tools described in those pages.  That effort will be detailed here.