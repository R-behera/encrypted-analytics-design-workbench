# Architecture

## Product framing

- Industry: privacy tech
- Core problem: Data teams need a practical way to evaluate privacy-preserving analytics designs before sensitive workloads are deployed.
- Upstream source: google/heir

## Stack

- FastAPI service for manifest and signal endpoints
- 3D static landing page for GitHub Pages in `docs/`
- Docker and Compose for local packaging
- GitHub Actions smoke workflow

## Workflow

1. The operator lands on the static product page and understands the decision context.
2. The app exposes a live manifest and signal layer via API.
3. The repo stays ready for extension into domain-specific data flows.
