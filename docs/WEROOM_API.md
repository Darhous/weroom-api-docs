# WeRoom 2.1.1 — توثيق API غير رسمي

المصدر: تحليل ثابت (static) لـ `WeRoom-Live-Voice-Chat_2.1.1_apkcube.apks`، مع 13 طلب GET عام بدون حساب (6 للـ API و7 للموقع) بتاريخ 2027-01-01.

**درجات الثقة**

| الرمز | المعنى |
|---|---|
| ✅ | جربته على السيرفر وشفت الرد |
| 📦 | النص موجود حرفيًا داخل التطبيق |
| 🧩 | اتأكد من تفكيك الكود (Blutter): الفعل/الـ body/الربط ظاهر في الكود المفكّك |
| 🔶 | استنتاج غير مؤكد |

> تم تفكيك `libapp.so` بأداة Blutter (فرع `cristan/blutter` لدعم Dart 3.14). الناتج في `analysis/blutter_out` (asm بأسماء الدوال، `pp.txt`). الأفعال وشكل الـ body اللي عليها 🧩 اتطلّعت من كود الـ repositories المفكّك.

## 1. البنية

| الجزء | القيمة | |
|---|---|---|
| Package | `com.loryana.meydan`، إصدار 2.1.1 (185)، Android 12L+ | 📦 |
| الواجهة | Flutter / Dart 3.14.2، Riverpod، go_router | 📦 |
| REST | `https://alpingo.weroom.app/api` (مكتبة Dio، خلف Cloudflare) | ✅ |
| Realtime | Socket.IO v4 (EIO=4) على `https://alpingo.weroom.app/socket.io/` | ✅ |
| الصوت والفيديو | LiveKit (WebRTC) بمكتبة `livekit_client` | 📦 |
| الميديا | `https://cdn.weroom.app`، وقديم `https://cdn-meydan.loryana.com` | 📦 |
| خدمات تانية | Firebase (FCM, App Check, Analytics, Crashlytics)، RevenueCat، YouTube iframe للموسيقى | 📦 |
| روابط التطبيق | `weroom://open` و `https://weroom.app/?room=` / `profile` / `club` / `event` / `conversation` | ✅ |

موقع `weroom.app` صفحة تعريفية (Next.js). `/login` بيرجع 404، فمالقتش نسخة ويب للغرف.

## 2. شكل الردود ✅

```json
{"success": true, "data": {}}
```
```json
{"success": false,
 "error": {"message": "Unauthorized", "code": "UNAUTHORIZED", "statusCode": 401},
 "timestamp": "2027-01-01T13:55:35.151Z", "path": "/api/rooms/feed"}
```

- حد الطلبات: 100 في نافذة تقريبًا 60 ثانية (`x-ratelimit-limit / remaining / reset`) ✅
- القوائم بتتقسم بـ cursor: `cursor`, `limit`, `nextCursor`, `hasMore` 📦

## 3. تسجيل الدخول

1. `GET /auth/login-security` ✅ ← `{"turnstileEnabled": false, "widgetUrl": null}` (وقت الفحص)
2. لو Turnstile شغال: تتعرض صفحة `GET /auth/turnstile` ✅ في WebView، والناتج يتبعت في header `X-Turnstile-Token` 🧩
3. `POST /auth/login` 🧩 — الدالة `ApiClient.postWithHeaders`، body فيه `{"phone": "..."}`، ومعاه **headers**: `X-OTP-Channel` (قيمته `whatsapp`، وSMS احتياطي)، `X-Firebase-AppCheck`، و`X-Turnstile-Token` لو مفعّل. الرد ← `otpId` و`smsFallbackOtpId`.
4. `POST /auth/verify` 🧩 — الدالة `verifyOtp`، body فيه `{"otpId": "...", "code": "..."}` ← `accessToken` و `refreshToken`.
5. مستخدم جديد: `/auth/complete-profile`، وفحص الاسم `/users/…/check-username` 🔶
6. تجديد: `POST /auth/refresh` 🧩 — خروج: `/auth/logout` 📦

| Header | |
|---|---|
| `Authorization: Bearer <accessToken>` | 🧩 على كل الطلبات المحمية (`ApiClient.get/post/...`) |
| `X-OTP-Channel`, `X-Turnstile-Token`, `X-Firebase-AppCheck` | 🧩 على `/auth/login` **بس** (مش على باقي الطلبات) |
| `Idempotency-Key` | 📦 |

فيه كمان هوية جهاز (`deviceId`، خدمة `DeviceIdentityService`) وأخطاء `DEVICE_BANNED` و `DEVICE_SESSION_INVALID`.

### ⚠️ نقطة حاسمة عن App Check (اتأكدت 🧩)
header `X-Firebase-AppCheck` بيتحط على طلب `/auth/login` **تحديدًا** (جوه `_requestOtp`)، مش على باقي الطلبات. يعني ده بوابة مكافحة bots عند تسجيل الدخول: الـ token بييجي من Firebase App Check (Play Integrity) وبيثبت إن الطلب من التطبيق الأصلي على موبايل حقيقي. عميل كمبيوتر مايقدرش يولّده. **لسه محتاج تجربة دخول حقيقية نعرف هل السيرفر بيرفض `/auth/login` من غير الـ token ولا بيقبله** (وقت الفحص `turnstileEnabled=false`، فممكن يكون مخفّف). لو بيرفض، مفيش دخول سليم من عميل مستقل من غير موافقة WeRoom.

أخطاء: `OTP_INVALID` `OTP_EXPIRED` `OTP_ALREADY_USED` `OTP_ATTEMPTS_EXCEEDED` `OTP_REQUEST_INVALID` `REFRESH_TOKEN_INVALID` `AUTH_REQUIRED` `ACCOUNT_DISABLED` `ACCOUNT_SUSPENDED`

### ⚠️ Firebase App Check
الدالتان `_requestOtp` و `_mobileAppCheckToken` في نفس ملف الكود، فغالبًا التطبيق بيرفق App Check (Play Integrity) مع طلب الكود. الـ token ده بيثبت إن الطلب جاي من التطبيق الأصلي على موبايل، وعميل الكمبيوتر مايقدرش يطلعه. **مش معروف هل السيرفر بيرفض الطلب من غيره ولا لأ.** ده أهم سؤال مفتوح في المشروع.

## 4. REST

المقاطع كلها 📦، أما تركيبها مع `{id}` فـ 🔶.

### جدول الأفعال (اتطلّع من كود الـ repositories المفكّك 🧩)
أهم الدوال وأفعالها — القائمة الكاملة في [weroom_endpoints_verbs.txt](weroom_endpoints_verbs.txt).

| الفعل | الدالة / المسار |
|---|---|
| **auth** | `GET botProtectionConfig` = `/auth/login-security` · `POST /auth/login` (postWithHeaders) · `POST verifyOtp` = `/auth/verify` |
| **غرف GET** | `fetchFeed` `/rooms/feed` · `getRoom` · `getRoomChat` · `getRoomAccess` `/access` · `getModeratorHistory` · `getLinkPreview` `/link-previews` |
| **غرف POST** | `fetchFeedUpdates` `/rooms/feed/updates` · `createRoom` `/rooms` · `joinRoom` · `leaveRoom` · `endRoom` · `raiseHand` · `lowerHand` · `joinStage` · `inviteToSpeak` · `approveSpeaker` · `acceptSpeakerInvite` · `moveToAudience` · `muteSpeaker` · `promoteToModerator` · `demoteModerator` · `banUser` · `kickUser` · `enableCamera` · `disableCamera` · `closeParticipantCamera` · `sendRoomChat` · `requestPrivateRoom`/`inviteToPrivateRoom`/`accept|decline|cancelPrivateRoomInvite` |
| **غرف PATCH/DELETE** | `PATCH updateRoomSettings` · `DELETE deleteRoomChatMessage` |
| **موسيقى** | `GET state` · `POST command` (`/music/commands`) · `GET search` (`/music/search`) |
| **مستخدم GET** | `getMe` `/me` · `searchUsers` · `getUser` · `getUserByUsername` · `getSuggestions` · `getFollowRequests` · `getBlockedUsers` · `getConnectionPresence` · `getRoomInviteCandidates` · `checkUsernameAvailability` |
| **مستخدم POST** | `followUser` · `unfollowUser` · `blockUser` · `pokeUser` · `dismissSuggestion` · `matchContacts` `/users/contacts/match` · `resolveFollowRequest` |
| **مستخدم PATCH** | `updateProfile` · `updatePreferredLanguage` · `updatePrivateAccount` · `updateCallPreference` · `updateMessagesFromMutualsOnly` · `updatePokesFromFollowingOnly` · `updateStoryPushPreference` · `promoteProfilePhoto`/`removeProfilePhoto` (ForSession) — كلها على `/me/...` · `DELETE deleteAccount` · `DELETE removeFollower` |
| **رسائل** | `GET getConversations` · `GET getMessagesPage` · `POST createConversation` · `POST sendMessage` · `POST markConversationRead` · `PATCH setConversationMuted` · `DELETE deleteConversation` · `DELETE deleteMessage` |
| **مكالمات** | `POST start` · `GET getCall` · `POST accept` · `POST decline` · `POST ready` · `POST end` · `POST registerVoipToken` `/me/voip-token` |
| **نوادي** | `GET getAllClubs`/`getMyClubs`/`getClubDetails`/`fetchDiscoverFeed`/`getMembersPage`/`getAdmissions` · `POST createClub`/`joinClub`/`sendChat`/`inviteMember`/`resolveRequest` · `PATCH updateClub`/`updateMemberRole`/`setMemberTrusted`/`setChatMuted` · `DELETE deleteClub`/`leaveClub`/`removeMember`/`cancelRequest`/`revokeInvitation` |
| **رفع** | `uploadFile`/`uploadImage` = `POST /uploads/presign` (postMultipartForSession) ← `POST /uploads/confirm` |
| **أمان** | `POST submitReport` `/reports` |

### حقول الـ body / الرد (اتطلّعت من الكود 🧩)
القائمة الكاملة لكل دالة في [weroom_body_fields.txt](weroom_body_fields.txt). (`data` = غلاف رد Dio، و`queryParameters` = باراميترات GET — مش حقول body.) أهمها:

**المصادقة**
- `POST /auth/login` (body): `phone`, `language` — (+ headers: OTP-Channel `whatsapp`, AppCheck, Turnstile) ← `otpId`, `smsFallbackOtpId`
- `POST /auth/verify` (body): `otpId`, `code` ← `accessToken`, `refreshToken`, `user{id}`

**الغرف**
- `POST createRoom`: `title`, `topic`, `type`, `clubId`, `languageCode`, `gameLanguageCode`, `pinnedItem`, `chatPermission`, `handRaising`, `allowChat`, `allowVideo`, `allowWebListening`, `spatialEnabled`, `strictModerationEnabled`, `autoApproveSpeakers`, `showConversations`, `replayEnabled`, `showReplayOnProfile`
- `PATCH updateRoomSettings`: نفس حقول الإنشاء + `soundboardEnabled`
- `GET getRoom` (query): `listenerCursor`, `listenerLimit` · `GET getRoomChat` (query): `limit`
- `GET fetchFeed` (query): `limit`, `cursor`, `languageCode` · `POST fetchFeedUpdates`: `ids`
- أفعال المشاركين (`banUser` `kickUser` `moveToAudience` `muteSpeaker` `promoteToModerator` `demoteModerator` `inviteToSpeak` `approveSpeaker` `closeParticipantCamera` `inviteUserToRoom` `requestPrivateRoom` `inviteToPrivateRoom`): `userId`
- `POST raiseHand`: `autoApproved` · `POST sendRoomChat`: `content`, `imageUrl`
- `GET getRoomAccess` ← `status`, `type`, `error`, `code` · `GET getLinkPreview` (query): `url`

**الرسائل**
- `POST sendMessage`: `content`, `type`, `replyToId`, `mediaUrl`, `mediaDurationMs`, `mediaMode`
- `POST createConversation`: `targetUserId` · `PATCH setConversationMuted`: `isMuted`
- `GET getMessagesPage` (query): `beforeId`, `page`, `limit`
- رفع صور الشات: `preparePhotoView` {`requestId`, `sessionId`, `mediaUrl`} → `commitPhotoView`/`closePhotoView` {`sessionId`}

**النوادي**
- `POST createClub` / `PATCH updateClub`: `name`, `description`, `avatarUrl`, `languageCode`
- `PATCH updateMemberRole`: `userId`, `role` · `PATCH setMemberTrusted`: `userId`, `isTrusted`
- `POST sendChat`: `content`, `type`, `mediaUrl`, `mediaDurationMs` · `POST markChatRead`: `messageIds`
- `POST inviteMember`: `userId` · `PATCH setChatMuted`: `isMuted`
- `GET fetchDiscoverFeed` (query): `cursor`, `query`, `languageCode`, `collection`, `limit` · `getMembersPage`/`getAdmissionsPage` (query): `limit`, `cursor`, `q`

**الرفع** (تدفق مؤكد 🧩)
- `POST /uploads/presign`: `kind`, `contentType`, `sizeBytes` ← `uploadUrl`, `publicUrl`, `key` → رفع على `uploadUrl` → `POST /uploads/confirm`: `key`

**المستخدم**
- `PATCH updateProfile`: `name`, `username`, `bio`, `statusText`, `avatarUrl`
- `PATCH` إعدادات `/me`: `isPrivate` · `acceptsCalls` · `messagesFromMutualsOnly` · `pokesFromFollowingOnly` · `storyPushEnabled` · `preferredLanguage` (كل واحدة لوحدها)
- `POST matchContacts`: `phoneHashes` · `POST resolveFollowRequest`: `accept`/`reject`
- `PATCH promoteProfilePhoto`: `avatarUrl`, `avatarSourcePhotoId`
- `GET searchUsers` (query): `q`, `includeBlocked` · `GET getUser` (query): `view`, `card` · `GET checkUsernameAvailability` (query): `username` ← `available`
- `POST followUser`: `refreshSuggestions` · `POST dismissSuggestion`: `seenIds`
- `POST registerVoipToken`: `token`, `isPhysicalDevice`

### كائنات الرد (الـ models) — من دوال `fromJson` (🧩)
القائمة الكاملة في [weroom_models.txt](weroom_models.txt). أهمها:

**RoomModel** (46 حقل): `id`, `title`, `topic`, `type`, `status`, `isRadio`, `languageCode`, `hostId`, `host`, `clubId`, `clubName`, `clubAvatarUrl`, `club`, `avatarUrl`, `speakers[]`, `listeners[]`, `raisedHands[]`, `raisedHandsTotal`, `totalParticipants`, `participantsCount`, `listenersPagination{total,nextCursor,hasMore}`, `pinnedItem`, `allowChat`, `allowVideo`, `allowWebListening`, `spatialEnabled`, `soundboardEnabled`, `strictModerationEnabled`, `chatPermission`, `handRaising`, `autoApproveSpeakers`, `replayEnabled`, `showReplayOnProfile`, `showConversations`, `weScoreBadgesEnabled`, `maximumActiveCameras`, `cameraSettings`, `canJoinStageDirectly`, `viewerHasSpecialEntrance`, `createdAt`

**ParticipantModel** (14): `id`, `name`, `username`, `avatarUrl`, `role`, `weScoreBadge`, `isMuted`, `isCameraEnabled`, `isOnPhone`, `isFollowing`, `isFollowRequested`, `isFollowedBy`, `pokesFromFollowingOnly`, `raisedAt`

**UserModel** (36): `id`, `name`, `username`, `avatarUrl`, `bio`, `email`, `emailVerifiedAt`, `emailMarketingConsent`, `nameChangeAvailableAt`, `usernameChangeAvailableAt`, `preferredLanguage`, `isPrivate`, `isDeleted`, `isOnline`, `lastSeenAt`, `acceptsCalls`, `storyPushEnabled`, `messagesFromMutualsOnly`, `pokesFromFollowingOnly`, `canViewProfile`, `isFollowing`, `isFollowRequested`, `isFollowedBy`, `isBlocked`, `hasBlockedMe`, `activeRoom`, `giftLevel`, `karma`, `followersCount`, `followingCount`, `mutualsCount`, `mutualFriendsCount`, `mutualFriendsPreview`, `clubs[]`, `replays[]`

**ClubModel** (21): `id`, `name`, `description`, `avatarUrl`, `languageCode`, `creatorId`, `joinPolicy`, `startPermission`, `speakPermission`, `chatAccess`, `canAccessChat`, `isChatMuted`, `currentUserRole`, `currentUserAdmission`, `activeRoomsCount`, `members[]`, `rooms[]`, `lastChatMessage`, `nextMembersCursor`, `createdAt` · **ClubMemberModel**: `userId`, `role`, `isTrusted`, `user`

**MessageModel** (19): `id`, `conversationId`, `senderId`, `sender`, `content`, `headline`, `type`, `storyId`, `mediaUrl`, `mediaDurationMs`, `mediaMode`, `mediaViewsUsed`, `remainingViews`, `isRead`, `readAt`, `createdAt`, `linkPreview`, `replyTo`, `directCall` · **ConversationModel** (10): `id`, `participants[]`, `messages[]`, `unreadCount`, `canCall`, `isSystem`, `isReadOnly`, `isMuted`, `isMessageRequest`, `updatedAt`

**RoomChatMessage** (12): `id`, `roomId`, `senderId`, `sender`, `name`, `username`, `avatarUrl`, `giftLevel`, `weScoreBadge`, `content`, `imageUrl`, `createdAt`

**RoomMusicState** (9): `roomId`, `revision`, `serverTime`, `positionSeconds`, `playing`, `volume`, `available`, `current`, `queue[]` · **RoomMusicTrack**: `id`, `videoId`, `title`, `channelTitle`, `thumbnailUrl`, `durationSeconds`

**RoomSpatialState** (13): `roomId`, `sessionId`, `enabled`, `revision`, `settingsVersion`, `theme`, `themeRevision`, `musicPlaying`, `musicStartedAt`, `musicRevision`, `serverTime`, `participants[]` · **SpatialPerson**: `id`, `name`, `avatarUrl`, `isJoined`, `x`, `y`

**RoomGameModel** (24): `gameType`, `roomId`, `hostId`, `phase`, `minPlayers`, `maxPlayers`, `roundDurationSeconds`, `roundNumber`, `totalRounds`, `endsAt`, `players[]`, `drawerId`, `drawerName`, `word`, `wordOptions`, `wordHint`, `strokes`, `guesses`, `winnerIds`, `pieces`, `legalMoves`, `currentPlayerId`, `currentPlayerIndex`, `diceValue`

**DirectCallModel** (11): `id`, `conversationId`, `callerId`, `calleeId`, `caller`, `callee`, `type`, `status`, `createdAt`, `acceptedAt`, `endedAt` · **NotificationModel** (8): `id`, `type`, `title`, `body`, `isRead`, `createdAt`, `senderId`, `sender`

**KarmaModel** (WeScore): `score`, `percentile`, `profileScore`, `engagementScore`, `badge`, `nextBadge`, `weScoreBadgesEnabled` · **ClubEventModel**: `id`, `title`, `description`, `scheduledAt`, `repeat`, `club`, `creator`, `coHosts`, `attendees`, `isRsvped`, `rsvps`

### قيم الـ enums النصية (🧩)
| الحقل | القيم |
|---|---|
| `Room.type` | `OPEN` (عام) · `CLOSED` (خاص) · `SOCIAL` — غرف النادي تُنشأ كـ `OPEN` |
| `Room.chatPermission` | `EVERYONE` · `HOST_FOLLOWERS` · `TRUSTED_FOLLOWERS` · `OFF` |
| `Room.handRaising` | `EVERYONE` · `HOST_FOLLOWERS` · `OFF` |
| `Room.status` | `LIVE` · `CLOSED` |
| الدور (`role`) في الغرفة | `HOST` · `CO_HOST` · `MODERATOR` · `SPEAKER` · `LISTENER` |
| `Club.joinPolicy` | `OPEN` · `APPROVAL` · `INVITE_ONLY` |
| `Club.startPermission` / `speakPermission` / `chatAccess` | `EVERYONE` · `ALL_MEMBERS` · `MANAGERS` · `MODERATORS_CHOOSE` · `TRUSTED_MEMBERS` |
| دور عضو النادي | `OWNER` · `ADMIN` · `MEMBER` |
| حالة الطلب/الدعوة للنادي | `REQUEST` · `INVITATION` · `APPROVAL` |

الملف: [weroom_enums.txt](weroom_enums.txt).

### الغرف
| المسار | الوظيفة |
|---|---|
| `/rooms` | إنشاء / قائمة |
| `/rooms/feed` ✅ (401 بدون token)، `/rooms/feed/updates` | الصفحة الرئيسية |
| `/rooms/{id}` | تفاصيل الغرفة |
| `/rooms/{id}/access`، `/preview` | صلاحية الدخول / معاينة |
| `/rooms/{id}/join`، `/leave`، `/end` | دخول / خروج / إنهاء |
| `/rooms/{id}/raise-hand`، `/lower-hand` | رفع اليد |
| `/rooms/{id}/join-stage`، `/move-to-audience` | طلوع / نزول |
| `/rooms/{id}/approve-speaker`، `/accept-speaker-invite` | قبول متحدث |
| `/rooms/{id}/invite-user`، `/mute`، `/kick`، `/ban`، `/promote`، `/demote` | إدارة |
| `/rooms/{id}/moderator-history`، `/settings` | السجل / الإعدادات |
| `/rooms/{id}/chat` | شات الغرفة |
| `/rooms/{id}/camera/enable`، `/disable`، `/close` | الكاميرا |
| `/rooms/{id}/music`، `/music/commands`، `/music/search` | الموسيقى |
| `/rooms/radio` | الراديو |
| `/rooms/private-invites`، `/{id}/accept`، `/decline` | الدعوات الخاصة |

حقول: `roomId` `title` `topic` `visibility` `hostId` `coHostIds` `participants` `participantsCount` `listenersCount` `speakersCount` `allowChat` `allowReplay` `handRaisedAt` `raisedAt` `isMuted` `isOnPhone` `hasSpeakerInvite` `canPublish` `canJoinStageDirectly` `soundboardEnabled` `spatialEnabled` `strictModerationEnabled` `mutualsOnly`

أدوار: `HOST` `CO_HOST` `MODERATOR` `SPEAKER` `LISTENER`

أخطاء: `ROOM_NOT_FOUND` `ROOM_ENDED` `ROOM_CLOSED` `ROOM_BANNED` `ROOM_KICKED` `ROOM_NOT_ACTIVE` `LIVEKIT_CONFIGURATION_MISSING`

### المستخدمون
`/users/{id}` · `/users/by-username/{username}` · `/users/search` · `/users/suggestions` · `/users/suggestions/page` · `/users/blocked/list` · `/users/contacts/match` · `/users/…/follow/{id}` · `/unfollow/{id}` · `/block` · `/poke` · `/mutual-friends` · `/connections` · `/connections/presence` · `/connections/room-invite-candidates` · `/me/followers/` · `/me/follow-requests` · `/me/follow-requests/count` · `/me/email` · `/me/email/verify` · `/me/push-token` · `/me/voip-token` · `/profile-photos`

### الرسائل
`/messages/conversations` · `/messages/conversations/{id}` · `/messages/conversations/unread-count` · `/messages/{id}` · `/read` · `/reply` · `/media` · `/notification-preference`

### المكالمات
`/messages/calls/{id}` مع `/accept` `/decline` `/cancel` `/end` `/ready` (🔶 التركيب) · `/call-transcripts/` · أخطاء: `CALL_ALREADY_ACTIVE` `CALL_FORBIDDEN` `USER_BUSY` `LINE_BUSY`

### النوادي والأحداث
`/clubs` · `/clubs/{id}` · `/clubs/discover` · `/clubs/mine/list` · `/members` · `/members/page` · `/members/role` · `/members/trust` · `/admissions` · `/join-request` · `/invite-candidates` · `/calls` · `/events` · `/events/{id}` · `/rsvp`

### الباقي
- إشعارات: `/notifications` · `/notifications/read-all` · `/notifications/unread-count`
- ستوري: `/stories` · `/stories/archive` · `/story-highlights` · `/view` · `/viewers` · `/like` · `/vote`
- رفع: `/uploads/presign` ← رفع مباشر ← `/uploads/confirm` (🔶 الترتيب) · `/uploads/message-image`
- هدايا: `/gifts/config` · `/availability` · `/wallet` · `/send` · `/history` · `/levels/me` · `/rooms/` · `/purchases/` · `/requests/` · `/payout-account`
- عام: `/mobile/config` ✅ · `/link-previews` · `/chat/emojis` · `/chat/gifs` · `/translate` · `/reports`

## 5. Socket.IO

الاتصال ✅: `pingInterval` 25000، `pingTimeout` 20000، `maxPayload` 65536، وترقية لـ websocket.

الـ namespaces اتأكدت 🧩: `/rooms` `/clubs` `/messages` `/notifications` (كل واحد له دالة `connectToX`)، transport `websocket`، والمصادقة بـ `token` في الـ handshake auth.

أسماء الأحداث كلها 📦، والاتجاه 🔶 من معنى الاسم:

| المجموعة | من العميل | من السيرفر |
|---|---|---|
| الصفحة الرئيسية | `hallway:join` | `room:list-updated` `speaker:hallway` |
| الغرفة | `room:join` `room:leave` | `room:joined` `room:subscribed` `room:user-joined` `room:user-left` `room:settings-updated` `room:participant-profile-updated` `room:ended` |
| الإدارة | | `room:kicked` `room:banned` `room:user-kicked` `room:user-banned` `room:moderator-action` `role:changed` `moderation:warning` `moderation:suspended` |
| المتحدثون | `participant:phone-state` `camera:toggle` | `hand:raised` `hand:lowered` `speaker:active` `speaker:invited` `speaker:muted` `speaker:unmute-requested` `participant:phone-state-changed` `camera:changed` |
| الشات والتفاعل | `reaction:send` `soundboard:send` | `room:chat-message` `room:chat-message-deleted` `reaction:received` `soundboard:received` `room:support-gift` |
| الترجمة النصية | `transcript:update` | `transcript:updated` |
| الموسيقى | | `music:state` `radio:changed` |
| التصويت | `poll:create` `poll:vote` `poll:state-request` `poll:participants-request` | `poll:state` |
| المكاني | `spatial:move` `spatial:theme` `spatial:music` `spatial:state-request` | `spatial:state` `spatial:moved` |
| الألعاب | `game:create` `game:join` `game:leave` `game:start` `game:stop` `game:guess` `game:word-select` `game:ludo-roll` `game:ludo-move` `game:stroke` `game:undo` `game:clear` `game:state-request` | `game:state` `game:canvas-clear` `game:canvas-undo` |
| الرسائل | `conversation:join` `conversation:leave` `conversation:typing` | `message:new` `message:deleted` `message:media-state` `messages:read` `messages:ready` `conversation:updated` `conversation:notification-preference` `presence:changed` |
| النوادي | `club:join` `club:leave` | `club:message-new` `club:chat-message` `club:chat-read` `club:chat-notification-preference` |
| المكالمات | | `call:incoming` `call:accepted` `call:ended` |
| المستخدم | | `notification:new` `notifications:updated` `user:relationships-updated` `user:profile-privacy-updated` `user:unavailable` `story:feed-updated` |

## 6. دورة دخول الغرفة (اتأكدت 🧩)

1. `POST /rooms/{id}/join` ← بيانات الغرفة، وجواها بيانات LiveKit: حقلين `url` و`token` (الكود بيقراهم ويمرّرهم لـ `Room.connect(url, token, connectOptions)` من `livekit_client`).
2. Socket: namespace `/rooms` بـ `token`، حدث `room:join` ← `room:joined` وقائمة المشاركين.
3. الاتصال بـ LiveKit بالـ `url` و`token`. المستمع يستقبل الصوت فقط.
4. الطلوع: `raise-hand` ← موافقة ← `role:changed` ← نشر المايك. صلاحية النشر بيحددها السيرفر (`canPublish`).
5. الخروج: `/leave` + `room:leave` + قطع LiveKit.

## 7. عميل الكمبيوتر

**المقترح:** Electron + React + TypeScript، مع `livekit-client` و `socket.io-client` الرسميتين. نفس بروتوكولات التطبيق، فمفيش حاجة في الصوت محتاجة تتكتب من الصفر. الطلبات تخرج من الـ main process، والـ tokens تتخزن بـ `safeStorage`.

| المرحلة | المحتوى |
|---|---|
| 0 | حسم App Check (تجربة دخول) — الأفعال والـ body بقوا معروفين 🧩 |
| 1 | دخول + قائمة الغرف + استماع |
| 2 | رفع اليد + مايك + شات + تفاعلات |
| 3 | رسائل + إشعارات + أدوات المشرف + اختصارات |
| 4 | نوادي وأحداث وموسيقى |

خارج النطاق المقترح: الهدايا والشراء والسحب (مرتبطة بفلوس حقيقية ومتجر Google).

## 8. المخاطر

- [شروط WeRoom](https://weroom.app/en/terms) بتمنع صراحة الهندسة العكسية والأتمتة والـ scraping، والحظر ممكن يشمل الحساب والجهاز والاتصال.
- لو السيرفر بيفرض App Check، مفيش طريق سليم للدخول من عميل مستقل غير موافقة WeRoom. التحايل عليه (تزوير أو نقل tokens) مش ضمن المشروع.
- الـ API غير معلن وممكن يتغير في أي تحديث.

## 9. اللي اتحلّ واللي لسه ناقص

**اتحلّ بتفكيك Blutter 🧩:**
- ✔ الفعل (GET/POST/PATCH/DELETE) لكل دالة repository — جدول القسم 4 و[weroom_endpoints_verbs.txt](weroom_endpoints_verbs.txt).
- ✔ body الدخول: `/auth/login` بـ `phone` + headers (OTP-Channel/AppCheck/Turnstile)، `/auth/verify` بـ `otpId`+`code`.
- ✔ حقول LiveKit في رد الدخول: `url` + `token` → `Room.connect`.
- ✔ الـ socket namespaces الأربعة + المصادقة بـ `token`.

- ✔ حقول الـ body/الرد لكل دالة repository — [weroom_body_fields.txt](weroom_body_fields.txt).
- ✔ كائنات الرد المتداخلة (RoomModel, UserModel, ClubModel, MessageModel, ...) — القسم أعلاه و[weroom_models.txt](weroom_models.txt).

- ✔ قيم الـ enums النصية (`type`, `chatPermission`, `handRaising`, `role`, `joinPolicy`, صلاحيات النادي) — القسم أعلاه و[weroom_enums.txt](weroom_enums.txt).

**لسه ناقص:**
- أنواع القيم الدقيقة (string/int/bool) لكل حقل، والحقول الاختيارية مقابل الإجبارية — محتاج قراءة أعمق للـ asm أو التقاط حي.
- **هل السيرفر بيفرض App Check على `/auth/login` فعلًا** — ده السؤال الوحيد الفاصل للمشروع، ومحتاج تجربة دخول حقيقية (مش تفكيك). لو بيفرضه، العميل المستقل محتاج موافقة WeRoom.

### حالة Blutter (2027-01-01) — ✅ تمّت
- التطبيق Dart 3.14.2 بـ snapshot موحّد (`_kDartSnapshotData`)؛ اتفكّك بفرع `cristan/blutter` (فيه دعم Dart 3.13+).
- اتبنى على Ubuntu/WSL (gcc-13 + ICU/Capstone محليًا بدون root). الناتج: `analysis/blutter_out/` — `asm/` (دوال بأسماءها)، `pp.txt`، `objs.txt`، `blutter_frida.js` (لو حبينا تحليل ديناميكي لاحقًا).
