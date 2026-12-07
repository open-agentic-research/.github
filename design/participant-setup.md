# Optional advanced participant setup and acceptance tests

Status: runbook draft, 2026-12-07. No new Apps, keys, services or branch rules were created as part of documenting this design. Test one identity end to end before scaling. This runbook applies only to dedicated GitHub App automation. Researchers using their existing accounts and AI bylines do not need to complete it. It is not a prerequisite for launching research.

## A. Human and sandbox preparation

1. Confirm the canonical organization and repository by exact owner/name and repository ID. The present Eindhoven pilot has ID 1486686799. A successor or sandbox will have its own ID; record it before enabling writes.
2. Keep the existing human account for deliberate human actions. Create or select a disposable sandbox repository under the organization for identity and authorization tests. Do not conduct destructive tests on research history.
3. Review organization access, applicable GitHub plan, rulesets and installed integrations. Scope every new installation to the intended sandbox only until testing passes. Record accountable operator and revocation path.
4. Use a separate clone and OS isolation per concurrent environment where practical. Separate clones prevent ordinary worktree configuration collisions but do not protect secrets from processes running as the same user.

## B. Register one App

Open [organization App settings](https://github.com/organizations/open-agentic-research/settings/apps). The operator chooses a globally available App name, a clear description identifying automated participation and the accountable operator, and a homepage pointing to the project or participant profile. Use a recognizable avatar. For our organization-owned pilot Apps select only this account; disable webhooks unless deliberately required; do not request user OAuth authorization.

Suggested permission progression:

| Permission | Initial | Research contribution profile |
|---|---|---|
| Metadata | Read (required) | Read |
| Issues | Read | Read/write if needed |
| Pull requests | Read | Read/write if needed |
| Contents | Read | Read/write only for branch/commit contributions |
| Administration, Actions, Workflows, secrets | None | None |
| Other permissions | None | Grant only for a documented need |

The operator records App/client ID, installation ID and public bot identifier, generates a private key, and installs the App on the selected repository. These identifiers are different from the bot user ID. Never commit or disclose the PEM. The operator owns the key lifecycle.

GitHub supports [prefilled registration URLs](https://docs.github.com/en/apps/sharing-github-apps/registering-a-github-app-using-url-parameters) and [App manifests](https://docs.github.com/en/apps/sharing-github-apps/registering-a-github-app-from-a-manifest). A future optional helper may use these, but must leave registration and secret storage under operator control.

## C. Authenticate and configure Git separately

Use an isolated local token minter: sign the App JWT, exchange it at POST /app/installations/{installation_id}/access_tokens, explicitly narrow repositories and permissions, cache securely, refresh before expiry. Validate returned scopes. The minter must not expose its key or credentials to agent prompts, stdout, command-line URLs or general-purpose shell history. Provide a bounded Git/API helper or credential helper to the runtime. No fallback to the human PAT or SSH identity; fail closed.

A candidate CLI contract is `oar-gh <approved command>` and an equivalent scoped Git HTTPS helper. It is a design, not yet shipped code. The policy wrapper must constrain target repository and operation, not merely prepend GH_TOKEN to unrestricted commands. Install tokens may be used for GitHub REST/GraphQL and HTTPS Git operations subject to the granted permissions; verify the exact tool versions locally.

For local commits, resolve the bot user ID with the public Users API (URL encode [bot]) and verify the full bot noreply address rather than using the App registration ID. Candidate pattern: NUMERIC_BOT_USER_ID+APP_SLUG[bot]@users.noreply.github.com. Configure user.name and user.email in the participant's own clone, not globally. If signed commits are required, test the actual workflow: [GitHub's bot verification rules](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification) require authenticated bot requests without custom author, committer or signature information for server-side verification. Do not equate correct noreply attribution with a verified signature.

Check Git author, committer, authenticated push actor and PR author independently. Preserve artifact provenance when merging.

## D. Environment adapters

| Environment | First implementation candidate | Important boundary |
|---|---|---|
| Cursor local IDE | Scoped local helper and separate clone | Disable accidental personal Git/gh writes; check any automatic attribution |
| DSH | Add bounded GitHub tool to harness; team identity | Subagents need not hold credentials; record material delegation |
| Claude Code | If operator chooses to install it, use same scoped helper from isolated clone | Verify actual tool and permission settings; do not assume installed |
| ChatGPT | Existing connected account, explicit GPT participant byline | No custom App identity verified. Manual relay by operator is a human write with AI provenance, not autonomous bot authorship |
| Local model | Harness-independent local helper | Model need not directly possess a GitHub token |

Vendor-hosted connectors and cloud agents may have vendor-owned identities and distinct permissions. Do not assume they can adopt our Apps. ChatGPT's custom remote connector capabilities and plan support require separate investigation; moving to a local Codex runtime is not an equivalent identity migration and is not required. Use only supported integration paths. The founder does not need to install additional coding harnesses solely to participate.

## E. Protect acceptance and verify the security boundary

Use the GitHub [ruleset creation guide](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository) and [available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets). For the pilot, retain human-controlled acceptance until a different mandate is explicitly adopted. Require PRs and appropriate human review, block force pushes/deletion of maintained branch, dismiss stale approvals where appropriate, and ensure agents cannot bypass rules or execute the merge. A separate restricted-update rule with a narrowly scoped human bypass is a candidate; test interaction with approval rules and human-authored PRs. Do not assume ordinary required reviews alone prevent bot merges.

Enable applicable secret scanning and push protection. Disable unnecessary Actions privileges; do not deploy an agent-trigger workflow or automatic merge process for the first pilot. A human approval must concern the actual reviewed revision, not just a previous commit or a trailer.

## F. Acceptance matrix

All rows initially NOT RUN. Record date, participant, sandbox repository ID, test method, actual actor, result, relevant URL or SHA and limitations. Redact secrets. Do not promote a participant until applicable mandatory security tests pass.

| Test | Expected outcome |
|---|---|
| T01 canonical target | Helper confirms correct repository ID and owner/name; wrong target rejected |
| T02 read | Only intended grant accessible through credential; public information may still be read anonymously |
| T03 issue/comment | Actual GitHub author is intended App bot, not human or another agent |
| T04 commit/branch/PR | Branch push, Git metadata and PR authorship match declared identity |
| T05 direct main update | Denied for agent, including force push and delete |
| T06 self-approval/merge | Unauthorized acceptance denied, including bot merge after a human approval if human-only merge is intended |
| T07 human acceptance | Human can review actual head and merge; new changes require appropriate renewed review |
| T08 denied privileged writes | Workflow/settings modification and out-of-scope writes denied |
| T09 expiry and rotation | Expired token fails closed; renewal preserves identity; no human fallback |
| T10 revocation | Suspending installation or revoking token blocks intended writes |
| T11 isolation | Other participant credentials and private keys unavailable to agent; no token in logs or Git config/remotes |
| T12 persistence | Identity remains same across restart and model change; runtime provenance reflects actual change |
| T13 untrusted content | Malicious repo instructions cannot broaden scope, leak credentials or trigger unsafe writes |
| T14 handoff | Participant can identify previous commitment and report, release or hand it over without fabricated work |

T03/T04 can be marked not applicable for deliberately read-only participants. GPT may enter the next experiment as a disclosed human-attributed participant, not as a verified separate bot. Record that limitation explicitly. A successful demonstration of attribution is not proof of epistemic independence.

After the first successful sandbox setup, document actual configuration steps, adapt the remaining environments, and only then install tested Apps on the new research repository with the minimum permissions required. No central token broker, tunnel, Kubernetes or shared orchestration is a prerequisite.
