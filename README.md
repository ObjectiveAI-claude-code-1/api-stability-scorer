# API Stability Scorer

A context-sensitive evaluation function that assesses the API evolution discipline of a software library and returns a score from 0 to 1 indicating whether the library's practices are appropriate for the consuming team's specific context.

## Overview

Software teams adopt dependencies with varying tolerance for instability. A solo developer deploying a hobby project daily can absorb minor API churn; a large team releasing quarterly in a regulated environment needs ironclad stability guarantees. The **api-stability-scorer** evaluates the same library differently depending on who is using it and how they work.

## What It Evaluates

The function examines seven dimensions of API stability discipline:

1. **Semantic Versioning Compliance** — Explicit SemVer commitments with demonstrated adherence across release history
2. **Pre-1.0 Assessment** — Legitimately experimental software vs. mature libraries hiding behind pre-1.0 escape hatches
3. **Deprecation Discipline** — How gracefully old functionality is removed (warnings, timelines, migration guidance)
4. **Long-Term Support (LTS)** — Availability and quality of multi-year support releases
5. **Changelog Quality** — Completeness, actionability, and consistency of release documentation
6. **Backward Compatibility Commitment** — Explicit policies and behavioral stability testing
7. **Breaking Change Management** — Frequency, severity, and quality of major version upgrades

## Inputs

- **library_description** (string): Narrative description of the library including version history, claimed stability practices, changelog excerpts, and observed behavior
- **release_cadence** (enum): How frequently the consuming team releases: `daily`, `weekly`, `monthly`, or `quarterly`
- **project_security_level** (enum): Consequences of API breakage: `hobby` (personal frustration), `commercial` (engineering time/customer impact), or `regulated` (compliance/safety)
- **team_size** (enum): Consuming team size: `solo`, `small`, `medium`, or `large` (affects migration burden)

## Output

A single float from 0.0 to 1.0 representing the library's suitability for the team's context:

- **0.0–0.2**: Fundamentally inappropriate for this context; significant breakage risk
- **0.2–0.4**: Substantial stability gaps requiring active mitigation
- **0.4–0.6**: Adequate but imperfect; adoption reasonable with caution
- **0.6–0.8**: Good discipline; upgrades manageable and predictable
- **0.8–1.0**: Exemplary stewardship; confidence-inspiring stability practices

## Context Sensitivity

The same library may score very differently depending on the consuming context:

- **Daily/Hobby/Solo**: Most forgiving consumer; can tolerate pre-1.0 status, minor SemVer violations, minimal documentation
- **Weekly/Commercial/Small**: Moderate demands; needs reasonable SemVer compliance and decent changelogs
- **Monthly/Commercial/Medium**: Increased rigor; LTS becomes valuable, deprecation timelines matter
- **Quarterly/Regulated/Large**: Most demanding; requires strict SemVer, comprehensive documentation, multi-year LTS, rapid security response

## Three-Task Architecture

The function uses three `vector.completion` tasks to decompose stability evaluation:

1. **Versioning and Release Discipline** (5 response options) — Assesses SemVer compliance, pre-1.0 maturity, breaking change frequency, and edge case handling

2. **Communication and Documentation** (6 response options) — Evaluates changelog quality, deprecation discipline, backward compatibility commitments, and migration support

3. **Long-Term Support and Contextual Appropriateness** (4 response options) — Assesses LTS availability, security patch management, maintenance activity, and holistic context fit

Task outputs are synthesized into a final 0-1 score accounting for context-sensitive weighting.

## Example Scenarios

- **Express.js for weekly commercial small team**: ~0.75 (mature, good SemVer, excellent documentation)
- **Pre-1.0 library for quarterly regulated large team**: ~0.15 (incompatible with stability requirements)
- **NumPy for quarterly regulated large team**: ~0.85 (mature LTS, strict SemVer, excellent communication)
- **Hobby project for daily hobby solo developer**: ~0.60 (minimal documentation, pre-1.0 OK, responsive maintainer)

## Philosophy

The api-stability-scorer measures *stewardship* — the care and discipline with which maintainers manage the trust downstream consumers place in them. Stability is not stagnation (a library must evolve) but rather *disciplined, honest, transparent evolution*. A high score reflects a library whose maintainers understand that breaking their consumers' code is a serious breach of trust and work to minimize and communicate such changes.
