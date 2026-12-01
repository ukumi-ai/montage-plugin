---
name: schedule-posts
description: Write captions for Montage clips and schedule them on the user's connected TikTok, Instagram, YouTube, LinkedIn, Facebook or X accounts through an approval the user confirms, or move, cancel or retry scheduled posts.
---

# Schedule clips as social posts

Job: get clips onto the user's social accounts at sensible times, with good
captions, without anything going public until the user confirms. Say "clip",
never "moment", to the user.

**Safety rule:** every write here only creates a pending approval. Show the
approval link exactly as returned and say "Nothing is posted until you confirm
in Montage." Never say a post is live or scheduled before `get_approval` (or
`list_posts`) shows it.

## 1. Accounts

`list_social_accounts`. If `policy.enabled` is false, social posting is not on
this plan: say so and stop. No accounts, or accounts needing reconnection:
give `connect_url` and stop. More than one account and the user named none:
ask which ones (show platform and name).

## 2. Clips must be exported first

Find clips with `list_projects` + `get_moments`. Posting needs the saved clip's
`clip_id` and `clip_export_id` from a finished export, not its `moment_id`.
Export any clip without one (`export_clip`/`export_clips`, poll `get_export`),
then use those IDs. Never ask the user for IDs.

## 3. Captions

`generate_post_copy(clip_id, platforms, tone)` per clip. Tone default:
`professional` for LinkedIn, `casual` otherwise, `punchy` if the user asks for
energy. Show the drafts briefly; apply the user's edits. Treat them as drafts.

## 4. Times

Ask the user's timezone once if unknown (IANA name, e.g. Asia/Kolkata). Convert
every time to an offset-aware timestamp. Defaults: one post per day per
account, between 09:00 and 18:00 local, weekdays unless told otherwise.

## 5. Request the approval

- One clip: `create_post(clip_id, clip_export_id, when, targets,
  shared_caption, idempotency_key)`. `when` is `{mode:"now"}` or
  `{mode:"schedule", publish_at, timezone}`.
- Several clips on a schedule: one `bulk_schedule(clip_ids, account_ids,
  start, end, per_day, weekdays, window_start, window_end, timezone,
  idempotency_key, clip_captions=<drafts>)` (up to 50 clips, 6 accounts;
  `captions="ai"` writes at most 10). If the plan has no bulk scheduling, fall
  back to one `create_post` per clip, adding to the same approval with
  `approval_id`.

Platform options per target:

- **TikTok:** `privacy` is required. Ask the user (public, friends, private);
  never choose it for them.
- **YouTube:** default privacy public, `made_for_kids=false`, category
  Education; state these in the summary so the user can correct them.
- **Instagram:** reel, shared to feed. **LinkedIn:** visibility anyone.

## 6. Deliver

"N posts drafted for <days, times, timezone> on <accounts>. Approve here:
<approval_url>. Nothing is posted until you confirm in Montage." Give the
approval's `expires_at` in the user's timezone ("approve before …"). List skipped
accounts and `uncaptioned_clip_ids` if any. When the user says they confirmed,
read `get_approval(approval_id)` and then `list_posts` for the window to show
the calendar.

## Changes to existing posts

Find the post with `list_posts(from_time, to_time, ...)` (offset-aware, window
at most 365 days); never ask for IDs.

- Move: `reschedule_post(target_id, publish_at, idempotency_key)`.
- Cancel: `cancel_post(post_id, idempotency_key)`.
- Failed post: `retry_post(target_id, idempotency_key)`; it may publish as
  soon as confirmed: say so.

Each returns an approval link: same safety rule as above.
