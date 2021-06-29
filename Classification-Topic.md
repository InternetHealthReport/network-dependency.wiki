Explanation of the fields in the classification topics

* `timestamp`: Timestamp (as UNIX epoch in seconds) for which the classification was run
* `scope`: Scope AS for the following dependencies
* `equal`: List of dependencies with equal rank.
  * Format: `(AS, BGP score, TR score, rank)`
* `mismatched`: List of dependencies with different rank.
  * Format: `(AS, BGP score, BGP rank, TR score, TR rank)`
* `bgp_only`: List of dependencies only occurring in BGP.
  * Format: `(AS, score, rank)`
* `tr_only`: List of dependencies only occurring in traceroute.
  * Format: `(AS, score, rank)`