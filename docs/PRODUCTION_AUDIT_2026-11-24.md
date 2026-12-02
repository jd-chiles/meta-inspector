# Production Audit — 2026-11-24

Status: **partial** (42 deduplicated known issues; 6 verification gates unexecuted plus scoping decisions open).
Tree: HEAD `a6db79d` (2026-11-18, APP_VERSION 41), clean worktree, node `v22.23.2`.
Method: five parallel inspected-body audit scopes (SDD/docs scope, evidence identity,
AI observation, secrets/data boundaries, verification/build/CI) plus a completeness
critic, one executed gap closure (`npm run lint`), and a deduplicating synthesis.
Every issue below cites an implementation, test, doc, or config body opened with
`read_file` by the auditing agent; search output was used only to locate candidates.
This document is an audit record, not an SDD approval, task acceptance, or native
state transition.

Counts: **4 blocker, 7 high, 19 medium, 12 low = 42 issues**, plus 9 unresolved /
not-verified items. Severity reflects production impact (data loss, wrong verdict,
mislabeled export, unbounded resource use, unverifiable release claim).

## Blockers (4)

### AUDIT-001 [blocker] [evidence-identity] Stale-snapshot clobber across sibling rooms
Location: `src/features/walkthrough/move-in-ready/shell.tsx:1422` (snapshot),
`1438/1453-1455` (awaits: sha256/store re-reads), `1468-1477` (persist of
`invalidateRoomEvidence(current, ...)`); same pattern in
`src/features/walkthrough/move-in-ready-flow.impl.tsx:1437` to `1483-1492`.
Repro: film room B so batch analysis starts (design goal "filming overlaps
analysis"), then film room A; while A's `handleClipChange` awaits hashing, B's
analysis completes and persists new clip identity/proposals/queue via
`replaceRoomProposals`; A's persist then overwrites `recordRef` with a snapshot
lacking B's updates, losing B's identity, proposals, decisions, and queue entries.
Per-room generation plus session checks (`shell.tsx:1418/1421/1439/1452`) cover
same-room races only. Contrast `attachDetectorStill` (`impl.tsx:2327-2344`),
which re-reads `recordRef` after awaits and uses functional `updateRecord`.
Impact: silent cross-room data loss.

### AUDIT-002 [blocker] [evidence-identity] Session-delete resurrection (photo flow)
Location: `src/storage/db.ts` `deleteSession` (Memory `321-325`; IndexedDB
`544-557`) hard-deletes with no tombstone, so `mergePreservingDeletion`'s
tombstone branch (`194-197`) is unreachable after delete (`!existing` returns
incoming, `189-193`); `src/features/walkthrough/session.ts` `deleteSession`
(`1622-1641`) sets the in-memory tombstone (`1628`) but never drains or serializes
inflight persists, and `persistSkipDeleted` is a no-op (`1668-1672`).
Repro: `captureLocal`'s `await persist()` (`session.ts:741`) is inflight on slow
storage when `deleteSession` runs; the hard delete commits first, then the live
`saveSession` lands and re-creates a live row; the next init `loadSession`
returns found and the deleted session's photos/drafts reappear.
Tests cover only merge-against-tombstone (`tests/unit/storage/db.test.ts:159-173`)
and immediate post-delete missing (`270-282`), never hard-delete-then-late-save.

### AUDIT-003 [blocker] [evidence-identity] Inspection-delete resurrection (move-in-ready)
Location: `shell.tsx` persist is fire-and-forget `void store.put` (`474-484`);
`clearSession` (`3151-3172`) and `deleteInspection` (`3130-3148`) hard-delete via
`src/features/walkthrough/inspection-store.ts` `delete` (`340-369`, no tombstone)
while `recordRef` still points at the old record during the awaits (`recordRef`
switches to fresh only at `3161`).
Repro (active session): confirm `clearSession`; while `await removeSession/delete`
pend, any `updateRecord` path (voice check, decision save, signoff) persists an
old-session snapshot whose put commits after the delete, re-creating the row so
the inspection list shows the "deleted" inspection again.
Analysis/clip completions are generation-guarded, but `updateRecord`/`persist`
carry no generation or tombstone check.
Same shape in `move-in-ready-flow.impl.tsx` persist `489-499` plus
`deleteInspection` `3143-3162` plus `clearSession` `3164-3185`; `shell.tsx` is the
live default export (`move-in-ready-flow.tsx:2-3`). See also AUDIT-030 (dual
implementation ownership).

### AUDIT-004 [blocker] [ai-observation] One-tap confirm turns an AI suggestion into a verdict
Location: `src/features/walkthrough/decision-draft.ts:136-177` `buildConfirmDraft`
copies `proposal.modelSuggestion` into choice, observation into rationale,
`deficiencySuggestion` into issue/correction/dates, forces
`planSuggestionReviewed=true`, and marks both fire-safety clauses;
`move-in-ready-flow.impl.tsx:2614-2668` `confirmProposalDraft` saves it without
the detail form, and `2431-2443` synthesizes `inPersonCheckAcknowledgment` with
`completedAt=decidedAt`.
This contradicts `src/domain/move-in-ready.ts:1-10` ("deliberately no path from a
proposal to an EvaluatorDecision") and inverts the photo-flow rule at
`src/domain/evidence.ts:1064-1082` where accept leaves `manualChecks` untouched;
the resulting A/D decisions feed `deriveFinalInspectionResult` approved/not-approved
(`move-in-ready.ts:1555-1559`).
Repro: LAHSA funding plus evaluator name plus unreviewed element plus current A
proposal, tap "Confirm AI draft" (`move-in-ready/notes.tsx:415-418`) -> persisted
A decision with rationale equal to the AI observation and an auto-created
acknowledgment; `tests/unit/walkthrough/decision-draft.test.ts:48-63` asserts this
copy, including an Approved confirm with blank observation and empty rationale.

## High (7)

### AUDIT-005 [high] [ai-observation] AI plan/rationale exported as evaluator content, no provenance
Location: `planSuggestionReviewed` exists only on the ephemeral `DecisionDraft`
(`decision-draft.ts:19-31`) and is auto-set true by confirm (`:170`), while
`EvaluatorDecision` D (`move-in-ready.ts:352-370`) carries `deficiency` with no
review/provenance field; `src/export/move-in-ready-pdf.ts:313-322`,
`src/export/lahsa-1083.ts`, and `src/export/case-note.ts` render that
deficiency/rationale as evaluator content.
The photo flow instead preserves `originalObservation` separately
(`src/export/summary.ts:128-135,368-381`).
Repro: D proposal with `deficiencySuggestion` -> one-tap confirm ->
`buildHmisReadyJson`/`buildCaseNoteText` -> `deficiency.issueDescription`/
correction and rationale equal the AI suggestion verbatim with no marker.

### AUDIT-006 [high] [ai-observation] Video proposals have no unknowns at all
Location: `ModelElementProposal` (`move-in-ready.ts:283-300`) carries
observation/confidence/evidence/`deficiencySuggestion` with no unknowns field;
`MODEL_PROPOSAL_KEYS` (`:417-424`) is a closed set so unknowns cannot even be
supplied (`:806-808` rejects them), and `validateModelProposalSet` never requires
them. The review UI renders only observation plus confidence
(`notes.tsx:289-296`) with no unknowns section.
Contrast the photo flow: `draft.unclaims` unknowns array
(`evidence.ts:35-36,346-350`) always rendered (`review.tsx:478-491`).
Repro: `validateModelProposalSet` with proposals containing zero unknowns ->
`ok:true`; review the element -> no "photo/video cannot establish" content is
shown or exported.

### AUDIT-007 [high] [ai-observation] Move-in-ready exports omit fixture/live and demo notice
Location: `move-in-ready-pdf.ts` contains no `analysisMode`/fixture/live/demoNotice
(only `MOVE_IN_READY_EXPORT_NOTICE` at `:242-243,:333-334` and LOCAL DRAFT banners
at `:422,:875,:1003`); `case-note.ts:38,60-115` carries only the draft label with
no demo/illustrative qualifier and does not propagate `LAHSA_1083_MAPPING_NOTICE`
(`lahsa-1083.ts:93-94`).
The UI badge says "Sample only" (`move-in-ready-flow.impl.tsx:3214-3215`) and the
staged-mock notice renders only on the capture step (`:3219-3223`), never the
verbatim `DEMO_NOTICE` required on "every demo surface"
(`src/domain/catalog.ts:20-22`), referenced only by the photo flow
(`summary.ts:164,558,819`). Contrast `summary.ts:617-620`, which stamps
fixture/live mode into every export header.
Repro: build any move-in-ready PDF/JSON/case-note from a fixture-mode inspection
and search the bytes for fixture/live/demo-notice text -> absent.

### AUDIT-008 [high] [ai-observation] Polish route can drop the draft label / flip facts
Location: `src/server/exports/polish-case-note.ts:85-131` validates only
non-empty/length; `POLISH_INSTRUCTIONS` (`:29-37`) asks the model to keep every
line but the output is never verified, and
`tests/unit/server/polish-case-note.test.ts:65-82` accepts "Polished note text."
(no `CASE_NOTE_DRAFT_LABEL`, no determination) as `polished:true`.
The caller likewise checks only non-empty
(`move-in-ready-flow.impl.tsx:181-204`) and downloads the polished string as the
file (`:2927-2934`); the draft label appears only in the toast notice
(`:2960-2963`), not the file.
Repro: `TEXT_POLISH_ENABLED=1`, provider returns text without the draft label or
with a flipped determination -> HTTP 200 `{polished:true}` and the downloaded
case-note `.txt` ships without required draft labeling.
Shares `polishWithMeta` with AUDIT-014; fix and re-test together.

### AUDIT-009 [high] [scope] Funding-route contradiction (REQ-001/REQ-015)
Location: `00-request.md:17`, REQ-001, REQ-015 require HUD-funded units to route
to the HQS block, but `docs/PRODUCT_BRIEF.md:19` and `docs/DECISIONS.md` #2
require Housing Authority/voucher selections to take the HQS branch while
HUD-funded CoC/ESG stays eligible for Form 1083.
Code implements the SDD variant only (`FundingType` lahsa|hud|unknown; hud to
hqs-branch-required; coc/esg to lahsa in `src/domain/move-in-ready.ts:233,1459-1490`);
no housing-authority/voucher funding values exist, so the brief/decisions scope is
unimplemented and HUD-funded CoC/ESG units are misrouted.

### AUDIT-010 [high] [scope] REQ-010 vs public deployment reality (REQ-010)
Location: REQ-010 requires "No public unauthenticated deployment", but the roadmap
states dev and production are public by explicit owner direction
(`docs/PRODUCTION_MVP_ROADMAP.md:5`) and the mvp32 release entry records passcodes
REMOVED with the apps "public, no auth, spend-exposed" (`06-release.md:22-24`).
The roadmap notes this needs a native scope decision, which is still open.

### AUDIT-011 [high] [server-bounds] Unbounded inbound JSON in voice speak handler
Location: `src/server/voice/handlers.ts:162` `handleSpeakRequest` parses
`await request.json()` with no content-length or byte bound before enforcing
`MAX_SPEAK_TEXT_LENGTH` (500 chars); every sibling JSON handler enforces an
application-level bound (guide 4KB `src/server/guide.ts:118-148`, prescreen 4KB
`src/server/prescreen/pipeline.ts:233-243`, polish 24KB
`src/server/exports/polish-case-note.ts:144-173`, jobs 16KB
`src/server/jobs/http.ts:119-153`).
Repro: POST `/api/voice/speak` with a 10MB JSON body — the full body is buffered
and parsed before the text-length check rejects it.

## Medium (19)

### AUDIT-012 [medium] [server-bounds] Unbounded Fish ASR provider JSON
Location: `src/server/voice/fish.ts:218` `transcribeAudio` does unbounded
`await response.json()` on the Fish ASR provider body; the TTS path in the same
file caps provider bytes (`MAX_TTS_RESPONSE_BYTES` via `readCappedBytes`,
`fish.ts:93-119`) and the Meta adapter caps provider JSON at 64KB with streaming
early-cancel (`readBoundedJson`, `src/server/meta/adapter.ts:383-411`).
Repro: Fish ASR returns an errant multi-MB JSON body — it is fully buffered into
memory before the `text` field is extracted.

### AUDIT-013 [medium] [server-bounds] Unbounded Meta ASR provider JSON
Location: `src/server/voice/muse-transcribe.ts:307` `transcribeWithMuse` does
unbounded `await response.json()` on the Meta ASR provider body with no byte cap,
unlike the Meta chat adapter's 64KB bounded read
(`src/server/meta/adapter.ts:383-411`) and the video pipeline's 64KB
`boundedJson` (`src/server/video/meta-sam.ts:1039-1079`).
Repro: Meta `/asr/transcribe` returns an oversized JSON body — fully buffered
before `transcript` extraction.

### AUDIT-014 [medium] [server-bounds] Unbounded Meta chat JSON in polish
Location: `src/server/exports/polish-case-note.ts:120` `polishWithMeta` does
unbounded `await response.json()` on the Meta chat provider body; only the
extracted text is length-checked afterward (`MAX_POLISHED_CHARS`, line 122), so
the enclosing provider JSON envelope has no cap, unlike the Meta adapter's 64KB
bounded read (`src/server/meta/adapter.ts:383-411`).
Repro: provider returns a huge choices payload with small text — the whole body
is buffered before extraction. Shares the function with AUDIT-008; fix together.

### AUDIT-015 [medium] [server-bounds] Leads webhook forward awaits hung fetch
Location: `src/app/api/leads/route.ts:116-120` does `await fetch(webhook, ...)`
with no `AbortSignal`/timeout and no response handling, despite the
"fire-and-forget" comment (line 112); a hung webhook endpoint delays the 200.
Repro: set server `LEADS_WEBHOOK_URL` to a black-hole host and POST `/api/leads`
— the route awaits the hung fetch until platform timeout instead of returning
promptly from the file-backed source of truth.

### AUDIT-016 [medium] [verification] Stale live-runner mapping; legacy runner orphaned
Deduped owner for the Scope-A live-smoke finding plus the CI stale-pointer
finding. `04-verification.md:13` describes "one synthetic MP4 stage=segment,
token-only map" with a `tests/live/smoke.mjs` self-test, but `package.json:18`
sets `test:live` to `tests/live/cloud-job-smoke.mjs`, an R2 signed-URL cloud-job
path the plan never describes. `04-verification.md:13`, `docs/DEMO.md:26`,
`docs/BUILD_PLAN.md:59`, and `docs/integration/ANALYZE_CONTRACT.md:149` all name
`node tests/live/smoke.mjs --self-test`, while legacy `smoke.mjs` (28-check
self-test, observed passing) is executed by no configured check.
The configured live check and the verification plan test different contracts.
Reconcile together with AUDIT-017.

### AUDIT-017 [medium] [verification] Closeout runbook contradicts wired test:live
Location: `docs/PRODUCTION_MVP_CLOSEOUT_2026-11-04.md:71` instructs
`SMOKE_VIDEO=/tmp/phone-like.mp4 npm run test:live`, but
`tests/live/cloud-job-smoke.mjs:151-155` (the `package.json` `test:live` entry)
exits BLOCKED whenever `SMOKE_VIDEO` is set, so following the doc guarantees a
blocked run.

### AUDIT-018 [medium] [verification] Stale failed e2e artifact; no current-tree evidence
Location: `test-results/.last-run.json` reports status failed with a boot-splash
failure directory (Nov 4), while HEAD is `a6db79d` (Nov 18, APP_VERSION 41) with
a clean worktree — the leftover artifact reads as a failure and no executed
build/e2e evidence covers the current tree.

### AUDIT-019 [medium] [verification] Real-FFmpeg unit coverage never runs in CI
Location: `tests/unit/server/video/source-stills.test.ts:92,113,131` gate 3 tests
on `VIDEO_FFMPEG_INTEGRATION_PATH` via `it.skipIf`, and `.github/workflows/ci.yml`
sets no such variable (consistent with the recurring "3 skipped" reports, but the
real decode/timestamp/timeout paths stay unverified).

### AUDIT-020 [medium] [verification] Two e2e specs can silently skip core flows
Location: `tests/e2e/room-prompt-completion.spec.ts:42,100` `test.skip` when the
browser cannot decode H264, bypassing the clip persistence/replacement
assertions; mitigated by `playwright.config.ts` channel "chromium" plus a
full-bundle CI install (verified via install `--dry-run` listing chromium-1248
and headless shell), but degraded environments pass silently instead of failing.

### AUDIT-021 [medium] [claims] Shipped UI copy asserts uncorroborated live deployment
Location: `src/app/landing.tsx:231,249` states sample-mode services are "(already
live on walkthroughkit.com)", while in-repo records show the apex had no A record
and release Not ready (`PRODUCTION_MVP_CLOSEOUT_2026-11-04.md:11,81`), with no
executed check corroborating live mode there.

### AUDIT-022 [medium] [claims] Historical live re-proof has no executed artifact
Location: `docs/REVIEW_AND_CI.md:46-49` (Nov 2) claims kitchen+bathroom
segment+map 200/200 with owner-confirmed spend, but
`.sdd/evidence/habitability-walkthrough-mvp.jsonl` records 10 live-smoke failed /
0 passed with last entries Oct 28-29, so the claim cannot be re-verified from any
repo artifact (the later Nov 4 freeze correctly claims no live result).

### AUDIT-023 [medium] [scope] Intra-SDD entry-point contradiction (REQ-009/REQ-014, TASK-103/107)
Location: TASK-103 and TASK-107 acceptance in `tasks.json` require "the app opens
on Capture", while REQ-009/REQ-014 and `02-design.md` require opening on the
Inspection Home dashboard. Both statements are presented as acceptance truth.

### AUDIT-024 [medium] [scope] Public landing beyond request, no covering REQ (TASK-103/107)
Location: `src/app/page.tsx:1-24` is a marketing landing page ("WalkthroughKit —
Check any LA building before you visit" with pre-screen copy) and the walkthrough
moved to `/app` (`src/app/app/page.tsx:1-13`).
This contradicts the `02-design.md` component table (`page.tsx` = Move-in Ready
shell) and TASK-103/107 acceptance, and the landing/pre-screen marketing surface
has no covering REQ.

### AUDIT-025 [medium] [scope] Design-only behavior with no requirement (REQ-005/008/014/015)
Location: `02-design.md:86-91` adds a participant co-signature export gate,
conditional strobe/visual-alarms checks, a reinspection queue, GPS attestation,
and a bilingual tour, altering REQ-005/008/014/015 behavior, but
`01-requirements.md` contains no participant sign-off, GPS, reinspection, or
Spanish-tour requirement. Design-only scope with no REQ or verification-row update.

### AUDIT-026 [medium] [verification] Missing verification-plan coverage for shipped features
Location: `04-verification.md` REQ rows cover only REQ-001..015 with no rows for
batch auto-analysis, voice tour/ASR/TTS, address pre-screen, LAHSA JSON,
case-note plus AI polish, bilingual fix list, participant/dual sign-off,
reinspection queue, GPS attestation, or Langfuse tracing/eval dataset — all
implemented per code and `02-design.md:82-94`.

### AUDIT-027 [medium] [verification] TASK-110 incomplete — gate unevaluated
Location: the gate record status is open with the authored single-clip gate
"unchanged and unevaluated" (`docs/evaluation/video-clip-gate.md:3-19`); the
scored two-room variance explicitly does not edit the authored gate or satisfy
TASK-110 (`video-clip-gate.md:21-25`; `03-plan.md:29`; `tasks.json` TASK-110
acceptance).

### AUDIT-028 [medium] [verification] TASK-109 evidence is stale
Location: `design-qa.md:3-15` states its measurements, screenshots, and check
counts describe older builds, not the current tree, with build plus full e2e
pending on the frozen content. The QA record does not cover the current
implementation. TASK-109.

### AUDIT-029 [medium] [verification] TASK-111/112 incomplete — no independent review
Location: no independent spec/plan reviews are recorded; `06-release.md` records
only same-agent reviews with the independence limit disclosed and no native
evidence. The independent-review tasks remain unexecuted by an independent
reviewer. TASK-111/TASK-112.

### AUDIT-030 [medium] [evidence-identity] Dual move-in-ready implementations, ownership unresolved
Location: `shell.tsx` is the live default export
(`src/features/walkthrough/move-in-ready-flow.tsx:2-3`) with fire-and-forget
persist (`shell.tsx:474-484`), and the same delete-resurrection shape is asserted
in `move-in-ready-flow.impl.tsx`. Any fix must cover both files or remove the
dead one; audit-complete does not resolve the ownership.
Cross-ref AUDIT-003.

## Low (12)

### AUDIT-031 [low] [ci] CI builds twice; e2e never tests the build-step artifact
Location: `.github/workflows/ci.yml` runs `npm run build` ("Production build")
then `npm run test:e2e`, whose `package.json` script is
`npm run build && npx --no-install playwright test`.

### AUDIT-032 [low] [verification] Partially-evidenced clean claims
Location: "no NEXT_PUBLIC / no server imports via grep over src/" gives no
pattern or file inventory. Spot-check supports the narrow form (`NEXT_PUBLIC`
zero hits in `src/`; `@/server` and `../../server` import patterns zero hits in
`src/app` plus `src/features`) but log/export/escaping clean claims cite only
~2 files each. Downgrade to sampled or attach pattern plus file inventory.

### AUDIT-033 [low] [sdd] REQ-003 context-still cap is stale (REQ-003)
Location: REQ-003 and the `02-design.md` video pipeline (lines 38,46) say at most
30 one-fps source stills, but code enforces `MAX_MUSE_SAMPLE_STILLS=12` within
4 MB total (`src/server/video/meta-sam.ts:115-116`), matching `DECISIONS.md` #9
and the `02-design.md:84` sprint note. The requirement text was never updated.

### AUDIT-034 [low] [sdd] Batch concurrency mapping is stale
Location: `02-design.md:84` specifies max 2 rooms for
`MAX_CONCURRENT_BATCH_ROOMS`, but `src/features/walkthrough/batch-scheduler.ts:9-10`
sets it to 3 while its own comment still says "two admission slots";
`design-qa.md:6-7` and `06-release.md` confirm the cap-3 change. Design was not
updated.

### AUDIT-035 [low] [sdd] TASK-103 owns a nonexistent file (TASK-103)
Location: `tasks.json` TASK-103 `files[]` lists `src/app/flow.tsx`, but `src/app`
contains only page/landing/app/boot-splash/layout/globals/tokens/walkthrough
files and no `flow.tsx`. Stale TASK-to-file mapping.

### AUDIT-036 [low] [sdd] TASK-108 owns a nonexistent spec (TASK-108)
Location: `tasks.json` TASK-108 `files[]` and `03-plan.md` cite
`tests/e2e/mobile-capture-viewport.spec.ts`, which does not exist; replacement
coverage (e.g. `tests/e2e/desktop-capture-layout.spec.ts:1-12`) exists but is
owned by no active task. Stale mapping plus unowned test files.

### AUDIT-037 [low] [sdd] Stale TASK-106/108 test ownership
Location: `tests/unit/server/video/track.test.ts:1-12` (and
`meta-adapter.test.ts`) exist outside TASK-106's three enumerated test files, and
the e2e directory holds ~19 specs against TASK-108's two enumerated files. New
tests were added without updating TASK `files` lists. TASK-106/TASK-108.

### AUDIT-038 [low] [sdd] Sprint REQ IDs beyond 001-015 are unmapped
Location: code cites REQ-E1 (`src/export/lahsa-1083.ts:2`), REQ-E2
(`src/export/case-note.ts:2`), REQ-O1
(`src/server/observability/langfuse-trace.ts:2-4`), REQ-S2/S5
(`src/features/walkthrough/batch-scheduler.ts:2`), REQ-F1/F2/L3
(`src/export/lahsa-1083.ts:9-15`), and `02-design.md:82-94` specifies Sprints 0-5,
but `01-requirements.md` defines only REQ-001..015 and `.sdd/config.json` maps
only REQ-001..015. `06-release.md` itself flags the voice-agent tour, live
copilot v2, passcode gate, stills analysis stage, and thin-client cloud port as
needing an explicit SDD scope decision.

### AUDIT-039 [low] [sdd] Unowned routes beyond design and TASKs (TASK-106)
Location: `/api/prescreen` (`src/app/api/prescreen/route.ts:1-9`) and
`/api/video/track` (`src/app/api/video/track/route.ts:1-8`) exist with no entry
in the `02-design.md` component table and no owning active task; TASK-106
enumerates only the segment route. Voice/prescreen/guide/exports server dirs are
likewise outside every active TASK `files` list.

### AUDIT-040 [low] [sdd] Verification exceeds requirements for REQ-009 (REQ-009)
Location: the `04-verification.md` REQ-009 row demands guided-journey/voice
evidence (collapsed AI Guide banner, 40-clip voice inventory, review voice-confirm
mapping) that does not appear in the REQ-009 text
(`01-requirements.md:37-39`). Acceptance criteria were added without a matching
requirement update.

### AUDIT-041 [low] [sdd] Missing native SDD state/evidence (TASK-103..113)
Location: `.sdd/state/habitability-walkthrough-mvp.json` shows stage=draft last
updated 2026-10-30; every `03-plan.md` active checkbox is unchecked (lines 21-31);
the roadmap confirms TASK-103..113 unchecked
(`docs/PRODUCTION_MVP_ROADMAP.md:11`); the evidence ledger contains no
TASK-103..113 entries; and `06-release.md` entries uniformly disclaim task
acceptance and native evidence. Local check results exist but no native
task/state/evidence records do. Disclosed; no native record exists.

### AUDIT-042 [low] [sdd] Stale authorization wording
Location: `03-plan.md:43-45` ("owner has authorized Codex implementation"),
`04-verification.md:17` ("Codex owns configured shell checks"), and
`03-plan.md:28,37` ("Codex refreshes/executes") name Codex as the executing agent
after the 2026-10-31 delegation to Muse Code (`docs/MUSE_CODE_HANDOFF.md:1-9`;
`AGENTS.md`). SDD docs assign execution to an agent that is not running the sprint.

## Unresolved / not verified (9)

These are not "no issue found" — they are gates and decisions the audit could
not close from repo artifacts:

1. `npm run typecheck` not run (tsconfig inspected only).
2. `npm run test:unit` not run (vitest config and suite layout inspected only).
3. `npm run build` not run (Dockerfile/next.config inspected only).
4. `npm run test:e2e` not run (playwright config and 18 spec files inspected
   only; additionally no Playwright browsers are installed locally —
   `~/.cache/ms-playwright` absent).
5. `npm run test:live` not run: requires owner authorization plus real
   Meta/Postgres/R2/worker credentials; fixture results never prove it (runner
   bodies and `--self-test` inspected/executed only).
6. Hosted CI run 41470720205 and external deployment states (Azure/VPS/
   walkthroughkit.com health, provider-dashboard spend) not verifiable from repo
   artifacts.
7. Canonical live runner undecided (`smoke.mjs` 28-check orphan vs wired
   `cloud-job-smoke.mjs`) plus doc fixes (`04-verification.md:13`, `DEMO:26`,
   `BUILD_PLAN:59`, `ANALYZE_CONTRACT:149`, closeout `SMOKE_VIDEO:71`).
8. REQ-010 public-unauthenticated contradiction needs a native SDD scope
   decision; TASK-110 gate unevaluated; TASK-111/112 independent reviews plus
   native state/evidence missing.
9. No patched-tree re-verification exists for the 3 evidence-identity races,
   5 bound/webhook issues, or 5 AI-observation issues.

## Verified positives (do not reopen as issues)

- `npm run lint` executed on the current tree: exit 0, 0 errors, 2 warnings
  (`next/no-img-element` at `src/app/landing.tsx:167` and `:171`).
- `node scripts/verify-sdd.mjs` exit 0 (15 reqs, 11 tasks, 7 checks) and
  `node scripts/ci-app.mjs` exit 0 observed on the current tree.
- Both live-runner `--self-test` pass offline (cloud 2/2, legacy 28/28).
- Node 22 consistent (`package.json` engines 22.x, CI setup-node 22, Dockerfile
  `node:22-alpine` in all 4 stages, local v22.23.2, `@types/node` 22.10.2).
- CI never runs `test:live` and blanks provider keys for fixture e2e (correct
  live separation); server mode handling fails closed with `SETUP_REQUIRED` and
  no fixture fallback on live failure.
- Secrets/boundaries sampled clean (see AUDIT-032 for the inventory caveat): no
  `NEXT_PUBLIC` secrets, no server-module imports in client bundles, logs carry
  IDs/codes only, exports escape worker/model text including the JSON script
  block, `analyze.ts` rejects client fetch-URL/model/prompt fields,
  `media/validate.ts` enforces 8MiB + magic-byte + structure + 20MP, deletion
  copy uniformly states local deletion does not delete provider copies.
- Correctly-guarded identity paths (inspected, no issue filed): photo
  commit-draft identity gate plus envelope provenance, session-manager
  `stillCurrent` checks with race tests, video `analysisIsCurrent` including
  batch, inspection-record validation, batch attribution by producing room,
  server `CURRENT_CLIP_SQL` on mutating job persists plus lease claims and
  revision-checked `saveInspection` with `SESSION_DELETED` guard; replacement/
  reanalysis paths clear decisions and signoffs.

## Limits and omissions

- Findings are deduplicated across the five scopes and the critic; the
  live-smoke mapping appears once (AUDIT-016) with a cross-ref to AUDIT-017.
- The lint gap was closed by execution during the audit; typecheck, unit, build,
  e2e, and live gates were not executed and remain open (items 1-5 above).
- External claims (hosted CI, Azure/VPS/walkthroughkit.com, provider spend)
  cannot be verified from repo artifacts and are reported as unverified, not as
  passing.
- No fix was applied and no patched-tree re-verification exists; items 1-9 must
  be re-checked after any remediation.

