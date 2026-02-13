A scalar.function that evaluates API stability and evolution discipline of a software library. Returns a score from 0-1 where 0 indicates unstable API evolution inappropriate for the team's cadence, and 1 indicates disciplined API evolution appropriate for the context. Evaluates Semantic Versioning (SemVer) compliance, pre-1.0 assessment, deprecation discipline, Long-Term Support (LTS) releases, changelog quality, backward compatibility commitment, and breaking change frequency/severity. The evaluation is context-sensitive: daily deployers can absorb minor instability; quarterly releasers need strict SemVer; regulated systems need LTS and detailed changelogs.

Input schema:
- library_description: Text description including version, release history, SemVer adherence, deprecation policies, LTS strategy, changelog
- release_cadence: One of 'daily', 'weekly', 'monthly', 'quarterly' - how frequently team releases
- project_security_level: One of 'hobby', 'commercial', 'regulated'
- team_size: One of 'solo', 'small', 'medium', 'large'

Output: Single float from 0-1 representing API stability appropriateness for the team's cadence and context.