# ExperimentHub — Feature flags and controlled product experiments

> **Planned project · Documentation only**
> This repository contains the design for a future implementation. All examples are hypothetical. There is no runnable software or measured performance yet.

Assign users consistently to product variants, collect exposure events and compare outcomes with explicit quality checks.

**Industry** — SaaS, e-commerce and product analytics

## The problem

A team rolling out a new checkout can count people who never saw the change, assign returning visitors to different variants or declare a winner before enough data arrives. Teams need a repeatable assignment policy and clear definitions for exposure, conversion and guardrail metrics.

### Who would use it

| User | Decision or task |
| --- | --- |
| Product manager | Define a hypothesis, primary outcome and stopping rule before launch. |
| Application developer | Integrate flag evaluation and record when a variant is shown. |
| Analyst | Check assignment quality, outcome windows and uncertainty before interpreting a result. |

## A worked example

A synthetic storefront compares a shorter checkout with the current flow. A visitor reloads the page three times and completes one order. The report should count one exposed participant and one conversion. If the flag was fetched but checkout never rendered, that fetch alone must not enter the exposure denominator.

### First release workflow

1. Define an experiment, randomization unit, eligibility rules, variant allocation and primary metric.
2. Publish an immutable configuration revision with a start date, observation window and guardrail policy.
3. Evaluate a stable assignment from an opaque subject ID and experiment seed. Record exposure when the variant is displayed.
4. Ingest deduplicated conversion and error events. Join outcomes to valid exposures inside the declared window.
5. Show counts, estimated effects, uncertainty and data-quality warnings before a human release decision.

## Proposed design

Separate flag evaluation from event processing. A client can use a previously validated configuration during a short outage and then fall back to the control experience when it expires. An analysis job snapshots eligible exposures and mature outcome windows before computing results.

### Technology choices

| Initial stack | Responsibility |
| --- | --- |
| Go and PostgreSQL | Serve versioned configuration, assignment rules and an initial event store. |
| TypeScript and React | Build the experiment console and browser SDK. |
| Python | Implement independent assignment fixtures and a fixed-horizon analysis report. |
| A local storefront simulator | Generate repeat visits, delayed outcomes and known synthetic effects. |

**Later options.** Introduce Kafka and ClickHouse only after measuring ingestion and query bottlenecks. Add a Python SDK that shares the browser SDK's assignment fixtures.

### Records and interfaces

Keep flag, experiment revision, allocation range, assignment unit, exposure and event ID distinct. Store pseudonymous participant IDs, event time and arrival time. Define a unique conversion event key and retain the analysis cutoff and metric version.

| Proposed interface | Expected behavior |
| --- | --- |
| `GET /flags/{key}` | Return an authorized configuration revision and expiry. |
| `POST /events` | Accept exposure and outcome events with per-event acknowledgments. |
| `GET /experiments/{id}/report` | Return variant counts, exclusions, intervals and warnings. |

## Correctness and failure handling

- Use identical assignment fixtures across SDKs. Freeze allocation during analysis or begin a separately tracked experiment.
- Flag an unexpected sample ratio or incompatible instrumentation before interpreting results.
- Handle repeated visits at the chosen randomization unit. Define the analysis horizon in advance and label early reports as provisional.

### Running the first pilot

Use synthetic traffic and opaque identifiers. Limit who can publish flags and audit configuration changes. Track configuration age, rejected events and ingestion delay. Provide a tested switch to restore the control experience independently of the analysis job.

## Implementation plan

1. Write a hypothesis and metric specification for one checkout experiment.
2. Build deterministic assignment and test the same fixtures in two languages.
3. Add event ingestion, deduplication and exposure attribution.
4. Replay a no-effect scenario, a known simulated effect and a broken instrumentation scenario. Compare with an independent calculation.

**Outside the first release.** Automatic winner selection, personalized pricing, real user tracking and high-stakes decisions.

## Acceptance tests

| Scenario | Expected outcome |
| --- | --- |
| A visitor refreshes checkout | Assignment stays stable and participant counts stay unique. |
| A conversion is delivered twice | The report records one outcome. |
| Exposure logging fails for one variant | The report flags data quality and withholds a recommendation. |

### What to measure

Report unique exposures, conversion rate differences with uncertainty intervals, assignment imbalance and guardrail changes. Run repeated no-effect simulations to check how often the chosen decision rule generates a false positive.

### Evidence for the first working release

Publish a repeatable setup with sample inputs, the acceptance test results and a short walkthrough of the example above. Include a failure and recovery path. Record the version, environment, workload and limitations alongside any measurements. Update the status at the top when an implementation is available.
