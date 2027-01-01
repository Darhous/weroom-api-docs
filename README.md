# WeRoom 2.1.1 — Unofficial API Documentation

> **Private, internal research repository.** Reverse-engineered notes on the WeRoom
> Android app (`com.loryana.meydan`, v2.1.1), produced to brief a developer building a
> companion **WeRoom Desktop** client. Do **not** make this repository public or
> redistribute it — see [Status & legal](#status--legal).

---

## 1. What is this?

WeRoom is a Flutter live **voice-chat** app (like Clubhouse). This repo documents its
private backend API — endpoints, request/response shapes, data models, real-time events —
so a programmer can understand **how the app talks to its server** without starting from zero.

Everything here was obtained by **static analysis only** (decompiling the shipped app).
No live server was probed with an account, and nothing here required breaking the app's
security. See [How this was produced](#4-how-this-was-produced).

## 2. Read in this order (for someone new)

1. **[`docs/WEROOM_API.md`](docs/WEROOM_API.md)** — start here. The full picture: architecture,
   auth flow, response envelope, errors, rate limits, the endpoint/verb table, request
   bodies, response models, enum values, Socket.IO events, the room-join lifecycle, and LiveKit.
2. **[`docs/endpoints_verbs.txt`](docs/endpoints_verbs.txt)** — quick lookup: every path + its HTTP verb.
3. **[`docs/body_fields.txt`](docs/body_fields.txt)** — request-body / response field names per repository method.
4. **[`docs/models.txt`](docs/models.txt)** — fields of every response object (RoomModel, UserModel, ClubModel, …).
5. **[`docs/enums.txt`](docs/enums.txt)** — the string values for enums (room type, roles, permissions, …).

## 3. The system at a glance

| Layer | Technology |
|---|---|
| REST API | `https://alpingo.weroom.app/api` (Dio client, behind Cloudflare) |
| Real-time | Socket.IO v4 — namespaces `/rooms`, `/clubs`, `/messages`, `/notifications` |
| Voice/audio | LiveKit (WebRTC); the room-join response returns a LiveKit `url` + `token` |
| Auth | Phone → OTP (WhatsApp/SMS) → `accessToken` + `refreshToken` (Bearer) |
| Other | Firebase (App Check / FCM / Analytics), Cloudflare Turnstile, RevenueCat |

**Response envelope:** `{ "success": true, "data": ... }`
**Error envelope:** `{ "success": false, "error": { "message", "code", "statusCode" }, "timestamp", "path" }`
**Rate limit:** ~100 requests / 60s.

Feature areas covered: auth, rooms (create/join/control/chat/music/games/spatial),
room moderation (ban/kick/mute/raise-hand/invite-to-speak/…), users (profile/follow/block/
suggestions), clubs, private messages & calls, uploads, notifications, safety/reports.

## 4. How this was produced

- The APK set (`.apks`) was unpacked and the Flutter engine + `libapp.so` extracted.
- `libapp.so` is a Dart AOT snapshot (Dart 3.14). It was decompiled with **Blutter**
  (the `cristan/blutter` fork, which supports the Dart 3.13+ unified snapshot format).
- Endpoints, verbs, request bodies, response models and enum values were extracted from the
  decompiled `repository` and `model` classes (their `fromJson` constructors and the
  `ApiClient` calls).

This is **interoperability/understanding research on a shipped binary** — standard
reverse-engineering. It did **not** bypass App Check, Turnstile or certificate pinning, and
it did **not** access production systems or any user data.

## 5. Important caveats for the developer

1. **Static, not live-verified.** Field *names* and *shapes* are confirmed from the code, but
   exact value types (string/int/bool), which fields are required vs optional, and some
   server behaviours should be confirmed against a real authorized session before you rely on them.
2. **Auth is the hard wall.** `/auth/login` is protected by **Firebase App Check** + **Cloudflare
   Turnstile**, and the app uses **certificate pinning**. A non-official client therefore
   *cannot* log in or register against production without defeating those protections. This repo
   does not do that and does not explain how to. A real third-party/desktop client needs a
   **sanctioned session** from WeRoom (e.g. an official device-link/QR flow, or a test
   environment) — not a workaround.
3. Note from the code: the **protected** endpoints carry only a `Bearer` token (App Check is on
   `/auth/login` only). This is an observation, not an invitation to source a token by
   circumventing the app.

## 6. Status & legal

- **Keep this repository private.** WeRoom's Terms prohibit reverse engineering and automation,
  and any public distribution or publication was explicitly made conditional on WeRoom's prior
  written approval and pre-release review. Share it only with a developer you engage directly
  (add them as a repo collaborator).
- This is research/documentation. Building and operating a client against WeRoom's live service
  still depends on WeRoom providing a sanctioned, authorized way to do so.

---
*Generated from static analysis on 2027-01-01. Owner: @darhous.*
