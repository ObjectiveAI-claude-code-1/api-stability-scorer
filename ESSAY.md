# API Stability Scorer: A Philosophy of Trustworthy Evolution

## Introduction

Software does not exist in isolation. Every library, every framework, every dependency a team adopts is an act of trust — a bet that the upstream maintainers will steward their API with discipline, communicate changes clearly, and respect the downstream consumers who have woven that library into the fabric of their own systems. The **api-stability-scorer** is a `scalar.function` that attempts to quantify this trust. It evaluates the API evolution discipline of a software library and returns a score from 0 to 1, where 0 represents chaotic, undisciplined API evolution that is inappropriate for the consumer's context, and 1 represents exemplary stewardship — an API that evolves with grace, transparency, and respect for its users.

But stability is not a monolith. A solo developer deploying daily from a hobby project lives in a fundamentally different universe than a large team shipping quarterly releases of a regulated medical device. The api-stability-scorer must be *context-sensitive*: it does not evaluate stability in the abstract, but stability *relative to who is consuming the library, how they ship, and what they can tolerate*. This essay explores the dimensions of evaluation, the philosophy underpinning each, and the subtle interplay between them.

---

## The Inputs: Defining the Evaluation Space

### Library Description

The primary input is a textual description of the library under evaluation. This is not a URL or a structured manifest — it is a *narrative*. It may include version numbers, release history summaries, documented SemVer adherence policies, deprecation workflows, Long-Term Support (LTS) strategies, changelog excerpts, and stated backward compatibility commitments. The richness (or poverty) of this narrative is itself a signal: a library that can articulate its evolution discipline clearly is more likely to practice it. A library described only by "v3.2.1, released last Tuesday" offers far less assurance.

The function must parse this narrative for both explicit claims ("We follow SemVer strictly") and implicit signals (a changelog full of undocumented breaking changes in minor versions). It must distinguish between *stated policy* and *demonstrated behavior*, because many libraries claim SemVer compliance while routinely violating it.

### Release Cadence

The consumer's release cadence — daily, weekly, monthly, or quarterly — is the critical contextual lens through which all stability metrics are refracted. This is not about the library's release cadence, but the *consumer's* release cadence. A team that deploys daily can absorb minor instability: if a patch release introduces a subtle regression, they can pin, patch, or adapt within hours. A team that releases quarterly has a three-month window during which they must trust that their dependencies remain stable, well-documented, and backward-compatible. For them, an undocumented breaking change in a minor version is not an inconvenience — it is a project-threatening event discovered during an already-stressful release cycle.

### Project Security Level

The stakes of failure vary enormously. A *hobby* project can tolerate API churn because the cost of breakage is measured in personal frustration, not business impact or human safety. A *commercial* project needs reasonable stability because breakage costs engineering time, delays features, and may affect customers. A *regulated* project — medical devices, financial systems, aviation software — needs ironclad stability guarantees because breakage may violate compliance requirements, trigger audit failures, or endanger lives. For regulated systems, LTS releases aren't a nice-to-have; they are a compliance necessity. Detailed changelogs aren't a courtesy; they are an audit trail.

### Team Size

Team size affects the capacity to absorb API instability. A *solo* developer has deep knowledge of every dependency but no backup if an upgrade goes wrong during a critical deadline. A *small* team has some redundancy but limited capacity for dependency maintenance. A *medium* team can likely dedicate someone to dependency management, but may struggle with coordination during major upgrades. A *large* team may have dedicated platform or infrastructure engineers who can manage upgrades, but the blast radius of a breaking change is enormous — hundreds of files, dozens of services, weeks of migration work across multiple sub-teams.

---

## The Dimensions of Evaluation

### 1. Semantic Versioning Compliance

Semantic Versioning is the social contract of the software ecosystem. When a library claims to follow SemVer, it promises three things: patch versions fix bugs without changing behavior, minor versions add functionality without breaking existing code, and major versions are the only releases that may introduce incompatibilities. SemVer compliance is not merely a technical practice — it is an *ethical commitment* to downstream consumers.

The function must evaluate several facets of SemVer compliance:

**Stated adherence.** Does the library explicitly claim to follow SemVer? If so, how prominently and unambiguously? A clear statement in the README or contributing guide ("This project adheres to Semantic Versioning 2.0.0") is stronger than silence or vague allusions to "versioning best practices."

**Demonstrated adherence.** Do the actual releases match the SemVer contract? A library that bumps from 2.3.1 to 2.4.0 while removing a public method has violated SemVer, regardless of what it claims. The description may contain evidence of such violations — changelogs mentioning "breaking changes" in minor releases, GitHub issues from users surprised by behavioral changes in patch versions, or migration guides attached to non-major releases.

**Edge case handling.** SemVer has well-known gray areas. Is changing the type of a return value from `int` to `float` a breaking change? Is deprecating a function (without removing it) a minor or patch change? Is fixing a bug that people have come to depend on a breaking change? Thoughtful libraries have documented positions on these edge cases. Undisciplined libraries leave consumers to discover the answers through broken builds.

**Context sensitivity.** For daily deployers, minor SemVer violations are inconvenient but survivable. For quarterly releasers, they are dangerous because the violation may compound with other changes over the quarter. For regulated systems, any SemVer violation undermines the predictability that compliance demands.

### 2. Pre-1.0 Assessment

The pre-1.0 period is a special case in SemVer: versions below 1.0.0 are explicitly exempt from backward compatibility guarantees. The specification states that "anything MAY change at any time" and "the public API SHOULD NOT be considered stable." This is appropriate for genuinely experimental software, but it is also frequently abused. Some libraries remain at 0.x for years, accumulating thousands of production users while hiding behind the pre-1.0 escape hatch to avoid the discipline that a 1.0 commitment requires.

The function must evaluate:

**Maturity vs. version number.** Is the library genuinely experimental, or is it widely used in production while remaining pre-1.0? A library with 50,000 GitHub stars, three years of development, and extensive production adoption that still sits at 0.27.0 is not "pre-1.0" in any meaningful sense — it is avoiding the social contract of stability.

**Pre-1.0 communication.** If the library is legitimately pre-1.0, does it communicate this clearly? Does it warn potential adopters about instability? Does it provide migration guides between minor versions? A responsible pre-1.0 library treats its early adopters with care, even while reserving the right to make breaking changes.

**Trajectory toward 1.0.** Is there a roadmap or stated intention to reach 1.0? Is there evidence of API stabilization over time (fewer breaking changes between recent minor versions)? A library that has been at 0.x for five years with no discussion of reaching 1.0 signals either perpetual instability or maintainer indifference to consumers.

**Context sensitivity.** For hobby projects and daily deployers, pre-1.0 libraries are acceptable risks. For regulated quarterly releasers, a pre-1.0 library is a red flag that should significantly lower the stability score, because it means the library explicitly disclaims the stability guarantees that the consumer needs.

### 3. Deprecation Discipline

How a library removes old functionality reveals its character. Deprecation discipline is the measure of how gracefully a library guides users from old patterns to new ones. Removing functionality without warning is the API equivalent of pulling the rug out from under your users. Thoughtful deprecation is the difference between a library that respects its users' time and one that treats them as an afterthought.

**Deprecation warnings.** Does the library provide deprecation warnings before removing functionality? Are these warnings emitted at runtime, documented in changelogs, or both? How far in advance of removal are deprecations announced? A library that deprecates in version N and removes in version N+1 gives users almost no time to adapt. A library that deprecates in N, warns loudly in N+1, and removes in N+2 demonstrates genuine respect for migration timelines.

**Migration guidance.** Are deprecation warnings accompanied by guidance on what to use instead? "This function is deprecated" is minimally helpful. "This function is deprecated; use `new_function()` instead, which provides the same behavior with improved performance" is genuinely useful. The best libraries provide automated codemods or migration scripts.

**Deprecation timeline.** Is there a stated deprecation policy? ("We maintain deprecated APIs for at least two major versions.") Predictable timelines allow teams to plan migration work, which is especially important for larger teams and longer release cadences.

**Context sensitivity.** Solo developers and daily deployers can often adapt to deprecations quickly. Large teams on quarterly cadences need substantial deprecation windows. Regulated systems may need to validate that the replacement API is functionally equivalent before they can migrate, which adds months to the timeline.

### 4. Long-Term Support (LTS) Releases

LTS releases are the backbone of stability for teams that cannot or should not upgrade frequently. An LTS release is a promise: "We will maintain this version with security patches and critical bug fixes for an extended period, without introducing new features or breaking changes." This promise is essential for regulated systems, embedded software, and any team whose upgrade cadence is measured in months or years rather than days or weeks.

**LTS availability.** Does the library offer LTS releases? How clearly are they designated? What is the support window? (Six months? Two years? Five years?)

**LTS quality.** Are LTS releases actually maintained? Are security patches backported promptly? Is there a clear end-of-life policy? Some libraries designate LTS releases but then neglect them, leaving users stranded on versions with known vulnerabilities.

**LTS overlap.** Do LTS versions overlap, giving users time to migrate from one LTS to the next without a gap in support? The best LTS policies ensure that at least two LTS versions are actively supported at any time.

**Context sensitivity.** For hobby projects and daily deployers, LTS is largely irrelevant — they're always on the latest version. For regulated quarterly releasers, LTS availability and quality are among the most important stability signals. The absence of LTS in a library used by regulated systems should dramatically lower the score.

### 5. Changelog Quality

The changelog is the library's communication channel with its users. It is how users learn what has changed, what they need to do, and what risks they face when upgrading. A high-quality changelog is not merely a list of commits — it is a curated, human-readable narrative of the library's evolution.

**Existence and format.** Does a changelog exist? Is it machine-readable (e.g., following Keep a Changelog format)? Is it human-readable? Is it both?

**Completeness.** Does the changelog document all user-facing changes? Are breaking changes prominently highlighted? Are deprecations listed? Are new features distinguished from bug fixes? A changelog that lists only "various improvements and bug fixes" is worse than no changelog at all, because it creates the illusion of communication without providing any useful information.

**Actionability.** Does the changelog tell users what they need to *do*? For breaking changes, are there migration instructions? For deprecations, are replacements named? For security fixes, is the severity communicated? A great changelog anticipates the reader's next question: "What does this mean for my code?"

**Consistency.** Is the changelog maintained consistently across releases? A changelog that is detailed for some releases and absent for others suggests inconsistent discipline — and if the changelog is inconsistent, the underlying stability practices probably are too.

**Context sensitivity.** For daily deployers, a terse changelog may suffice because they can inspect the diff. For quarterly releasers, the changelog is their primary window into three months of evolution. For regulated systems, the changelog may be a compliance artifact — auditors may require evidence of what changed between the version that was validated and the version being deployed.

### 6. Backward Compatibility Commitment

Backward compatibility is the most fundamental stability promise: code that works today should continue to work tomorrow (within the same major version). But backward compatibility exists on a spectrum, and the function must evaluate where the library falls.

**Explicit commitment.** Does the library state a backward compatibility policy? Is it specific? ("We guarantee backward compatibility within major versions for all public APIs.") Or is it vague? ("We try to minimize breaking changes.")

**Scope of commitment.** What is considered part of the public API? Libraries that clearly distinguish public APIs from internal implementation details (through naming conventions, documentation, or module structure) make stronger stability guarantees because they define the surface area of the contract. Libraries where everything is public and nothing is internal create an impossible backward compatibility burden.

**Behavioral stability.** Does the library maintain not just interface compatibility but behavioral compatibility? A function that accepts the same arguments but returns different results is technically interface-compatible but practically broken. The best libraries distinguish between "the interface is stable" and "the behavior is stable" and commit to both.

**Testing and verification.** Does the library run compatibility test suites? Are there tests that verify that old usage patterns still work? Some libraries maintain "golden tests" from previous major versions specifically to catch accidental backward incompatibilities.

**Context sensitivity.** For daily deployers, behavioral changes in minor versions are noticeable quickly. For quarterly releasers, they may not surface until integration testing weeks before a release. For regulated systems, behavioral changes may invalidate previous validation efforts, which can cost months.

### 7. Breaking Change Frequency and Severity

Not all breaking changes are created equal. A library that has a major release once every two years with clear migration paths is far more stable than one that ships major releases quarterly with sparse documentation. And even within major releases, the *severity* of the breakage matters: renaming a rarely-used function is very different from restructuring the entire API surface.

**Frequency of major versions.** How often does the library ship major versions? A new major version every six months suggests rapid, potentially disruptive evolution. A new major version every two to three years suggests measured, deliberate evolution.

**Severity of breaking changes.** When breaking changes occur, how severe are they? Can users upgrade with find-and-replace, or must they rewrite significant portions of their integration? Are breaking changes localized to specific modules, or do they ripple across the entire API?

**Migration support.** Are major version upgrades supported with migration guides, codemods, compatibility layers, or incremental adoption paths? Can users adopt a new major version incrementally, or must they upgrade everything at once?

**Bundling of breaks.** Are breaking changes bundled into major versions (as SemVer prescribes), or do they leak into minor or patch releases? Bundling is a sign of discipline; leaking is a sign of carelessness or insufficient testing.

**Context sensitivity.** Daily deployers can absorb frequent, small breaking changes. Quarterly releasers need infrequent, well-documented breaking changes. Regulated large teams need breaking changes to be rare, thoroughly documented, bundled into clearly designated major versions, and supported with migration tooling and extended overlap periods.

---

## The Interplay of Context Variables

The four context variables — release cadence, project security level, team size — do not operate independently. They interact in complex ways that the scoring function must account for.

### The Forgiving Corner: Daily + Hobby + Solo

A solo developer deploying a hobby project daily is the most forgiving consumer. They have complete knowledge of their codebase, can react to breakage immediately, and face no compliance requirements. For this consumer, a library at version 0.14.0 with minimal documentation but a responsive maintainer who answers GitHub issues may score surprisingly well. The cost of instability is low; the ability to absorb it is high.

### The Demanding Corner: Quarterly + Regulated + Large

A large team releasing quarterly in a regulated environment is the most demanding consumer. They need strict SemVer, LTS releases, comprehensive changelogs, long deprecation windows, explicit backward compatibility commitments, and rare, well-supported major version upgrades. For this consumer, even a mature, well-maintained library may score poorly if it lacks LTS releases or has sparse changelogs. The cost of instability is enormous; the ability to absorb it is minimal.

### The Middle Ground

Most real-world scenarios fall between these extremes, and the function must interpolate gracefully. A small commercial team deploying weekly needs reasonable SemVer compliance and decent changelogs, but doesn't need LTS releases or formal deprecation policies. A medium-sized team deploying monthly on a regulated system needs more structure — but perhaps not the full rigor demanded by quarterly regulated deployments.

---

## The Philosophy of Scoring

### Stability is Stewardship

The api-stability-scorer is ultimately measuring *stewardship* — the care and discipline with which maintainers manage the trust that downstream consumers place in them. A high score does not mean the library never changes; it means the library changes *responsibly*, with clear communication, predictable timelines, and respect for the people who depend on it.

### Stability is Not Stagnation

A library that never releases new versions is not stable — it is abandoned. True stability is *active maintenance with disciplined evolution*. The function should not reward libraries that have simply stopped changing; it should reward libraries that continue to evolve while honoring their commitments to existing users.

### Absence of Information is a Signal

When the library description is vague or silent about versioning policies, deprecation practices, or backward compatibility commitments, this silence is itself informative. A library that does not articulate its stability practices probably does not have disciplined stability practices. The function should treat missing information as a mild negative signal rather than a neutral one.

### Context Determines Threshold, Not Dimension

The same dimensions are evaluated for all contexts — SemVer compliance, deprecation discipline, changelog quality, etc. What changes across contexts is the *weight* and *threshold* of each dimension. SemVer compliance matters for everyone, but it is critical for quarterly regulated teams and merely important for daily hobby developers. LTS matters enormously for regulated systems and barely at all for hobby projects. The function does not evaluate different things for different contexts; it evaluates the *same things with different urgency*.

---

## Use Cases

### Dependency Adoption Decisions

A team evaluating whether to adopt a new library can use the api-stability-scorer to assess whether the library's evolution discipline is compatible with their release cadence and risk tolerance. A score of 0.3 for a quarterly regulated team is a clear warning; a score of 0.8 is an encouraging signal.

### Dependency Audit and Risk Assessment

Organizations can periodically score their dependency tree to identify stability risks. Libraries whose scores have declined over time (perhaps due to maintainer turnover or accelerating release cadence) can be flagged for closer monitoring or replacement.

### Vendor and Library Comparison

When choosing between competing libraries that offer similar functionality, the api-stability-scorer provides an objective comparison of their evolution discipline. Two libraries may be functionally equivalent, but if one scores 0.9 and the other 0.4 for the team's context, the choice is clear.

### Compliance and Governance

For regulated teams, the api-stability-scorer can be part of the compliance evidence — demonstrating that dependency selection considered API stability as a risk factor, and that chosen dependencies meet the stability thresholds required by the regulatory framework.

---

## Dimensional Interactions and Compound Signals

The individual dimensions are not independent. They form a web of reinforcing and compensating signals:

- **SemVer compliance + Changelog quality**: A library that follows SemVer strictly but has poor changelogs forces users to guess what changed. A library with excellent changelogs but poor SemVer compliance at least tells you what broke, even if it shouldn't have broken. The combination of both is the gold standard.

- **Deprecation discipline + Breaking change frequency**: Frequent breaking changes are partially mitigated by excellent deprecation practices. If every breaking change is preceded by two minor versions of deprecation warnings with migration guidance, the frequency is less painful.

- **LTS availability + Release cadence context**: LTS matters only when the consumer's release cadence is slow enough that they need it. For daily deployers, LTS is irrelevant. For quarterly regulated teams, it is essential. The function must modulate the weight of LTS based on this context.

- **Pre-1.0 status + Project security level**: A pre-1.0 library in a hobby project is a non-issue. A pre-1.0 library in a regulated system is a serious concern that should substantially lower the score, regardless of how well the library performs on other dimensions.

- **Backward compatibility + Team size**: The cost of a backward incompatibility scales roughly with team size and codebase size. A solo developer can fix one call site in minutes. A large team may have hundreds of call sites across dozens of services, requiring coordinated migration across multiple sprint cycles.

---

## The Nature of the Output

The function returns a single scalar float between 0 and 1. This simplicity is intentional: it forces the function to synthesize multiple dimensions into a single judgment that accounts for context. But the score should be understood as a *contextual appropriateness measure*, not an absolute quality measure. A library that scores 0.9 for a daily hobby developer might score 0.5 for a quarterly regulated team — not because the library changed, but because the context demands different things.

- **0.0–0.2**: The library's API evolution practices are fundamentally inappropriate for this context. Adopting it would create significant risk of unexpected breakage, difficult upgrades, and (for regulated teams) compliance exposure.
- **0.2–0.4**: The library has significant stability gaps that would require active mitigation (pinning versions tightly, maintaining internal patches, allocating substantial upgrade effort).
- **0.4–0.6**: The library's stability practices are adequate but imperfect. Adoption is reasonable with appropriate caution and monitoring.
- **0.6–0.8**: The library demonstrates good API evolution discipline that is well-suited to this context. Upgrades should be manageable and predictable.
- **0.8–1.0**: The library exhibits exemplary API stewardship for this context. Its versioning, communication, and evolution practices inspire confidence.

---

## Conclusion

The api-stability-scorer is, at its heart, a trust evaluator. It asks: "Given who I am, how I work, and what I need, can I trust this library to evolve without breaking my world?" The answer is always contextual, always multidimensional, and always a matter of degree. By decomposing this question into its constituent dimensions — SemVer compliance, pre-1.0 maturity, deprecation discipline, LTS availability, changelog quality, backward compatibility commitment, and breaking change management — and by evaluating each through the lens of the consumer's release cadence, security requirements, and team size, the function provides a principled, reproducible assessment of API stability that serves developers across the entire spectrum of software practice.

The library that scores well is not the library that never changes. It is the library that changes *honestly*, *transparently*, and *respectfully* — the library whose maintainers understand that every downstream consumer has placed a bet on them, and who honor that bet with discipline and care.
