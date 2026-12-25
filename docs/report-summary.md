# Research report summary

## Network & Predictive Analytics: Assessing evolving trust and collaboration patterns in the crypto asset market from 2010 to 2016

**Authors:** Ryan Strauss and Supanut Chindawan  
**Context:** DAAN 846, Penn State graduate Data Analytics program

## Research objective

The study explores how trust and distrust develop in an online cryptocurrency reputation network. It evaluates whether reputation scores, brokerage measures, community structure, and temporal patterns offer complementary ways of identifying potentially concerning relationships. The network is based on ratings between Bitcoin OTC users, rather than transfers of cryptocurrency.

## Dataset and analytical design

The Stanford SNAP Bitcoin OTC dataset contains 35,592 timestamped rating events covering 5,881 users. Ratings range from −10 to +10 and are approximately 89% positive. A directed edge represents the source user's assessment of a target user.

The supplied notebook normalizes ratings to the interval [−1, 1], converts Unix timestamps to UTC datetimes, and aggregates repeated directed rating relationships by their mean. Community membership in the exploratory implementation is derived from an undirected absolute-weight projection of the directed network.

The final report extends this exploratory analysis with directed graph methods, Leiden communities, and time-based snapshots. Results from the report and saved notebook outputs therefore should not be treated as identical implementations.

## 1. Identifying high-risk users over time

The research uses the Fairness–Goodness Algorithm (FGA) as a network-based reputation measure. A user's goodness depends on the ratings received and the fairness of raters; fairness measures how consistently a rater's ratings agree with the estimated goodness of the users they rate. Fairness multiplied by the target's goodness provides a predicted rating. Here, fairness refers to rating reliability, not demographic fairness.

The final report identified 180 users with full-history goodness scores of −1. Many had only one or two received ratings, and elevated-risk episodes were generally short, often lasting one or two months. The result highlights the need to interpret reputation scores alongside the volume and recency of available evidence.

![Monthly goodness analysis](../figures/monthly-goodness.png)

*Monthly goodness analysis from the final report.*

## 2. Identifying key brokers and potentially risky gatekeepers

Brokerage centrality identifies users that may connect otherwise separated parts of the network. The notebook estimates this using:

- Louvain community membership and the number of edges crossing community boundaries.
- A candidate score combining bridge-edge counts and degree.
- A 150-user shortlist followed by proximal (local) betweenness calculations in two-hop ego networks, with sampling to reduce runtime for larger ego graphs.
- Fairness and goodness estimates to distinguish structural importance from reputation.

The revised final report uses directed graph analysis and Leiden communities, directed degree, and a composite measure combining local betweenness and degree. It reports a modularity of 0.4894 for its directed community analysis.

The June 2011 snapshot, the most active month by edge activity according to the report, illustrated a core-periphery structure. Most prominent brokers had relatively favorable reputation, although some structurally important users had lower goodness. Brokerage should not be interpreted as evidence of misconduct on its own.

![Directed network](../figures/directed-trust-network.png)

*Directed trust network from the final report.*

## 3. Assessing distrust clustering

Negative relationships may be concentrated among a small group, form clustered patterns, or extend beyond community boundaries. The exploratory notebook compares:

- Positive, negative, and signed intra-community edge densities.
- Clustering coefficients calculated on negative-edge subgraphs.
- Positive and negative incoming ratings, both globally and within the user's own community.
- Stability of community negative-density rankings under repeated deletion of 70% of edges, using fixed baseline communities across ten repetitions.

The revised report examines both intra-community and inter-community negative edges in directed snapshots. Its August 2013 analysis describes negative relationships within some communities as well as across communities, illustrating that distrust is not restricted to a single isolated cluster.

![Directed distrust clustering](../figures/directed-distrust-clustering.png)

*Distrust clustering from the final report.*

![Community meta-graph](../figures/community-meta-graph.png)

*Community-level relationships from the final report.*

## 4. Investigating network evolution

The temporal analysis compares monthly network activity, largest weakly connected component, negative-rating patterns, and modularity. The final report describes activity and connectivity peaks in 2011 and 2013 followed by a decline, episodic spikes in negative ratings, and increasing modularity as community separation becomes more pronounced.

![Monthly network evolution](../figures/monthly-network-evolution.png)

*Monthly network evolution from the final report.*

## Limitations and interpretation

- A reputation rating is not an independently verified fraud label. Neither low goodness nor structural brokerage establishes misconduct.
- Users with few ratings are subject to sparse-evidence effects.
- Community assignments depend on graph construction, time window, algorithm, and parameters. Community labels in different analyses are not necessarily comparable.
- The exploratory brokerage implementation uses candidate shortlisting and local/sampled betweenness for computational efficiency, not an exact global centrality ranking.
- The edge-removal exercise measures sensitivity to missing connections under fixed community assignments; it does not establish out-of-sample predictive performance.
- No held-out evaluation of predicted ratings is included in the supplied notebook.
- The supplied notebook includes the exploratory brokerage and distrust-clustering analyses only. The final report's revised directed-Leiden implementation and monthly analyses are summarized here, not represented as reproducible notebook code.

## References

- Stanford Network Analysis Project, [Bitcoin OTC trust weighted signed network](https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html).
- Kumar et al. (2016), [Edge Weight Prediction in Weighted Signed Networks](https://cs.stanford.edu/~srijan/pubs/wsn-icdm16.pdf).

This document summarizes the collaborative final research report for portfolio purposes. The figures are reproduced from that report.
