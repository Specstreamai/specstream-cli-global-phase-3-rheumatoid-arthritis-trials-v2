# Global Phase 3 Rheumatoid Arthritis Trials v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Clinical Trial Registry v2 Directory** (613,819 total rows across global clinical trial protocol lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global Phase 3 Rheumatoid Arthritis Trials v2 2026"
```

## Sample Schema

Columns: `nct_id`, `study_title`, `sponsor`, `sponsor_class`, `condition`, `intervention`, `phase`, `study_type`, `status`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-clinical-trial-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
