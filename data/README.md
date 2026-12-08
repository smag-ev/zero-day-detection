# Data

The datasets are **not** included in this repository. Download them from the Canadian Institute for Cybersecurity (University of New Brunswick):

| Dataset | Source |
|---|---|
| CIC-IDS2017 | https://www.unb.ca/cic/datasets/ids-2017.html |
| CSE-CIC-IDS2018 | https://www.unb.ca/cic/datasets/ids-2018.html |
| CICIoT2023 | https://www.unb.ca/cic/datasets/iotdataset-2023.html |

Place the CSV (or Parquet) files under `data/datasets/`, one folder per dataset:

```
data/
└── datasets/
    ├── CICIDS2017/        # flow CSVs
    ├── CSE-CIC-IDS2018/   # flow CSVs
    └── CICIoT2023/        # flow CSVs
```

The notebook assigns files to a dataset by matching the path against `2017`, `2018`, or `iot` / `2023` (case-insensitive), so each dataset's folder or file names must contain one of those keywords. Subfolders are searched recursively.

Processed subsets are cached in `data/cache/` after the first run. Delete that folder to rebuild them.

If you use a different location, change `DATA_DIR`, `CACHE_DIR` and `RESULT_DIR` in the second code cell of the notebook.
