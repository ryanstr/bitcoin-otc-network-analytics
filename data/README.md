# Data source

Download `soc-sign-bitcoinotc.csv.gz` from the [Stanford SNAP Bitcoin OTC dataset page](https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html), and save it in this directory without decompressing it:

```
data/
├── README.md
└── soc-sign-bitcoinotc.csv.gz
```

The compressed file is a headerless CSV with four columns:

| Column | Description |
|---|---|
| SOURCE | User providing the rating |
| TARGET | User receiving the rating |
| RATING | Signed reputation rating from −10 to +10 |
| TIME_EPOCH | Rating timestamp (Unix seconds, UTC) |

The raw dataset is not included in this repository. See the source page for the original data documentation and citation information.
