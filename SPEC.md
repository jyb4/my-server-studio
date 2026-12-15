# Lesson 01 specification

## STUDIO-001 · Launch a tested calculator on an existing server

**Status:** Live deployment verified; awaiting automated CI and published PR review.
**Next step:** Review the evidence and publish the scoped branch.
**Instructor implementation:** [issue #9](https://github.com/kaw393939/373_hosting/issues/9).
Create your own issue from the [lesson template](.github/ISSUE_TEMPLATE/studio-calculator.md).

## Agreed result

Launch the supplied published calculator image through the existing Caddy HTTPS
service and a nonconflicting hostname. Preserve unrelated services and host
access. Do not add another proxy/updater or build a substitute image.
The [release selection](studio/calculator-release.json) supplies the expected
commit and multi-platform digest independently of the running website.
An explicitly agreed adoption of a matching existing deployment is recorded
as adoption, not a fresh launch. This bounded lesson does not certify the whole
server baseline or a vulnerability-free image.

- **Public hostname:** `https://jybdeployment.com`.
- **New launch or adopted deployment, and reason:** New launch; Caddy's apex
  upstream changed from the production WatchVault port to the calculator's
  loopback-only port `8090`.
- **Own issue / feature branch:** [issue #2](https://github.com/jyb4/my-server-studio/issues/2);
  feature branch pending publication.
- **Agreed scope or actual access/configuration gap:** Preserve
  `qa.jybdeployment.com` and `watchvault.jybdeployment.com`; Caddy is the
  existing HTTPS proxy, rather than the template's unused Traefik network.

Private SSH targets and configuration stay in ignored local state. Share only
reviewed, selected evidence; never commit credentials or raw server output.

## Evidence to keep

| Evidence | Actual result / link |
|---|---|
| Prepared Black/Pylint/pytest and real-image browser checks | Local Python is unavailable in this workspace; CI is pending |
| Hosted image/commit, trusted HTTPS, valid and rejected API cases | [sanitized evidence](studio/evidence.json) records the checked release and results |
| Preservation of unrelated services | QA and WatchVault alias each returned HTTP 200 after the Caddy update |
| Own prediction, check interpretation, browser observation and keep/revise reason | [LEARNING.md](LEARNING.md) records the learner's reviewed statements and supplied help |
| Accuracy review before publishing learner excerpts | Pending learner review of this draft |
| Actual PR, latest CI, merge and issue closure | Pending |

Link the exported `studio/evidence.json`, actual CI and issue/PR when available.
CI does not deploy this server. A fixture, green check, timestamp, closed issue
or AI assertion alone does not establish the full result. `status` reports
recorded evidence and readiness for instructor review; it does not grade,
certify authorship or establish understanding.

## Optional instructor history

The records below are background, not steps to repeat. Their original anchors
remain here so earlier links continue to work.

## HOST-001 · Keep the Traefik dashboard private

[Historical requirement and evidence](book/changes/hosting-spec-history.md#host-001--keep-the-traefik-dashboard-private).

## HOST-002 · Controlled host maintenance

[Historical requirement and evidence](book/changes/hosting-spec-history.md#host-002--controlled-host-maintenance).

## HOST-003 · Companion image security maintenance

[Historical requirement and evidence](book/changes/hosting-spec-history.md#host-003--companion-image-security-maintenance).
