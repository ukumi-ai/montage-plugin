---
name: export-clips
description: Render saved Montage clips into downloadable video files (MP4) in the right shape for each platform, and optionally request a public share link.
---

# Export clips

Job: turn saved clips into finished files the user can download or share. Say
"clip", never "moment", to the user; tools still take `moment_id(s)`.

## 1. Find the clips

`list_projects(name=...)` then `get_moments(project_id)`; match clips by title
or "all clips from <recording>". Never ask for IDs. Ambiguous: show titles.

## 2. Choose options (defaults, do not ask)

- Saved clip settings are used: captions on by default, music off unless the
  clip has licensed music, audio cleanup as saved.
- Always pass `aspect`: 9:16 unless the user names a destination that needs
  another shape (4:5 for LinkedIn or Instagram feed, 16:9 for a YouTube video).
  An export with every option omitted can fail as `export_compile_rejected`;
  if one does, retry once with `aspect` set and a new key.
- Quality: saved choice, `1080p` if asked for "HD"; `4k` only if asked and the
  plan allows it.
- Unsaved edits still open in a browser tab are not included: say so if the
  user mentions editing just now.

## 3. Export

- One clip: `export_clip(moment_id, idempotency_key, ...)`.
- 2–20 clips: one `export_clips(moment_ids, idempotency_key, ...)`; more than
  20: batches of 20, each with its own key.
- After an interrupted response, reuse the same key and options to recover the
  jobs instead of starting new ones.
- Poll `get_export(job_id)` per job, honoring `retry_after_seconds`, max 10
  polls each. Keep `clip_id` and `clip_export_id` from each finished result:
  posting and share links need them, not the clip's `moment_id`.

## 4. Deliver

A table: clip title, status, download link (exactly as returned, "valid for
about an hour"), and `omitted_features` in plain words if any (e.g. a caption
style the plan does not include). A link that expired: call `get_export` again
for a fresh one; do not export again.

Per-clip failures in a batch: list them with the reason, keep the rest.
"Clip export isn't available yet" or a missing `clips:export` permission: say
so plainly and give the editor link to export from Montage instead.

## Share link (only when asked)

`create_share_link(clip_id, clip_export_id, idempotency_key)`. If it returns
`share_url`, give it. Otherwise show the approval link exactly as returned and
say: "Nothing is public until you confirm in Montage." When the user says they
confirmed, read `get_approval(approval_id)` and then give the link.

Next step line: "Want me to schedule these on your social accounts?"
