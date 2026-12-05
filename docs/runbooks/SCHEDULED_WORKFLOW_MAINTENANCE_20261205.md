# Scheduled workflow maintenance audit — 2026-12-05

## Scope

Documentation-only operational record. No application code, workflow configuration, data or infrastructure settings are changed.

## Observations

- Repository: mosesy5688-cell/ai-nexus.
- Default branch at inspection: main, commit 0bf0c8a7cc78a0537f12e2012fe0a21ddf384fc2, dated 2026-10-11 UTC.
- Repository owner reported a GitHub warning that Factory 1/4 - Harvest will soon be disabled due to 60 days of repository inactivity. Estimated threshold: 2026-12-10; actual timing is controlled by GitHub.
- GitHub workflow metadata returned state active for each of the following at inspection on 2026-12-05:

| Workflow file | State |
| --- | --- |
| factory-harvest.yml | active |
| factory-process.yml | active |
| factory-aggregate.yml | active |
| factory-upload.yml | active |
| factory-enrich.yml | active |
| factory-hosted-on.yml | active |
| factory-s2orc.yml | active |
| reliability-probe.yml | active |
| global-health-monitor.yml | active |
| infra-alert.yml | active |

- Recent successful scheduled runs observed: [Hosted-On Collector](https://github.com/mosesy5688-cell/ai-nexus/actions/runs/47511041220), [Reliability Probe](https://github.com/mosesy5688-cell/ai-nexus/actions/runs/47510333327), [Global Health Monitor](https://github.com/mosesy5688-cell/ai-nexus/actions/runs/47480475518).
- Active state is not proof of recent execution, data freshness or complete Factory success. Full Factory run history and Cloudflare runtime metrics were not verified in this audit.
- Initial branch creation returned HTTP 403. After repository owner installed the GitHub integration, branch creation succeeded. No credentials are recorded here.

## Change control

Main is protected by nine required status checks. Do not bypass them. The existing Infra Deploy workflow triggers on every push to main, including documentation-only merges; review deployment results after merging. No workflow configuration change is proposed.

## Recurring maintenance procedure

Every 30 days, inspect default-branch activity, workflow enablement, recent Factory runs and publication freshness, health probes and available Cloudflare metrics. Record evidence with dates and links; distinguish PASS, FAIL and UNKNOWN. Escalate inactivity warnings or failed/disabled critical workflows promptly. Submit a substantive documentation update through normal review and CI when appropriate; do not assume scheduled runs alone satisfy repository activity requirements. Confirm the inactivity warning is resolved separately. Do not automatically bypass gates, modify production configuration or rerun data-producing workflows.

Reference: [GitHub workflow disabling and enabling](https://docs.github.com/actions/managing-workflow-runs/disabling-and-enabling-a-workflow).
