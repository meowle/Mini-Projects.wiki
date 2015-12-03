- UPGMA (Unweighted group method with arithmetic mean):
    * Sequential clustering algorithm
    * Start with things most similar: build a composite OTUs
    * Distance to this OTU are computed as arithmetic means.
    * From new group of OTUs, pick pair with highest similarity etc.
- Average-linkage clustering
- UPGMA weakness:
    * UPGMA assumes that the rates of evolution are the same among different lineages.
    * In general, should not use this method for phylogenetic tree reconstruction (unless believe assumption)
    * Produces a rooted tree
    * As a general clustering method (as we discussed in an earlier lecture), it is better…