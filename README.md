# Efficient LLM Inference for Diverse Muslim Languages and Cultures

Website for the competition at the **Muslims in ML Workshop, NeurIPS 2026**.

**Live site:** https://mojtabaa4.github.io/efficient-inference-challenge/

Teams build the fastest serving system for multilingual chat in English, Persian, Arabic,
Indonesian, Hindi and Urdu, on two tracks:

| Track | Hardware | Model | Baseline |
|---|---|---|---|
| 1 | 1× NVIDIA H200 | Gemma 4 31B (dense) | 1.1 req/s |
| 2 | 1× NVIDIA GB10 (DGX Spark) | Gemma 4 26B-A4B (MoE) | 0.2 req/s |

A submission is ranked by its claimed request rate, but only if it stays within 4 percentage points
of the baseline accuracy in every language and passes a 30-minute run with p95 TTFT ≤ 15 s,
p95 ITL ≤ 100 ms and ≤ 3% failed requests.

- Data: https://huggingface.co/EfficientLLMInferenceCompetition
- Proposal: https://openreview.net/forum?id=V6lS3h7E01

## Editing the site

The site is plain HTML/CSS/JS, so there is no build step. Edit and push to `main`.

| What | Where |
|---|---|
| Dates | `index.html`, search for `EDIT DATES HERE` (the Timeline section) |
| Contact channel | `index.html`, search for `EDIT CONTACT HERE` |
| Starter kit / submission instructions | `index.html`, the `#participate` section (replace the "Coming soon" banner) |
| Leaderboards | `index.html`, the `#leaderboard` cards |
| Organizer photos and affiliations | `assets/img/organizers/README.md` |
| Colors, fonts, layout | `assets/css/style.css` (variables at the top) |

Preview locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploying (GitHub Pages)

Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)`.
The `.nojekyll` file makes GitHub serve the files as-is.

## License

Site content is licensed under [CC BY 4.0](LICENSE).
