# Review of `t3-vcs-seam.md` — accuracy and completeness

> Second pair of eyes on the VCS-seam research note. Reviewed by `openai-codex/gpt-6.1-sol` (thinking: high) against HEAD `694661d03f` on 2026-12-07. The reviewer's role is read-only, so its findings are preserved here verbatim below the stamp. Line numbers of the form "Note N" refer to `.agents/notes/jj/t3-vcs-seam.md` as committed in `464a6a3dc5` (before the corrections applied after this review).

## Verification stamp (main session)

Four of the "Wrong" findings were re-checked by the main session against the same HEAD before any edit was applied; all four hold:

- `apps/server/src/git/GitWorkflowService.ts:245` — `ensureGitCommand` runs `registry.resolve({ cwd })`, and `createWorktree` (`:481-485`) calls it before delegating to `gitManager.createWorktree`. Worktree provisioning is therefore registry-gated; the note's "ignores the kind entirely" was wrong.
- `packages/contracts/src/orchestrationV2.ts:1713-1731` — the persisted checkpoint record carries `id, threadId, scopeId, runId, nodeId, parentCheckpointId, ordinalWithinScope, appRunOrdinal, ref, conversationOnly, status, files, filesTotal, capturedAt`; "the only persisted state is the `VcsCheckpointRange`" was wrong.
- `packages/provider-core/src/server/ProviderAdapter.ts:49-79` — the adapter input also carries optional `folders` (`name, path, isGitRepository`) and `extraRoots`; "cwd only" was imprecise (no branch or VCS-kind field exists, which is the part that matters).
- `apps/web/src/i18n/translations/en.json` — lines containing the substring: git 71, branch 174, worktree 125, **commit 110** (the note said 61), pull request 356. The note now states the metric.

## Findings (verbatim)

## Verdict

The registry, checkpoint seam, and most named bypasses are reliable.
Do **not** treat the note as a complete parity checklist: several conclusions are false, and important authorization and adapter touchpoints are missing.
I did not create the requested report file because my review role prohibits file changes.

## Wrong

- **Note 154, 157, 328: “thread launch / clone / worktree ignore the configured kind.”** Clone bypasses it, but worktree provisioning does not universally bypass it: `apps/server/src/git/GitWorkflowService.ts:241-261` resolves the configured driver before `createWorktree` delegates to Git at `apps/server/src/git/GitWorkflowService.ts:481-485`. Correct statement: launch mixes registry-gated operations with direct Git calls; configuring `jj` can prevent provisioning.
- **Note 159: pure-jj worktree creation necessarily reaches Git’s “not a git repository” error.** `apps/server/src/orchestration-v2/ThreadLaunchService.ts:495-519` performs admission checks, and `apps/server/src/git/GitWorkflowService.ts:481-485` resolves the driver first. Correct statement: failure can occur before `git worktree add`; its precise error depends on the entry point.
- **Note 219: “the only persisted state is the `VcsCheckpointRange` in SQL.”** False: `packages/contracts/src/orchestrationV2.ts:1715-1730` persists checkpoint refs, status, summaries, and timestamps—not that range. `apps/server/src/checkpointing/CheckpointDiffQuery.ts:390-438` reconstructs comparisons from projected refs. Also remove the contradictory “SQL diff cache” from **note 131**.
- **Note 138, 262: “cwd only.”** The adapter also receives optional workspace folders, each with `isGitRepository`, and writable `extraRoots`: `packages/provider-core/src/server/ProviderAdapter.ts:51-78`; populated by `apps/server/src/orchestration-v2/RuntimePolicy.ts:181-198`. No branch or VCS-kind field is confirmed, but the boundary is not VCS-neutral.
- **Note 140: translation “keys” and counts.** Keys are hashes (`apps/web/src/i18n/translations/en.json:2-14`). Recounting raw matching lines reproduces 71 Git / 174 branch / 125 worktree / 356 pull-request lines, but **commit is 110, not 61**. Counting matching translation entries instead gives **64 / 135 / 111 / 97 / 274**. Specify the metric.

## Imprecise

- **Note 231-237: checkpoint “contract” versus implementation.** First-parent Git linkage is driver-internal, not independently enforced by orchestration; range fields are documented at `apps/server/src/vcs/VcsDriver.ts:25-42`. Refs themselves are mutable (`apps/server/src/vcs/GitVcsDriver.ts:2172`). Conversely, preserve exclusive-copy semantics (`apps/server/src/vcs/GitVcsDriver.ts:2314-2321`), exclusions, and pre-rewind recovery snapshots (`apps/server/src/orchestration-v2/CheckpointService.ts:906-963`); these matter more than reproducing Git’s object layout.
- **Note 234: “Baseline within a 5 s budget.”** Not a five-second end-to-end ceiling: workspace-lock waiting precedes separately bounded copy/capture operations. See `apps/server/src/orchestration-v2/CheckpointService.ts:393-422,498-547`. A replacement driver must support interruption safely, not merely return within five seconds.
- **Note 133: “filterIgnoredPaths … zero callers” and pure-jj “FAIL.”** There are internal callers at `apps/server/src/vcs/GitVcsDriver.ts:1354,1374`; workspace consumers bypass it. Without Git, file listing degrades rather than necessarily failing (`apps/server/src/workspace/WorkspaceEntries.ts:547-600`); search likewise has an outside-repository fallback (`apps/server/src/workspace/WorkspaceSearchIndex.ts:1388-1406`).
- **Note 162-166 and section 2’s “WORKS/WRONG” jj predictions:** these are not established by reading T3. In particular, arbitrary checkpoint refs becoming remote-tracking branches, bookmark convergence, and behavior inside additional Git worktrees need version-specific jj evidence. Keep them explicitly unverified; do not base the driver architecture on them.

## Missing touchpoints

- **Authorization and remote exposure:** `packages/contracts/src/clientRpcPermissions.ts:21-114` is the protected-method/scope table new mutation RPCs must consider; `apps/server/src/ws.ts:922-1024` enforces authorization. This affects web, desktop, both mobile clients, and remote callers. The checklist needs required scopes and guest behavior, not just route names.
- **Forge adapters bypass the seam themselves:** `apps/server/src/sourceControl/ServerSourceControlHost.ts:39-53` exposes direct Git methods beyond polymorphic remotes. Literal Git processes also exist in `packages/source-control-github/src/server/GitHubSourceControlProvider.ts:596-613`, `packages/source-control-github/src/server/githubStackRebase.ts:81`, `packages/source-control-gitlab/src/server/GitLabCli.ts:536`, `packages/source-control-azure-devops/src/server/AzureDevOpsCli.ts:548`, and `packages/source-control-forgejo/src/server/ForgejoSourceControlProvider.ts:668-718`. All PR-capable clients reach these; they remain Git-shaped after driver registration.
- **Project identity and workspace admission:** `apps/server/src/project/RepositoryIdentityResolver.ts:288-289,364-373` derives identity through Git; `apps/server/src/project/worktreeContainer.ts:46-85` inspects gitfiles, indexes, and Git worktree listings; `apps/server/src/workspace/KnownWorkspaces.ts:100-130` validates paths against Git listings. `apps/server/src/workspace/WorkspaceFolders.ts:329` classifies repositories by `.git`. Colocated jj appears Git-shaped; native jj workspaces need an explicit identity/admission decision across all clients.
- **CLI and provider-specific discovery:** `apps/server/src/cli/thread.ts:67-92` performs Git discovery outside the GUI flow; Cursor independently resolves the Git root in `packages/provider-cursor/src/server/workspaceMcpServers.ts:107`. The latter affects Cursor MCP configuration regardless of which client launches the thread.
- **Review-guide and triage plumbing:** `apps/server/src/pullRequest/PullRequestReviewGuideService.ts:36-37` and `apps/server/src/triage/TriageService.ts:15` are listed as imports but lack dedicated capability rows. Their direct Git behavior needs parity decisions rather than being hidden under generic PR support.
- **Agent/setup configuration:** `.agents/skills/t3-agent-config/SKILL.md:18` assumes shared `.git/config`; `AGENTS.md:76,122` prescribes Git worktrees and Git-based reference reads. These affect agents independently of UI copy. Enumerate MCP capabilities and their handlers rather than treating the broad “MCP tools” row as complete.
- **Structural UX vocabulary:** seven difficult clusters are branch selection (`apps/web/src/components/BranchPicker.tsx:216-227`), launch/environment selection (`apps/web/src/components/BranchToolbar.tsx:111,721`), stacked actions (`apps/web/src/components/GitActionsControl.tsx:198,1165`), tracked-repository selection (`apps/web/src/components/WorktreeRepositoriesControl.tsx:49-62`), naming settings (`apps/web/src/components/settings/BranchNamingSettings.tsx:33-35`), mobile branch occupancy (`apps/mobile/src/features/threads/git/GitBranchesSheet.tsx:69-76`), and Nitro branch models (`apps/mobile-nitro/src/features/newChat/NewChatBranchScreen.tsx:8,40`). These require model/behavior decisions, not translation replacement alone.

## Confirmed

- Verified: only Git registered; auto/unknown→Git; quoted registry errors; four polymorphic consumer sites; ten checkpoint operations; no `VcsDriverCapabilities` consumers; all three ReviewService routing differences; direct cleanup/clone/MCP imports; literal Git handoff and its ref namespace; migration 063 drops the old diff cache and requests recompute diffs.

## Suggested edits to the note

1. Replace **154–159 and 328** with the mixed-routing explanation; correct **138/262**, **140**, and **219**; remove the stale cache claim at **131**.
2. Rewrite **231–237** around observable checkpoint guarantees; add the missing rows above; downgrade unsupported jj predictions in **162–166** and remove “COMPLETE” at **9**.
   Skipped: runtime checks, historical commit-statistic verification, and external jj-behavior validation; no files were changed.
   Risk: registration plus colocated Git delegation does not, by itself, establish jj workspace, checkpoint, or authorization parity.
