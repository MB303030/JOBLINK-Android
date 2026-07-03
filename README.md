# JOBLINK — Android

Planning + tracking hub for bringing **JOBLINK** (the adults 18+ job app) to
Android. Sister repo: **[LINKTEEN-Android](https://github.com/MB303030/LINKTEEN-Android)**
(the teen app) — the setup steps are ~90% identical, done once per app.
**Read the LINKTEEN plan first** for the shared detail, then the JOBLINK plan
for what differs.

JOBLINK is React Native + Expo (SDK ~54, RN 0.81.5, new arch ON) and has
**only ever been built for iOS**. No rewrite is needed — Android support is
setup/plumbing plus a handful of code fixes.

---

## Document

- **[JOBLINK_ANDROID_PLAN.md](JOBLINK_ANDROID_PLAN.md)** — the JOBLINK plan:
  the shared blockers plus the **JOBLINK-specific delta** (an iOS-only face
  camera in employer verification with no Android fallback).

## One-paragraph status

Same as LINKTEEN: a working Android build is **~2–4 focused engineering days**;
**live on Google Play is ~2–3 weeks calendar** (Google's 12-tester / 14-day
closed test — **start it Day 0**). The custom Face-ID / App-Lock module is
already safely disabled on Android and Apple Sign-In is hidden — **not**
blockers. The one JOBLINK-only blocker is the employer **face-selfie
verification** (iOS-only Apple Vision view) — v1 fix is an `expo-camera`
fallback on Android.

## JOBLINK identifiers

| | value |
|---|---|
| Android package | `il.joblink.app` (dev `il.joblink.app.dev`) |
| Scheme | `joblink` |
| iOS ASC App ID | `6782588152` |
| EAS project id | `bd1c7017-5c76-4d6b-9a37-84260352f419` |
| Supabase ref | `zamvqwbnldahzpoewird` |
| Firebase | FCM push only (no Firebase Hosting) |
| Play data-safety / rating | adults — simpler than LINKTEEN's minors form |

## Where the actual code lives

This repo holds **docs only.** Android is the *same* Expo code built for
another platform — the code changes happen in the **JOBLINK app repo** (use
the isolated worktree per the `joblink-worktree` skill) on a
`feat/android-support` branch, not here.

---

_Created 2026-07-03 from a code audit. Keep this in sync as the work lands._
