# Steps
1. IP-to-AS mapping
    * Unknown hops are mapped to `*`
    * If replies for a hop originate from different ASes, include as an AS set.
2. Remove `*` entries
3. Remove duplicate ASes

# Special cases
While we keep track of the following cases, we do **not** remove them during preprocessing since we are interested in _differences_ between BGP and traceroute data.

* **IXP AS:** Additional entry in the AS path caused by an IXP.
* **Sibling AS:** Different ASN caused by organizations which own multiple ASes but do not announce all.
* **AS "loops":** Traceroute hops can result in AS paths of the form `A B A`, which would be invalid for BGP. An actual routing loop, however, would lead to the traceroute not terminating. Furthermore, we do not care about the order of ASes, just if they occur in the path or not. For this purpose, we can simply remove this duplicate.
* **Private ASNs:** This is a bit of a chicken-and-egg problem. These should not occur in BGP announcements, but they will only occur in the traceroute data, if they occur in BGP announcements. The IP-to-AS mapping is done based on BGP data after all.
* **Hops after destination:** Similar to the AS "loops" it can happen that the traceroute reaches the destination AS that contains the target IP, but then appears to leave it temporarily. This is an artifact of multiple traceroute probes being routed over different paths (e.g., due to load balancing). Since these are valid cases (some packet entered these ASes after all), we include them.
* **Third party addresses:** Caused by traceroute's behavior of replying with the _outgoing_ interface's address instead of the _incoming_ one. Might lead to differences in the path. We will look at them when they become a problem, but according to [Hyun2003] they are rather rare.

[Hyun2003]: https://www.caida.org/publications/papers/2003/3rdparty/3rdparty.pdf


