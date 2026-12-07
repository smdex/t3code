> **Scout-grade notes — verify before citing.** Produced 2026-12-03 by a `zai/glm-5.3-flash` scout in a ~25-minute read-only run (watchdog-stopped as it finished). Raw sources are preserved outside the repo at `~/.cache/t3-jj-scout/`. The verified companion note is `t3-vcs-seam.md` (research ticket on the wayfinder map for first-class jj integration). Part of the jj integration effort; see `.agents/skills/t3-agent-config/SKILL.md` for the tracker.

# T3 Code VCS seam — scouting report for a Jujutsu (jj) driver

Repo: `/home/smaximov/src/t3code` @ HEAD `4b8199987c` (upstream pingdotgg/t3code main, 2026-12-03). Read-only scout. All paths relative to repo root. Everything cited is verified at HEAD; speculation is labeled.

TL;DR: the "pluggable VCS driver foundation" (#2435, 2026-05-02) is a **narrow waist that nothing walks through**. Only 4 call sites are driver-polymorphic (registry dispatch in `VcsDriverRegistry`, `CheckpointStore`, `ReviewService`, `VcsProvisioningService`). Everything else — thread launch, worktrees, task folders, cloning, PR flows, status broadcasting, handoff, storage cleanup — imports `GitVcsDriver`/`GitManager`/`GitWorkflowService` directly and speaks raw git. A `JujutsuVcsDriver` can exist today and satisfy checkpointing + detection + workspace files, but the product surface above the seam (commits, pushes, PRs, branch pickers, diffs) is Git-concept-shaped end to end.

---

## 1. Foundation depth

### 1.1 The driver interface (`apps/server/src/vcs/VcsDriver.ts`)

The portable interface is tiny and **all members are required** (`apps/server/src/vcs/VcsDriver.ts:141-161`):

```ts
export class VcsDriver extends Context.Service<
  VcsDriver,
  {
    readonly execute: (
      input: Omit<VcsProcess.VcsProcessInput, "command">,
    ) => Effect.Effect<VcsProcess.VcsProcessOutput, VcsError>;
    readonly checkpoints: VcsCheckpointOps;
    readonly detectRepository: (
      cwd: string,
    ) => Effect.Effect<VcsRepositoryIdentity | null, VcsError>;
    readonly isInsideWorkTree: (cwd: string) => Effect.Effect<boolean, VcsError>;
    readonly listWorkspaceFiles: (
      cwd: string,
    ) => Effect.Effect<VcsListWorkspaceFilesResult, VcsError>;
    readonly listRemotes: (cwd: string) => Effect.Effect<VcsListRemotesResult, VcsError>;
    readonly filterIgnoredPaths: (
      cwd: string,
      relativePaths: ReadonlyArray<string>,
    ) => Effect.Effect<ReadonlyArray<string>, VcsError>;
    readonly initRepository: (input: VcsInitInput) => Effect.Effect<void, VcsError>;
  }
>()("t3/vcs/VcsDriver") {}
```

Note: `checkpoints` is **required**, not optional — `VcsCheckpointOps` (`VcsDriver.ts:93-140`) has 10 operations:

- `captureCheckpoint(input: VcsCaptureCheckpointInput) => VcsCheckpointRange | null` (`VcsDriver.ts:96-99`)
- `resolveCleanHead(cwd) => string | null` — "HEAD's commit when the folder matches it exactly: nothing staged, modified or untracked" (`VcsDriver.ts:101-106`)
- `captureHeadCheckpoint(input: VcsCaptureHeadCheckpointInput) => void` — "Snapshots a folder that was clean at `head` from that commit, without reading its files" (`VcsDriver.ts:107-110`)
- `hasCheckpointRef`, `copyCheckpointRef`, `copyCheckpointRefIfUnchanged`, `restoreCheckpoint`, `diffCheckpoints`, `listAuthoredPaths`, `deleteCheckpointRefs` (`VcsDriver.ts:111-139`)

The contract type `VcsDriverCapabilities` (`packages/contracts/src/vcs.ts:22-30`, fields `supportsWorktrees`, `supportsBookmarks`, `supportsAtomicSnapshot`, `supportsPushDefaultRemote`, `ignoreClassifier: "native"|"git-compatible-fallback"`) exists **but has zero consumers outside its own definition** — it is aspirational dead code. `VcsDriverHandle` (`apps/server/src/vcs/VcsDriverRegistry.ts:30-34`) carries only `{ kind, repository: VcsRepositoryIdentity, driver }`.

### 1.2 The git driver

Two layers:

- **`makeVcsDriverShape`** (`apps/server/src/vcs/GitVcsDriver.ts:765`) builds the portable 8-member object (returned at `GitVcsDriver.ts:2986-2995`: `execute, checkpoints, detectRepository, isInsideWorkTree, listWorkspaceFiles, listRemotes, filterIgnoredPaths, initRepository`). `makeVcsDriver` (`:2998-3001`) + `layerVcs` (`:3008`) provide `VcsDriver`.
- **`GitVcsDriver`** (`GitVcsDriver.ts:418`, populated by `makeGitVcsDriverCore` at `apps/server/src/vcs/GitVcsDriverCore.ts:1103`, object returned at `GitVcsDriverCore.ts:8384`; `layer` at `GitVcsDriver.ts:3009`) is the wide git-only service (~46 methods, `GitVcsDriver.ts:421-607`). Method list with the git command each wraps (line = interface decl; command from implementation):

| GitVcsDriver member                                                                                                                                | line         | git plumbing                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------- |
| `execute`                                                                                                                                          | 421          | arbitrary `git <args>`                                                    |
| `status` / `statusDetails` / `statusDetailsLocal` / `statusDetailsRemote`                                                                          | 422-433      | `git status --porcelain`, `rev-list --count` ahead/behind, upstream reads |
| `readCurrentBranch`                                                                                                                                | 423          | `git symbolic-ref --quiet HEAD` (dup at `GitWorkflowService.ts:359-377`)  |
| `readStatusRefreshRefs` / `readStatusPoll` / `readRefSnapshot`                                                                                     | 434-447      | `for-each-ref` snapshot caching                                           |
| `prepareCommitContext` / `commit`                                                                                                                  | 448-465      | index staging + `git commit` (selected-file commits, exclusions)          |
| `pushCurrentBranch` / `pushHooks` / `resolvePushTarget`                                                                                            | 466-481      | `git push`, hook pre-reads                                                |
| `readRangeContext`, `getReviewBranchCommits`, `getReviewDiffPreview`, `getReviewDiffFileContents`                                                  | 482-494      | `git log`, `diff-tree`/`diff --numstat`, merge-base                       |
| `readConfigValue` / `writeConfigValue` / `readBranchBase`                                                                                          | 495-510      | `git config` (incl. `branch.<b>.t3-merge-base`, see §4)                   |
| `resolveBranchName` / `listRefs` / `listLocalBranchNames`                                                                                          | 507-513, 606 | `for-each-ref`                                                            |
| `pullCurrentBranch`                                                                                                                                | 514          | `git pull`/fetch+ff                                                       |
| `createWorktree`                                                                                                                                   | 515-522      | `git worktree add` (see §4)                                               |
| `updateWorktreeSubmodules`                                                                                                                         | 523-529      | `git submodule update`                                                    |
| `fetchRefIntoBranch` / `fetchRefCommit` / `fetchRemote` / `fetchRemoteBranch` / `fetchRemoteTrackingBranch`                                        | 530-575      | `git fetch` variants                                                      |
| `resolveCommit`                                                                                                                                    | 536          | `rev-parse --verify`                                                      |
| `refreshCheckedOutBranch`                                                                                                                          | 539          | fetch + ff-merge of upstream                                              |
| `ensureRemote` / `resolvePrimaryRemoteName` / `remoteExists` / `remoteBranchExists`                                                                | 542-559      | `git remote`, `config --get-regexp remote\..*\.url`                       |
| `resolvePublishedBranchRef` / `resolveRemoteTrackingCommit` / `resolveWorktreeBaseRemote` / `fetchWorktreeBaseCommit` / `resolveDefaultBranchName` | 544-569      | remote ref resolution                                                     |
| `setBranchUpstream` / `createBranch`                                                                                                               | 576-580      | `branch --set-upstream-to`, `branch <name>`                               |
| `removeWorktree` / `pruneWorktrees` / `listWorktreePaths`                                                                                          | 584-590      | `git worktree remove/prune/list --porcelain`                              |
| `deleteLocalBranch` / `renameBranch`                                                                                                               | 591-596      | `branch -D`, `branch -m`                                                  |
| `createRef` / `switchRef`                                                                                                                          | 597-602      | `switch -c`/`checkout`                                                    |
| `initRepo`                                                                                                                                         | 603          | `git init`                                                                |
| `invalidateRefs`                                                                                                                                   | 605          | cache invalidation                                                        |

`checkpoints` ops (§3) live only in `makeVcsDriverShape`; `GitVcsDriverCore.ts` contains no checkpoint code (grep `checkpoint` → 0 matches).

### 1.3 The registry (`apps/server/src/vcs/VcsDriverRegistry.ts`)

- `get(kind)` fails with `VcsUnsupportedOperationError` `detail: "No ${kind} VCS driver is registered."` for anything but git (`:51-60`); `drivers` map is `{ git }` (`:47-49`).
- `detectResolvedKind` (`:96-107`): non-auto/non-unknown `requestedKind` → `get(requestedKind)` (fails for jj); otherwise **hard-codes git**: `detectWithDriver("git", git, input.cwd)`.
- `detect` (`:142-160`) consults `VcsProjectConfig.resolveKind` (`.t3code/vcs.json`), then a `Cache` (capacity 2048, TTL 5 min, `:18-19`) keyed `requestedKind\0cwd`, invalidated by `readDiskState` which **stats `<folder>/.git` existence** (`:121-141`) — git-shaped cache invalidation.
- `resolve` (`:162-179`) fails `VcsUnsupportedOperationError` with `detail: "No supported VCS repository was detected at ${cwd}."` (auto) or `"No ${requestedKind} repository was detected..."`.

### 1.4 Consumer → seam table

| Consumer file                                                             | Seam used                                                                                                                                                                                                                                                             | Kind-aware?                                            |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `apps/server/src/vcs/VcsDriverRegistry.ts:51,96,142,162`                  | registry `get/detect/resolve`                                                                                                                                                                                                                                         | yes (dispatch by kind)                                 |
| `apps/server/src/checkpointing/CheckpointStore.ts:123-138`                | `registry.resolve({cwd})` → `handle.driver.checkpoints`; `detect({requestedKind:"git"})` in `isGitRepository`                                                                                                                                                         | driver-polymorphic (good); `isGitRepository` git-named |
| `apps/server/src/review/ReviewService.ts:96-145`                          | `registry.detect({requestedKind:"auto"})`; `getBranchCommits`/`getDiffFileContents` throw `VcsUnsupportedOperationError` when `handle.kind !== "git"` (`:103-110`, `:136-143`); `getDiffPreview` **calls `git.getReviewDiffPreview` regardless of kind** (`:118-130`) | partially                                              |
| `apps/server/src/vcs/VcsProvisioningService.ts:40-52`                     | `registry.get(kind)` → `driver.initRepository` (defaults `"git"`, rejects `"unknown"`)                                                                                                                                                                                | yes                                                    |
| `apps/server/src/git/GitWorkflowService.ts:212-260,252-430`               | `registry.detect/resolve` used only as a boolean repo gate, then delegates to `GitManager`/`GitVcsDriver` directly; `repositoryRoot` filters `handle?.kind === "git"` (`:294`)                                                                                        | git-only                                               |
| `apps/server/src/git/GitManager.ts:898-906,4582`                          | `GitVcsDriverCore` internals + `SourceControlProviderRegistry`; no registry                                                                                                                                                                                           | git-only                                               |
| `apps/server/src/orchestration-v2/ThreadLaunchService.ts:48,861-960`      | `GitVcsDriver.GitVcsDriver` directly (`git.createWorktree`, `git.currentBranch`)                                                                                                                                                                                      | git-only                                               |
| `apps/server/src/workspace/TaskFolders.ts:48,371,1128,1312,1559,1566`     | `GitVcsDriver` directly (`createWorktree`)                                                                                                                                                                                                                            | git-only                                               |
| `apps/server/src/workspace/KnownWorkspaces.ts:15,57`                      | `GitVcsDriver`                                                                                                                                                                                                                                                        | git-only                                               |
| `apps/server/src/workspace/WorkspaceFolders.ts:28,417`                    | `GitVcsDriver`                                                                                                                                                                                                                                                        | git-only                                               |
| `apps/server/src/workspace/restoreMissingWorktree.ts:21,199`              | `GitVcsDriver.CreateWorktreeOptions` types                                                                                                                                                                                                                            | git-only                                               |
| `apps/server/src/orchestration-v2/WorktreeBranchSync.ts:8-9`              | `GitWorkflowService` + `VcsStatusBroadcaster`                                                                                                                                                                                                                         | git-only                                               |
| `apps/server/src/vcs/VcsStatusBroadcaster.ts:216-247`                     | `refreshBranchStatus/streamBranchChanges/refreshLocalStatus/refreshAfterCheckout/refreshStatus/streamStatus` over GitWorkflowService status                                                                                                                           | git-only                                               |
| `apps/server/src/sourceControl/SourceControlProviderRegistry.ts:264,305`  | `vcsRegistry.resolve({cwd})` to locate a repo before probing remotes                                                                                                                                                                                                  | half-aware; providers parse git remote URLs            |
| `apps/server/src/sourceControl/SourceControlRepositoryService.ts:447-452` | hard-wired `git clone` via `git.execute`                                                                                                                                                                                                                              | git-only                                               |
| `apps/server/src/peer/handoff/HandoffGit.ts:146,283,328`                  | git refs `refs/t3code/handoff/<id>/<name>`                                                                                                                                                                                                                            | git-only                                               |
| `apps/server/src/storageCleanup.ts:2152,2200`                             | git ref prefixes `refs/t3/checkpoints/<base64(threadId)>/turn/`, `refs/t3/orchestration-v2/checkpoints/`                                                                                                                                                              | git-only                                               |
| `apps/server/src/ws.ts:3454-3618`                                         | RPC handlers → `gitWorkflow`, `gitManager`, `vcsProvisioning`, `review`                                                                                                                                                                                               | via above (git-only)                                   |
| provider adapters (`apps/server/src/orchestration-v2/Adapters/*`)         | receive `cwd` only; no VCS calls                                                                                                                                                                                                                                      | n/a                                                    |

Where `VcsDriverRegistry`/`GitVcsDriver` are imported (rg `VcsDriverRegistry|GitVcsDriver` outside `apps/server/src/vcs/`): exactly the rows above — no other consumer.

---

## 2. The Git-shaped surface above the seam, and what happens with kind "jj" today

### 2.1 Git-only operations reachable from RPC / orchestration

WS methods (`packages/contracts/src/rpc.ts:560-575`; handlers `apps/server/src/ws.ts:3454-3618`):

- `vcs.pull` → `gitWorkflow.pullCurrentBranch` (`ws.ts:3459-3466`) → `git pull` semantics.
- `vcs.refreshStatus` / `subscribeVcsStatus` / `vcs.refreshBranch` → `VcsStatusBroadcaster` (`ws.ts:3454-3462`).
- `git.runStackedAction` → `gitWorkflow.runStackedAction` → `GitManager.runStackedAction` (`GitManager.ts:4582-4702`): phases `branch → commit → push → pr` (`GitActionProgressPhase`, `contracts/git.ts:28`); LLM branch/commit message via `sourceControlWriterModelSelection`/`sourceControlWritingStyle`; guards on `initialStatus.branch` ("Cannot push from detached HEAD." `GitManager.ts:4619-4622`), `expectedBranch` drift (`:4627-4634`).
- `git.resolvePullRequest` / `git.preparePullRequestThread` (`ws.ts:3528-3535`) — branch↔PR mapping (mode `local | worktree`).
- `vcs.listRefs` → `gitWorkflow.listRefs` (`ws.ts:3536`) — `for-each-ref` with `isDefault`, `upstreamRef: "Full Git ref, for example refs/remotes/origin/feature"` (`contracts/git.ts:96-99`).
- `vcs.createWorktree` → task-folder first, else `gitWorkflow.createWorktree` (`ws.ts:3537-3557`).
- `vcs.removeWorktree` → `taskFolders.removeIfTaskFolder` else `gitWorkflow.removeWorktree` (`ws.ts:3558-3580`).
- `vcs.createRef` / `vcs.switchRef` → `gitWorkflow.createRef/switchRef` + `refreshAfterCheckout` (`ws.ts:3581-3597`).
- `vcs.init` → `vcsProvisioning.initRepository` (kind-aware; jj fails at `registry.get`) (`ws.ts:3598-3600`).
- `review.getBranchCommits|getDiffPreview|getDiffFileContents` (`ws.ts:3601-3603`) — §5.
- Client-guarded scopes: `vcsPull/vcsCreateWorktree/vcsRemoveWorktree/vcsCreateRef/vcsSwitchRef/vcsInit` = `AuthSourceControlWriteScope` (`packages/contracts/src/clientRpcPermissions.ts:70-80`).

Orchestration-only git ops (no RPC): `ThreadLaunchService` fetch/base-ref resolution (`:776-800`), `createWorktree` (`:903`), `renameBranch` after LLM naming (`:1014-1090`), `WorktreeBranchSync.reconcile` (branch propagation to threads sharing a worktree, `WorktreeBranchSync.ts:19-59`), checkpoint capture/restore (§3), submodule updates, `pruneWorktrees`.

### 2.2 What happens TODAY if a project is configured kind "jj" (`.t3code/vcs.json`)

1. **Every registry-honoring path fails, loudly.** `detect/resolve` call `get("jj")` → `VcsUnsupportedOperationError("No jj VCS driver is registered.")` (`VcsDriverRegistry.ts:51-60`).
   - `GitWorkflowService.ensureGit`/`ensureGitCommand` wrap it in `GitManagerError`/`GitCommandError` "Failed to resolve the VCS driver for this Git workflow/command." (`GitWorkflowService.ts:220-251`) → **all `git.*` and `vcs.*` RPCs error**: status, pull, listRefs, create/switch ref, create/remove worktree, stacked actions, PR prepare/resolve.
   - `CheckpointStore.resolveCheckpoints` (`CheckpointStore.ts:123-130`) fails → **checkpoint capture, restore, and turn diffs fail** for that project (error propagates from `CheckpointCaptureService`/`CheckpointRollbackService`/`CheckpointDiffQuery`).
2. **Review is split**: `getBranchCommits`/`getDiffFileContents` throw `VcsUnsupportedOperationError` (`ReviewService.ts:103-110,136-143`); `getDiffPreview` detects, then **calls `git.getReviewDiffPreview` anyway** (`ReviewService.ts:118-130`) — inside a jj-configured project `detect` fails first, so it errors too.
3. **Launch/clone/worktree ignore the kind entirely** and run git regardless of `vcs.json`: `ThreadLaunchService` calls `GitVcsDriver.createWorktree` directly (`ThreadLaunchService.ts:903`), task folders ditto (`TaskFolders.ts:1128,1312`), project clone is literal `git clone` (`SourceControlRepositoryService.ts:447-452`). So a "jj" project still gets **git worktrees on git branches**.
4. **Unconfigured (auto) pure-jj repo (no `.git`)**: `detectResolvedKind` probes git → null → `detect` returns null → status RPCs return `nonRepositoryStatus`/`nonRepositoryLocalStatus` (`GitWorkflowService.ts:155-186`): UI shows "not a repository"; review returns empty; `CheckpointStore.isGitRepository` false → checkpoints recorded `status:"missing"` and turns diff as empty (`CheckpointDiffQuery.ts:433-436` "A thread folder that is not a Git repository records missing checkpoints"). Launch still runs git and fails (no `.git`), unless the repo is **colocated** (`jj git init --colocate`), where git probes succeed and the whole git path silently works — **colocated jj repos run the git driver with no knowledge of jj's working-copy change `@` or the operation log**: git sees jj's working-copy commit as an uncommitted-change state; t3 checkpointing would stage/commit over it, and `jj` operations that rewrite `@` are invisible to t3's ref-based logic (speculation on exact breakage mode, but the two systems share the working copy and index without coordination).

---

## 3. Checkpointing

### 3.1 Capture (git plumbing) — `apps/server/src/vcs/GitVcsDriver.ts:1348-2180` (`capture.once`)

Hidden-ref model: checkpoint refs are **arbitrary ref strings** carried as `CheckpointRef` (a `makeEntityId` string, `packages/contracts/src/baseSchemas.ts:368-369`). Producers: `refs/t3/orchestration-v2/checkpoints/<Base64Url(scopeKey)>/<name>` built by `checkpointRefForScopeOrdinal` (`apps/server/src/orchestration-v2/CheckpointService.ts:37,294-296`); legacy `refs/t3/checkpoints/<base64(threadId)>/turn/...` (`apps/server/src/storageCleanup.ts:2152,2200`). Peer handoff uses `refs/t3code/handoff/<handoffId>/<name>` (`apps/server/src/peer/handoff/HandoffGit.ts:146`).

Capture sequence (per call, on a scratch index — the real index is never mutated):

1. `resolveCaptureRepository` — locate common dir/index/top-level/prefix/HEAD.
2. Read HEAD moves (`readHeadMoves`; reflog-based) and record a `headMark` for the commit-message trailer `HEAD_MARK_TRAILER` (`:1356-1367`, message at `:2020-2022`: `t3 checkpoint ref=<ref>` + trailer).
3. Scratch index `t3-checkpoint-index-<uuid>` inside the git common dir; **private object store** `tmp_objdir-t3-checkpoint-*` + `GIT_OBJECT_DIRECTORY`/`GIT_ALTERNATE_OBJECT_DIRECTORIES`/`GIT_QUARANTINE_PATH` env (`:1375-1458`) so bulk check-in is isolated from other git writers, then published by hardlink/rename into `objects/` fanouts (`:2076-2145`).
4. LFS: private `lfs.storage`, clean-filter runs inside the private store; objects published to the real LFS storage with rename-or-copy (`:1382-1436`).
5. Stage everything with exclusions: `git add -A` equivalent via `stageFiles` with `:(exclude,literal)` pathspecs for excluded/nested scopes (`:1743-1825`); sparse-checkout awareness (`:1506-1520`, `--sparse` capability probe via `git add -h`).
6. `write-tree` (`:1838`, `:1987`) → `commit-tree` with parents `HEAD` (first parent, `:2036-2048`) and the previous checkpoint (`turnStart`) → `update-ref <checkpointRef> <commitOid>` (`:2147`).
7. `hasFlaggedIndexEntries` scans `ls-files -v` for assume-unchanged/skip-worktree bits (`:1268-1305`); index reuse cache `CheckpointCaptureIndex` keyed by index mtime+size (`:1263-1266`, `checkpointCaptureIndex.ts`); config-driven quirks: `core.splitIndex=false`, `splitIndex.sharedIndexExpire=never`, `core.ignorestat=false`, fsmonitor off (`indexConfig`, `:1307-1320`); submodule recursion (`deleteCheckpointRefs` recurses into gitlinks, `:2952-2982`).

### 3.2 Clean-head, head snapshot, restore, diff, authored paths

- `resolveCleanHead` (`:2216-2242`) — one status; returns HEAD only when the tree is pristine.
- `captureHeadCheckpoint` (`:2243-2282`) — `commit-tree` from the existing HEAD tree (no file reads) + `update-ref` (`:2279`).
- `hasCheckpointRef` (`:2284-2288`), `copyCheckpointRef(IfUnchanged)` (`:2289-2380`, `update-ref -f`/CAS `update-ref <to> <commit> <expected>` at `:2296`, `:2377`) — cheap re-tagging when nothing changed.
- `restoreCheckpoint` (`:2382-2610`): `ls-files --cached --with-tree=<commit>`, then `git restore --source <commit> --worktree --staged [--ignore-skip-worktree-bits] -- . <exclusions>` (`:2496-2503`), `git reset --quiet` fallback on interrupt (`:2470-2478`), sparse `ls-files --sparse -v` + `sparse-checkout check-rules` handling (`:2512-2560`).
- `diffCheckpoints` (`:2617-2694`): `diff-tree` numstat/patch between checkpoint commits, byte-capped (`CHECKPOINT_DIFF_MAX_OUTPUT_BYTES`, exported `VcsDriver.ts`).
- `listAuthoredPaths` (`:2695-2951`): walks checkpoint-range commits (`log --no-walk=unsorted --format=%H %P`, `resolveTurnStart` `:1216-1237`) to separate the turn's own edits from what a pull/rebase brought in.

### 3.3 Orchestration + persistence above the checkpoints ops

- `CheckpointService` (`apps/server/src/orchestration-v2/CheckpointService.ts`, 1269 lines): ref factory (`:37,294-296`), scope bookkeeping (thread root scope + per-repository scopes), capture bookkeeping events (`checkpoint-scope.created`, `CheckpointCaptureService.ts:227-238`), `hasCheckpointRef` reuse (`:593`), turn mapping by `ordinalWithinScope`.
- `CheckpointCaptureService` (`orchestration-v2/CheckpointCaptureService.ts`, 459 lines): captures before/around each run for the thread scope + repository scopes (`repositoryScopes`/`nestedScopePaths`, `:116-198`).
- `CheckpointRollbackService` (`:606 lines`) + `CheckpointRestoreSafety` — restore via `CheckpointStore.restoreCheckpoint`.
- `CheckpointDiffQuery` (`apps/server/src/checkpointing/CheckpointDiffQuery.ts`, 489 lines): `getTurnDiff/getFullThreadDiff` — numstat pre-selection of changed repositories (`repositoryDiffs`, concurrency 6, `:211-269`), pathspec batching under Windows 32k limit (`MAX_PATHSPEC_CHARS = 24_000`, `:24-27`), import filtering via `listAuthoredPaths` (`retainedFilePaths`, `:167-181`), truncation marker `CHECKPOINT_DIFF_TRUNCATED_MARKER`.
- Migration `apps/server/src/persistence/Migrations/003_CheckpointDiffBlobs.ts`: table `checkpoint_diff_blobs(thread_id, from_turn_count, to_turn_count, diff, created_at, UNIQUE(...))` + index `idx_checkpoint_diff_blobs_thread_to_turn` — a **SQL cache of generated turn diffs** (VCS-agnostic; survives a jj swap).

### 3.4 What a jj repo would need

- Detection/identity: `.jj` dir; colocated repos also have `.git` (registry's `readDiskState` `.git` stat would misfire, `VcsDriverRegistry.ts:121-141`).
- Capture: jj **auto-snapshots the working copy into `@` on every command** — `captureCheckpoint` can become "record the current op/commit id" (near-free), `resolveCleanHead` = `@` empty-diff check (`jj diff --stat`/`jj st`), `captureHeadCheckpoint` = read `@`'s tree. The whole private-object-store/LFS/hardlink machinery has **no jj equivalent and no need**.
- Restore: `jj restore --from <change> --to @` (or `jj op log` undo). Note jj's op-log makes t3 checkpoints partly **redundant** for agent-undo (jj can undo its own snapshots), but t3 checkpoints are still needed for **cross-provider turn semantics, byte-capped diffs, per-scope exclusions, and purge-on-delete** (`deleteCheckpointRefs` → `jj abandon`).
- Diff: `jj diff --from <changeA> --to <changeB>`; numstat via `--summary`/`git`-format output (`jj diff --git`).
- The ref-string `CheckpointRef` contract is VCS-neutral (opaque string) — a jj driver could store change ids or map to colocated refs; but `storageCleanup.ts:2152,2200` and `HandoffGit.ts:146` poke the git ref namespace directly.

---

## 4. Worktrees and thread isolation

- Strategy: `ThreadLaunchWorkspaceStrategy` — `root | worktree | existing_worktree` (fields `branch`, `baseRef`, `startFromOrigin`, `repositories`, `worktreePath`; used `ThreadLaunchService.ts:118,644-760`; contract in `packages/contracts/src/orchestrationV2.ts`). `"root"` = current checkout + its current branch (`launchBranch`, `:325-328`).
- Per-thread branch: temporary name `t3<hex8>` (or legacy `t3code/<uuid-v4>`), pattern `TEMP_WORKTREE_BRANCH_PATTERN` in `packages/shared/src/git.ts:5-11` (`WORKTREE_BRANCH_PREFIX = "t3"`), built at `ThreadLaunchService.ts:725-741` (`buildTemporaryWorktreeBranchName`), then **LLM-renamed** from the first message via `generateBranchName` with settings `branchNamingMode(static|semantic|custom)/branchNamePrefix/branchNameInstructions` (`:674-706`) and `renameBranch`; rename failures propagate to child threads sharing the worktree (`:1060-1090`). Naming helpers `sanitizeBranchFragment`/`formatGeneratedBranchName`/`sanitizeFeatureBranchName` (`packages/shared/src/git.ts:13-61`) — git ref syntax (no `@`, `/` segments, 64-char clamp).
- Base ref: `workspaceStrategy.baseRef`; `startFromOrigin` fetches `origin` first (`ThreadLaunchService.ts:776-800`); default base recorded in git config key **`branch.<branch>.t3-merge-base`** (`apps/server/src/vcs/GitVcsDriverCore.ts:72`, read `:3304,6326`, written `:4868,7452`) — a git-config side channel.
- Creation: `git worktree add [--no-checkout] [--lock --reason t3] -- <path> <ref>` with `checkout.workers` config, progress lines, sparse `sparse-checkout set --no-cone --stdin` + `checkout`, submodule init/update (`GitVcsDriverCore.ts:7263-7380`); `worktree list --porcelain` (`:1696`); prune `:8040`. Removal with lock handling in `apps/server/src/vcs/worktreeRemoval.ts:119,267`; rollback `worktree unlock/remove --force` in `apps/server/src/vcs/worktreeCheckoutCache.ts:625-641`.
- Fast path: `worktreeCheckoutCache` clones a template checkout; on macOS the actual copy is `clonefile(2)` via FFI (`apps/server/src/vcs/CheckoutCloner.ts:27-64` — "macOS `clonefile(2)`, which clones a folder hierarchy in the kernel"). Generations invalidate the cache (`worktreeCheckoutCache.ts:625+`).
- Multi-repo: `TaskFolders` (`.t3/tasks/...` folders containing per-repo worktrees) created by the same `gitDriver.createWorktree` (`apps/server/src/workspace/TaskFolders.ts:1128,1312,1559,1566`); `vcs.createWorktree` RPC prefers task folders when the project tracks repositories (`ws.ts:3537-3547`).
- Setup UX: `WorktreeSetupTracker` streams stages `setup-script → checkout → submodules → agent` to clients (`ws.ts:3455-3458` `subscribeWorktreeSetup`/`worktreeSetupCancel`; progress wiring `ThreadLaunchService.ts:861-920`). Setup scripts come from project `t3.json` (`GitVcsDriverCore.ts:6770-6805` reads patterns/t3.json **from the ref itself** pre-checkout).
- Provider adapters receive **cwd only** — never branch/git state: Codex gets a `cwd <path>` line in its config (`apps/server/src/orchestration-v2/Adapters/CodexAdapterV2.ts:257,1037,1781`); ACP providers get `cwd` in `session/new` (`packages/provider-acp/src/server/AcpSessionRuntime.ts:100,113`; spawn cwd `:1505,2478-2503`); `runtimePolicy.cwd` flows from the thread's `worktreePath` in `ThreadLaunchService.ts:1005-1054`.

**jj mapping** (design notes): `git worktree add` → `jj workspace add` (independent working copy sharing the repo); branch-per-thread → a **bookmark per thread** plus `jj new <bookmark>` at launch, or a **change per thread** with `jj git push --change <change-id>` for publishing. The temporary-`t3<hex8>`-then-LLM-rename flow maps to "create anonymous bookmark head, then `jj bookmark set -r @ -n <generated>`". The merge-base config side-channel would need a jj equivalent (colocated git config still works for colocated repos; otherwise store in `.t3code/` state).

---

## 5. Diffs and review

- **Contracts** (`packages/contracts/src/review.ts`): `ReviewDiffPreviewInput` (`:18-40`: `cwd`, `baseRef`, optional `mergeBase` constrained `/^(?:[0-9a-f]{40}|[0-9a-f]{64}|HEAD)$/` `:8-10`, `commitSha`, `sourceKind: "working-tree"|"branch-range"`, `trackedOnly`, `completionToken`, per-`file` override), `ReviewBranchCommitsInput/Result` (`:44-58`: `sha/subject/committedAt` + `truncated`), `ReviewDiffFileStat` (`:74-81`), `ReviewDiffPreviewSource` (`:83-100`: `id/kind/title/baseRef/headRef/mergeBase/diff/diffHash/truncated/patchesDeferred/files`), `ReviewDiffFileContentsInput/Result` (`:102-114`), `ReviewDiffPreviewResult` (`:116-122`), error union `[VcsError, GitCommandError]` (`:124`).
- **Server**: `ReviewService` (`apps/server/src/review/ReviewService.ts:96-145`) — kind gates as in §2.2; actual work in `git.getReviewBranchCommits/getReviewDiffPreview/getReviewDiffFileContents` (`GitVcsDriver.ts:486-494`).
- **Turn diffs**: `CheckpointDiffQuery` (§3.3) feeds `orchestration.getTurnDiff/getFullThreadDiff`; diff text cached in `checkpoint_diff_blobs` (migration 003).
- **Web rendering**: `apps/web/src/components/DiffPanel.tsx` + `DiffPanelShell.tsx` + `apps/web/src/components/diffs/` + `DiffWorkerPoolProvider.tsx` (worker-parsed patches); docs `docs/user/diffs.md` describes "Review turn changes", "Commits view" (last 100 local commits), branch comparison (`docs/user/source-control.md:15-20`). The UI vocabulary is commit/branch-range based ("No commits on this branch.", "Uncommitted" — `apps/web/src/i18n/translations/en.json`).
- **Driver's `getDiffPreview`**: no method on the portable `VcsDriver` interface — review diffing is GitVcsDriver-only. A jj driver would add `jj diff`-backed implementations behind the same `ReviewService` seams; `ReviewMergeBase`'s 40/64-hex-or-HEAD pattern (`review.ts:8-10`) can carry jj change ids (48-hex? no — jj change ids are short alphanumeric prefixes; commit ids are 40/64-hex, so commit-id-based sources fit today).
- Note: `docs/internals/pull-request-file-revisions.md` **does not exist** at HEAD (`docs/internals/` contains only `00_glossary.md`–`17_scripts.md` + `adding-a-provider.md`). Closest material: `ReviewDiffPreviewSource.sourceKind: "commit"` handling in `GitVcsDriver` review methods.

---

## 6. PR workflows

- **Stacked action engine**: `GitManager.runStackedAction` (`apps/server/src/git/GitManager.ts:4582-4702`) — phases `branch` (optional feature branch via LLM), `commit` (staged or `filePaths` selected-file commit), `push` (`wantsPush` incl. auto-push when PR needs it, `:4600-4612`), `pr` (create). Progress events `GitActionProgressKind` (`contracts/git.ts:30-38`). Guard rails: expected-branch drift, detached HEAD, default-branch confirmation handled client-side by `requiresDefaultBranchConfirmation` (`packages/client-runtime/src/state/gitActions.ts:436-448`).
- **PR creation goes through hosting providers, not the git binary**: `GitManager` resolves `sourceControlProvider(cwd)` from `SourceControlProviderRegistry` (`GitManager.ts:898-906,3162-3172`, `createPullRequest` `:263`). Providers: 8 built-ins in `apps/server/src/sourceControl/sourceControlDefinitions.ts:15-25` — GitHub, CursorOrigin, GitLab, GitCafe, TanStackSource (flagged `tanstackSource`, `apps/server/src/sourceControl/builtInDrivers.ts:26-29`), Forgejo, Bitbucket, AzureDevOps. CLIs used elsewhere: `gh`/`glab`/`fj`/`gt`/`origin`/`az` (`docs/user/source-control.md:5-13`); `isChangeRequestCloseCommand`/`changeRequestsClosedBy` parse shell commands like `gh pr merge 19` (`sourceControlDefinitions.ts:35-51+`).
- **Provider packages**: `packages/source-control-github/src/server/GitHubSourceControlProvider.ts`, `packages/source-control-gitlab/src/server/GitLabSourceControlProvider.ts`, `packages/source-control-bitbucket/src/server/{BitbucketApi,BitbucketSourceControlProvider,BitbucketPullRequestProvider,driver}.ts`.
- **The "native JJ/Sapling checkout flows" Bitbucket comment does NOT exist at HEAD**: `rg -in "jujutsu|sapling"` across apps/packages/docs finds only the discovery label, the icon, the settings mapping, and the i18n install hint (see §8). `packages/source-control-bitbucket/src/server/BitbucketApi.ts:95-125` contains only `BitbucketRepositoryLocatorError`/`BitbucketRequestError`/`BitbucketResponseError` classes. (Task premise not found; possibly from an older or future revision.)
- **Branch → PR mapping**: `branchPullRequest`, `checkedOutPullRequest`, `pullRequestDetail`, `invalidateRemoteStatus` (`GitManager.ts:223-249`); ws `git.resolvePullRequest`/`git.preparePullRequestThread` (`ws.ts:3528-3535`); after `runStackedAction` success: `linkCreatedPullRequest` + `refreshPushedPullRequests` (`ws.ts:3513-3535`); watch/babysit polling in `orchestration-v2/ThreadPullRequestService.ts`.
- **What a bookmark-based jj flow needs**: PR hosts key on branches, so t3 would generate a bookmark per thread (`t3/<slug>` or the LLM name), publish with `jj git push --bookmark <name>` (or `--change` for a throwaway change id and let jj synthesize `push-<change>` bookmarks — this is the natural mapping for the temporary-branch flow), and keep `expectedBranch`-style guards against `@` movement instead of branch switches. Stacked PRs (`githubStackActions` — merge stack/rebase stack in the UI, `docs/user/source-control.md:80-84`; merge/stack plumbing in `GitManager`+providers) map to jj's native stacked changes + `jj rebase` but the host-side merge ordering logic would be reused unchanged.

---

## 7. Contracts and clients

- **`packages/contracts/src/git.ts`** (Git-shaped wire surface): `GitStackedAction` literals (`:20-26`: `commit|push|commit_push|commit_push_pr|create_pr|pull` — verify literals at file), `GitActionProgressPhase = ["branch","commit","push","pr"]` (`:28`), `VcsRef { name, isRemote?, remoteName?, upstreamRef? ("Full Git ref, for example refs/remotes/origin/feature"), current, isDefault, worktreePath }` (`:85-100`), `VcsWorktree { path, refName }` (`:102-105`), `VcsStatusInput/Result` (`:111-114`, `:226-274`: `refName`, `isRepo`, `hasPrimaryRemote`, `isDefaultRef`, `hasWorkingTreeChanges`, `workingTree { files, insertions, deletions }`, `hasUpstream`, `aheadCount`, `behindCount`, `aheadOfDefaultCount`, `pr`), `GitRunStackedActionInput { actionId, cwd, action, commitMessage?, featureBranch?, expectedBranch?, filePaths?, threadId?, projectId? }` (`:135-147`), `VcsListRefsInput` (`:149-160`), `VcsCreateWorktreeInput { cwd, refName, newRefName?, baseRefName?, path }` (`:162-169`), `VcsCreateRefInput/Result`, `VcsSwitchRefInput` (`:192-208`), `VcsInitInput { cwd, kind? }` (`:210-215`), `GitResolvePullRequestResult`, `GitPreparePullRequestThreadInput { cwd, reference, mode, threadId? }` (`:177-183`). Everything is `refName`-based — no staging-area field is on the wire (staging is server-internal).
- **`packages/shared/src/git.ts`**: `WORKTREE_BRANCH_PREFIX = "t3"`, `TEMP_WORKTREE_BRANCH_PATTERN` (`:5-11`), `sanitizeBranchFragment` (`:13-30`), `formatGeneratedBranchName` (`:32-45`), `sanitizeFeatureBranchName` (`:47-61`), plus `BranchNamingOptions`, `isGitImport`, turn-diff file summary helpers imported by server + clients.
- **`packages/client-runtime/src/state/git.ts`** (27 lines): `createGitEnvironmentAtoms` — `pullRequestResolution` (`gitResolvePullRequest`) and `preparePullRequestThread` (`gitPreparePullRequestThread`) RPC atoms with `vcsCommandScheduler` + ref invalidation (`git.ts:13-27`).
- **`packages/client-runtime/src/state/gitActions.ts`** (512 lines): `GitActionIconName = "commit"|"push"|"pr"` (`:10`), `GitDialogAction = "commit"|"push"|"create_pr"` (`:12`), `buildMenuItems` (`:54`), `resolveQuickAction` (`:121`), `getGitActionDisabledReason` (`:315`), `requiresDefaultBranchConfirmation` (`:436`), `resolveDefaultBranchActionDialogCopy` (`:449`), `changeRequestTerminologyFor` (`:48`) — the only host-flexible naming seam ("change request" vs "pull request").
- **Web surfaces**: `apps/web/src/components/{BranchPicker,BranchToolbarBranchSelector,GitActionsControl,DiffPanel,WorktreeBaseBranchPicker,PullRequestThreadDialog}.tsx`, `apps/web/src/components/pullRequest/`, `apps/web/src/components/diffs/`, sidebar thread rows show branch/worktree chips; command palette git actions; `apps/web/src/components/Icons.tsx:81` `JujutsuIcon`.
- **"Branch/commit/stage"-shaped copy that would be wrong for jj** (`apps/web/src/i18n/translations/en.json`; 264 matching strings): "Commit", "Commit & push", "Commit on new branch", "Sync branch", "Branch has diverged from upstream. Rebase/merge first.", "Detached HEAD: checkout a branch before pushing." (×2), "Worktree is clean. Make changes before committing.", "No local commits to push.", "Commit & push to default branch?", "Push to default branch?", "Hand off thread to a git worktree", "New worktree", "Uncommitted", "No commits on this branch.", "Commit message (optional)". Mobile reuses the same contracts + i18n pattern (`packages/client-runtime`, `apps/mobile` mirrors of GitActionsControl). None of these say "stage" to users — staging is invisible in the UI (server-side index staging only), which softens the no-staging-area conflict.

---

## 8. Settings

- **Server settings** (`packages/contracts/src/settings.ts`): `branchNamingMode: "static"|"semantic"|"custom"` (`:1136`, default `:1625-1627`), `branchNamePrefix` (default `"t3"`, `:1628`), `branchNameInstructions` (`:1629`), `sourceControlWritingStyle` (`:1131-1135`, `:1631`), `sourceControlWriterModelSelection` (`:1282`, `:1634`), `worktreesDirectory` (`:1444`, optional `:1937`), `sourceControlHosts` (`:1652`), `offeredSourceControlProviders`, background `automaticGitFetchInterval` (`DEFAULT_AUTOMATIC_GIT_FETCH_INTERVAL`; resolved in `apps/server/src/vcs/VcsAutomaticFetchInterval.ts:9-26` via `resolveServerBackgroundActivitySettings`). Per-project overrides via `resolveProjectSettings(settings, projectId)` (`ThreadLaunchService.ts:678-681`, `GitManager.ts:4652-4669`).
- **Project VCS kind**: only `.t3code/vcs.json`, schema `{ vcs?: { kind }, vcsKind? }` → default `"auto"` (`apps/server/src/vcs/VcsProjectConfig.ts:18,54,75`). **No UI reads or writes it** (`rg "vcs.json|vcsKind"` → only `VcsProjectConfig.ts`). The `vcs.init` RPC accepts `kind` (`contracts/git.ts:210-215`) and `VcsProvisioningService` honors it, but no client sends a non-git kind.
- **Settings UI** (`apps/web/src/components/settings/SourceControlSettings.tsx`, 658 lines): "Version Control" section lists `SourceControlDiscovery` results with per-kind icons (`jj: JujutsuIcon`, `:66`; `VCS_ICONS`) and a "Rescan Git and hosting integrations" button (`:571-575,607`); "Source control providers" section toggles `offeredSourceControlProviders` per host (`:620-639`); `ProjectDefaultsSettings category="source-control"` (`:574`) carries branch-naming/writing-style defaults. Discovery marks jj `implemented: false` with hint "Install Jujutsu with `brew install jj` or from https://github.com/jj-vcs/jj." (`apps/server/src/sourceControl/SourceControlDiscovery.ts:55-65`; label surfaced via `packages/client-runtime/src/contractLabels.ts:248`). A user **cannot choose vcs.kind anywhere in the UI** today.

---

## 9. Docs

- `docs/internals/00_glossary.md`: "Worktree — A separate Git checkout a thread can use instead of the project's main checkout." (`:14`); "Turn — One user-to-agent cycle (a run). Provider work can end before checkpoint and diff work settles." (`:16`); "Outbox effect — Side-effect intent committed with the events, such as starting a provider turn or capturing a checkpoint." (`:28`). A jj integration must re-word Worktree (workspace) and decide whether "checkpoint" stays t3-owned vs maps to jj's op log.
- `docs/internals/01_architecture.md`, `02_effect-services.md`, `03_providers.md` — no VCS-driver guidance beyond provider ACP material; `docs/internals/adding-a-provider.md` is about coding agents, not VCS.
- `docs/user/source-control.md`: entirely Git-centric — "Install Git and authenticate on the machine running your T3 Code server" (`:3-4`), "initialize a new Git repo in `~/.t3/projects/<slug>`" (`:17`), turn-diff semantics (`:15-20`), PR create/review/merge (`:22-30`), GitHub stacks (`:80-84`). Would need a jj story for clone/publish/push credentials.
- `docs/user/diffs.md`, `docs/user/multi-repo-projects.md`, `docs/user/project-settings.md`, `docs/user/thread-sidebar.md`, `docs/user/keybindings.md` — git-terminology surfaces (diff pane sources, worktree threads).
- `docs/internals/pull-request-file-revisions.md` does not exist at HEAD (see §5).

---

## 10. Tests and what a second driver must pass

- **Contract harness** `apps/server/src/vcs/testing/VcsDriverContractHarness.ts` (`runVcsDriverContractSuite({ name, kind, layer, fixture })`, `:23-175`): a `Layer` providing `VcsDriver` + a `VcsDriverFixture { createRepo, writeFile, trackFile?, commit?, ignorePath }` (`:9-21`). Covers exactly three groups: repository detection (`detectRepository` identity + nested dirs + `freshness.source === "live-local"`, `isInsideWorkTree`, `:50-79`), workspace files (`listWorkspaceFiles` tracked/untracked/truncation/freshness, `:81-120`), ignored-path filtering (`filterIgnoredPaths`, `:122-174`). **No checkpoints, remotes, or init coverage** — those are GitVcsDriver-test-only today. A jj driver must implement the fixture via `jj git init`/`jj file`-equivalent ops; the harness's shallowness means a conforming jj driver still needs new suites for checkpoints/diff parity (speculation: upstream would demand them before merge).
- **Git fixtures**: `apps/server/src/vcs/testing/GitVcsDriverCore.fixture.sh` (shell-built fixture repos); `apps/server/src/testUtils/gitConfig.setup.ts` forces `core.autocrlf=false, core.filemode=false, core.longpaths=true, commit.gpgsign=false, tag.gpgsign=false, init.defaultBranch=main` through `GIT_CONFIG_KEY_n/VALUE_n` env so every git child is deterministic.
- **Driver-level tests**: `apps/server/src/vcs/GitVcsDriver.test.ts` (423+ lines; constructs refs like `CheckpointRef.make("refs/t3/checkpoints/test")` `:241,344`; asserts `driver.checkpoints.hasCheckpointRef` `:775`) — the checkpoint semantics a jj driver must mirror: range parents, copy-if-unchanged, restore exclusions, numstat diff.
- **Kind-aware tests already green**: `apps/server/src/vcs/VcsProjectConfig.test.ts` and `apps/server/src/git/GitWorkflowService.test.ts` exercise `kind: "jj"` (registry error paths + non-repo fallbacks).
- Repo-wide convention: `vp test run <files>` (vitest/@effect/vitest); `it.layer` for service suites.

---

## 11. Upstream trajectory (seam stability)

`git log --oneline -- apps/server/src/vcs packages/contracts/src/vcs.ts` → **433 commits** from foundation to HEAD:

- Foundation: `6d7fe2eeb7 2026-05-02 "Introduce pluggable VCS driver foundation (#2435)"` — the `VcsDriverKind`/interface have **not changed shape since** (`git log -S VcsDriverKind` shows only that commit). Seven months, single driver.
- Themes by frequency: **worktrees** (74 commits: recovery `2cd4074925`, checkout-cache index locks `7438821b2c`, removal races `9a66ff1e31`, task folders), **checkpoints** (42 commits: perf/caching `a3664ff21d` "captures reuse a per-thread index", `424895558f` "run fewer git commands", `59d84c03d6` "turns no longer re-snapshot repositories they left alone"; LFS `ca81b7b97a`/`8576520f5f`; colon-prefixed nested repos `42452/42472`), **branch/checkout races** (`69f8c10ea7` "commit to main stops when the checkout moves during staging", `4e2e266b3d`, `9c846a85f3`), **reftable** support (`ddeb226831` "refresh status in reftable repos"), Unicode/Windows paths (`c2fcbd7952`, `8b609772ef`, `0894b42f11`).
- Reading: the **seam is stable** (interface unchanged since May) but the **implementation churn is heavy and deeply git-plumbing-specific** (index state, reflogs, LFS filters, submodule gitlinks, reftable). Recent perf work (Nov 2026) is all about making git capture cheaper — a jj driver would inherit that motivation for free (jj snapshots are automatic).

---

## Seam assessment

### (a) Exact list of methods a `JujutsuVcsDriver` must implement today

All required, from `apps/server/src/vcs/VcsDriver.ts:141-161` + `:93-140`:

1. `execute(input: Omit<VcsProcess.VcsProcessInput, "command">) => Effect<VcsProcessOutput, VcsError>` (command fixed by the driver — `jj`)
2. `checkpoints` (all 10): `captureCheckpoint`, `resolveCleanHead`, `captureHeadCheckpoint`, `hasCheckpointRef`, `copyCheckpointRef`, `copyCheckpointRefIfUnchanged`, `restoreCheckpoint`, `diffCheckpoints`, `listAuthoredPaths`, `deleteCheckpointRefs`
3. `detectRepository(cwd) => VcsRepositoryIdentity | null` (must populate `kind: "jj"`, `rootPath`, `metadataPath` (`.jj`), `freshness`)
4. `isInsideWorkTree(cwd) => boolean`
5. `listWorkspaceFiles(cwd) => VcsListWorkspaceFilesResult` (tracked+untracked non-ignored, `truncated`, `freshness`)
6. `listRemotes(cwd) => VcsListRemotesResult` (git remotes of a colocated repo, or jj `remote` config)
7. `filterIgnoredPaths(cwd, relativePaths) => string[]` (jj globs/gitignore)
8. `initRepository(input: VcsInitInput) => void`

That is the _entire_ registered surface: `VcsDriverRegistry.get/detect/resolve` + `VcsProvisioningService.initRepository` + `CheckpointStore.*` + `ReviewService` kind gates are the only polymorphic consumers. Nothing else would dispatch to it — see (c).

### (b) Git-concept-shaped conflicts above the seam

- **Staging/commits**: `GitVcsDriver.prepareCommitContext/commit` (`GitVcsDriver.ts:448-465`), `GitManager.runStackedAction` "commit" phase with `filePaths` selected-file commits and stage-exclusion fixes (`a0d15a07fe`, `eec394de84`). jj has no index; a selected-file commit maps to `jj split`/`jj commit --include`, a different interaction contract.
- **Branches vs bookmarks**: `VcsRef.upstreamRef` docs say `refs/remotes/origin/feature` (`contracts/git.ts:96-99`); `listRefs`/`currentBranch`/`switchRef`/`renameBranch`/`setBranchUpstream`/`deleteLocalBranch` are all branch-shaped; jj bookmarks are close but `@`-detached HEAD has no meaning ("Detached HEAD" copy in UI, `GitManager.ts:4619-4634`).
- **Working-copy change `@`**: every git status assumes `@`-like working copy _is_ untracked diff; in jj the working copy is itself a commit. `resolveCleanHead`'s contract ("nothing staged, modified or untracked", `VcsDriver.ts:101-106`) needs re-interpretation as "@ has empty diff".
- **No staging area**: checkpoint capture exploits the index (scratch index, `git add -A`, write-tree) — a jj `captureCheckpoint` is conceptually simpler (snapshot already exists) but the `copyCheckpointRefIfUnchanged` fast paths assume index stat reuse (`checkpointCaptureIndex.ts`).
- **Worktrees vs workspaces**: `git worktree add/lock/prune/list --porcelain` plumbing (`GitVcsDriverCore.ts:1696,7318,8040`, `worktreeRemoval.ts`, `worktreeCheckoutCache.ts`) + macOS `clonefile` fast path map to `jj workspace add` + `jj workspace list`; worktree cache invalidation stats `.git` (`VcsDriverRegistry.ts:134-141`).
- **Refs namespace**: checkpoints `refs/t3/orchestration-v2/checkpoints/...`, handoff `refs/t3code/handoff/...`, cleanup prefixes, merge-base in git config `branch.<b>.t3-merge-base` — jj has a git-ref bridge (colocated) but native jj wants op-log/change-id storage.
- **Ahead/behind + default-branch semantics**: `aheadCount/behindCount/aheadOfDefaultCount`, `isDefaultRef`, `resolveDefaultBranchName`, `resolvePublishedBranchRef` — jj equivalents exist (`jj log` ranges vs `main@origin`) but the _shapes_ presume a single tracking remote branch.
- **Conflicts**: jj's first-class conflicts surface as normal files with conflict markers in status/diff; t3's `hasWorkingTreeChanges`/`pr` merge-conflict detection assumes git's merge-state files (`GitRemoteStatusDetails`). Untested interaction (speculation).
- **Operation log/undo**: t3 checkpoint restore overlaps jj `jj op log`/`jj restore`; keeping both means double undo semantics unless the jj driver maps `restoreCheckpoint` → `jj restore --from <change>` and _not_ op-undo.

### (c) Top bypass sites (git invoked/assumed outside the driver)

1. `apps/server/src/sourceControl/SourceControlRepositoryService.ts:447-452` — literal `git clone --progress` for every project clone.
2. `apps/server/src/orchestration-v2/ThreadLaunchService.ts:903` — `git.createWorktree` directly (thread worktrees never consult the registry/kind).
3. `apps/server/src/workspace/TaskFolders.ts:1128,1312,1559,1566` — multi-repo task folders via `GitVcsDriver.createWorktree`.
4. `apps/server/src/git/GitWorkflowService.ts:294-430` — the entire RPC git facade: registry used only as a boolean gate, then raw `git.execute` (`rev-parse --verify`, `for-each-ref`, `symbolic-ref`) and `GitManager` delegation; `repositoryRoot` filters `handle?.kind === "git"`.
5. `apps/server/src/git/GitManager.ts` (4849 lines) — status/commit/push/pull/PR/stacked-action engine; `runStackedAction` `:4582`.
6. `apps/server/src/vcs/GitVcsDriver.ts:765-2998` + `GitVcsDriverCore.ts` (8.4k lines) — status broadcaster data, review diffs, checkpoints (all via `GitVcsDriver` service, not the registry).
7. `apps/server/src/vcs/VcsDriverRegistry.ts:121-141` — `.git`-existence disk probes for cache invalidation; `detectResolvedKind` hard-codes git for `"auto"` (`:107`).
8. `apps/server/src/peer/handoff/HandoffGit.ts:146,283-347` — handoff snapshot via git refs + `git fetch`/`push` of `refs/t3code/handoff/...`.
9. `apps/server/src/storageCleanup.ts:2152,2200` — direct `refs/t3/...` ref deletion prefixes.
10. `apps/server/src/workspace/KnownWorkspaces.ts:57`, `WorkspaceFolders.ts:417`, `restoreMissingWorktree.ts:199` — GitVcsDriver imports for worktree bookkeeping.
11. `apps/server/src/sourceControl/SourceControlProviderRegistry.ts:264,305` — resolves the repo via registry then parses **git remote URLs**; all 8 host providers assume git remotes (`origin`, `refs/remotes`).

### (d) What happens today when a project is kind "jj"

- `.t3code/vcs.json` `vcs.kind: "jj"`: every registry-honoring RPC/service (`git.*`, `vcs.*`, review, checkpoints) fails with `VcsUnsupportedOperationError` → `GitManagerError` ("Failed to resolve the VCS driver for this Git workflow.") or surfaces the registry detail "No jj VCS driver is registered."; `vcs.init` with `kind:"jj"` also fails at `registry.get`. Meanwhile thread launch, worktree creation, and cloning ignore the kind and run git anyway (`ThreadLaunchService.ts:903`, `TaskFolders.ts:1128`, `SourceControlRepositoryService.ts:447`) — so the project half-works through git while its status/checkpoint/review surfaces error out. `ReviewService.getBranchCommits/getDiffFileContents` would throw `VcsUnsupportedOperationError` with `detail: "Review commit lists require a Git repository."` / `"Unchanged diff expansion currently requires a Git repository."` (`ReviewService.ts:103-110,136-143`) whenever a jj handle existed.
- No `vcs.json`, native jj repo (no `.git`): git detection returns null → `nonRepositoryStatus` everywhere (project looks like a plain folder), checkpoints `missing`, launch fails in `git.createWorktree`.
- No `vcs.json`, **colocated** jj repo: full git path silently drives the repo — checkpoints stage/commit the shared working copy with private object stores while jj concurrently rewrites `@`; no code path is jj-aware (speculation on concrete clobber mode: t3's scratch-index commits and jj's auto-snapshots both commit the same worktree; t3's `update-ref` refs are invisible to jj and jj's rewritten `@` is invisible to t3's HEAD-move logic, so the two histories diverge silently).

### Practical path (opinion, labeled)

Smallest credible jj integration: implement the 8-member interface for colocated jj repos (git refs still exist, so checkpoint refs/handoff/cleanup keep working via the git side), register it in `drivers` map + make `detectResolvedKind` probe jj when git finds no repo, and route `ThreadLaunchService`/`TaskFolders`/`SourceControlRepositoryService` through the registry for kind dispatch. Native (non-colocated) jj requires re-homing the ref-namespace bypass sites (HandoffGit, storageCleanup, merge-base config) before checkpoints/review can work.
