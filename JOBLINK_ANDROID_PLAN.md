# PLAN — JOBLINK Android Launch

**Status:** Not started. JOBLINK has only ever been built/shipped for iOS.
**Author:** research pass 2026-07-03 (direct config + code audit of
`/Users/mishka/Desktop/JOBLINK`).
**Goal:** Ship JOBLINK to Android — first a working internal build, then Google Play.
**Target:** Work begins the week of 2026-07-06.

> JOBLINK is the **adults (18+)** job platform — the twin of LINKTEEN.
> This plan mirrors `LINKTEEN_ANDROID_PLAN.md`; read that one first, then
> read this for the **JOBLINK-specific deltas**. The stack is identical
> (Expo ~54, RN 0.81.5, new arch ON, managed/CNG workflow). The main extra
> gap is a **second iOS-only native module (face camera)** used in employer
> verification.

---

## 0. TL;DR

- Same story as LINKTEEN: **no rewrite**, cross-platform code, ~2–4 focused
  engineering days to a working Android build; **~2–3 weeks calendar** to
  Play Store production (Google's 12-tester / 14-day closed test — §6).
- **JOBLINK identifiers (different from LINKTEEN):**
  - Android package: `il.joblink.app` (dev: `il.joblink.app.dev`)
  - Scheme: `joblink` (dev: `joblink-dev`)
  - iOS ASC App ID: `6782588152`
  - EAS project id: `bd1c7017-5c76-4d6b-9a37-84260352f419`
  - Supabase project ref: `zamvqwbnldahzpoewird`
- **The one JOBLINK-only blocker:** the employer face-selfie verification
  uses a custom **iOS-only Apple Vision native view** (`joblink-face-camera`)
  with **no Android fallback** — it will break on Android. See §2 → JB1.
- Everything else matches LINKTEEN: EAS Android profiles, Firebase Android
  app + `google-services.json`, Google OAuth Android client + SHA-1,
  keystore + Play creds, KeyboardAvoidingView sweep (~18 screens here),
  Android `<queries>` for deep-links.

---

## 1. What already works on Android (no action needed)

Same as LINKTEEN §1 — the shared stack is Android-ready:

- All core Expo modules + RN native deps support Android.
- **Apple Sign-In** guarded to iOS; its plugin is a no-op on Android.
- **Biometric / App Lock** — `src/lib/biometric.ts` guards every native
  call with `Platform.OS !== 'ios'` (verified) → safe "not available" on
  Android, no crash. App Lock absent on Android v1.
- Notification channel already created at runtime in
  `src/lib/messaging/pushNotifications.ts`.
- Safe-area, status bar, RTL, most Platform-branched UI already handled.

---

## 2. Real blockers — must be done before an Android build is usable

### JB1 — Employer face-camera selfie verification (JOBLINK-ONLY) · ~1 day  ⚠
`src/components/employer/SelfieCameraModal.tsx` imports `JoblinkFaceCameraView`
from `modules/joblink-face-camera` (`platforms: ["apple"]`, Swift + Apple
Vision only) and **renders it at top level with no Android branch**. Used by
`app/employer/verification.tsx`. On Android the native view does not exist →
the verification screen crashes / renders nothing.

**v1 fix (pragmatic, recommended):** gate the native face-camera behind
`Platform.OS === 'ios'` and provide an Android fallback capture using
`expo-camera` / `expo-image-picker` (front camera selfie, no liveness
guidance overlay). The server-side verification still receives a photo;
Android just skips the Apple-Vision live face-tracking UX.

**Full fix (defer):** implement an Android native face-detection view with
Google ML Kit Face Detection to match the iOS liveness UX. ~2–3 extra days.
Not required for v1.

> Note: `joblink-biometric` (the other custom module) is fine — it's behind
> the guarded `src/lib/biometric.ts` wrapper, same as LINKTEEN. Only
> `joblink-face-camera` lacks a fallback.

### JB2 — EAS Android build profiles · ~1h
`eas.json` has no Android build entries (only `submit.production.android.track`).
Add `android` blocks to `development` / `preview` / `production`.

### JB3 — Firebase Android app + `google-services.json` (push) · ~half day
No `googleServicesFile` referenced. Add a Firebase Android app for
`il.joblink.app` (+ `.dev`), download `google-services.json`, reference it
in `app.config.ts` → `android.googleServicesFile`, upload FCM v1 creds to
EAS. Code side ~70% ready (channel + token storage exist).
> JOBLINK uses Firebase only for FCM push (there is no Firebase Hosting for
> JOBLINK — the parent/share HTML flows don't exist here).

### JB4 — Google OAuth Android client + SHA-1 · ~half day (+ external wait)
Google Sign-In sets only `iosClientId` + `webClientId`. Create an Android
OAuth client for `il.joblink.app` keyed by the signing SHA-1; add
`androidClientId` to the plugin config and `GoogleSignin.configure()`; add
the Android client ID to Supabase Auth → Google → Authorized Client IDs.
(`webClientId` is reused as-is; `hasPlayServices()` already called.)

### JB5 — Signing keystore + Play service account · ~1h (mostly external)
Let EAS generate the Android keystore; store passwords as EAS Secrets.
Create a Google Play service-account JSON for `eas submit`.

### JB6 — Google Play Console account · external, START EARLY (§6).

---

## 3. Code fixes — should-fix before device QA

### JC1 — KeyboardAvoidingView (~18 screens) · ~2h  ⚠ highest-impact code fix
`behavior={Platform.OS === 'ios' ? 'padding' : undefined}` → keyboard covers
inputs on Android. Change the Android branch to `'height'` and verify
per-screen. (Grep: 18 files under `src/`+`app/`.)

### JC2 — Android `<queries>` for `canOpenURL` · ~1h
Declare `whatsapp://`, `waze://`, and the maps HTTPS intent so Android 11+
`Linking.canOpenURL()` doesn't silently return false (WhatsApp + Waze
options vanish otherwise). Check `src/lib/` deep-link + navigation helpers.

### JC3 — OAuth redirect intent filter · verify during JB4
Confirm `joblink://` / `il.joblink.app` redirect resolves on Android for the
Google/Supabase flow (usually auto-handled once JB4 is set — verify on device).

### JC4 — Shadow-only cards without `elevation` · ~15min (polish)
Sweep for shadow-only styles that look flat on Android (same class as
LINKTEEN's BulkActionToast). Add `elevation` where missing.

---

## 4. Optional (explicitly deferred for v1)

- **Android biometric App Lock** — Kotlin `BiometricPrompt` port of
  `modules/joblink-biometric`. Not needed for v1 (safely disabled).
- **Android face-camera liveness** — ML Kit Face Detection Android view to
  match iOS (see JB1 full fix). Ship the simple selfie fallback for v1.
- **Localized Hebrew permission strings on Android.**

---

## 5. Suggested day-by-day for next week

> Do JOBLINK code work in the **isolated worktree** per the `joblink-worktree`
> skill / Rule (parallel agents share the JOBLINK tree). Branch:
> `feat/android-support`.

- **Day 0:** Start **Google Play Console registration** + **closed-test
  clock** (§6) — the only unavoidable calendar lag.
- **Day 1 — Setup:** Firebase Android app + `google-services.json` (JB3);
  Google OAuth Android client (JB4); EAS Android profiles (JB2).
- **Day 2 — Code:** KeyboardAvoidingView sweep (JC1), `<queries>` (JC2),
  elevation polish (JC4), **face-camera Android fallback (JB1)**. Fire
  `eas build --profile development --platform android`.
- **Day 3 — Device QA:** install on a real Android device. Walk every flow:
  signup (phone + Google), RTL, keyboard, push token + test push,
  WhatsApp/Waze deep-links, camera/photo/contacts/location, document
  scanner, **employer verification selfie (Android fallback path)**.
- **Day 4 — Preview + testers:** `eas build --profile preview --platform
  android`, upload to Play **closed testing**, add 12 testers (14-day clock).

---

## 6. The calendar blocker (same as LINKTEEN)

Google Play requires **new personal developer accounts** to run a **closed
test with ≥12 testers for 14 continuous days** before production eligibility,
plus registration/verification (days) and review. Earliest Play production
is ~**2–3 weeks** out regardless of how fast the code lands. **Day 0 = start
the Play account + closed test.**

> If LINKTEEN and JOBLINK ship from the **same** Google Play developer
> account, the account-level identity verification is done once, but each app
> still needs its own 12-tester / 14-day closed test. Run both closed tests
> in parallel starting Day 0.

---

## 7. External setup checklist (outside the repo)

**Google Play Console**
- [ ] Register account ($25, ID verification) — Day 0 (shared with LINKTEEN if same account)
- [ ] Create app listing (`il.joblink.app`), Hebrew metadata, icon,
      screenshots, privacy URL, data-safety, content rating (adults — simpler
      than LINKTEEN's minors questionnaire).
- [ ] 12 closed-test testers, opted-in 14 days.

**Firebase**
- [ ] Add Android app(s) → `google-services.json`. FCM v1 creds → EAS.

**Google Cloud (OAuth)**
- [ ] Android OAuth client(s) for `il.joblink.app` (+ `.dev`) with SHA-1.
- [ ] Add Android client ID(s) to Supabase Auth (`zamvqwbnldahzpoewird`)
      → Google → Authorized Client IDs.

**EAS**
- [ ] Android keystore (EAS-generated) + passwords as secrets.
- [ ] Google Play service-account JSON for `eas submit`.

---

## 8. File-level gap index

| File | Gap | Section |
|---|---|---|
| `src/components/employer/SelfieCameraModal.tsx` | imports iOS-only `JoblinkFaceCameraView`, no Android fallback | JB1 |
| `app/employer/verification.tsx` | consumes the face-camera modal | JB1 |
| `eas.json` | no Android build profiles; submit has no creds | JB2, JB5 |
| `app.config.ts` `android` block | no `googleServicesFile`, no `<queries>` | JB3, JC2 |
| `app.config.ts` google-signin plugin | `iosUrlScheme` only; no Android client | JB4 |
| `src/lib/auth.ts` | no `androidClientId` in `GoogleSignin.configure()` | JB4 |
| ~18 screens | `KeyboardAvoidingView` behavior `undefined` on Android | JC1 |
| `src/lib/` deep-link/navigation | `canOpenURL` needs Android `<queries>` | JC2 |
| `modules/joblink-biometric/` | no `android/` impl (optional) | §4 |
| `modules/joblink-face-camera/` | no `android/` impl (v1 = expo-camera fallback) | JB1 |

---

## 9. Rules this work touches

- **`joblink-worktree` skill / isolation rule:** do all JOBLINK code work in
  the isolated worktree — parallel agents share the JOBLINK tree.
- **Launch-week build isolation (LINKTEEN Rule 11 twin):** keep Android on
  its own branch; don't bundle into an iOS rebuild.
- **App version management (JOBLINK Rule 13):** Android has its own
  `versionCode` train, independent of the iOS App Store train.
- **Security:** `google-services.json`, keystore, Play service-account JSON
  are secrets — never commit.
- **RTL:** re-verify on a real Android device.
