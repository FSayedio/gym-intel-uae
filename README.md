# Gym Intel UAE

Tracks published gym membership prices in the UAE and shows them on one dashboard, with a source link and a date behind every number.

It is a small data platform that runs entirely on a laptop: a CSV goes in, a background job validates and stores it, and Grafana shows the result. Around that sits the part most side projects skip: least-privilege database roles, backups that are proven to restore, a local Kubernetes cluster, and a CI pipeline that rebuilds the whole thing from nothing on every pull request.

<!-- Add a dashboard screenshot here: docs/images/dashboard.png -->

## Why

Gym prices are hard to compare. One brand advertises a monthly figure, another hides a joining fee in the checkout, a third ties the price to a commitment. This project records only what an official page actually states, on the date it was read. Anything the page does not say stays unknown. It helps you read the offers and decide for yourself. It does not rank gyms or pick a winner.

## How it works

```mermaid
flowchart LR
    A[Membership CSV] --> B[Elixir app + Oban jobs]
    B --> C[(PostgreSQL)]
    C --> D[Grafana dashboard]
    E[Official gym pages] -. weekly change check .-> B
```

1. A reviewed CSV of membership offers is submitted.
2. An Oban background job validates every row and imports the file in one transaction, so a bad row rejects the whole file.
3. PostgreSQL stores each offer as an observation with its source and date.
4. Grafana reads the database through a read-only account and draws the comparison.
5. Every Monday at 09:00 Dubai time, a scheduled job re-reads the official source pages and flags any that changed, so a person can review them. It never changes a price by itself.

## What is in here

| Area | What was built |
| --- | --- |
| Application | Elixir with Ecto and Oban, packaged as a release that runs as a non-root user |
| Database | PostgreSQL with separate owner, migrator, app and read-only roles |
| Dashboard | Grafana, with its dashboard and data source defined in Git |
| Containers | Multi-stage Dockerfile with digest-pinned base images; build tools kept out of the runtime image |
| Kubernetes | Local Kind cluster: app and Grafana Deployments, PostgreSQL StatefulSet on a persistent volume, scoped Secrets, readiness probes, CPU and memory limits |
| Backups | Every update takes a backup, restores it into a separate database to prove it works, then keeps the latest two |
| Recovery | Interrupted imports are detected and resumed safely |
| Source checks | Weekly change detection across seven official pages for four gym brands, including one page that needs a headless browser |
| CI | Two GitHub Actions jobs on ARM64. One creates a disposable Kubernetes cluster and runs the full migrate, update, backup and restore cycle |
| Tests | More than 200 automated tests, about three times as much test code as application code |

## Run it

You need an ARM64 Mac or Linux machine with Docker running, plus `kubectl`, `curl`, `openssl` and `shasum`. First create the local secret files described in [local development](docs/local_development.md).

```sh
sh scripts/k8s.sh bootstrap   # download a pinned Kind binary and create the cluster
sh scripts/k8s.sh prepare     # build images, create Secrets, start PostgreSQL
sh scripts/k8s.sh roles       # create the database roles
sh scripts/k8s.sh migrate     # apply the schema
sh scripts/k8s.sh start       # start the app and Grafana
sh scripts/k8s.sh update data/memberships.csv
```

Then open <http://127.0.0.1:3001/d/gym-intel-offers>.

Docker Compose is kept as a development and recovery alternative. See the [operator runbook](docs/operator_runbook.md).

## Data and limits

- Prices are advertised charges as published on the date shown. They are not live quotes or all-in costs.
- Plans from different gyms are not equivalent. Terms, access and commitments differ.
- The weekly check detects that a page changed. It does not verify that a price is still correct.
- This is a local deployment. It has no high availability and no off-device backup.
- This project is independent and is not affiliated with any gym brand.

## Documentation

**Running it**
- [Kubernetes setup and daily commands](docs/kubernetes.md)
- [Operator runbook (Compose)](docs/operator_runbook.md)
- [Local configuration and credentials](docs/local_development.md)

**How it works**
- [Data contract](docs/data_contract.md)
- [Update lifecycle](docs/update_lifecycle.md)
- [Backup and restore verification](docs/database_recovery.md)
- [CSV import recovery](docs/csv_import_recovery.md)
- [Weekly source checks](docs/source_checks.md)
- [Observation integrity](docs/observation_integrity.md)
- [Update status reports](docs/update_status.md)

**Project**
- [CI checks](docs/ci.md)
- [Roadmap](docs/roadmap.md)

## How it was built

I designed the system and directed an AI coding agent to implement it. Every change arrived as a pull request and had to pass both CI jobs before I merged it. The working rules for the agent are in [AGENTS.md](AGENTS.md).
