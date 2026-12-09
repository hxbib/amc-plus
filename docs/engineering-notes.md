# Engineering notes

## Problem and design

The monitoring problem combines changing upstream data with a subjective ranking function. Keeping the two concerns conceptually separate makes it possible to evaluate ranking without contacting a cinema provider.

The historical code represents showtimes, seats and candidate groups in `amc_api.py`. Profiles and monitoring lifecycle live in `amc_monitor.py`. The catalog watcher is an independent entry point.

## Ranking model

`score_seat` maps a seat's row and column position within a layout to a numeric preference score. The original design favors horizontally centered seats around 62% of the way back, with penalties for less desirable positions. The result is classified into quality tiers. This is a heuristic based on personal viewing preferences; it is not an acoustic or optical simulation.

Group selection considers adjacency and connected loveseat pairs. The group model provides stable identifiers that the monitoring layer can compare across snapshots.

A useful future offline demonstration would visualize synthetic layouts, the ranking surface and the selected groups, including edge cases such as irregular rows and unavailable seats.

## Reliability choices

- Background discovery and per-profile monitoring allow independently configured movies to be tracked.
- Local state enables comparisons across scans and process restarts.
- Temporary-file writes, fsync and replacement reduce the risk of partially written state files.
- Caching, backoff and circuit breakers are present in the historical implementation.
- Notification serialization helps separate delivery from monitoring bursts.

These mechanisms do not establish exactly-once delivery, crash-proof behavior or production reliability.

## Trade-offs and limitations

The original design prioritized solving a time-sensitive personal problem. Its main monitor is large and combines several responsibilities; configuration is also extensive. Upstream responses can change, and the scoring heuristic depends on the accuracy of the normalized layout. No current provider integration has been verified for this documentation refresh.

Historical reservation and transport experiments remain outside the scope of this documentation update. A supported future public version should use authorized data sources and notification-only behavior, with purchases handled manually.

## Verification roadmap (not implemented by this refresh)

| Area | Proposed offline check |
| --- | --- |
| Ranking | Known synthetic layouts, bounds, deterministic results and center preference |
| Groups | Row boundaries, gaps, unavailable seats and connected pairs |
| State | Unchanged and changed snapshots, restart recovery and corrupted input |
| Scheduling | Mock-clock transitions and cancellation |
| Delivery | Mock webhook success, failure and duplicate events |
| Packaging | Reproducible dependency lock, CI and a documented runtime |

No benchmark numbers or test results are presented because these checks have not been run.
