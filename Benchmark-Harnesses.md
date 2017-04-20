Back to [[Performance Group]]

<hr>
#Harnesses
We currently use three separate test harnesses for benchmarking Riak:

1. **basho_bench**

  Our oldest and most extensively vetted tool, erlang-based. 
  
  Repo can be found at https://github.com/basho/basho_bench.  

  Extensive, though perhaps somewhat out-of-date documents can be found at http://docs.basho.com/riak/kv/2.1.4/using/performance/benchmarking/.

2. **YCSB**

  Java-based Yahoo Cloud Serving Benchmark, extensively used by the rest of the world for comparing database performance.  Our fork of YCSB, containing Riak-specific drivers, can be found at https://github.com/basho-labs/YCSB

3. **SJB**

  A Java-based tool written by Brian McClain as a sanity-check on our modifications to YCSB.  Repo can be found at https://github.com/BrianMMcClain/simple-java-benchmark

# Framework
**basho-perf**

The performance group is currently migrating to a framework that allows configurable deployment of Riak/Cassandra to a variety of test clusters, with testing driven by any of the above harnesses, runnable by anyone with access to the basho-labs repos from the local commandline.  

This framework is encapsulated in the repo https://github.com/basho-labs/basho-perf, with in-repo documentation TBD by Bill Soudan, and hopefully here as well!