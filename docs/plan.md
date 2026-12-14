# Shiftly — App & Data Structure Plan

**Shiftly** is the Pro version of ShiftManager Lite (repo `shiftmanager-Lite-V1`), built in this new repo.

## Context
ShiftManager Lite is finished. In Lite, each store has exactly one admin, who is invited and is the only person who can change anything. Everyone else can only view the schedule through a share link and has no account. Shiftly is a **new, separate app** (new repo, new Supabase project) with these features:

- **Self sign-up** for managers and employees. Employees join a store with an **invite link or code**.
- **Several managers per store** (owner / manager / employee roles).
- **Employee self-service**: employees see their own shifts. **Anything that affects the schedule needs a manager's approval**: availability changes, time off, swaps and pick-ups. The only things employees change directly are their own contact info (phone, email) and profile photo.
- **Shift swaps and open shifts**, approved by a manager.
- **Notifications**: push notifications in the native app, plus an in-app inbox.
- **Draft → Publish**: employees only see a week after the manager publishes it, and publishing notifies them.
- **Week templates.**
- **Hours & labor (optional)**: a store switch, `labor_tracking`, that is **off by default**. When it's on, the store gets per-employee max hours and wages, weekly hours, labor-cost totals and max-hours warnings. Every labor field is nullable, and nothing else in the app depends on it. **Overtime rules are skipped for now.** No overtime columns yet; we'll add them later.
- **Tips (optional, its own store switch)**: each store **builds its own tip policy**. The policy covers where tips come from (card, gratuity, cash, other), deductions (tax or fees, as a % or a fixed amount), sharing with other teams such as the kitchen (% or a fixed amount), and how each team divides its share (by hours, equally, by % per person or role, by points, or by fixed amounts).
- **Tip entry mode (per store)**: either **pooled** (only managers enter tips, then the policy divides them) or **individual** (each employee enters their own tips, and a manager approves them).
- **Trainees**: simulated profiles with **no account**. A store can have one or several at the same time. They can be scheduled, clocked in **by their trainer** (or a manager), and counted in hours, labor and tips. Their **wage and tips are reduced by a percent**, and the tips taken off go **back to their team**. When a trainee finishes training and is hired, the manager sends them a **personal register link**. Signing up through it turns the trainee profile into their account, and all their history stays.
- **Schedule visibility**: once a week is published, **every employee sees the whole store schedule**. A **"Highlight my shifts"** toggle on the **monthly, weekly and daily** views fades everyone else's shifts. It's remembered in the user's prefs.
- **Time clock**: clock in and out, and compare planned hours with actual hours. Employees can **clock in at any time**. Nothing is ever blocked, and anything unusual is **flagged** for managers to review. Presence check: **GPS geofence and/or an NFC sticker**, chosen per store. Flag reasons are `off_site`, `no_shift` (no published shift that day), `early` and `late` (outside the store's grace minutes around the shift).
- **Announcements** with **photos, comments and polls**.
- **Import from Lite**: a one-time copy of a Lite store into Shiftly.
- Platform: **native first (iOS/Android), web too.** Billing is **not decided yet**. The data model only keeps a `plan` field for it.

Not included: the viewer share link, auto-scheduling, calendar sync, the reports/export screen, and multiple stores in the UI. The schema still lets one person belong to several stores, so multi-store can be added later without a migration.

## Stack
- Expo (use the newest SDK when the repo is created; check `package.json` and the versioned docs, as AGENTS.md requires), Expo Router, Supabase (Postgres + Auth + Storage + Edge Functions), TanStack Query, EAS Build/Submit/Update.
- `expo-notifications` and the Expo Push Service for push. Push needs a development build, not Expo Go.
- `expo-image-picker` for profile photos and announcement photos. `expo-location` for the geofence. `react-native-nfc-manager` (config plugin, needs a development build and the iOS NFC entitlement) to read the sticker. On the web there is no NFC, except Chrome on Android (Web NFC), so web clock-in uses GPS only.

### Code reused from Lite (copied into the new repo, then adapted)
- Lite `src/lib/schedule.ts`: Morning/Night rule, availability, Copy a Week. Its unit tests Lite `src/lib/schedule.test.ts` come too.
- Lite `src/lib/dates.ts`: date and time formats.
- Lite `src/lib/staged.ts` and Lite `src/lib/unsaved.ts`: editing until Done, and the unsaved-changes guard.
- Lite `src/lib/queries.ts` and Lite `src/lib/supabase.ts`: query and client setup.
- Components: WeekGrid, ShiftCard, MonthCalendar, InlineShiftForm, AvailabilityTable/Editor, Avatar, RoleBadge, plus `src/ui/` (theme, including dark mode).
- Lite `supabase/schema.sql`: the patterns we keep are `security definer` helper functions, RLS applied in a loop over tables, and photo paths stored under `<store_id>/…`.

## Data model (Postgres / Supabase)
Conventions are the same as Lite: dates are `date`, shift times are `'HH:MM'` text, and real moments in time (clock-in, posts) are `timestamptz`. Every store-owned row has a `store_id`.

### Accounts & membership
| Table | Key columns | Notes |
|---|---|---|
| `profiles` | `user_id` PK → auth.users, `display_name`, `avatar_path`, `prefs jsonb` | `prefs` holds `{ highlightMyShifts, theme }`. Highlighting happens only in the app. |
| `stores` | `id`, `name`, `timezone`, `open_hours`, `break_time`, `join_code` (unique, can be regenerated), `labor_tracking` bool (default false), `tips_enabled` bool (default false), `swap_needs_approval` bool, `lat`/`lng`/`geofence_m` (default 100), `clock_checks` text[] (`gps`, `nfc`), `clock_grace_min` (default 15), `plan` text (default `'free'`), `created_by` | Same as Lite's store, minus `admin_user_id` and `share_token`. |
| `members` | `id`, `store_id`, `user_id` (nullable), `role` (`owner`\|`manager`\|`employee`), `status` (`trainee`\|`invited`\|`pending`\|`active`\|`archived`), `name`, `email`, `phone`, `photo_path`, `availability jsonb`, `max_weekly_hours` | Employees may update only `phone`, `email` and `photo_path` on their own row, through the RPC `update_my_contact`. Only managers write `availability` directly. **Replaces Lite's `employees`.** Rows with no account (`user_id` null) are roster entries that a person claims when they sign up. Unique on (`store_id`, `user_id`). Managers who also work shifts are members too. |
| `availability_requests` | `id`, `store_id`, `member_id`, `proposed jsonb` (same shape as `availability`), `effective_from`, `note`, `status` (`pending`\|`approved`\|`denied`\|`cancelled`), `decided_by`, `decided_at` | Employees propose an availability change. When a manager approves it, the RPC copies `proposed` into `members.availability`. |
| `member_pay` | `member_id`, `hourly_wage`, `effective_from` | A separate table so that **only managers** can read pay. It keeps the wage history. |
| `trainings` | `id`, `store_id`, `trainee_member_id`, `trainer_member_id`, `start_date`, `end_date` (nullable), `wage_cut_pct`, `tip_cut_pct`, `status` (`active`\|`hired`\|`ended`) | One row per training period. It keeps history and lets the manager change the trainer. While a training is `active`, labor cost uses `wage × (1 − wage_cut_pct)` and the tips calculation uses `tip_cut_pct` (see Tips). |
| `member_invites` | `id`, `member_id`, `token` (unique), `expires_at`, `used_at`, `created_by` | A **personal register link** `/claim/<token>` for one member: a hired trainee, or a roster row the manager made. |
| `push_tokens` | `user_id`, `token`, `platform`, `updated_at` | One row per device. |

**How someone joins:** they open `/join/<code>`, sign up or log in, and call the RPC `join_store(code)`. If an `invited` member with the same email exists, the RPC links the account to that row and makes it `active`. Otherwise it creates a `pending` member, and a manager approves it. When someone signs up as a manager, the app calls `create_store(name)`, which creates the store and an `owner` member.

**Trainee life cycle:**
1. The manager adds a trainee: a `members` row with `status = trainee` and no account (`user_id` null), plus a `trainings` row that names the trainer and the cut percents. There can be several trainees at once.
2. The trainee is scheduled, clocked in and paid like anyone else. Their shifts show a "Trainee" badge.
3. When the trainee is hired, `hire_trainee(member_id)` closes the training (`hired`), sets the member to `invited`, and creates a `member_invites` link that the manager shares.
4. The trainee opens `/claim/<token>`, signs up, and `claim_member(token)` sets `user_id` and makes them `active`. Every shift, time entry and payout is already on their member id, so nothing is copied.
5. If the trainee isn't hired, `end_training` archives the profile.

### Scheduling
| Table | Key columns | Notes |
|---|---|---|
| `roles`, `shift_types`, `store_closures` | same as Lite | `store_closures` = Lite's `store_unavailability`. |
| `unavailability` | `id`, `store_id`, `member_id`, `start_date`, `end_date`, `reason`, `status` (`pending`\|`approved`\|`denied`), `requested_by`, `decided_by`, `decided_at` | One table covers time-off requests and dates a manager sets (those are created already `approved`). Only `approved` rows block scheduling. |
| `schedule_weeks` | `store_id`, `week_start` (Mon), `status` (`draft`\|`published`), `published_at`, `published_by`, `has_unpublished_changes` | One row per week that has shifts. |
| `shifts` | `id`, `store_id`, `date`, `shift_type_id`, `role_id`, `member_id` (**null = open shift**), `note` | **The draft.** Only managers can read or write it. Replaces `shift_assignments`. |
| `published_shifts` | same columns plus `published_at` | **What employees see: every member can read the whole store's published schedule.** `publish_week(week_start)` copies `shifts` here (same ids), compares old and new, and notifies only the affected employees. |
| `week_templates` | `id`, `store_id`, `name` | |
| `template_shifts` | `template_id`, `weekday`, `shift_type_id`, `role_id`, `member_id` (nullable) | Applying a template writes draft `shifts`, using Lite's copy rules (skips closed days and people who are unavailable). |

### Swaps & open shifts
| Table | Key columns | Notes |
|---|---|---|
| `shift_requests` | `id`, `store_id`, `type` (`swap`\|`give_away`\|`pick_up`), `shift_id`, `from_member_id`, `to_member_id` (nullable), `other_shift_id` (for swaps), `status` (`pending`\|`accepted`\|`approved`\|`denied`\|`cancelled`), `decided_by` | All writes go through RPCs (`request_swap`, `accept_request`, `approve_request`). On approval the RPC updates `shifts` and `published_shifts` in one transaction. |

### Time clock & labor
| Table | Key columns | Notes |
|---|---|---|
| `time_entries` | `id`, `store_id`, `member_id`, `shift_id` (nullable), `clock_in`, `clock_out`, `break_minutes`, `in_check jsonb` / `out_check jsonb` (GPS lat/lng/accuracy/distance, NFC tag id, result), `flags` text[] (`off_site`, `no_shift`, `early`, `late`), `reviewed_by`, `reviewed_at`, `edited_by`, `edit_reason`, `clocked_by` (member who pressed the button) | Employees only clock in and out through RPCs (`clock_in`, `clock_out`), and **they are never blocked**. **Trainees:** their active trainer (or any manager) calls `clock_in(for_member_id)` from their own phone. The presence check uses that phone, and `clocked_by` records who did it. **The RPC works out the flags on the server.** It computes the distance to the store, validates the NFC tag secret, and compares the clock time with the member's published shift ± `clock_grace_min`. The app never decides the result. Managers see a "Flagged" queue, mark entries reviewed or correct them, and the app records who edited. |
| `nfc_tags` | `id`, `store_id`, `label` ("Back door"), `secret`, `active`, `created_at` | The sticker holds the link `https://<app>/clock?tag=<id>&k=<secret>`. Tapping it opens the app, which clocks in with that tag and also sends GPS. Managers write and replace stickers from the app. Replacing gives a new secret, so a copied or shared link stops working. A sticker can be copied, so combining it with GPS is recommended. |
| Views | `v_weekly_hours` (planned from published shifts, actual from time entries), `v_labor_cost` (hours × wage effective on that date) | Only managers can read them. Hours are always available, and pay only when `labor_tracking` is on. The schedule editor warns when someone goes over `max_weekly_hours`. There are no overtime rules yet. |

### Tips (each store sets its own policy)
How it works: **collect** tips by source → **deduct** (tax, card fee…) → **share** part of the pool with other teams (e.g. kitchen) → **divide** each team's amount among its people.

| Table | Key columns | Notes |
|---|---|---|
| `tip_sources` | `id`, `store_id`, `name` ("Card", "Gratuity", "Cash", "Other"), `kind` (`card`\|`gratuity`\|`cash`\|`other`), `active` | The defaults are created with the store, and managers can rename them or add more. |
| `tip_teams` | `id`, `store_id`, `name` ("Front", "Kitchen") | |
| `tip_team_roles` | `team_id`, `role_id` | Maps scheduling roles to teams, so a person's team for a shift follows the role on that shift. A per-member override is allowed. |
| `tip_policies` | `id`, `store_id`, `name`, `effective_from`, `entry_mode` (`pooled`\|`individual`), `pool_scope` (`shift_period`\|`day`\|`week`), `rounding` | **`pooled`**: only managers enter tips, and the split rules divide them. **`individual`**: each person enters their own tips, and a manager approves them. Splits and shares still apply if the policy has any (e.g. a share for the kitchen). The policy in effect on a date is the one with the latest `effective_from` on or before it, so past results stay as they were calculated. |
| `tip_policy_deductions` | `policy_id`, `label` ("Tax", "Card fee"), `source_id` (nullable = all sources), `method` (`percent`\|`fixed`), `value`, `order` | Deductions are applied in order, before sharing. |
| `tip_policy_shares` | `policy_id`, `from_team_id` (nullable = whole pool), `to_team_id`, `source_id` (nullable = all), `method` (`percent`\|`fixed`), `value` | E.g. "Kitchen gets 20% of card + gratuity". |
| `tip_policy_splits` | `policy_id`, `team_id`, `method` (`hours`\|`equal`\|`percent`\|`points`\|`fixed`) | How a team divides its amount. Methods that need values (`percent`, `points`, `fixed`) use `tip_split_weights`. |
| `tip_split_weights` | `policy_id`, `team_id`, `role_id` or `member_id`, `value` | A %, point or fixed amount per role or person. |
| `tip_collections` | `id`, `store_id`, `date`, `period` (morning/night, nullable), `source_id`, `amount`, `member_id` (nullable = into the pool; set = earned directly by that person), `note`, `entered_by`, `status` (`pending`\|`approved`\|`denied`), `approved_by` | The raw amounts, **each tagged with where it came from**. In `pooled` mode a manager enters them, already `approved`. In `individual` mode employees enter their own through the RPC `submit_tips`, the row starts `pending`, and a manager approves it from the Inbox. A trainee's tips are entered by their trainer or a manager. Only `approved` rows are counted. |
| `tip_runs` | `id`, `store_id`, `period_start`, `period_end`, `policy_snapshot jsonb`, `status` (`draft`\|`final`), `finalized_by`, `finalized_at` | The result of one calculation. It keeps a snapshot of the policy, so later policy changes don't rewrite history. |
| `tip_payouts` | `run_id`, `member_id`, `team_id`, `hours`, `gross`, `deductions`, `net`, `breakdown jsonb` (per source, deduction and share) | Employees can see **their own** payouts once a run is final. Managers see all of them. |

**Worked example: our store's policy.** "Each shift, combine all tips, 10% goes to the kitchen, and the rest is divided equally."
- `entry_mode = pooled`, `pool_scope = shift_period` (Morning and Night pools are separate).
- Sources: card + gratuity + cash, all in one pool. No `tip_policy_deductions` rows (deductions are money that leaves, like tax or fees. Here nothing leaves).
- `tip_policy_shares`: from the whole pool → Kitchen, `percent`, 10.
- `tip_policy_splits`: Front team `equal`; Kitchen team `equal` (or `hours`, whichever the store chooses).
- E.g. a Night pool of $500 with 4 front staff: Kitchen gets $50, and each server gets $112.50. If one server is a trainee with `tip_cut_pct` 50, they get $56.25, and the other $56.25 is split equally among the other 3 servers ($131.25 each).

The policy screen shows this as plain steps: *Pool by: Shift → Kitchen gets 10% → Front divides equally*. It also shows a live preview with a sample amount, so a manager can check the setup before saving.

**Trainee cut:** after a trainee's share is worked out (by split or by their own entry), `tip_cut_pct` of it is taken off and **divided among the rest of their team** using the same split method, so the payouts still add up to the pool. In `individual` mode, the amount taken off goes to the team members who worked the same pool scope (period, day or week). Each payout's `breakdown` shows the trainee cut.

The calculation is one pure TypeScript module (`src/lib/tips.ts`) with unit tests. The Edge Function `calculate-tips` runs the same module on the server, writes `tip_runs` and `tip_payouts`, and uses hours from `time_entries` (or from published shifts if the store has no time clock).

### Announcements
| Table | Key columns |
|---|---|
| `announcements` | `id`, `store_id`, `author_member_id`, `body`, `pinned`, `created_at` |
| `announcement_photos` | `announcement_id`, `path`, `position` (Storage: `<store_id>/announcements/…`) |
| `announcement_comments` | `id`, `announcement_id`, `member_id`, `body`, `created_at` |
| `polls` / `poll_options` / `poll_votes` | poll: `announcement_id`, `question`, `multi_select`, `closes_at`. Vote: unique (`option_id`, `member_id`) |
| `announcement_reads` | `announcement_id`, `member_id`, `read_at` (shows managers who has read it) |

### Notifications
- `notifications`: `id`, `user_id`, `store_id`, `type`, `payload jsonb`, `read_at`. This is the in-app inbox.
- An Edge Function, `send-push`, is triggered by a database webhook on insert into `notifications`. It sends to the user's `push_tokens` through the Expo Push API.
- Notification types: schedule published or changed, swap or pick-up request and its result, time-off decision, new announcement or comment, missed clock-out reminder.

### Access rules (RLS)
- Helper functions (security definer, like Lite's `is_store_admin`): `my_member_id(store)`, `is_member(store)`, `is_manager(store)` (owner or manager), `is_owner(store)`.
- **Managers** can do everything in their store. Only **owners** can change who is a manager and delete the store.
- **Employees** can read store setup tables (roles, shift types, closures), `published_shifts`, open shifts, member names and photos (through a `member_directory` view that leaves out email and pay), announcements, comments and polls. They can see all of their own rows.
- Employees **cannot** read `shifts` (the draft), `member_pay`, labor views, tip policies, collections, or anyone else's payouts. They change data only through RPCs, and **every change that affects the schedule is a request a manager approves** (availability, time off, swaps, pick-ups). Changes that apply directly are limited to their own contact info and photo, clocking in and out, poll votes, and comments.

## App structure (Expo Router, `src/app/`)
```
(auth)/sign-in, sign-up, forgot-password
join/[code]                    join a store with the store code
claim/[token]                  personal register link (hired trainee / roster row)
onboarding/create-store
(app)/_layout                  loads the current member and their role, and registers push
  (tabs)/
    schedule/                  month / week / day views, each with the "highlight my shifts" toggle
      [week]                   manager: draft editor, publish bar, template apply, labor warnings
      day/[date]               daily detail (ported from Lite)
    feed/                      announcements list; [id] = photos, comments, poll
    clock/                     employee: clock in/out, my hours, my tips; manager: today's entries, Flagged queue, corrections
    inbox/                     notifications + requests (manager: approvals; employee: my requests)
    more/                      profile, settings, team, templates, labor, tips, store settings, invite code
  tips/                        manager: collections entry, policy builder (sources, deductions, shares, splits), runs + payouts
  team/[memberId]              member detail, availability, pay (manager); for trainees: training, trainer, cut %, Hire / End training
  team/new-trainee             add a trainee profile
  requests/new                 time off / availability change / swap / give away / pick up
  profile/                     own contact info (phone, email) + photo: the only direct edits employees have
```
The tabs are the same for both roles. What each screen shows depends on the role, and the database enforces it too (RLS and RPCs), not only the app.

## Component architecture (reuse and composition first)
**Rule:** anything that appears twice, or that could appear on another screen, is a component. Route files in `src/app/` stay **thin**. They read params, call hooks from `features/`, and arrange components. They don't define styled views or call Supabase.

### Layers (each imports only from the layers below it)
```
src/app/                 routes: compose only
src/features/<domain>/   data hooks: TanStack Query + RPC calls (useWeekShifts, usePublishWeek, useClockIn, useTipRun…)
src/components/<domain>/ domain components: props in, events out, no fetching
src/ui/                  primitives: themed (light/dark), no domain knowledge
src/lib/                 pure logic, unit tested (schedule.ts, dates.ts, tips.ts, money.ts, geo.ts, permissions.ts)
```

### `src/ui/`: primitives
Screen, Header, Section, Card, ListRow, Button, IconButton, TextField, MoneyField, PercentField, Select, TimeSelect, DateField, Switch, Checkbox, SegmentedControl, Chip, Badge, StatusPill, Avatar, Banner (Lite's UnavailableBanner, made generic), Dialog, ConfirmDialog, BottomSheet, Toast, EmptyState, LoadingState, ErrorState, PhotoPicker, PhotoGrid. Lite's `src/ui/` (Button, Card, Select, TimeSelect, dialogs, theme) is the starting point.

### `src/components/`: domain building blocks
| Domain | Components | Where they're reused |
|---|---|---|
| schedule | `MonthCalendar`, `WeekGrid`, `DayView`, `PeriodSection` (Morning/Night), `ShiftCard` (props: `dimmed`, `isMine`, `trainee`, `open`, `draft`), `RoleBadge`, `InlineShiftForm`, `DateRangeNav` (← range → Today), `HighlightMyShiftsToggle`, `PublishBar`, `TemplatePicker` | Month, week and day views, template editor, open shifts, swap picker. "Highlight my shifts" is **one prop that every view passes down to `ShiftCard`**. |
| people | `MemberAvatar`, `MemberRow`, `MemberPicker` (Available / Others groups, from Lite), `TraineeBadge`, `AvailabilityTable`, `AvailabilityEditor` (`mode: 'edit' \| 'request'`), `RolePicker`, `InviteLinkCard` | Team, the manager's availability edit **and** the employee's availability request (same editor), trainee hire, join code |
| requests | `RequestCard` (one card for every request type: time off, availability, swap, give away, pick up, tip entry, join), `ApprovalActions`, `RequestList` (filter by type and status), `RequestDiff` (before → after) | Inbox for managers and employees, member detail |
| clock | `ClockButton`, `PresenceStatus` (GPS / NFC result), `FlagChips`, `TimeEntryRow`, `ClockForList` (trainer's trainees, manager's staff) | Employee clock, trainer, manager review queue, member hours |
| labor | `HoursSummary` (planned vs actual), `MaxHoursWarning`, `LaborCostBar` | Schedule editor, member detail, labor screen |
| tips | `MoneyAmount`, `TipSourceTag`, `TipEntryForm` (pooled or individual), `PolicyStepList` (plain-language steps), `PolicyPreview` (live sample), `PayoutBreakdown`, `PayoutRow` | Manager tips, employee "My tips", approval cards |
| feed | `AnnouncementCard`, `AnnouncementComposer`, `CommentThread`, `CommentComposer`, `PollCard`, `PollEditor`, `ReadReceipts` | Feed list, detail, pinned post on the schedule |
| notifications | `NotificationRow`, `UnreadDot` | Inbox, tab badges |

### Composition patterns
- **Role gating:** `useMember()` returns `{ member, role, store }`. `<Can do="publish">…</Can>` uses `lib/permissions.ts`, the same rules the RLS tests check. Screens never compare roles inline.
- **One component, several modes** instead of copies: `AvailabilityEditor` (edit/request), `TipEntryForm` (pooled/individual), `ShiftCard` (draft/published/open/dimmed), `RequestCard` (any request type, through a small renderer map).
- **Slots over flags** for layouts: `Card` / `Section` take `header`, `actions` and `footer`, so new screens can be built from them without adding new props.
- **Shared form pieces:** `FormField` (label, hint, error) wraps every input, and money and percent use their own inputs everywhere.
- **Dev component gallery:** `src/app/dev/components.tsx`, only in `__DEV__`, shows each component in light and dark mode with sample data. Use it to check components without going through the app's flows.

## Build phases (each phase ends with something shippable)
1. **Foundation**: new repo with the layer folders above, `src/ui/` primitives + dev component gallery, copy the reusable Lite code, schema for accounts, stores, members and scheduling, RLS, sign-up, create store, join by code, personal claim links, several managers, trainee profiles (add, hire → link, end).
2. **Scheduling**: port the week, day and month views. Add Draft → Publish, week templates and the highlight-my-shifts preference.
3. **Notifications**: push tokens, the `notifications` table, the `send-push` function, and the inbox. Connect it to Publish.
4. **Employee self-service**: My shifts, editing own contact info and photo, availability-change requests and time-off requests, and the manager approval queue for both.
5. **Swaps & open shifts.**
6. **Time clock**: clock in and out at any time with the GPS geofence (store location set on a map in settings), NFC stickers (write and replace from the manager's phone), flags (`off_site`, `no_shift`, `early`, `late`) with a manager review queue, corrections, and planned vs actual hours.
7. **Labor (optional, off by default)**: pay rates, max hours and warnings, labor cost. No overtime rules.
8. **Tips (optional, off by default)**: sources, teams, the policy builder, collections entry, `calculate-tips`, runs and payouts, and the employee "My tips" screen.
9. **Announcements**: photos, comments, polls, read status.
10. **Lite import + store release**: `scripts/import-lite.ts` is run by us with both projects' service keys. Lite employees become `invited` members with no account (the manager fills in emails so people can claim their rows), and assignments become published shifts. Then TestFlight, Play internal testing and web hosting.

## Open questions (to decide before the phase that needs them)
- **Overtime rules**: later. When we add them, they go in a new `overtime_rules` table, with no change to existing tables.
- **Billing**: later. `stores.plan` is ready for it.

## Verification
- RLS tests: a SQL test script (pgTAP or plain asserts run with `supabase test db`) that acts as owner, manager, employee and an outsider. It checks that employees can read the whole published schedule but not drafts, pay, tip policies or other people's payouts, can't write shifts or `availability` directly (an approved request is the only way), can change only their own phone, email and photo, and can only reach their own requests.
- Unit tests: carry over Lite's `schedule.test.ts`. Add tests for publish diffs, template apply, clock-in flags (inside or outside the geofence; valid, replaced or wrong NFC secret; no shift; early or late past the grace minutes → flagged, never blocked), weekly hours and labor cost, and **tips**. For tips, test the worked example above exactly ($500 → $50 kitchen, $112.50 each, and the trainee case), each split method, deductions as % and fixed, shares with the kitchen, per-source policies, rounding (payouts add up to the pool exactly), a policy change leaving past runs unchanged, both entry modes (pending individual entries are left out), and the trainee cut going back to the team (payouts still add up to the pool). For trainees: a trainer can clock in only their own active trainee, and an employee can't clock in for anyone else. Labor cost uses the reduced trainee wage. After a claim, history stays on the same member id.
- Run `npx expo lint` and `npx tsc --noEmit` before each phase is called done (AGENTS.md). An ESLint `no-restricted-imports` rule enforces the layers: `src/app` can't import `lib/supabase`, `components` can't import `features`, and `ui` can't import `components`.
- Component gallery: every new component is added to `/dev/components` and checked in light and dark mode, on the web and on a phone.
- End to end: use a development build on a real phone to sign up, join by code, publish, receive the push, swap a shift, and clock in and out. Use the web build for the manager screens.
