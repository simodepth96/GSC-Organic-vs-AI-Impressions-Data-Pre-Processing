# GSC Organic vs AI Impressions Data Pre-Processing


## How to Use

### Step 1 — Get your GSC exports
Go to **Google Search Console → Performance → Search results**, set your date range, then click **Export → Download CSV or Excel**. Do this twice:

- **Standard report** — clicks, impressions, CTR, position by page
- **AI features report** — switch the search type to "AI features" and export again

### Step 2 — Open Google Colab
Go to [colab.research.google.com](https://colab.research.google.com) → New notebook, paste the script into a single cell and run it.

### Step 3 — Upload your files
When prompted, click **Choose Files** and select both exports at the same time. The script will auto-detect which file is which based on their sheet structure.

### Step 4 — Adjust thresholds (optional)
| Variable | Default | Description |
|----------|---------|-------------|
| `CLICKS_PERCENTILE` | `0.25` | What counts as "low clicks" for zero-click detection |
| `AI_PERCENTILE` | `0.75` | What counts as "high AI impressions" |

### Step 5 — Clustering & charts
For the GSC Only, GSC AI Only, and Zero-click segments, the script:
- Strips the domain from each URL and tokenises the path
- Runs HDBSCAN clustering
- Applies one-hot encoding to label each cluster
- Plots Plotly bar charts showing impressions by category

## Outputs

### CSVs

| File | Segment | Description |
|------|---------|-------------|
| `gsc_ai_all_pages.csv` | All pages | Full merged dataset with segment labels |
| `gsc_ai_user_ai_signals.csv` | User & AI signals | Pages in both GSC standard and GSC AI |
| `gsc_ai_gsc_only.csv` | GSC only | Organic pages absent from AI — BOFU intent or technical AI eligibility gap? |
| `gsc_ai_ai_only.csv` | AI only | AI-visible pages outside top GSC — TOFU or informational intent? |
| `gsc_ai_zero_click.csv` | Close to zero-click | Pages where AI answers the query, driving few clicks |
