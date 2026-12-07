# Tower packet traffic anomalies

Status: proposal. Tracking: [NashMesh suggestion #80](https://github.com/nashmesh/nashmesh.github.io/issues/80).

## Goal

Help operators spot unusual packet volumes at infrastructure tower nodes without manually watching traffic. Flag a potential problem for investigation; do not infer an outage cause or take action on a node.

## Proposed first version

- Define the tower-to-observer mapping and whether the metric counts unique packets or observations. Validate it against packets reported by multiple observers before selecting a default.
- Aggregate counts into hourly or daily buckets using existing CoreScope observer data. Mark incomplete or missing buckets as unknown rather than zero. Establish a minimum history requirement and check for expected time-of-day changes and low-variance or low-volume baselines.
- Surface the observed count, baseline, threshold, direction, tower, and time bucket in a graph or reviewable alerts queue. Evaluate the suggested warning and critical thresholds of three and six standard deviations against historical samples before treating them as defaults.
- Compare CoreScope’s existing write-source anomaly detection before adding alert plumbing. That detector monitors ingestion behavior; the requested metric is infrastructure-node traffic.

## Verification

Cover normal variations, spikes, drops, a missing observer, insufficient baseline history, and packets reported by multiple observers. Verify that a flag shows the data behind it and cannot trigger an automatic node intervention.
