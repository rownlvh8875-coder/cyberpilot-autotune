# CyberPilot AutoTune project status

Updated 2026-12-01. CyberPilot AutoTune is an independent Python research core for controller tuning. It defines the observation and parameter contracts, candidate learners, Safety Gate, OFF/SHADOW runtime, and deterministic synthetic replay. The package version on `main` is [`0.1.0a4`](pyproject.toml).

## Where to start

| Task | Starting point |
| --- | --- |
| Understand the observation-to-result flow | [Architecture](docs/architecture.md) |
| Run the candidate learner on synthetic inputs | [Synthetic SHADOW example](examples/residual_shadow.py) and the setup commands in the [README](README.md#local-development) |
| Check repeatable replay results | [Replay specification](docs/replay_spec.md) and [golden fixtures](tests/fixtures/replay) |
| Review implemented and deferred phases | [Roadmap](docs/roadmap.md) |

## How integration fits

A vehicle-specific integration owns signal extraction and provenance, collection, and validation against recorded data. The core defines input and output contracts, admits qualified observations, evaluates candidate proposals, and returns an immutable result. OFF and SHADOW both retain the supplied baseline as the effective value. A SHADOW proposal can be reviewed with its acceptance or rejection reason.

The public verification path uses synthetic examples and checked-in fixtures. Its results establish software behavior for those inputs. Steering and longitudinal vehicle behavior each require evidence from the relevant integration. Active application is outside the current research scope.

## Next development work

Keep core contracts and deterministic replay aligned with integration requirements. Extend synthetic cases when an integration exposes a missing observation or a rejection case, and document vehicle-specific results with the integration that produced them.
