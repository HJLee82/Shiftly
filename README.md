# Shiftly

Shift scheduling for small restaurants and stores, for managers and their teams.
Managers build and publish the schedule. Employees see it, ask for changes, clock in and out, and get their tips worked out.

Shiftly is the Pro version of **ShiftManager Lite** (repo `shiftmanager-Lite-V1`). Lite has one admin per store and read-only share links. Shiftly adds accounts for the whole team.

> **Status:** planning. No app code yet. The full app and data design is in **[docs/plan.md](docs/plan.md)**.

## Features

**Team & accounts**
- Managers and employees sign up themselves. Employees join a store with the store's invite code, or with a personal register link from their manager.
- Each store has owner, manager and employee roles, and can have several managers.
- **Trainees** are profiles with no account. They can be scheduled, clocked in by their trainer, and counted in hours and tips at a reduced percent. When a trainee is hired, they get a register link and keep all their history.

**Scheduling**
- Monthly, weekly and daily views. Once a week is published, everyone sees the whole schedule, and a **Highlight my shifts** toggle fades everyone else's shifts.
- Draft → Publish: employees see a week only after it's published, and publishing notifies them.
- Week templates and Copy a Week.
- Open shifts, swaps, give-aways and pick-ups.
- Employees can change only their own contact info and photo. Availability changes, time off and shift changes are **requests that a manager approves**.

**Time clock**
- Employees clock in and out on their phone at any time. The app never blocks them.
- Presence check with a **GPS geofence** and/or an **NFC sticker** at the store. Unusual entries are flagged (`off-site`, `no shift`, `early`, `late`) for managers to review.

**Labor & tips** (each can be turned on per store)
- Wages, max weekly hours, planned vs actual hours, and labor cost. Overtime rules will come later.
- Each store sets its own **tip policy**: where tips come from (card, gratuity, cash…), deductions, shares for other teams such as the kitchen, and how each team divides its tips (equally, by hours, %, points or fixed amounts). Tips are either pooled and entered by managers, or entered by each employee and approved by a manager.

**Team communication**
- Announcements with photos, comments and polls.
- Push notifications and an in-app inbox.

**Migration**
- One-time import of a ShiftManager Lite store.

## Stack

- **Expo** (React Native) + **Expo Router**. Native first (iOS / Android), with the web too.
- **Supabase**: Postgres with Row Level Security, Auth, Storage and Edge Functions.
- **TanStack Query** for server data.
- **EAS** for builds, store submission and over-the-air updates.
- `expo-notifications`, `expo-location`, `expo-image-picker`, `react-native-nfc-manager`.

Read [AGENTS.md](AGENTS.md) before touching Expo APIs. It says to check the installed SDK's versioned docs, not memory.

## Project structure (planned)

```
src/
  app/                    Routes only (Expo Router). Thin: read params, call hooks, arrange components
  features/<domain>/      Data hooks: queries, mutations, RPC calls
  components/<domain>/    Reusable domain components (schedule, people, requests, clock, labor, tips, feed, notifications)
  ui/                     Themed primitives (Button, Card, Select, Dialog, Banner…), light and dark
  lib/                    Pure logic with unit tests (schedule, dates, tips, money, geo, permissions)
supabase/
  migrations/             Schema, RLS policies, RPCs
  functions/              Edge Functions (send-push, calculate-tips)
  tests/                  RLS tests per role
scripts/
  import-lite.ts          One-time ShiftManager Lite → Shiftly import
docs/
  plan.md                 App & data structure plan
```

**Component rule:** anything used twice, or that could be used on another screen, is a component. Each layer imports only from the layers below it (`app → features → components → ui → lib`), and ESLint enforces this. In development, `/dev/components` shows every component in light and dark mode.

## Getting started

_Not set up yet. This section will be filled in during phase 1, when the Expo app and Supabase project are created._

```bash
npm install
npx expo start              # dev server
npx expo lint               # lint
npx tsc --noEmit            # typecheck
```

Push notifications and NFC need a **development build** (`npx expo run:ios|android` or `eas build --profile development`). Expo Go is not enough.

## Roadmap

1. **Foundation**: repo, UI primitives + component gallery, accounts, stores, members, roles, invite codes and links, trainees
2. **Scheduling**: month, week and day views, Draft → Publish, templates, Highlight my shifts
3. **Notifications**: push + inbox
4. **Employee self-service**: profile, availability and time-off requests, approvals
5. **Swaps & open shifts**
6. **Time clock**: GPS / NFC presence, flags, review
7. **Labor** (optional)
8. **Tips** (optional): policy builder, calculation, payouts
9. **Announcements**: photos, comments, polls
10. **Lite import & store release**

Not decided yet: overtime rules and billing.
