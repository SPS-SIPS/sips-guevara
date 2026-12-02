# Security pipeline lab: settlement header tenant guard

## Change and ASVS Level 2 requirements

Change: a participant-only caller with no tenant ID must be denied when requesting settlement headers. A caller with the SPS `QueryNSI` permission may still request the full list. A participant with a tenant ID sees only headers involving that BIC.

| Requirement | Verification |
| --- | --- |
| ASVS Level 2 access control: enforce policy in a trusted server component | `GetSettlementInfoQueryHandler` rejects a participant-only identity without a tenant before reading rows. |
| ASVS Level 2 access control: enforce record ownership / tenant boundaries | The existing query limits headers to details whose debtor or creditor BIC matches the caller's tenant ID. |
| ASVS Level 2 access control: deny by default when access context is missing | A missing or blank tenant ID does not disable filtering for participant-only identities. |

## Three abuse cases

1. A participant account loses its tenant mapping but retains `QueryParticipantNSI`, then requests a day's settlement list to enumerate other banks. The new guard denies it.
2. A participant supplies a different bank's BIC in the request. The handler uses the server-side identity tenant ID, so the supplied value cannot widen the list.
3. A participant is granted a supervisor query role accidentally. `AuthorizationBehavior` denies supervisor-only operations to identities with a tenant ID; role assignment and tenant mapping must also be reviewed before release.

## Data flow and STRIDE (W03)

```text
Participant / SPS staff
  -> HTTPS API + authentication
  -> authorization behavior (QueryParticipantNSI or QueryNSI)
  -> GetSettlementInfoQueryHandler (tenant guard and row filter)
  -> storage broker / settlement headers and details
  -> projected response
```

Trust boundaries: external client to API; authenticated principal to application handler; handler to settlement database.

| STRIDE category | Threat | Control / evidence |
| --- | --- | --- |
| Spoofing | Caller impersonates another participant | Authentication resolves tenant from the server-side principal. |
| Tampering | Caller changes a query parameter to another tenant | Query uses `identity.TenantId`, not a client tenant parameter. |
| Repudiation | Caller disputes a settlement lookup | Preserve request and authentication audit records through existing operational logging. |
| Information disclosure | Blank tenant ID returns all banks' headers | New deny-by-default guard and regression test. |
| Denial of service | Repeated date queries burden the database | Existing authentication and API rate limits; monitor request volume. |
| Elevation of privilege | Participant obtains SPS-wide query role | Authorization behavior restricts supervisor roles for tenant identities; review role grants. |

## Evidence and release checklist

- [x] Change scoped to one handler guard and a regression test.
- [x] Threat model, ASVS requirements and abuse cases recorded above.
- [x] Semgrep installed locally: version 1.187.0 (`pip install --user semgrep`).
- [x] Existing CI Semgrep rules (`p/security-audit`): 436 tracked targets, 88 rules run, 0 findings, exit 0. Full machine-readable output: [security-pipeline-semgrep.json](security-pipeline-semgrep.json).
- [x] Additional C# rules (`p/csharp`): 383 tracked targets, 27 rules run, **7 blocking findings**, exit 1. Full output: [security-pipeline-semgrep-csharp.json](security-pipeline-semgrep-csharp.json). These findings occur in files unchanged from `main`: five path-combine warnings in `TemplateRenderer.cs` and `FileService.cs`, and two SQL/command-construction errors in `BackupJob.cs`. Semgrep also reported 62 partial parsing warnings, so the C# scan is incomplete for some modern syntax.
- [x] Security tests: 49 total, 45 passed, 4 skipped, exit 0. The new `ParticipantWithoutTenantCannotListAllSettlementHeaders` test passed. Local SDK 10.0.101 was used with a temporary `global.json` override and `RuntimeFrameworkVersion=10.0.1`; the committed `global.json` remains at 10.0.404. This run used cached restore assets.
- [x] `git diff --check` passed; `git diff --binary | git apply --reverse --check -` passed as a patch rollback applicability check.
- [x] Pull request opened: [#11](https://github.com/SPS-SIPS/sips-guevara/pull/11), `feature/security-pipeline` into `main`.
- [ ] Two human reviewer approvals recorded on the pull request.
- [ ] CI security jobs green: secrets, SAST, tests, dependency audit and DAST. The local run does not establish this.
- [ ] Triage or remediate the seven C# findings and confirm C# parse coverage before claiming clean C# scanning.
- [ ] Release owner signs this checklist and raises the change request.
- [ ] Deployment owner validates the rollback in a disposable environment.

Change request draft: deploy the settlement header tenant guard after two-reviewer approval and green security CI. Risk: a participant-only principal with a missing tenant mapping will now receive a forbidden response; this is intentional. Rollback: revert the change commit and redeploy the prior tested build. Record the deployed build, approver, test results, rollback rehearsal and execution time in the change ticket.

Release sign-off: **pending**. No approval or deployment is implied by this document.

## Commands and outcomes

The Semgrep executable was installed in the Python 3.14 user Scripts directory, which is not on the machine's default `PATH`. In PowerShell:

```powershell
$env:PATH = 'C:\Users\LENOVO\AppData\Roaming\Python\Python314\Scripts;' + $env:PATH
semgrep --version
# 1.187.0
semgrep scan --config p/security-audit --error --metrics=off --json --output docs/security-pipeline-semgrep.json .
# exit 0; 0 findings
semgrep scan --config p/csharp --error --metrics=off --json --output docs/security-pipeline-semgrep-csharp.json .
# exit 1; 7 findings
git diff --check
# exit 0
git diff --binary | git apply --reverse --check -
# exit 0; checks patch applicability only
```

The normal `dotnet test` command cannot select SDK 10.0.404 on this machine. For this local verification only, the original bytes of `global.json` were saved, the SDK version was temporarily set to 10.0.101, and the file was restored in a `finally` block. The test command was:

```powershell
dotnet test tests/Security.Tests/Security.Tests.csproj --no-restore --configuration Release -p:RuntimeFrameworkVersion=10.0.1 -p:RollForward=LatestPatch --verbosity normal
# exit 0; 45 passed, 4 skipped, 0 failed
```
