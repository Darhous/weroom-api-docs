# WeRoom 2.1.1 — Unofficial API Documentation

Reverse-engineered notes on the WeRoom Android app (`com.loryana.meydan`, v2.1.1),
produced to brief a developer building a companion **WeRoom Desktop** client.

---

## 1. What is this?

WeRoom is a Flutter live **voice-chat** app (like Clubhouse). This repo documents its
backend API — endpoints, request/response shapes, data models, real-time events — so a
programmer can understand **how the app talks to its server** without starting from zero.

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
| REST API | `https://alpingo.weroom.app/api` (Dio client) |
| Real-time | Socket.IO v4 — namespaces `/rooms`, `/clubs`, `/messages`, `/notifications` |
| Voice/audio | LiveKit (WebRTC); the room-join response returns a LiveKit `url` + `token` |
| Auth | Phone → OTP (WhatsApp/SMS) → `accessToken` + `refreshToken` (Bearer) |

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

## 5. Note for the developer

Field **names** and **shapes** are confirmed from the code, but exact value types
(string/int/bool) and which fields are required vs optional should be confirmed against a
real session before you rely on them.

---
*Generated from static analysis on 2027-01-01. Owner: @darhous.*
