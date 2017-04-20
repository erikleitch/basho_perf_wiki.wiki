Back to [[Performance Group]]

<hr>

# Performance-Related Resources

## Index
* <a href=#graph>Graphing Tools</a>
* <a href=#profile>Profiling Tools</a>
* <a href=#bench>Benchmarking Tools</a>
* <a href=#analysis>Analysis Tools</a>
* <a href=#data>Datasets and Data Simulators</a>

## <a name=graph>Graphing Tools</a>

I've created a github repo with some of my code for producing graphviz diagrams at https://github.com/erikleitch/riak_graphviz.  It could use a lot more work, but it's a start!

## <a name=profile>Profiling Tools</a>

* Profiling of the query path has been done with a simple C++ library implemented as an erlang NIF, that allows timing of arbitrary sections of the codebase in a unified way within both the erlang layer and the various C/C++ bits of the code. That code is encapsulated here: https://github.com/erikleitch/profiler, with use examples in the README.

* I've started a meta-repo of scripts to automate Riak profiling, including emacs lisp macros for adding profiling points into an existing riak codebase, erlang scripts for running exercising the various code paths, python scripts for merging the results with riak diagrams, and bash scripts to orchestrate the entire process.  These are not well-documented, because they have so-far only been used by me, but are being maintained at: https://github.com/erikleitch/riak_profiling.

## <a name=bench>Benchmarking Tools</a>

Similar to the profiling tools mentioned above, this is a meta-repo of scripts for using both riak_test and basho-perf to profile TS and KV latencies and throughputs.  Repo https://github.com/erikleitch/basho-perf-scripts contains erlang modules and riak_test scripts for profiling latencies during riak_test runs, bash scripts for executing those tests, and python scripts for graphing the results.

## <a name=analysis>Analysis Tools</a>

* [[Dynamic Ring Analysis]]
* [[Query Sonograms]]

## <a name=data>Datasets and simulators</a>

### TCW Data

We came away with some very useful data from our visit to the Weather Company in January, which we've made available for testing purposes.

Thanks to Chris Coughlan and Paul Hagan this has now been organized into an access-controlled s3 bucket, which is available to anyone within the company for appropriate internal use.

Data are located in S3 bucket called 'twc-data' (http://twc-data.s3.amazonaws.com/) and Chris has created an IAM user with read-only access to that bucket.

Files containing three types of TWC data have been uploaded to the bucket:

   `$ s3cmd ls s3://twc-data`<br>
   `2016-02-04 12:04 1327727136   s3://twc-data/impression_20160113.json.gz`<br>
   `2016-02-04 12:09 3454678685   s3://twc-data/locationupdate_20160113.json.gz`<br>
   `2016-02-04 12:22 5730372401   s3://twc-data/wu_20160113.json.gz`<br>

If you do want to use the data, please first get approval from Dave or Erik, then contact Paul or Chris for access credentials.

## Riak Configuration for Rapid Convergence

James has done some research into improving cluster convergence speed, and has recommendations for advanced config parameters.  Those recommendations are detailed <a href=https://github.com/basho/internal_wiki/wiki/Riak-Test-Rapid-Cluster-Convergence>here</a>.
