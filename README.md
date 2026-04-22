# Encrypted Analytics Design Workbench

Data teams need a practical way to evaluate privacy-preserving analytics designs before sensitive workloads are deployed.

Inspired by [google/heir](https://github.com/google/heir).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/encrypted-analytics-design-workbench/`
