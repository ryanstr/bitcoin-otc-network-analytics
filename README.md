# Bitcoin OTC: Network & Predictive Analytics

**Analyzing evolving trust, brokerage, and distrust in cryptocurrency markets, 2010–2016**

A graduate network analytics research project by **Ryan Strauss and Supanut Chindawan**, Penn State Data Analytics (DAAN 846).

## Project overview

Online peer-to-peer cryptocurrency marketplaces rely on reputation to establish trust between participants. This project uses a signed, directed, temporal network of Bitcoin OTC reputation ratings to investigate the evolution of trust, the structural importance of brokers, and the concentration of negative relationships. The objective is to identify network-based risk signals that complement conventional transaction or user-level analysis.

The project combines graph analytics, reputation scoring, community detection, exploratory data analysis, and temporal network analysis.

## Data

The [Stanford SNAP Bitcoin OTC trust network](https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html) contains:

| Metric | Value |
|---|---:|
| Users (nodes) | 5,881 |
| Rating events | 35,592 |
| Positive ratings | Approximately 89% |
| Rating scale | −10 to +10 |
| Observation period | November 2010–January 2016 |

Each edge represents a reputation rating from one user to another, including its timestamp. These are **not** Bitcoin blockchain transactions.

## Research questions

1. **User risk:** Which users exhibit the lowest trust scores, and how does their reputation evolve over time?
2. **Network brokerage:** Which users connect communities, and do structurally important brokers also exhibit low trust?
3. **Distrust clustering:** Are negative relationships concentrated within communities or distributed across groups?
4. **Network evolution:** How do network activity, connectivity, negative ratings, and community structure change over time?

## Methodology

- Constructed a directed, signed, weighted network and aggregated repeated rating relationships.
- Applied the Fairness–Goodness Algorithm (FGA) to estimate user reputation and rater reliability, including fairness–goodness products as rating predictions.
- Identified candidate brokers through cross-community edges, degree, and local betweenness centrality.
- Used Louvain community detection in the supplied exploratory notebook and directed Leiden community detection in the revised research report.
- Measured positive and negative edge density, negative-edge clustering, and received positive and negative ratings.
- Investigated robustness by repeatedly removing a portion of edges and comparing community-level rankings.
- Examined monthly network activity, connectivity, reputation, and modularity in the broader report.

## Key findings from the final report

- **Low reputation is often based on limited evidence.** The report identified 180 users with full-history goodness scores of −1; many had very few received ratings, and high-risk episodes were generally short.
- **Brokerage is not inherently a risk indicator.** The June 2011 analysis illustrated a core-periphery network with most prominent brokers exhibiting relatively favorable reputation, alongside some lower-goodness users.
- **Distrust is both local and cross-community.** The August 2013 analysis showed that negative ratings were concentrated in some communities while also crossing community boundaries.
- **The network changed substantially over time.** Monthly activity and the largest weakly connected component peaked during active periods in 2011 and 2013 before declining; negative-rating spikes and increasing modularity suggested changes in community segregation.

These findings concern reputation-network patterns, not confirmed fraudulent activity or causal effects.

### Network structure and evolution

![Directed trust network from the final report](figures/directed-trust-network.png)

*Directed trust-network visualization from the final report.*

![Monthly network evolution from the final report](figures/monthly-network-evolution.png)

*Temporal network metrics reported across the observation period.*

## Repository contents

| File or folder | Purpose |
|---|---|
| [notebooks/bitcoin_otc_network_analytics.ipynb](notebooks/bitcoin_otc_network_analytics.ipynb) | Python exploratory analysis for brokerage and distrust clustering, including saved outputs |
| [docs/report-summary.md](docs/report-summary.md) | Summary of all four research questions, final methodology, findings, and limitations |
| [figures/](figures/) | Selected visualizations from the final research report |
| [data/README.md](data/README.md) | Dataset source and download instructions |
| [requirements.txt](requirements.txt) | Python dependencies for the supplied notebook |

**Scope:** The supplied notebook records earlier Louvain-based analyses for research questions 2 and 3, including iterative development of the broker pipeline. The final report also discusses monthly analyses and a revised directed-Leiden approach. Those additional analyses are documented here, but their runnable code is not included in the supplied notebook. Saved notebook outputs reflect the original runs rather than a fresh execution.

## Getting started

1. Download the compressed Bitcoin OTC ratings file from the SNAP dataset page and place it at `data/soc-sign-bitcoinotc.csv.gz`.
2. From the repository root, install the notebook dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start JupyterLab:

   ```bash
   jupyter lab
   ```

4. Open `notebooks/bitcoin_otc_network_analytics.ipynb`. Follow the notebook section headings; earlier interrupted brokerage experiments can be skipped in favor of the optimized pipeline.

The notebook can also be opened directly on GitHub without running it. For Google Colab, upload the dataset into a `data` directory in your Colab working directory before running the data-loading cell.

## Technology

Python · pandas · NumPy · NetworkX · Jupyter Notebook · Graph Analytics · Community Detection · Predictive Reputation Modeling

## Attribution

Research by Ryan Strauss and Supanut Chindawan as part of the Penn State DAAN 846 graduate course. The data are provided by the Stanford Network Analysis Project (SNAP). See the dataset page for citation information and any applicable data-use terms.
