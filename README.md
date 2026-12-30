# remote-jobs-index

Daily public index used by the Apify actor [remote-jobs-latam](https://apify.com/diegocraft26/remote-jobs-latam).

- `manifest.json` — schema version, `generated_at`, counts, shard checksums.
- `directory.json.gz` — company boards (ATS vendor + slug), with optional inferred company domain.
- `jobs/<ats>.jsonl.gz` — compact active job records per ATS.

## Usage

Base URL: `https://diegocraft26.github.io/remote-jobs-index`

```bash
curl -s https://diegocraft26.github.io/remote-jobs-index/manifest.json | jq
```

The Apify actor loads this index by default (`source: "index"`); override with `indexUrl` or `MULTI_ATS_INDEX_BASE`.

## Attribution

Company directory built from the open dataset
[LastRound AI Hiring Data](https://github.com/fyrosofttech/lastroundai-hiring-data)
by LastRound AI, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Study: https://lastroundai.com/blog/salary-transparency-study-2026

The index only contains data from publicly accessible job-board endpoints
(Greenhouse, Lever, Ashby, Workable, Recruitee). SmartRecruiters is excluded.
Not affiliated with any ATS vendor.
