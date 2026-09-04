# Downloading a Subset of Physiological Data with DataLad

This guide shows how to download only the physiological data you need from the OpenNeuro dataset ds006644, without downloading the rest of the dataset (which includes large neuroimaging files).

`docs/ONBOARDING.md` §2.1 has the condensed version; this is the full walk-through. Clone the dataset **outside** the project repo, or under the gitignored `data/` directory — never commit dataset content.

## 1. Activate your Python virtual environment

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

## 2. Install DataLad

```bash
pip install datalad
```

DataLad also requires Git and git-annex. Make sure these are installed on your system.

## 3. Clone the dataset

```bash
datalad clone https://github.com/OpenNeuroDatasets/ds006644.git
cd ds006644
```

This downloads the dataset structure and metadata, but does not retrieve all of the large data files.

## 4. Find the physiological files

Before downloading anything, inspect the dataset structure:

```bash
find . -iname '*physio*' -o -iname '*phys*'
```

This identifies files and directories related to physiological data without downloading the contents of large annexed files.

## 5. Download only the physiological data you need

The physio recordings sit under each subject's functional runs as a BIDS
`_physio` pair — a `.json` sidecar (column names, `SamplingFrequency`,
`StartTime`) and a gzipped TSV of samples:

```
sub-01/ses-01/func/sub-01_ses-01_task-rest_physio.json
sub-01/ses-01/func/sub-01_ses-01_task-rest_physio.tsv.gz
```

Use `datalad get` on exactly those paths. Get the `.json` too — the parser
needs it to know which column is the cardiac / PPG / pulse-ox channel.

```bash
# one run
datalad get sub-01/ses-01/func/sub-01_ses-01_task-rest_physio.json \
            sub-01/ses-01/func/sub-01_ses-01_task-rest_physio.tsv.gz

# all physio files for one subject
datalad get "sub-01/**/*_physio.*"

# all physio files in the dataset (still far smaller than the imaging)
datalad get "**/*_physio.tsv.gz" "**/*_physio.json"
```

Do **NOT** run this — it retrieves the entire dataset, imaging included:

```bash
datalad get .
```

## Important

Check the dataset structure before running `datalad get`, since the exact paths determine where the physiological recordings or derived physiological data are stored. The goal is to retrieve only the required physiological files and keep the download as small as possible.