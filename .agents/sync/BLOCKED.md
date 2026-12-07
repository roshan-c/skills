# Upstream sync blocked

The reconcile guard stopped before Pi because `upstream/main` at `b2fb44151ea2afdfc7a15b5928eff495285e2dc4` removed or obscured a Triathlon hook point.

- `.changeset/add-implement-spec-skill.md`: fork delta type `D` is not marker-managed.
- `.changeset/domain-modeling-trigger-context-adr.md`: fork delta type `D` is not marker-managed.
- `.changeset/fix-yaml-frontmatter-colons.md`: fork delta type `D` is not marker-managed.
- `.changeset/grilling-add-hr-between-questions.md`: fork delta type `D` is not marker-managed.
- `.changeset/grilling-remove-em-dashes.md`: fork delta type `D` is not marker-managed.
- `.changeset/remove-em-dashes-repo-wide.md`: fork delta type `D` is not marker-managed.
- `.changeset/skill-tool-invocation-terminology.md`: fork delta type `D` is not marker-managed.
- `.changeset/user-invoked-skill-invocation.md`: fork delta type `D` is not marker-managed.
- `.changeset/wait-what-context-map.md`: fork delta type `D` is not marker-managed.
- `.claude-plugin/plugin.json`: modified fork file has no TRIATHLON-FORK region.
- `CHANGELOG.md`: modified fork file has no TRIATHLON-FORK region.
- `package.json`: modified fork file has no TRIATHLON-FORK region.
- `skills/engineering/setup-matt-pocock-skills/SKILL.md` region 2: surrounding upstream hook lines are missing, duplicated, or reordered.

No fork region was moved or dropped. A human must choose a new hook point, update the markers on the fork's main branch, and rerun the workflow.
