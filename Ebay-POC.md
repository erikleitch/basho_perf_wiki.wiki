Back to [[Established Benchmarks]]

<hr>

# <a name=ebay_poc>Scalability Study for eBay/BT</a>

_Last updated 13 February 2017 by Erik Leitch_

* <a href=#ebay_intro>Description</a>
* <a href=#ebay_10byte>Short Duration Throughput Grids</a>
  * <a href=#ebay_10byte>Short Duration 10-byte Throughput Grids</a>
  * <a href=#ebay_100byte>Short Duration 100-byte Throughput Grids</a>
  * <a href=#ebay_summary>Summary</a>
* <a href=#ebay_long_duration>Long-Duration Tests</a>
* <a href=#ebay_workload_comp>Workload Comparisons</a>
* <a href=#ebay_ring_comp>Ringsize Investigation</a>
* <a href=#ebay_opt_comp>OS optimizations</a>
* <a href=#ebay_os_comp>OS Comparison</a>

<a name=ebay_intro></a>

## Description

This past week we've been running tests of TS write throughput to address questions from eBay and British Telecom about max RiakTS throughput and scalability.  

The initial test plan is to run grids of short, write-only (i.e., PUT) benchmarks, where the grid is over table-schema size (i.e., number of columns per table row) and number of harness threads for different cluster sizes (5, 10 and 15-node clusters).  These will tell us the configurations that give us maximum _instantaneous_ throughput, and how that instantaneous throughput scales with cluster size.  

Then we can run long-duration tests for selected configurations at each cluster size, to see how long-duration throughput compares to the short-duration throughput (ie, once leveldb compaction kicks in, and disk I/O becomes significant).

All tests are being run on AWS, with clusters comprised of m4.2xlarge instances.  Currently, we are running with Ubuntu 14.04 -- the plan is to rerun on Ubuntu 16.04 when Bill has had a chance to test the framework on that platform.

## Short-duration Throughput Grids

For the grids shown below, I've constructed three clusters: one with 5 harness nodes driving a RiakTS cluster of 5 nodes (5 + 5), one with 10 harness nodes driving a cluster of 10 nodes (10 + 10), and one with 15 harness nodes driving a cluster of 15 nodes (15 + 15).  In each set of benchmarks, we are writing TS data consisting of a variable number of columns (from 1-100), all varchar types, all the same length (10 or 100 bytes), with and without batching.

Here I'm showing the cumulative distribution of data in the 5, 10 and 15-node cluster tests (left to right, for a 1-minute benchmark), demonstrating that the data are being distributed evenly around the ring with no hot-spotting:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/aws_dist.png)

Nodes are visualized as concentric rings, with partitions containing data highlighted, in proportion to the fraction of data contained in each partition (purple).  The outer ring is the cumulative distribution of data over all nodes (magenta).  The quoted rms is over all partitions in the ring -- hence the claim of even distribution.  Although these are static distributions, I've also checked the dynamic loading of the data, and it is also even.

<a name=ebay_10byte></a>
**Throughput Grids with 10-byte Columns**

The first set of grids were run with 10-byte columns, i.e., for every table schema, each column is a varchar type that is 10 bytes long.  Unbatched results are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/nodeComp10Byte.png)

A couple things to note:

* Maximum throughput, in terms of ops/sec, is 113K ops/sec for the 5+5 cluster, 207K ops/sec for the 10+10 cluster, and 295K ops/sec for the 15+15 cluster.  The instantaneous maximum throughput therefore shows _roughly_ proportional scaling -- about 1.8x between the 5+5 cluster and 10+10 cluster, and 2.6x between the 5+5 and 15+15 cluster.

  The numbers quoted above are for the maximum throughput at each cluster size, which not surprisingly occurs for #col = 1.  For the 10-byte data, this ratio is roughly independent of row size, with an average over the grid of 1.87 between 5+5 and 10+10, and 2.54 between 5+5 and 15+15.

* The maximum is fairly shallow in # of harness threads, and remains roughly constant around 64 threads per harness node.

* The performance is relatively flat with number of columns, so as the number of columns is increased, the number of writes/sec (or cols/sec), and therefore also the throughput in terms of _bytes/sec_, goes up dramatically.  For example, 10+10 achieves less than 60% of the ops/sec for 100-column tables vs. 1-column tables, but of course is writing 100x the data per operation.  

  What this also means is that if you have data from multiple sensors with the same timestamp, you're _much_ better off -- in terms of rapid ingest -- writing a single large table row than writing them as multiple short table rows.

* For 100-column table schema, 10-bytes per column, the 15+15 cluster achieves 174MB/sec, or about 15TB/day ingest.

<a name=ebay_100byte></a>
**Throughput Grids with 100-byte Columns**

The next set of grids were run with 100-byte columns, i.e., for every table schema, each column is a varchar type that is 100 bytes long.  Unbatched results are shown below:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/nodeComp100Byte.png)

A couple things to note:

* Maximum instantaneous throughput is 104K ops/sec (5+5), 208K ops/sec (10+10), and 289K ops/sec (15+15) -- the slope is slightly closer to 1 than for the 10-byte data.  The average over the grid is quite similar, however (see <a href=#ebay_summary>summary plot</a>).

* The maximum at any given schema size is again quite shallow in #threads, occurring around 64 threads per harness node.  

* Performance in terms of ops/sec declines more sharply than the 10-byte case, and shows a bi-modal character around 30-columns per row.  This is similar to the bimodal behavior with object size observed in KV benchmarking, and I suspect corresponds to a shift from the regime where the latency is dominated by transport and handling of the data through the server, to a regime where the latency is dominated by leveldb activities.  

* For 100-column table schema, 100-bytes per column, the 15+15 cluster achieves 639MB/sec, or about 55TB/day ingest.

<a name=ebay_batching></a>
**Effect of Batching**

To explore the effect of batching, I also ran grids of benchmarks over #thread and batchsize for fixed schema sizes.  Shown below are results for the largest schema-size explored, 100-columns:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/nodeComp100Byte100ColBatch.png)

* In general, batching simply trades between ops/sec and number of rows per operation: at a fixed threadcount, harness threads perform more operations/sec for smaller batch sizes, achieving roughly the same maximum data throughput (ie, cols/sec or bytes/sec) for all batchsizes > 10.  (except at the largest nthread explored, 256, where the throughput begins to decline as batch size increases, suggesting a per-connection overhead is beginning to contend with processing of the data)

  Batching however, avoids the per-row processing overhead, so that maximum throughput is somewhat higher than can be achieved without batching -- 11-24% higher, with the range corresponding to cluster size.  The larger the cluster, the more effective batching is.

* For all three cluster sizes, the highest data throughput is already achieved for batchsize = 10, and actually declines slightly for significantly larger batch sizes.

* For the 100-byte, 100-column schema investigated here, the 15+15 cluster achieved a throughput of 792MB/sec, or 68TB/day.

**Effect of More Harness Nodes**

For both the 5+5 and 10+10 clusters, I also investigated adding more harness nodes, to ensure that we're really maxing out the server, and not just maxing out the harness nodes.  

For the 5+5 cluster, the max ops/sec achieved was 113K ops/sec, compared to 111K ops/sec for a 7+5 cluster.  Similarly, the max ops/sec achieved for the 10+10 cluster was 209K ops/sec, vs. 204 ops/sec for a 15+10 cluster.  

This demonstrates that the server does not have any significant additional capacity beyond the throughput measured in these tests.  I doubt the differences above are statistically significant, but if anything, they support the assumption that the cluster is saturated during the tests, since adding more harness nodes at saturation would add to processing contention in the riak_api layer, and actually _reduce_ the CPU available for processing data.

<a name=ebay_summary></a>
**Summary**

I've tried to summarize the results of the grid testing in a single plot below.  In each panel, the x-axis is the cluster size, so there are three points representing the 5, 10 and 15-node clusters.  In every plot, the blue lines present results for the 10-byte column data, and cyan points present results for the 100-byte column data.

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/nodeCompPlot.png)

* The upper left plot shows the maximum throughput, in ops/sec, achieved for each cluster and data size.  The maximum ops/sec all occur for the smallest table schema (1 column/row).  

  The fact that they are roughly the same for 10 or 100-byte data means that we are in a regime where the single-column PUT latency is still dominated by handling of the data, and not datasize.

* Throughput in ops/sec scales _roughly_ proportionately with cluster size, but with a slope somewhat less than one -- this is illustrated in the ratio plot in the upper right panel, where I'm plotting the mean over the entire grid of throughput ratios to the 5+5 cluster for both 10 and 100-byte data (solid lines).  I've also taken the maximum throughput -- wherever that happens to occur in #threads -- for each ncol, calculated the ratios of those maxima, and averaged over ncol to obtain the dashed lines.

  All of these statistics show more or less the same scaling -- approximately 1.87 between the 5+5 and 10+10 clusters, and 2.54 between the 5+5 and 15+15 clsuters.

  The fact that slope is less than one suggests that if the data you're ingesting are separable, then you will achieve slightly better throughput, say,  with two 10+10 clusters than with a single 20-node cluster.

* The lower left panel shows the maximum throughput, in cols/sec for both 10 and 100-byte data (solid lines) and for batched 100-byte data (dashed line).  In terms of columns/sec, throughput is maximized for smaller datasize -- i.e., 100 10-byte columns are faster to process than 100 100-byte columns -- peaking around 17M cols/sec.

* The lower right panel shows the maximum throughput in bytes/sec for both 10 and 100-byte data (solid lines) and for batched 100-byte data (dashed line).  In terms of bytes/sec, throughput is maximized for larger datasize -- i.e., for the same schema size, it is faster to write a row of 100-byte columns than 10 rows of 10-byte columns -- peaking around 800MB/sec, or 70TB/day.

<a name=ebay_dataorg></a>
To put all of these results in context, it may be helpful to consider them simply as a related set of operations, representing successive batching operations on the data.  Suppose you have a bunch of 10-byte items that you ultimately want to write to disk.  There are many ways to do this in RiakTS, each with its own advantages, and they yield a continuous spectrum of throughput performance, understandable in terms of the different bottlenecks in the PUT path.  Below I show six different methods of writing those 10-byte items to disk:

![Riak](https://github.com/erikleitch/basho-perf-scripts/blob/master/images/continuum.png)

In the first, labeled `1c x 10b`, items are written as individual single-column rows, each 10-bytes long.  This method gives you the fastest per-row operation rate, but is least efficient at getting data to disk, because you suffer the per-row overhead for every item written to disk.

In the next two methods, items are grouped into 10-column and 100-column rows (`10c x 10b` and `100c x 10b` respectively), each batching operation yielding a huge improvement in data volume written to disk, because in each step, the per-row overhead is reduced by a factor of 10.  (The first grouping increases throughput by nearly an order of magnitude, while the second increases it by a factor of 6x, as the per-row overhead represents a smaller fraction of the total put-path latency as the object size grows)

The point labeled `10c x 100b` is a rearrangement of the data from 100-column rows of 10 bytes each, to 10-column rows of 100 bytes each.  By merging 100 columns into 10, we gain 35% in throughput by reducing the per-column overhead by a factor of 10.

The point labeled `100c x 100b` once again batches those merged columns into longer rows, saving on the per-row overhead, but the gain is even smaller than before, since that per-row overhead now represents an even smaller fraction of the total put-path latency for the larger objects -- about 2.7x in throughput.

Finally, the point labeled `100c x 100b B` represents 100-column rows of 100-byte columns, batched together into 10 rows per operation.  This reduction in per-row overhead in shipping the data from client to server represents a final gain of 24% in throughput.

_NB: I don't believe that the results shown here are limited by bandwidth.  The maximum throughput achieved is, roughly speaking, 800 Megabytes/sec cluster-wide, or 800/15 = 53 Megabytes/sec per node, or 427 Megabit/sec.  This is a factor of two lower than the 1 Gigabit/sec bandwidth provided by the m4.2xlarge AWS instances, so we should have plenty of bandwidth overhead if there were spare server capacity to handle it._

<a name=ebay_long_duration></a>
## Long-duration Tests

To explore how the throughput varies with time, I'm running a series of long-duration tests.  The first is with the 5+5 cluster in AWS, with 64 threads writing 100-column data, 10 bytes per column.  As can be seen in the plot below, the throughput slowly declines over the course of an hour to a level approximately 20% lower than the instantaneous value:

![5by5 1hr](Benchmarks/ebay_poc/ycsb_5by5_1hr_sys.png)

If we call the average throughput 50K, then this corresponds to 180GB of data written to disk (36GB per node) over the course of an hour.  There's some evidence that the decline is asymtotically leveling off, so I'm running a longer test now.  

As can be seen in the leveldb stats, this is plenty sufficient to provoke many leveldb compaction cycles, so I believe it to be a fair examination of throughput in the presence of background compaction:

![5by5 1hr](Benchmarks/ebay_poc/ycsb_5by5_1hr_leveldb.png)

Ok, ran a ~4-hr test last night, and the throughput declines by 35% before leveling off (but it does appear to level off, which is good):

![5by5 4hr](Benchmarks/ebay_poc/ycsb_5by5_5hr_smoothed.png)

After ~4 hours, the test had written approximately 98 GB per node, which is close to the allocated disk space per node, so I want to increase this limit and run a longer test tonight.

![5by5 10hr](Benchmarks/ebay_poc/ycsb_5by5_10hr_smoothed.png)

After ~10 hours, the test had written over 250 GB (compressed) per node, and showed similar behavior to the 5-hr tests, starting around 53K ops/sec and plateauing to around 32K ops/sec, a drop of about 40%.

To address whether this really represented an asymptote or whether the
throughput showed further decline over time, I subsequently ran some
much longer tests.  The intention was to run for at least 72 hours,
but for various reasons the longest test was just over 40 hours:

![5by5 40hr](Benchmarks/ebay_poc/ebayLdplot.png)

The results are quite interesting.  For one, the plateau after 10
hours turns out to be a _minimum_, rather than an asymptotic value.
After 15 hours, the throughput actually rises slightly, to asymptote
at 70% of the starting value.  Secondly, the general behavior
(although not so much the exact timing) is _very_ repeatable.  All
four subsequent runs show the same initial decline to ~60%, and the
two tests that ran 24 hours or more both showed the later rise to 70%.

It is an open question, though probably beyond the scope of these
initial tests, to investigate exactly _what_ about leveldb's
activities causes this particular EKG.  For the 24-hour test, I've
collected leveldb statistics as well, and intend to look at
correlations with the throughput behavior.

For purposes of addressing the sustainable throughput achievable with
TS, it is sufficient to say that these tests indicate a sustained rate
of 70% of the initial throughput.

<a name=ebay_workload_comp></a>
## Workload Comparison

All of the preceding tests have been done with pure varchar field
types (plus family/series/time for the partition key).  I wanted to
know how performance with varchar types compared to other types likely
to be used in TS context, namely integers and doubles.

For these tests, Brian modified the YCSB workload so that buckets
could be created with arbitrary numbers of columns, as before, but
also with variable type.  This enables us to run direct comparison of
benchmark grids against 10-byte varchar types, for example, 8-byte
signed integer types, and 8-byte double types.

![5by5 Type Comp](Benchmarks/ebay_poc/typeComp.png)

Results are shown above.  10-byte varchar and 8-byte integers are
quite comparable, while 8-byte doubles are significantly slower to
process -- up to 60% slower as the processing time becomes dominated by the
per-write handling (ie, large numbers of columns):

![5by5 Type Comp](Benchmarks/ebay_poc/intDoubleComp.png)

This suggests that if you have data that can be represented as
integers _or_ double, you are significantly better off representing it
as integers (i.e., temperatures as integer tenths of degrees, for
example: 2334 tenths, instead of 23.34 C)

<a name=ebay_ring_comp></a>
## Ringsize Comparison

All of the scaling model benchmarks were executed with a fixed
ringsize of 64.  In these tests, we modify the ringsize from 8 - 64 to
examine the effect, if any, of ringsize on the write throughput.

![5by5 Ring Comp](Benchmarks/ebay_poc/ringComp.png)

The only notable effect is that for ringsize < #node, some nodes are
not processing data, but for ringsize > #node, performance is flat.

<a name=ebay_opt_comp></a>
## OS Optimizations

Bill has implemented scripts that prepare all the optimizations we
recommend in our website, and short-duration benchmark grids showed no
positive effect on the throughput (in fact, there is a slight decline
in throughput when the optimizations are put in place):

![5by5 Os Opt Comp](Benchmarks/ebay_poc/osOptComp10Byte.png)

(Teal is without optimizations, and blue is with).

To investigate whether the optimizations provided any benefit in
long-duration tests, I've also now completed a 72-hr test where the
cluster is saturated with writes of 10 x 10-byte columns.  Results are
shown below:

![5by5 Os Opt Comp](Benchmarks/ebay_poc/ebayLdOptCmp.png)

The long-duration results are consistent with the short-term grids, in
that for the first 24 hours of the test, the optimized cluster
actually had somewhat lower throughput than the non-optimized version.
At approximately 26 hours, the optimized cluster had a sudden drop in
throughput w.r.t. to the non-optimized cluster, and throughput
remained lower for the duration of the test.

From that point onward, both clusters showed a similar (percentage)
decline in throughput vs. time until the disk was filled.  The traces
are truncated at roughly the point where the disk was 98% full in both
cases (0.98 out of a max of 1TB per system host), at which point the
throughput showed another stepwise drop by 50% from the mean level.
(the optimized cluster took longer to reach this point than the
non-optimized cluster, since the average throughput had been lower for
the previous 40 hours).

Note that this test was slightly different from the previous
long-duration tests described <a href=#ebay_long_duration>here</a>; in
those tests we were writing 100 columns of 10-byte data rather than 10
columns of 10-byte data, so the rate of bytes to disk was
significantly higher.  With the higher data-rate, the throughput was
more constant with time as a function of percentage of the disk
filled, which you can see when all traces are overplotted:

![5by5 Os Opt Comp](Benchmarks/ebay_poc/ebayLdPlot2.png)

<a name=ebay_os_comp></a>
## Comparison across OS Images

To address performance variation on different operating systems, I
reran two sets of benchmarks (for the 5+5-node cluster, for both 10
and 100-byte columns) on both Ubuntu14.04 and on Kubernetes
Ubuntu16.04.  

![5by5 Ubuntu Comp](Benchmarks/ebay_poc/ubuntuComp.png)

Despite expectations to the contrary, the throughput on Kubernetes was
actually somewhat _lower_ than on the U14.04 instances.  (In the plots
above, the teal surface is for U14.04, magenta is for U16.04 -- top
row are the 10-byte column benchmarks, while the bottom row are the
100-byte column benchmarks)

In the process of doing these tests, Bill and I spent some time
investigating storage options in AWS.  There are two storage
specifications -- one with the AMI used to set up the instance, and
storage specifier on the instance.  We found that the _instance_
storage specifier takes precendence over the _AMI_ storage specifier.

The upshot of the storage investigations was that all of our
Ubuntu14.04 tests have been run using an AMI with 'standard' storage
specifier, but with an instance specification of 'gp2', and the
instance storage type was therefore gp2.  For the Ubuntu comparison
above, the instance storage type was gp2 for both U14.04 and U16.04.

Bill did find that there was a significant performance difference
between gp2 and standard storage -- nearly a factor of 3. (The default
YCSB TS test run for an hour on a 5-node cluster with gp2 storage gave
53K ops/sec average throughput, while the same test on standard
storage gave 18K ops/sec)

I subsequently reran some long-duration tests with a canonical version
of Xenial (Ubuntu 16.04.1 LTS (GNU/Linux 4.4.0-62-generic x86_64)),
with OS optimizations discussed below, and the results are
interesting.

Below I'm putting all of the long-duration tests I ran onto the same
plot, with integrated ops shown in the top panel, and relative ops/sec
shown in the bottom panel:

![5by5 Type Comp](Benchmarks/ebay_poc/ebayLdPlot3.png)

You can see that the Ubuntu16.04 trace is _very_ ratty to begin with,
but stabilized at a higher percentage of the initial throughput than
the Ubuntu14.04 tests.  (Curiously, the period of stabilization
coincided with when I turned on leveldb perf_counter logging, which
had been off to begin with.  This may just be a coincidence, or it may
be that the rattiness is related to leveldb activities whose behavior
is changed by the perf_counter logging).

Despite the initial instability, the U16.04 test gives a higher
integrated ops of any of the 10-byte x 10-column long-duration tests.
(I plot the integrated operations, because the absolute throughput
levels, while similar, are slightly different for each of the tests.
(Some tests had a lower throughput, but a higher sustained
_percentage_ throughput, than others).  Note however that the
_highest_ throughput was achieved in the U14.04 10-byte x 100-column
test that ran for only 24 hours (the blue trace).  
