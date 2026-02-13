# API Stability Scorer - Function Tasks

This document describes the three key tasks that the `api-stability-scorer` function must perform to evaluate API evolution discipline in a context-sensitive manner.

---

## Task 1: Evaluate Versioning and Release Discipline

**Purpose:** Assess how well the library adheres to semantic versioning principles, manages pre-1.0 status, and controls the frequency and severity of breaking changes.

**What This Task Must Judge:**

This task evaluates the library's versioning contract and release practices through multiple lenses:

- **SemVer Compliance:** Does the library explicitly claim to follow Semantic Versioning? More importantly, does the release history demonstrate actual adherence? The task must look for evidence of violations — breaking changes in minor versions, behavioral changes in patch releases, or migration guides attached to non-major releases. It must distinguish between stated policy ("we follow SemVer") and demonstrated behavior (changelog evidence of violations).

- **Pre-1.0 Maturity Assessment:** If the library is at version 0.x, is this legitimately experimental software, or is it a mature library hiding behind the pre-1.0 escape hatch? The task must evaluate the disconnect between version number and actual maturity/adoption. A library with years of production use, thousands of stars, and extensive documentation that remains at 0.27.0 is not respecting the social contract of stability. The task must also assess whether pre-1.0 libraries communicate their instability clearly and provide migration guidance between minor versions.

- **Breaking Change Management:** How often does the library introduce breaking changes, and how severe are they? A major version every six months suggests rapid disruption; every two to three years suggests measured evolution. When breaking changes occur, can users upgrade with simple find-and-replace, or must they rewrite significant integration code? Are breaking changes properly bundled into major versions, or do they leak into minors and patches?

- **Edge Case Handling:** Does the library have documented positions on SemVer gray areas? Is deprecating a function (without removal) a minor or patch change? Is fixing a widely-depended-upon bug considered breaking? Thoughtful libraries articulate these positions; undisciplined ones leave consumers to discover through broken builds.

**Context Sensitivity:**

The standards for this task vary dramatically by context:

- **Daily deployers + hobby projects** can tolerate minor SemVer violations and pre-1.0 instability. They can react quickly to breakage.
- **Quarterly releasers + regulated projects** need strict SemVer compliance, mature (1.0+) versions, and rare, well-documented breaking changes. A SemVer violation or pre-1.0 status should significantly reduce the score.
- **Large teams** face enormous blast radius from breaking changes — hundreds of files, weeks of migration. They need infrequent, bundled breaking changes.

**Signals of High Quality:**
- Explicit SemVer commitment with demonstrated adherence across release history
- Pre-1.0 libraries that either graduate to 1.0 or clearly communicate instability
- Breaking changes only in major versions, with 2-3 year intervals
- Documented positions on versioning edge cases
- Evidence of regression testing to prevent accidental breaks

**Signals of Low Quality:**
- Breaking changes in minor/patch releases
- Mature libraries permanently stuck at 0.x with no roadmap to 1.0
- Frequent major versions (every 6 months or less)
- Vague or absent versioning policy
- Evidence of user complaints about unexpected breakage

---

## Task 2: Evaluate Communication and Documentation Discipline

**Purpose:** Assess the quality, completeness, and actionability of the library's changelog, deprecation notices, and backward compatibility commitments.

**What This Task Must Judge:**

This task evaluates how well the library communicates changes and guides users through evolution:

- **Changelog Quality:** Does a comprehensive changelog exist? Is it consistently maintained across releases? Does it distinguish between breaking changes, new features, deprecations, and bug fixes? A changelog saying "various improvements and bug fixes" is worse than no changelog — it creates the illusion of communication without providing information. The task must evaluate completeness (are all user-facing changes documented?), actionability (does it tell users what they need to do?), and consistency (is it maintained for every release?).

- **Deprecation Discipline:** How does the library remove old functionality? Are deprecations announced well in advance of removal? Does the library provide deprecation warnings (at runtime, in documentation, or both)? Are these warnings accompanied by migration guidance — not just "this is deprecated" but "use this instead, which provides equivalent behavior"? What is the deprecation timeline? A library that deprecates in version N and removes in N+1 gives almost no adaptation time. One that maintains deprecated APIs for two major versions demonstrates respect for users' migration timelines.

- **Backward Compatibility Commitment:** Does the library explicitly state a backward compatibility policy? Is it specific ("we guarantee interface and behavioral compatibility within major versions for all public APIs") or vague ("we try to minimize breakage")? Does the library clearly define what constitutes the public API versus internal implementation? Does it commit to both interface and behavioral stability? Are there compatibility test suites that verify old usage patterns still work?

- **Migration Support:** For major version upgrades, does the library provide migration guides, codemods, compatibility layers, or incremental adoption paths? Can users migrate incrementally, or must they upgrade everything at once?

**Context Sensitivity:**

Communication requirements scale with release cadence, team size, and regulatory requirements:

- **Daily deployers** can inspect diffs directly; terse changelogs suffice.
- **Quarterly releasers** depend on changelogs as their primary window into three months of evolution; comprehensive documentation is critical.
- **Regulated systems** may require changelogs as compliance artifacts for auditors.
- **Solo developers** can adapt to deprecations quickly.
- **Large teams** need long deprecation windows (multiple major versions) to coordinate migration across dozens of services.
- **Regulated teams** may need to validate replacement APIs before migrating, adding months to timelines.

**Signals of High Quality:**
- Comprehensive, consistently maintained changelog following Keep a Changelog format
- Breaking changes prominently highlighted with migration instructions
- Deprecation warnings provided 2+ major versions before removal
- Migration guidance includes replacement APIs and behavioral equivalence notes
- Explicit backward compatibility policy with clear public API definition
- Automated migration tooling (codemods, compatibility layers)

**Signals of Low Quality:**
- Missing or inconsistent changelogs
- Vague entries like "various improvements"
- Deprecations removed in the next version with no warning
- No migration guidance for breaking changes
- Absence of backward compatibility policy
- Sudden removal of functionality without deprecation cycle

---

## Task 3: Evaluate Long-Term Support and Contextual Appropriateness

**Purpose:** Assess whether the library provides the long-term maintenance guarantees required by the consumer's context, and synthesize all dimensions into a holistic judgment of stability appropriateness.

**What This Task Must Judge:**

This task focuses on long-term stability guarantees and holistic assessment:

- **LTS Availability and Quality:** Does the library offer Long-Term Support releases? Are they clearly designated? What is the support window (6 months, 2 years, 5 years)? More importantly, are LTS releases actually maintained? Are security patches backported promptly? Is there a clear end-of-life policy? Do LTS versions overlap, giving users time to migrate from one LTS to the next without a support gap? Some libraries designate LTS releases but then neglect them, leaving users stranded on versions with known vulnerabilities.

- **Security Patch Management:** For LTS releases and current versions, how quickly are security vulnerabilities addressed? Are patches released promptly? Are they backported to supported versions? Is there transparency about security issues?

- **Maintenance Activity:** Is the library actively maintained, or is it stagnant/abandoned? Active maintenance with disciplined evolution is very different from abandonment. The task must distinguish between "stable because well-maintained" and "stable because dead."

- **Holistic Context Fit:** This is the synthesis task. It must consider the cumulative effect of all dimensions and catch patterns that individual assessments might miss. Does the library demonstrate practical awareness of user needs, or wishful thinking about hard problems? Is domain expertise evident in the pitch? Are there specific, actionable stability practices, or vague aspirations?

**Context Sensitivity:**

LTS needs vary dramatically by context:

- **Daily deployers + hobby projects:** LTS is irrelevant. They're always on the latest version.
- **Monthly/quarterly deployers:** LTS becomes valuable as upgrade cadence slows.
- **Regulated systems:** LTS is often a compliance necessity. Medical devices, financial systems, and aviation software may require years of support for validated versions. The absence of LTS for regulated consumers should dramatically lower the score.
- **Embedded systems/long-lived deployments:** May need 5+ year support windows.

The holistic assessment must also integrate the context variables into a final judgment:

- **Forgiving context (daily/hobby/solo):** Even pre-1.0 libraries with minimal documentation may score moderately well if they're responsive and evolving actively.
- **Demanding context (quarterly/regulated/large):** Even mature libraries may score poorly if they lack LTS, have sparse changelogs, or show poor deprecation discipline.

**Signals of High Quality:**
- Clear LTS designations with multi-year support windows
- Overlapping LTS versions to prevent support gaps
- Prompt security patch releases and backporting
- Active maintenance with regular releases
- Evidence of domain expertise and practical awareness
- Acknowledged challenges with mitigation plans

**Signals of Low Quality:**
- No LTS releases despite mature library status
- LTS versions neglected or abandoned
- Slow security patch response
- Stagnant/abandoned library (no recent releases)
- Magical thinking about stability challenges
- Vague on execution, specific only on vision

---

## How the Tasks Work Together

These three tasks decompose the multi-dimensional stability assessment into coherent evaluation domains:

1. **Task 1** evaluates the *versioning contract* — does the library make and honor promises about what changes when?
2. **Task 2** evaluates the *communication contract* — does the library explain changes clearly and guide users through evolution?
3. **Task 3** evaluates the *long-term commitment* and synthesizes everything into a contextual appropriateness judgment.

Together, they answer the fundamental question: **"Given who I am, how I work, and what I need, can I trust this library to evolve without breaking my world?"**

The final score from 0 to 1 reflects not absolute quality, but contextual appropriateness — the same library may score 0.9 for daily hobby developers and 0.4 for quarterly regulated teams, because the context demands different things.
