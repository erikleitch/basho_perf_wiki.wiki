Back to [[Established Benchmarks]]

<hr>

# <a name="ts1.6">Benchmarks for TS1.6 Release Candidates</a>
_Last updated 14 March 2017 by Erik Leitch_

* <a href=#ts1.6_putcmp>PUT Baselines</a>
* <a href=#ts1.6_querycmp>QUERY Baselines</a>
* <a href=#ts1.6_limit>LIMIT Investigation (Query Buffer Performance)</a>
* <a href=#ts1.6_perc>PERCENTILE Investigation</a>
* <a href=#ts1.6_stats>Stats Investigation (Adding stats to the QUERY path)</a>

---
**<a name=ts1.6_putcmp>PUT Baselines</a>**

Comparison of TS1.5 and TS1.6 demonstrates that PUT performance has
improved between TS1.5 and TS1.6 by an average of 16%:

![Riak](Benchmarks/ts1.6/putCmpTs1.5Ts1.6.png)

I have not yet done profiling to determine where this improvement is
coming from.

---
**<a name=ts1.6_querycmp>QUERY Baselines</a>**

Comparison of TS1.5 and TS1.6 demonstrates that single-quantum query
performance hasn't changed (without query buffers):

![Riak](Benchmarks/ts1.6/queryCmpTs1.5Ts1.6.png)

---
**<a name=ts1.6_perc>PERCENTILE Investigation</a>**

Queries with PERCENTILE_DISC functionality (ie, "select
percentile_disc(myint, 0.5) from Bucket where filter") were compared
to queries using MEAN ("select mean(myint) from Bucket where filter"),
which allows a comparison of queries returning the same amount of data
but processed differently.  PERCENTILE_DISC is 25% slower than mean for small queries, asymptoting to comparable performance by nrow = 10^4:

![Riak](Benchmarks/ts1.6/queryCmpPercMean.png)

When compared to queries with no aggregation ("select * from Bucket
where filter"), the average increase in latency over my fiducial grid
was 7%, but only because large queries that return many rows of data
are much less efficient than percentile queries that return
single values:

![Riak](Benchmarks/ts1.6/queryCmpPercNone.png)

Small percentile queries are 25-40% slower than non-aggregated queries, but the crossover point is around nrow = 50.  That is, a single value aggregated via percentile_disc over 50 rows takes about the same time as a non-aggregated query that returns 50 rows.

---
**<a name=ts1.6_limit>LIMIT Investigation (Query Buffer Performance)</a>**

As with TS1.5, I tested query-buffer performance, by executing
single-quantum queries with and without an imposed LIMIT condition.
The results are shown below: 

for the default setting of riak_kv.query.timeseries.qbuf_inmem_max:

![Riak](Benchmarks/ts1.6/limitPlotDef.png)

and for riak_kv.query.timeseries.qbuf_inmem_max set to 10GB (all in-memory):

![Riak](Benchmarks/ts1.6/limitPlotInmem.png)

The default setting for riak_kv.query.timeseries.qbuf_inmem_max shows
the same behavior as the all-inmemory version, as it should, since all
except the largest of my test queries (200-columns x 10
bytes-per-column x 10000 rows) are below the default threshold of
10MB.

For small queries, the in-memory latency ratio (LIMIT/NO LIMIT) converges to approximately
3.5x. I have not investigated where that
time is being spent, but I assume that that difference now reflects
just the overhead of the LIMIT operation, since no setup of query
buffers should be occurring.

Lastly, for riak_kv.query.timeseries.qbuf_inmem_max set to 1B (all
leveldb):

![Riak](Benchmarks/ts1.6/limitPlotLeveldb.png)

The all-leveldb version shows similar latency behavior to the default
TS1.5 behavior (see <a href=https://github.com/basho/internal_wiki/wiki/Ts1.5-Benchmarks#ts1.5_limittest>here</a>)
, which is not surprising given that it uses the same mechanism (AFAIK) for
initializing leveldb instances and performing operations against them.

For small queries, the latency converges to the constant floor
associated with setup of the leveldb instances (see discussion <a href=https://github.com/basho/internal_wiki/wiki/Ts1.5-Benchmarks#ts1.5_limittest>here</a>).  For large queries (many rows) but
small data size (few columns), the latency ratio is roughly 3x --
dominated by the LIMIT operation overhead mentioned above.  For large
queries and large data size, the ratio converges to 1 -- in other
words, the overhead of both the leveldb operations and the LIMIT
operation is irrelevant compared to the latency associated with
handling large objects in riak.

---
**<a name=ts1.6_stats>Stats Investigation</a>**

Andy has put together a branch that adds stats to the query path
(https://github.com/basho/riak_kv/tree/at-stats-poc).

As a sanity check, I first ran comparative benchmarks of the PUT path
against TS1.6, and TS1.6 + this branch.  The results show no
difference between the two (as expected, since only the query path has
been modified):

![Riak](Benchmarks/ts1.6/putCmpAtStats.png)

Next, I ran comparative benchmarks of the QUERY path against TS1.6,
and TS1.6 + this branch.  The results show an average +2% increase in
the query latency, of some statistical significance:

![Riak](Benchmarks/ts1.6/queryCmpAtStats.png)

I believe most of that difference however, is coming from low-frequency noise in the measurements themselves.  More careful direct measurement of the stats operation indicate that it contributes about 4.5 microseconds to the query latency, which is approximately 1% of the small-query latency (single-row, low number of columns).

So as a rough rule of thumb, I estimate that every (similar) stat operation will add about 1% to the QUERY latency.  Adding the same stats to the PUT path would add about 2% per stat, since the PUT path for small writes is approximately twice as fast as the QUERY path.



