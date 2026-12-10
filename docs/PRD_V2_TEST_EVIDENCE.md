# Test evidence and real phone checklist

Historical environment snapshot: November 3, 2026. Environment: managed Windows workstation with the production Supabase project linked through the Supabase CLI, plus live browser/phone testing. Local PGlite evidence remains separate from live evidence. The earlier batch-by-batch sections below preserve what was known at that time; use the current snapshot for present-day test counts and remaining gaps.

## Mobile layout coverage (December 10, 2026)

App change [`45dea2e`](https://github.com/pskelton0330/SnapQuest/commit/45dea2e4dd416bfda688b7f04323bdcbcdab7a10) and [PR 13](https://github.com/pskelton0330/SnapQuest/pull/13) address the reported iPhone 16 Pro clipping. The Safari project uses that device profile, including its smaller visible viewport with browser controls. The added checks cover home/sign-in, My Hunts, draft editing, the Hunt Library and preview, lobby, account settings, organizer review/results, all four player phases, expanded chat, and system-admin lists/confirmation.

Local verification passed 93 unit/PGlite tests and 32 focused browser cases across desktop/mobile Chromium and WebKit. Lint passed with four existing warnings outside the changes. The complete browser suite contains 368 cases and remains a release gate; the PR records the corresponding workflow results. Checks exercise 320px and 402px portrait layouts, 874px landscape layouts, long unbroken names, form text sizes that avoid iOS focus zoom, and a simulated 34px home-indicator inset. The editor Save action must remain above the fixed navigation and accept a real pointer hit test. The earlier 200% text check also exposed and now covers expanded chat overflow.

The inset and browser profile are emulation. Physical Safari focus zoom, the software keyboard, device text-size preferences, and the reported handset still need a user check. Verify the served revision with the [live build manifest](https://pskelton0330.github.io/SnapQuest/build-info.json) and use a cache-busting URL when checking the release.

## Automated evidence snapshot (November 7, 2026)

- Current app-code/test checkout is `82a525c9240a05ab3770b2fcf66ad40295e2985a`. Local verification passed 84/84 unit/PGlite tests, 248/248 browser cases across desktop/mobile Chromium and desktop/iPhone-sized WebKit, lint, and production build (131.9 KiB gzip against the 150 KiB budget). [Pages workflow `42383673082`](https://github.com/pskelton0330/SnapQuest/actions/runs/42383673082) and [isolated Supabase workflow `42383673083`](https://github.com/pskelton0330/SnapQuest/actions/runs/42383673083) passed; the live [build manifest](https://pskelton0330.github.io/SnapQuest/build-info.json) matched this commit. The WebKit suite uses a clipboard test shim because Playwright cannot grant WebKit's clipboard permission; this is not native iOS clipboard/share-sheet, camera, or VoiceOver testing. The isolated Supabase verifier seeds synthetic 366-day and 364-day audit rows and confirms both remain. Physical iOS testing is waived by the owner; WebKit automation is not native-device acceptance.
- Supabase production migrations 202610280001 through 202611060024, plus targeted 202611070026 through 202611070028, are applied and recorded. Read-only inspection confirmed migration 028's seven expected tables were already in `supabase_realtime`; only its migration-history record was reconciled. Migration 202611070025 is a no-op. Migration 202611070029 removes any earlier pruning behavior. Ephemeral CI now verifies both 364-day and 366-day audit events remain. No hosted Supabase branch is used during development.
- Read-only production authorization checks on November 7 found no public table with RLS disabled and no anonymous EXECUTE on public security-definer functions outside `list_hunt_templates(boolean)` and `preview_invitation(text)`. For functions created by `postgres` in `public`, the default ACL grants neither anon nor PUBLIC EXECUTE. This verifies catalog grants only; production role-specific row visibility and Storage HTTP acceptance remain unverified. The previously recorded live PostgREST probe denied anon `get_hunt_invites` and allowed the two intended public RPCs.
- A fresh read-only Supabase CLI inventory found the connected account has one project (production) and no hosted preview branches. The successful GitHub Supabase workflow uses an ephemeral local stack; it does not prove production role-specific row visibility or production Storage HTTP behavior. A hosted branch remains an owner-approved cost decision; do not create one or run destructive authorization tests against production without approval.
- Read-only production ACL checks found 43 app `SECURITY DEFINER` RPCs executable by anon before migration 027. After migration 027, only `list_hunt_templates(boolean)` and `preview_invitation(text)` remain executable by anon; the PostgreSQL default function ACL also no longer grants anon.
- Live PostgREST checks after migration 027: anon `get_hunt_invites` request was denied with HTTP 401 / SQLSTATE 42501; the public `list_hunt_templates(false)` and `preview_invitation` invalid-token requests both returned HTTP 200. Requests used the deployed public client key and did not mutate production data.
- A read-only aggregate of the production audit log for the past 30 days returned one `game_start_now / success` event (latest November 3) and no other event types/outcomes. The query returned only counts and timestamps, not event details or participant data. This confirms the table is receiving at least some server events; it does not demonstrate operation-stage troubleshooting traces.
- Read-only production checks confirm the four-argument stable-cursor get_hunt_messages RPC is installed and the legacy three-argument overload has been removed. The function is authenticated-only; live anon PostgREST requests resolve to permission denial (HTTP 401 / SQLSTATE 42501), confirming the schema cache sees it. PGlite and desktop/mobile browser tests cover the stable cursor path (205 same-timestamp messages, without gaps or duplicates) and fallback behavior for stale deployments. Winner-card browser tests inspect downloaded PNG output for team-selfie rendering, no-selfie/unavailable-selfie color fallback, and long-name support. Live authenticated multi-session paging and reconnect behavior remain unverified.
- The suite also verifies participant and organizer photo preview retry after signing/image-load failure. These checks use mocked browser service responses and local PGlite; they do not prove live Storage HTTP policies, multi-connection PostgreSQL races, physical-device behavior, screen-reader usability, or real email delivery.

## Production migration update (November 19, 2026)

- The active production project is `ykfkwczcomkhxaraqpuq`. The live migration ledger was queried through the Supabase connector and confirmed directly against `supabase_migrations.schema_migrations`. It contains one record for each latest migration: `202611090030_auto_approve_hunt_photos`, `202611090031_saved_winner_celebrations`, `20261119185427_restore_photo_review`, and `20261119185440_self_serve_organizer_accounts`. The earlier transient duplicate display for migration 031 was not present in the final ledger.
- All four migrations are applied. Supabase generated the 032 and 033 remote versions at apply time; the repository filenames now use those exact versions. Migration 032's production data correction matched zero rows, so it changed no existing submissions.
- Production checks found `public.winner_celebration_cards` with RLS enabled and three table policies. The private `winner-cards` Storage bucket allows PNGs up to 2 MiB and contains zero objects. Storage policies exist for reading, inserting, updating, and deleting winner-card objects. `submissions.approval_status` defaults to `pending`.
- `can_manage_winner_card`, `ensure_my_organizer_profile`, and `submit_hunt_photo` are security-definer functions granted to `authenticated`, not `anon`. The new organizer-profile function is available only to signed-in, non-anonymous users. Supabase's health advisor reported no lints. Security/performance advisors still report broader findings for separate review, including invitation-table policy configuration, the approved public RPC allowlist, authenticated security-definer RPCs, and unindexed foreign keys; these were not part of this migration operation.
- The deployed UI remains at https://pskelton0330.github.io/SnapQuest/ with verified revision `18beded62c73cea3987aaee8b3697118a3b24fe9`. This migration update does not change the historical automated test counts above.

## Live production smoke evidence

The production migration set `202610280001` through `202611030011` was applied to project `ykfkwczcomkhxaraqpuq` and verified in the remote migration history. A controlled hunt was then completed through the public app:

- `start_game_now(uuid)` was recorded as a successful backend audit event.
- The hunt reached `completed` with an `ended_at` timestamp.
- Five challenge items existed; two photo submissions were recorded and both were approved.
- Final scores were stored server-side: Team Red ranked first with 2 points and Team Blue ranked second with 0 points.
- The PostgREST schema cache was refreshed after migration deployment.
- Reschedules, added time, early ending, and transition into review now write privacy-safe server-side audit events; their live function definitions were verified after deployment.

This confirms the core live path—organizer setup, immediate start, participant capture, organizer review, and server-calculated final scoring—for this controlled scenario. It does not replace the adversarial, reconnect, multi-device, media-retention, or montage acceptance scenarios below.

The current reliability batch adds client-side persisted cleanup retries for replaced photos and submission reconciliation after an uncertain RPC response. Automated coverage now totals 52 passing tests; this behavior still requires physical-device interruption and multi-device acceptance testing.

The team identity batch adds a unique pre-start team-name update, one private current team selfie, authorized replacement, and top-of-screen time/all-team accepted-photo progress bars. Automated coverage now totals 53 passing tests; the new migration and UI still require physical-device synchronization testing.

## Automated evidence for session batch

- npm.cmd test: 47 tests passed (39 retained plus seven session-helper tests and one membership/ownership database regression).
- TypeScript stage of npm.cmd run build passed. npm.cmd run lint passed without warnings.
- Production build attempted: Vite/esbuild failed with spawn EPERM. No successful bundle is claimed.
- New helper tests cover existing guest/permanent identities, restore-before-create ordering, no guest creation during passive rejoin, no anonymous fallback on restoration errors, only known name-required responses opening registration, uncertain-response retry with same identity, and invalid names causing no writes.
- New PGlite regression: permanent owner joins, rescans the other team QR without reassignment/duplication, resumes after invitation rotation and early closeout, retrieves current review context. A second organizer may join as a player but cannot start the owner's game. These sequential database tests do not prove multi-connection concurrency or real JWT behavior.
- App hydration UI and foreground listeners type-check but have not had automated DOM/real-phone verification. Component lifecycle is not covered by helper tests alone.

## Browser and remote checks

No browser or physical-device checks performed for this batch. Existing browser tests from November 1 are historical, not verification of these changed session paths. PGlite runs are local database tests, not a live Supabase integration run. Actual email delivery, anonymous provider settings, Storage HTTP, token refresh and Realtime behavior remain unverified.

## Priority manual protocol

Use an approved isolated backend and controlled permanent owner A, organizer B, and guest phone sessions. Record device, OS/browser versions, origin, test environment, game ID, time, expected/actual outcomes and evidence. Never log invitation tokens or credentials. Do not use broad cleanup against production data.

1. A opens a team invitation while already authenticated; verify Auth user ID stays unchanged. Reopen invitation after refresh. Do not describe full Play/Manage UI as implemented yet.
2. Guest joins once, scans another team QR, locks for longer than a normal refresh interval, switches apps, refreshes and reopens the same browser. Verify one participant row, same ID/team and current server phase.
3. Interrupt connectivity during restoration and return online. Verify retry UI and no new anonymous user. Check accepted photo remains correct after refresh.
4. Repeat after deadline, invitation rotation and finalization; existing members resume permitted views while unrelated new joins fail. Verify B cannot manage A's game.
5. Clear test browser site data or use a different origin/device. Verify honest lost-credential guidance; never recover by name alone.

## Full PRD acceptance register

All physical-device/end-to-end scenarios below remain NOT RUN. Partial local evidence is recorded above and in PRD_V2_CHECKLIST.md; it is not a substitute for these acceptance runs.

| Test | Scenario | Expected outcome | Current device result |
| --- | --- | --- | --- |
| AT-01 | Signed-out visitor browses and attempts to host | Public templates accessible; account required to create/start game. | NOT RUN |
| AT-02 | Two organizer accounts access each other's game IDs | Private data/actions denied across ownership boundaries. | NOT RUN |
| AT-03 | Team-specific QR registration | Correct game/team; name required once; no email/password needed. | NOT RUN |
| AT-04 | Concurrent shared-QR joins and repeated submissions | Persisted balanced assignment; one participant per identity/game. | NOT RUN |
| AT-05 | Rescan another team's QR after joining | No silent reassignment or duplicate participant. | NOT RUN |
| AT-06 | Owner taps Join this team and switches Play/Manage | Same permanent identity/team retained; management still available. | NOT RUN |
| AT-07 | Another organizer joins only as a participant | No management access to the host's game. | NOT RUN |
| AT-08 | Lock/unlock, app switch, refresh, and reopen same browser | Return to correct game/team without name reentry or new identity. | NOT RUN |
| AT-09 | Resume after deadline or after finalization | Authoritative phase restored; no expired upload controls. | NOT RUN |
| AT-10 | Temporary connection loss / expired access token refresh | Reconnect without treating transient failure as a new registration. | NOT RUN |
| AT-11 | Cleared storage or different browser | Honest recovery path; no identity claim based only on a name. | NOT RUN |
| AT-12 | Selfie submitted/replaced or missing | One team image; private; no points/progress; documented missing-image behavior. | NOT RUN |
| AT-13 | Scheduled start, Start Now, reschedule, Add Time, End Early | Server-consistent transitions; duplicate start does not reset clock. | NOT RUN |
| AT-14 | Device clock is deliberately wrong | Server rules unchanged; displayed time reconciles. | NOT RUN |
| AT-15 | iPhone/Android capture with representative images | Correct orientation/fit; supported formats; clear unsupported-file errors. | NOT RUN |
| AT-16 | Upload succeeds but response is interrupted | Reconcile acceptance without duplicate submission or false failure. | NOT RUN |
| AT-17 | Replacement fails or two teammates race | Prior accepted image protected; one final active image and cleanup path. | NOT RUN |
| AT-18 | Upload finishes after deadline or early end | Consistent rejection; no client-timestamp exception. | NOT RUN |
| AT-19 | Multiple teams submit and one replaces a photo | All progress bars update; replacement does not increase count. | NOT RUN |
| AT-20 | Rival participant probes submission/progress endpoints | Counts permitted; rival photos/answers/paths denied during play. | NOT RUN |
| AT-21 | Quick-review game with valid, missing, and rejected entries | Non-rejected accepted entries earn configured points on explicit finalization. | NOT RUN |
| AT-22 | Legacy manual-review game retains pending entries | Legacy finalization behavior preserved; no retroactive rule change. | NOT RUN |
| AT-23 | Equal final totals | Shared ranks; no forced speed tiebreak. | NOT RUN |
| AT-24 | Optional voting: zero votes, self-vote, duplicate, rejected photo | Correct eligibility; no zero-vote award; one effective team vote. | NOT RUN |
| AT-25 | Repeated finalize / network retry | Same results; one completed-play count and one logical montage job. | NOT RUN |
| AT-26 | Timer expires but organizer has not finalized | No montage generation yet. | NOT RUN |
| AT-27 | Finalize while renderer unavailable | Results visible; job failure/pending explicit and safely recoverable. | NOT RUN |
| AT-28 | Render valid game with absent selfie and tied winners | Branded real video, correct placeholders, eligible photos, correct standings. | NOT RUN |
| AT-29 | Unapproved/disabled music selected | Excluded from export; approved tracks retain required attribution. | NOT RUN |
| AT-30 | Guest closes browser and returns after completion | Read-only results and ready reel available during authorized window. | NOT RUN |
| AT-31 | Share supported/unsupported; user cancels sharing | User-triggered share or download fallback; cancellation is not upload failure. | NOT RUN |
| AT-32 | Organizer deletes media during queued/running render | Job cannot resurrect assets; cleanup verified; results/count preserved. | NOT RUN |
| AT-33 | Expiry boundary and failing deletion retry | Honest expiry UI, server restriction, actual object cleanup when configured. | NOT RUN |
| AT-34 | Unset retention policy in development | No invented dates, timed deletion, or unlimited-retention promises. | NOT RUN |
| AT-35 | Edit public template / customize personal copy | Original and game snapshots protected; no unintended publication. | NOT RUN |
| AT-36 | TV review, long names, many teams, keyboard/reduced motion | Readable comparison, navigable controls, no clipping or forced animation. | NOT RUN |

## Before requesting shared migration approval

A read-only migration-history audit on November 7 confirms production through migration 022. Migrations 023 and 024 contain non-destructive input hardening and stable chat pagination; migration 025 is a no-op; migration 029 removes earlier pruning behavior. The November 7 history check found no production application of migrations 023–025 at that time; development verification runs only in ephemeral CI. Physical iOS testing is waived by the owner.
