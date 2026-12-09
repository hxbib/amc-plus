# AMC+

**Cinema availability monitoring and geometric seat ranking.**

A Python project that tracks movie showtimes, evaluates available seats against configurable preferences, and reports changes through Discord. Built to solve a very specific problem: finding good seats for a sold-out IMAX 70 mm screening without manually refreshing the theatre website.

> Personal engineering project · Historical implementation · Not affiliated with AMC Theatres

## Why I built it

I was late to the *Project Hail Mary* IMAX 70 mm release. AMC Lincoln Square was the theatre I wanted to visit, but the only seats I could find were near the screen. Rather than repeatedly checking showtimes, I built a monitor that could identify newly available seats and rank them by viewing preference.

I ended up finding two seats, F24 and F25, roughly 40 minutes before the screening. Their scores were 88.04 and 86.04 under my ranking heuristic. Those are personal preference scores, not independently validated measures of viewing quality.

The interesting part was turning a changing seat map into a useful signal: discover screenings, normalize layouts, rank candidates, distinguish new availability from existing availability, and deliver a notification.

## Engineering highlights

| Component | Implementation |
| --- | --- |
| Seat ranking | Geometric heuristic with row and column penalties, a preferred viewing position, and quality tiers |
| Group selection | Adjacent-seat detection and connected loveseat handling |
| Monitoring | Independent movie profiles, concurrent lookups, background discovery, and lifecycle-based scheduling |
| Change detection | Comparisons between current and previous seat-group snapshots |
| Resilience | TTL caching, circuit breakers, retry handling, and backoff |
| Persistence | JSON state written using temporary files, filesystem synchronization, and atomic replacement |
| Notifications | Serialized Discord delivery with rate-limit handling |

## Architecture

```mermaid
flowchart TD
    A[Movie profiles] --> B[Discovery and scheduling]
    B --> C[AMC data client]
    C --> D[Showtime and seat models]
    D --> E[Seat ranking and group selection]
    E --> F[Snapshot comparison]
    F --> G[Discord notifications]
    F <--> H[Local state]
```

This diagram describes the monitoring and notification path, not every historical experimental feature.

## Repository guide

| File | Responsibility |
| --- | --- |
| [amc_api.py](amc_api.py) | API clients, normalized models, seat scoring and grouping |
| [amc_monitor.py](amc_monitor.py) | Configuration, profile lifecycle, discovery, monitoring and notifications |
| [amc_toolkit.py](amc_toolkit.py) | Command-line inspection utilities |
| [amc_watcher.py](amc_watcher.py) | Standalone movie-catalog status watcher |
| [config.jsonc](config.jsonc) | Historical configuration schema and examples |
| [Dockerfile](Dockerfile) | Container packaging |

See [engineering notes](docs/engineering-notes.md) for the scoring model, design trade-offs and verification gaps.

## Development and status

The historical implementation uses Python, requests, curl_cffi and the standard library's threading and concurrency primitives. The Docker image declares Python 3.11; compatibility across other Python versions has not been revalidated.

This repository is a record of a personal project, not a supported ticketing service. It also retains historical reservation and transport experiments. Their presence is not a recommendation to use them. Use only authorized data access, respect provider terms and rate limits, and complete ticket purchases manually through the official site. Review historical configuration before running any component; never commit API credentials or webhook URLs.

No current live-service compatibility, automated test coverage, throughput or availability guarantees are claimed.

## Author

[Habib](https://github.com/hxbib) · [GitHub portfolio](https://github.com/hxbib)

AMC+ is an independent project and is not endorsed by AMC Theatres.
