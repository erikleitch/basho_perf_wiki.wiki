Back to [[Established Benchmarks]]

<hr>

_Last updated 13 February 2017 by Erik Leitch_

## KV PUT Latencies

We've spent considerable time in the past looking at mean latencies
for both KV and TS, but the mean is only a small part of the picture,
so I've wanted to revisit this topic for some time.  I finally took
some time to look into this in detail last week, and this page is an
attempt to summarize a few of the important points.

All the tests here were done on my laptop, by instantiating a single
client connection to a Riak node and writing a large number of
objects, measuring the round-trip latency for each one.  All writes
described here used normal buckets (i.e., not write-once), and nval=1
or 3.

### 1/f Noise ###
First, a note about real-world measurement.  When you set out to
measure end-to-end performance, you are, by definition, measuring the
performance of the entire system.  This means that depending on what
statistic you're looking at, your measurements can be strongly biased
by things that have _nothing whatsoever_ to do with the piece of the
system you actually care about -- in this case, latencies associated
with Riak's internal handling of data.

For example, in a well-designed test, the latency for writing a
fixed-size object in KV will be tightly-clustered around some value
that relates to your system's bandwidth, the internal architecture of
Riak, and backend handling of that object, including details of your
disk I/O.  That tight clustering of latencies is generally what we
mean to characterize when we set out to measure "KV PUT latencies".

But in practice, the platform you're running tests on is itself
non-deterministic.  A linux OS might decide to rebuild a locate
database in the middle of your tests, the round-trip response back to
the client might bog down for a few seconds while some unrelated
process saturates your bandwidth, or another user-space process might
preempt CPU cycles from your cluster while, say, a disk is being
backed up.  These are all examples of what in time-series analysis is
generally called "1/f noise" -- because in systems where the noise is
independent of time-scale (i.e., "white noise"), they inject
low-frequency noise that generally rises in inverse proportion to
frequency.

As an example, take a set of 10,000 latency measurements for KV writes
of a 1KB object:

![full hist](Benchmarks/kvlatency_distribution/histFullPlot.png)

You can see that the main distribution -- the thing that we actually
care about -- is tightly clustered (albeit with a non-negligible tail)
around 450 microseconds, but that there are two _very small_ secondary
peaks near 1500 and 2100 microseconds.  The tightly-clustered
distribution is repeatable from test to test, but those secondary
bumps in the extended tail are not.  That's because they have nothing
to do with Riak -- they are rare events where the system is doing
something unrelated and _everything_ -- including Riak -- bogs down.

Although those events are rare (maybe 100 integrated events out of
10,000), if the latencies associated with those events are large
enough, they can completely skew statistics like the mean, leading to
meaningless results (or at least, useless answers to the sorts of
questions we are typically trying to address with these kinds of
tests).

The standard pragmatic approach to this problem is _outlier rejection_
-- rejecting points that are inconsistent with the statistics of the
parent distribution.  As an example, if the width (standard deviation)
of the main distribution tells you that a 2000-microsecond latency
should occur much less than 1 time in 10,000 events, then you can
safely reject latencies > 2000 microseconds as spurious (or at least,
as not coming from the parent distribution).

### Means and Modes ###

With that in mind, we can attempt to pare down the results to the data
that actually have to do with Riak itself, and look at the behavior of
the latencies under different cluster architectures.  Below I present
a grid of 1KB PUT latency distributions for 1-node and 3-node clusters
(top to bottom), with nval set to either 1 or 3 (left to right).

![hist grid](Benchmarks/kvlatency_distribution/histGridPlot.png)

Note that all these tests were run on a single physical machine (my
laptop), so the multi-node tests are really just for illustration, not
intended to provide quotable numbers about how a physically-distinct
multi-node system should behave.  All the panels are on the same
x-scale, so you can see the general behavior that you'd expect: nval =
1 is faster than nval = 3, for example.

Another behavior that you should expect, but may not think about in
terms of statistics, is what happens when you move from 1 node to 3
with nval=1 (compare the top-left and bottom-left panels).  The
distribution no longer has a single peak (mode), but becomes bi-modal.
This is because with 3 nodes, 1/3 of requests are for writes to
partitions handled by the coordinating node (the first, smaller peak),
while 2/3 of requests have to be forwarded from the coordinator node
to the vnodes that own the relevant partitions (the second, larger
peak).

This multi-modality is typical of asymmetric systems like Riak, where
some requests take one path, and other requests take another.  It's
one example of why statistics like the mean are often beside the
point; consider a bimodal system where the two peaks are of equal
height and widely separated -- in that case, the mean represents a
value where the system spends virtually _no_ time, while the modes
represent places where the system spends virtually _all_ its time.
Asymmetric distributions with large tails are another; consider
node=1, nval=1 above, for example.  You may want to know where the
system spends _most_ of its time (the peak, or mode), or the point
above and below which the system spends _half_ its time (the median),
but the mean doesn't generally map to anything you actually want to
know.

And likewise with standard deviations -- statistics like the mean and
std only have simple interpretations for symmetric distributions
(specifically Gaussian distributions), but are not generally useful
for real-world distributions.  For an arbitrary distribution, it is
generally much more useful to talk about the _maximum likelihood
estimate_ (or, MLE), and _confidence intervals_ about that value --
usually intervals containing 68%, 95% and 99% of the distribution.  
Those confidence intervals are the generalization of the Gaussian
intervals encompassing 1, 2 and 3-standard deviations about the mean,
but for arbitrary asymmetric distributions.

<a name="kvputlatencyfull"></a>
### Latencies vs object size, Normal buckets, Nval = 1 ###

With all that in mind, we can draw some conclusions from these tests.
Below I'm plotting latencies for writes of KV objects as a function of
object size:

![latencies](Benchmarks/kvlatency_distribution/latencyCmpPlot.png)

The solid line is the mode (i.e., the peak, or _most common_ value for
the latency), the dashed line is the mean (the average latency), and
the dotted line is the median (value which 50% of latencies are above
and below).  Per the discussion above, the fact that the
mode/mean/median are different just means that the distributions have
strong asymmetric tails, and I would claim that the mode is the most
meaningful statistic, in terms of _what most people actually want to
know_.  The colored intervals are where the latencies lie 68% of the
time (green), 95% of the time (blue) and 99% of the time (pink).

* As noted in earlier investigations (see <a
href=https://github.com/basho/internal_wiki/wiki/Established-Benchmarks#riakkv_latencies>here</a>),
there is a plateau below 10KB in object size where the average latency
is independent of object size (though the widths of the 95th and 99th
percentile regions grow a bit with size).

* Within that plateau, the mode/mean/median are all around 500
microseconds, the upper bound of the 95th percentile region is 20-30%
above that value, and the upper bound of the 99th percentile region is
within 40% of that value.

* Between 10KB and 100KB, the system transitions from being dominated by
communication hops through Riak, to being dominated by data handling,
and therefore scales with data size.

* Beyond 100KB, the latency scales roughly linearly with data size,
reaching a most common latency (mode) of 30,000 microseconds (0.03s)
by 5MB, where the 99th percentile region lies just above 100,000
microseconds (0.1s), or 3x the mode.

### Latencies vs object size, Write-once buckets, Nval = 1 ###

With all that in mind, we can draw some conclusions from these tests.
Below I'm plotting latencies for writes of KV objects as a function of
object size:

![latencies](Benchmarks/kvlatency_distribution/latencyCmpPlot_nval1_w1c.png)

* For write-once buckets, the behavior is the same, transitioning to
  data-size domination around 100KB as before.

* At sizes < 10KB, the write-once latencies are roughly a factor of 2
  smaller than normal-bucket latencies, because in this regime the
  latency is dominated by riak operations, and write-once buckets
  eliminate the extra operation of a read before write.

* As can be seen below, where I've overlaid the normal and w1c latency
  curves, at sizes > 100KB, the write-once latency converges on the
  normal-bucket latency, since the read-before-write becomes
  increasingly irrelevant as the latency is dominated by backend
  handling of the large objects.

![latencies](Benchmarks/kvlatency_distribution/latencyCmpPlot_nval1_normal_w1c_cmp.png)