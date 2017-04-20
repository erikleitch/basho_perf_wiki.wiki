Back to [[Established Benchmarks]]

<hr>

# <a name="ts1.4">Benchmarks for TS1.4 Release Candidates</a>
_Last updated 22 August 2016 by Erik Leitch_

While our automated benchmarking framework is being debugged, I've run a number of single-node latency benchmarks for tag riak_ts_ee-1.4.0rc2.  

**TS1.4 vs TS1.3 Put-path Comparison**

First I investigated PUT-path consistency between TS1.4 and TS1.3, running benchmarks measuring latency while writing single rows of data, over a grid of # columns per row and # bytes per column.  During a complete run, the latency at each grid point (i.e., for each value of (ncol, nbytes)) is averaged over 100-1000 iterations of the put path.  In all, 50 iterations of the PUT-path latency grid were run, and the results are summarized in the following plot, showing (left panel) TS1.3 PUT-path latency, (middle panel) TS1.4 PUT-path latency, and (right panel) fractional difference (TS1.4 - TS1.3)/(TS1.3).  

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputcomp_ts1.3v1.4.png)

Also shown in the right panel is the mean fractional difference over the entire grid (-5%), the accumulated chi-squared difference over the grid (936.17), and the probability to exceed under the null hypothesis (i.e., p-value).

_My conclusion is that the PUT-path latency has decreased by approximately 5% from TS1.3 to TS1.4 (which I suspect is due to the changes to how repl hooks are implemented, see discussion [here](https://github.com/basho/internal_wiki/wiki/Riak-Profiling#riaktsput1.1_1.3)).  The decrease is extremely statistically significant, as indicated by the large chi-square value (and tiny PTE)._

In addition to the single-node latency tests discussed above, we've now run a number of multi-node throughput tests on Softlayer.  These are summarized below:

| Harness | Duration | Where  | TS1.3 Ops/sec | TS1.4 Ops/sec | TS1.4/TS1.3 Ratio |
|---------|---------:|-------:|--------------:|--------------:|------------------:|
| SJB     | 5 min    | SL-B   | 135,170       | 142,351       | 1.05              |
| YCSB    | 5 min    | SL-A   | 150,460       | 158,086       | 1.05              |
| YCSB    | 30 min   | SL-A   | 141,235       | 147,923       | 1.05              |

These results are consistent with the 5% decrease in PUT-path latency noted above, between TS1.4 and TS1.3.

**TS1.4 vs TS1.3 Query-path Comparison**

Similarly, I investigated latency on the query path between TS1.3 and TS1.4, running grids of benchmarks over number of columns per row, and number of rows returned per query.  For the sake of simplicity, grids were run with a fixed number of bytes per column (1000 in this case).  Queries are significantly slower than PUTs, so each grid point represents the average of only 10-100 iterations of a query of the specified (ncol, nrow), as opposed to 100-1000 iterations that were run for PUTs.  Each grid was run for a total of 10 iterations, and the results are summarized in the plot below, showing (left panel) TS1.3 query latency, (middle panel) TS1.4 query latency, and (right panel) fractional difference (TS1.4 - TS1.3)/(TS1.3).

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerycomp_ts1.3v1.4.png)

The average difference over the grid is -1%, and the difference is not statistically significant (as indicated by the chi-squared value, which is consistent with the number of degrees of freedom, 25 in this case).

_My conclusion is that the query path latency has not changed between TS1.3 and TS1.4._

**Group-By**

To investigate the performance impact of the new GROUP BY feature implemented in TS1.4, I constructed a simple test to compare latency for queries which return the same number of fields and the same size data, but where one set orders the return values by invoking the GROUP BY feature, and one does not.  Each grid point represents the average of 10-100 queries at that (ncol, nrow), over a total of 10 iterations of the complete grid.  The results are summarized in the following plot, showing (left panel) TS1.4 queries with no grouping, (middle panel) same queries with grouping, and (right panel) fractional difference (GROUP - NOGROUP)/(NOGROUP):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerycomp_ts1.4_groupby.png)

The average difference over the grid is +18%, and the difference is extremely statistically significant (as indicated by the large chi-squared value).    The difference is largest for small ncol and large nrow, where presumably the latency associated with grouping the results is largest, compared to the latency associated with bulk transport of the data.

_My conclusion is that grouping has a significant impact on query latencies, as much as 40% for large numbers of small return values, declining to ~10% as the balance between data items and data size shifts.  Note however, that these tests are specifically designed to maximize the latency (real-world usage of GROUP BY would return a much smaller percentage of data relative to the total number of rows aggregated)._

**Date Parsing**

To investigate the performance impact of the new date parsing feature implemented in TS1.4, I constructed a simple test to compare latencies populating the database with records via the SQL INSERT statement, with timestamps passed as integers and timestamps passed as their equivalent ISO8601 date/time strings.  Grids of benchmarks were run, as with the TS1.3/TS1.4 put tests, over number of columns per row and number of bytes per column.  Each grid point represents the average over 100-1000 iterations of INSERTs, and the complete grid was run for 10 iterations.  Results are summarized in the plot below, showing (left panel) TS1.4 INSERT latency for timestamps as integers, (middle panel) TS1.4 INSERT latency for timestamps as ISO8601 strings, and (right panel) fractional difference (STRING - INT)/(INT):

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsinsertcomp_ts1.4_intvdate.png)

The average difference over the grid is 3% -- small, but statistically significant.  The difference is roughly independent of ncol and number of bytes per column, as expected, since it should only affect handling of the timestamp field.

_My conclusion is that date-string handling on INSERTs represents a small increase in the INSERT latency, of order 3%.  Date handling on queries was not investigated, since it should represent an even smaller fraction of the much larger query latency._

**Expiry**

Similar tests were done to the PUT and QUERY tests described above, to compare performance with expiry turned off vs expiry turned on.  Comparison of the PUT latency is shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsputcomp_ts1.4_expiry.png)

and throughput comparison from a short run on Softlayer is given here:

| Harness | Duration | Where  | TS1.4 (rc7)<br>Ops/sec, Expiry off | TS1.4 (rc7)<br>Ops/sec, Expiry on |
|---------|---------:|-------:|--------------:|--------------:|
| SJB     | 10 min   | SL-B   | 136,670       | 136,078       |

While query latencies are compared below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/tsquerycomp_ts1.4_expiry.png)

_My conclusion is that expiry has little to no effect on short-term PUT or QUERY performance.  More important will be a long-running test probing the short-term impact of expiry while expiration is actually occurring._
