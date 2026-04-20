This page is used to keep track of my own progress, please ignore :smile: 

### Changes to do ASAP

- [ ] **#1 - `PIN_MESSAGES` permission (`1 << 51`) missing from bitflags**
  Active since Jan 12, 2026. Bots calling pin/unpin without this explicit permission receive a 403. The bitflag doesn't exist in the library so bots can't even request it.
  `MANAGE_MESSAGES` no longer grants pin/unpin.

- [ ] **#2 - `BYPASS_SLOWMODE` permission (`1 << 52`) missing from bitflags**
  Active since Feb 23, 2026. New permission split from `MANAGE_MESSAGES`, `MANAGE_CHANNEL`, and `MANAGE_THREADS`. Entirely absent from the permission builder.

- [ ] **#3 - `CREATE_GUILD_EXPRESSIONS` (`1 << 43`) and `CREATE_EVENTS` (`1 << 44`) now require explicit bot permission**
  Active since Feb 23, 2026. Bots creating emoji, stickers, or scheduled events without these explicit permissions now receive 403s. Both are missing from the permission builder.

- [ ] **#4 - Paginated pin endpoints - library uses deprecated routes**
  Old routes deprecated June 25, 2025. Migrate before Discord removes them:
  - `GET /channels/{id}/pins` → `GET /channels/{id}/messages/pins`
  - `PUT /channels/{id}/pins/{message.id}` → `PUT /channels/{id}/messages/pins/{message.id}`
  - `DELETE /channels/{id}/pins/{message.id}` → `DELETE /channels/{id}/messages/pins/{message.id}`

- [ ] **#5 - `Request Guild Members` rate limit not handled**
  Active since Oct 1, 2025. Requesting all members (`limit: 0`, empty `query`) is rate-limited to 1 request per guild per bot every 30 seconds. Exceeding it returns a `RATE_LIMITED` gateway event which the library silently ignores.

- [ ] **#6 - Community invites response format changed**
  Active since Feb 5, 2026. `Get Channel Invites` now returns partial role objects - code reading role fields beyond `id`, `name`, `position`, `color`, `colors`, `icon`, `unicode_emoji` will get `nil`. Types need updating.

- [ ] **#7 - `attachment_size_limit` missing from interaction payload types**
  Active since April 2025. Interaction payloads include `attachment_size_limit` (varies by guild boost/Nitro). Missing from the interaction type definitions.

- [ ] **#8 - `message_snapshots` / message forwarding not implemented**
  Forwarded messages arrive with a `message_snapshots` array that the library doesn't parse - bots silently lose all forwarded content. `message_reference.type = FORWARD` also unhandled.
  As of April 14, 2026: forwarding without message content access returns error `160014`.
  > `TODO` comment exists at `packages/classes/src/message/message.luau:701`

### Important changes

- [ ] **#9 - ~38 gateway events defined but never dispatched by the Bot class**
  The single biggest usability gap. Bots cannot subscribe to any of the following through the public API:
  - Reactions: `MessageReactionAdd`, `MessageReactionRemove`, `MessageReactionRemoveAll`, `MessageReactionRemoveEmoji`
  - Threads: `ThreadCreate`, `ThreadUpdate`, `ThreadDelete`, `ThreadListSync`, `ThreadMemberUpdate`, `ThreadMembersUpdate`
  - Entitlements: `EntitlementCreate`, `EntitlementUpdate`, `EntitlementDelete`
  - Guild: `GuildAuditLogEntryCreate`, `GuildEmojisUpdate`, `GuildStickersUpdate`, `GuildIntegrationsUpdate`, `GuildMembersChunk`, `GuildRoleCreate`, `GuildRoleUpdate`, `GuildRoleDelete`
  - Scheduled Events: `GuildScheduledEventCreate`, `GuildScheduledEventUpdate`, `GuildScheduledEventDelete`, `GuildScheduledEventUserAdd`, `GuildScheduledEventUserRemove`
  - Integrations: `IntegrationCreate`, `IntegrationUpdate`, `IntegrationDelete`
  - Invites: `InviteCreate`, `InviteDelete`
  - Misc: `PresenceUpdate`, `TypingStart`, `VoiceStateUpdate`, `VoiceServerUpdate`, `WebhooksUpdate`, `StageInstanceCreate`, `StageInstanceUpdate`, `StageInstanceDelete`, `Resumed`
  - Polls: `MessagePollVoteAdd`, `MessagePollVoteRemove`
  - Auto-Mod: `AutoModerationRuleCreate`, `AutoModerationRuleUpdate`, `AutoModerationRuleDelete`, `AutoModerationActionExecution`
  - Commands: `ApplicationCommandPermissionsUpdate`

- [ ] **#10 - Role `colors` field missing (gradient roles)**
  Gradient roles are widely used. Missing `colors` array field on the role object and class means incomplete data for any guild using them. `color` is deprecated upstream; `colors` is the replacement.
  `ENHANCED_ROLE_COLORS` guild feature flag also missing from the guild features type union.

- [ ] **#11 - User `primary_guild` field missing (guild tags)**
  New `primary_guild` field on user objects (1–4 character badge). Missing from the user class and API types.

- [ ] **#12 - Search Guild Messages endpoint not implemented**
  Added March 19, 2026. `GET /guilds/{guild.id}/messages/search`
  Filters: content, author, channel, mentions, attachments, embeds. Sort by timestamp or relevance.
  Requires `READ_MESSAGE_HISTORY` + `MESSAGE_CONTENT` privileged intent. Error code `110000` for index-not-ready.

- [ ] **#13 - Get Guild Role Member Counts endpoint not implemented**
  Added December 9, 2025. Simple endpoint - returns member count per role for a guild.

- [ ] **#14 - Modify Current Member missing `banner`, `avatar`, `bio` fields**
  Added September 10, 2025. `PATCH /guilds/{guild.id}/members/@me` now accepts these three fields. Missing from the REST type for `ModifyCurrentMember`.

- [ ] **#15 - Context menu command limit not updated (5 → 15 per type)**
  Limit for User Commands and Message Commands increased from 5 to 15 per application per type (March 3, 2026). Any validation enforcing the old limit of 5 needs updating.

### Trivial changes

- [ ] **#16 - Soundboard - entire feature area absent**
  7 REST endpoints, 5 gateway events, new types, and 2 new permissions. All missing.

  **Endpoints:**
  - `POST /channels/{id}/send-soundboard-sound`
  - `GET /soundboard-default-sounds`
  - `GET /guilds/{id}/soundboard-sounds`
  - `GET /guilds/{id}/soundboard-sounds/{sound.id}`
  - `POST /guilds/{id}/soundboard-sounds`
  - `PATCH /guilds/{id}/soundboard-sounds/{sound.id}`
  - `DELETE /guilds/{id}/soundboard-sounds/{sound.id}`

  **Gateway events:** `GUILD_SOUNDBOARD_SOUND_CREATE`, `GUILD_SOUNDBOARD_SOUND_UPDATE`, `GUILD_SOUNDBOARD_SOUND_DELETE`, `GUILD_SOUNDBOARD_SOUNDS_UPDATE`, `VOICE_CHANNEL_EFFECT_SEND`

  **New type - `SoundboardSound`:** `sound_id`, `name`, `volume`, `emoji_id`, `emoji_name`, `guild_id`, `available`, `user`

  **Permissions:** `USE_SOUNDBOARD`, `USE_EXTERNAL_SOUNDS`

- [ ] **#17 - Components V2 - 7 new message components not implemented**
  Opt-in via message flag `IS_COMPONENTS_V2` (`1 << 15`). Existing messages unaffected.

  | Component | Purpose |
  |---|---|
  | `Section` | Combines text with an accessory component |
  | `Container` | Customizable accent color wrapper |
  | `Separator` | Visual spacing / divider |
  | `Text Display` | Markdown-enabled text block |
  | `Thumbnail` | Image inside a section |
  | `Media Gallery` | Image/video grid |
  | `File` | Embedded attachment display |

  When flag is set: `content`, `embeds`, `poll`, `stickers` all disabled. Max 40 total components.
  No builders or API types exist for any of these.

- [ ] **#18 - New modal components not implemented**
  All modal-only. ActionRow + TextInput still works for now.

  | Component | Added | Notes |
  |---|---|---|
  | `Label` | Aug 25, 2025 | Replaces ActionRow in modals; wraps Text Input or Select |
  | String Select in modals | Aug 25, 2025 | Must be inside Label; `required` supported |
  | User/Role/Mentionable/Channel Select in modals | Sept 10, 2025 | Must be inside Label |
  | Text Display in modals | Sept 10, 2025 | Top-level, markdown |
  | `File Upload` | Oct 15, 2025 | 0–10 files, configurable min/max |
  | `Radio Group` | Feb 12, 2026 | Single-selection; must be in Label |
  | `Checkbox Group` | Feb 12, 2026 | Multi-selection with min/max values; must be in Label |
  | `Checkbox` | Feb 12, 2026 | Boolean toggle; must be in Label |

  `ActionRow + TextInput` deprecated in favour of `Label` for accessibility.

- [ ] **#19 - New community invite endpoints not implemented**
  Added January 13, 2026. Only relevant for invite-gating / community bots.
  - `GET /channels/{id}/invites/target-users` - get allowed users
  - `PATCH /channels/{id}/invites/target-users` - update allowed users
  - `GET /channels/{id}/invites/target-users/job-status` - check CSV processing status
  - `Create Channel Invite` gained `target_users_file` (CSV) and `role_ids` parameters

- [ ] **#20 - SKU / Subscription endpoints missing**
  `Entitlement` object and events already exist in the library. Missing:
  - `GET /applications/{id}/skus`
  - Subscription management endpoints
  Only relevant for monetized apps.

- [ ] **#21 - Server-side message moderation endpoints**
  Added February 20, 2026. Two endpoints for modifying application-scoped moderation metadata on game DMs and lobby messages. Discord Social SDK integration - very niche for this library's use case.

- [ ] **#22 - Slack/GitHub webhook execution not implemented**
  Endpoint URLs declared in the endpoint enum but no implementation functions in `webhook.luau`. Low demand but easy win.

- [ ] **#23 - Remove dead Guild Create endpoint**
  `POST /guilds` was removed July 28, 2025. The endpoint is still in the library - it will 403 if called. Cleanup only.

---

### Long Term Changes

- [ ] **#24 - Voice implementation (DAVE E2EE protocol)**
  The `voice` package is an empty stub (`@unreleased`). Any implementation now **must** use the DAVE protocol - non-E2EE voice calls are rejected as of March 1, 2026.
  Requires: gateway voice state flow, separate voice WebSocket, UDP audio stream, Opus encoding, DAVE E2EE crypto layer.