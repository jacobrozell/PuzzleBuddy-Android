# Telemetry (Android)

**Canonical spec (iOS + Android):** [`../PuzzleBuddy/docs/telemetry.md`](../../PuzzleBuddy/docs/telemetry.md)

**Cross-platform parity:** [`../workspace/firebase-cross-platform-parity.md`](../../../workspace/firebase-cross-platform-parity.md)

**Verify allowlists match iOS:**

```bash
~/Desktop/personal/DaRules/scripts/check-firebase-parity.sh
```

When changing Analytics, Crashlytics, or `eventName` strings, update **both** repos and re-run the checker.

## 1.1.0 depth (allowlist + live call sites)

**Last updated:** 2026-11-06

Android allowlists match iOS tag `1.1.0`. The app version is 1.1.0 (2). Call sites were checked against the Phase 6 table on 2026-11-06.

**Live on Android today**

| Helper or event | When |
|-----------------|------|
| `AnalyticsSessionContext` | Cold launch (`AppBootstrapper`) + first list load |
| `AnalyticsUserContext` | Launch, onboarding complete/skip, collection mutations |
| `AnalyticsMilestones` | After add / complete / collection change |
| `count_wishlist` / `count_abandoned` | Real counts from puzzle status |
| `puzzle_completion_recorded` | Real completion number from `appendCompletion` |
| `puzzle_completion_deleted` / `updated` / `undone` | History editor and the undo banner |
| `puzzle_timer_started` / `puzzle_timer_paused` | Timer card and status changes |
| `puzzle_redo_started`, `puzzle_marked_on_loan`, `puzzle_marked_returned` | Puzzle again, loan form, Mark returned |
| `whats_new_shown` / `whats_new_dismissed` | What's New sheet |
| `pick_next_puzzle_selected` | Pick next on the list and Stats |
| `store_review_requested` / `store_review_link_opened` | Log only. Not on the Firebase allowlist, same as iOS |
| `model_container_load_failed`, `model_container_reset_failed`, `model_container_ephemeral_fallback`, `model_container_store_reset` | Database factory |

**Allowlisted, no Android call site**

- `puzzle_backup_restored` — restore UI is not in 1.1, same as iOS Settings
- `widget_opened` — iOS 1.2.0 home screen widgets. Allowlisted so the working trees match. Android has no widget and does not fire it. CI still diffs against iOS tag `1.1.0`, which does not have this event.
