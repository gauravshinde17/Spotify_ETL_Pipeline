# Spotify ETL Pipeline

A serverless, event-driven data pipeline that extracts playlist data from the Spotify Web API, transforms it into clean relational tables, and makes it queryable with SQL — built entirely on AWS.

## Architecture

```mermaid
flowchart LR
    S[Amazon EventBridge<br/>daily schedule] -->|triggers| A[Lambda: Extraction]
    A -->|raw JSON| B[(S3: raw_data/to_processed)]
    B -.S3 event: object created.-> C[Lambda: Transformation]
    C -->|clean CSVs| D[(S3: transformed_data)]
    B -.moved after processing.-> E[(S3: raw_data/processed)]
    D --> F[Glue Crawler]
    F -->|schema| G[Glue Data Catalog]
    G --> H[Athena]
    H -->|SQL queries| I[Analysis / BI]
```

**Flow:**
1. **Amazon EventBridge** triggers the extraction Lambda on a daily schedule — no manual runs needed.
2. **Extraction Lambda** authenticates with Spotify (Client Credentials flow), pulls track data for a given playlist, and saves the raw JSON response to S3 (`raw_data/to_processed/`).
3. An **S3 event notification** (object-created trigger) automatically invokes the transformation Lambda the moment a new raw file lands — no manual hand-off between stages.
4. **Transformation Lambda** reads the raw JSON files from S3, splits them into three normalized tables — `songs`, `albums`, `artists` — deduplicates where appropriate, and writes each as CSV back to S3 (`transformed_data/`). Processed raw files are moved to `raw_data/processed/` to avoid reprocessing.
5. **AWS Glue Crawler** scans the transformed CSV folders and automatically infers a schema, registering it in the Glue Data Catalog.
6. **Amazon Athena** queries the cataloged tables directly with standard SQL — no separate database needed.

The pipeline is fully event-driven end to end: a scheduled trigger starts extraction, and an S3 event automatically chains into transformation — no manual intervention required between steps.

## Tech stack

- **Python** — `spotipy`, `boto3`, `pandas`
- **AWS Lambda** — extraction and transformation, each as an independent function
- **Amazon EventBridge** — scheduled trigger for the extraction Lambda
- **Amazon S3** — raw and transformed data storage (data lake pattern), with event notifications chaining the pipeline stages
- **AWS IAM** — least-privilege roles scoped to the project bucket
- **AWS Glue** — schema inference and data cataloging
- **Amazon Athena** — SQL querying over S3 data

## Project structure

```
.
├── lambda/
│   ├── extraction/
│   │   └── lambda_function.py       # Pulls playlist data from Spotify, saves raw JSON to S3
│   └── transformation/
│       └── lambda_function.py       # Transforms raw JSON into songs/albums/artists CSVs
├── notebooks/
│   └── S_Data_Pipeline.ipynb        # Local exploration and prototyping
├── .env.example                     # Required environment variable names (no real values)
└── README.md
```

## Setup

**Environment variables** (set in Lambda console or local `.env`, see `.env.example`):
```
client_id=your_spotify_client_id
client_secret=your_spotify_client_secret
```

**IAM permissions required** for the Lambda execution role:
- `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` scoped to the project bucket

**Triggers:**
- Extraction Lambda: Amazon EventBridge rule on a daily schedule
- Transformation Lambda: S3 event notification (`s3:ObjectCreated:*`) on the `raw_data/to_processed/` prefix

**Dependencies:**
```
spotipy
boto3
pandas
```

## Example query

Once the Glue Crawler has run, the transformed data is queryable directly in Athena:

```sql
SELECT * FROM "spotify_db"."songs_data" LIMIT 10;
```

## Possible extensions

- Connect Athena to a BI tool (QuickSight / Power BI) for dashboards
- Add error handling for malformed or partial track records
- Add a Glue trigger so the crawler re-runs automatically after each transformation, instead of on a fixed schedule