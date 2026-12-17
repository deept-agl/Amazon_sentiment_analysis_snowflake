# AI Sentiment Analysis in Snowflake: Amazon reviews with Cortex AI_SENTIMENT and Streamlit

**Turn thousands of Amazon product reviews into overall and aspect-level sentiment (quality, value, usability, durability, packaging) with Snowflake Cortex `AI_SENTIMENT`, flag reviews where the stars don't match the words, and explore it all in a Streamlit dashboard.** Data comes free from Snowflake Marketplace.

![Project overview](docs/project_image.png)

▶️ **Video walkthrough:** [AI Sentiment Analysis Dashboard in Snowflake](https://youtu.be/nfCa2VROUkI)

---

## What this project does

**Marketplace data → review sample → `AI_SENTIMENT` → analysis table → views → Streamlit**

- Reads products and reviews from the **Amazon Best Sellers Ratings and Reviews** Marketplace listing.
- Builds a balanced, cost-capped sample: up to 500 reviews, at most 20 per product.
- A stored procedure sends only not-yet-analysed reviews to `AI_SENTIMENT`, in batches you choose, and stores the overall sentiment plus 5 aspect sentiments. Sentiment is computed once, so the dashboard never calls Cortex on refresh.
- It compares stars with the written sentiment (`RATING_SENTIMENT_MATCH`, `MISMATCH_TYPE`) and sets `REQUIRES_ATTENTION` on reviews worth a look.
- Four views feed a Streamlit app with Overview, Product Analysis and live-analysis tabs.

## Architecture

```mermaid
flowchart TB
    MP[("Marketplace<br/>AMAZON_BEST_SELLERS_RATINGS_AND_REVIEWS<br/>PRODUCTS · REVIEWS")] --> S[("REVIEW_SAMPLE<br/>≤500 reviews, ≤20 per product")]
    S --> P["PROCESS_REVIEW_SENTIMENT(n)<br/>only unanalysed rows"]
    P -->|AI_SENTIMENT<br/>overall + 5 aspects| A[("REVIEW_SENTIMENT_ANALYSIS")]
    A --> V1[[VW_SENTIMENT_OVERVIEW]]
    A --> V2[[VW_PRODUCT_SENTIMENT]]
    A --> V3[[VW_ASPECT_SENTIMENT]]
    A --> V4[[VW_RATING_MISMATCH]]
    V1 & V2 & V3 & V4 --> UI["Streamlit<br/>Amazon Review Sentiment Analyzer"]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN` in a region where Cortex `AI_SENTIMENT` is available (or cross-region inference on).
- The free Marketplace listing **Amazon Best Sellers Ratings and Reviews**, installed as database `AMAZON_BEST_SELLERS_RATINGS_AND_REVIEWS` (Data Products > Marketplace > search the name > Get).
- Streamlit in Snowflake (or Snowflake CLI to deploy the app folder).

## Setup and run order

```bash
git clone https://github.com/deept-agl/Amazon_sentiment_analysis_snowflake.git
```

| # | File | What happens |
|---|---|---|
| 1 | `sql/01_account_setup.sql` | Warehouse `AMAZON_SENTIMENT_WH`, database `AMAZON_SENTIMENT_DB`, schema `ANALYTICS`, and the `CORTEX_USER` grant. |
| 2 | `sql/02_inspect_marketplace_data.sql` | Row counts, empty or very short reviews, star distribution and verified purchases. Read-only. |
| 3 | `sql/03_create_review_sample.sql` | Builds `REVIEW_SAMPLE` from valid reviews joined to products. |
| 4 | `sql/04_test_sentiment.sql` | Tries `AI_SENTIMENT` on 5 reviews, overall and with the 5 aspects, so you see the result shape. |
| 5 | `sql/05_create_analysis_table.sql` | Creates `REVIEW_SENTIMENT_ANALYSIS`. |
| 6 | `sql/06_create_processing_procedure.sql` | Creates `PROCESS_REVIEW_SENTIMENT(P_LIMIT)`. |
| 7 | `sql/07_run_analysis.sql` | Runs 10 reviews, checks them, then 100 more, and shows progress. Repeat the `CALL` until the sample is done. |
| 8 | `sql/08_create_views.sql` | Creates the 4 dashboard views. |
| 9 | `Review_analysis_app/` | Create a Streamlit app in Snowsight with `streamlit_app.py` (database `AMAZON_SENTIMENT_DB`, schema `ANALYTICS`, warehouse `AMAZON_SENTIMENT_WH`), or run `snow streamlit deploy` from that folder. |

No secrets or config files: the app uses the active Snowflake session.

## Expected output

- `REVIEW_SAMPLE` with up to 500 rows.
- After step 7, each analysed review has `OVERALL_SENTIMENT` (positive, negative, neutral or mixed) and the 5 aspect columns. Aspects a review doesn't mention come back as not applicable.
- Reviews like 5 stars with negative text show `RATING_SENTIMENT_MATCH = FALSE` and a `MISMATCH_TYPE`.
- The dashboard shows the sentiment split, stars vs sentiment, aspect sentiment, and a per-product drill-down.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Database 'AMAZON_BEST_SELLERS_RATINGS_AND_REVIEWS' does not exist` | Get the Marketplace listing first and keep that database name, or edit the name in `02` and `03`. |
| `Unknown function AI_SENTIMENT` | Cortex isn't available in your region. Run `ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION';` |
| Dashboard says to run the procedure first | `REVIEW_SENTIMENT_ANALYSIS` is empty. Run `CALL AMAZON_SENTIMENT_DB.ANALYTICS.PROCESS_REVIEW_SENTIMENT(10);` |
| Worried about cost | Keep the batch size small. Each review is analysed once, and re-running the procedure skips analysed reviews. |

## Cleanup

Run `cleanup.sql` (drops the schema, database and warehouse). Remove the Marketplace database under Data Products if you no longer need it.

## What you'll learn

- Using Snowflake Marketplace data with no ingestion
- Cortex `AI_SENTIMENT` for overall and aspect-based sentiment
- Cost control: sampling, batching and storing AI results once
- Building a Streamlit in Snowflake dashboard on top of views
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
