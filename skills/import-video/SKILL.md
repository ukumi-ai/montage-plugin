---
name: import-video
description: Import a video into Montage from a Google Drive or Dropbox link, report when it is ready to use, resume an upload that stopped, or check an upload's progress.
---

# Import a video

Job: get the user's recording into Montage and tell them, in plain words, when
it is usable and what to do next. Say "clip", never "moment", to the user.

## 1. Get a supported link

- Only Google Drive links shared as "Anyone with the link" and Dropbox share
  links work. YouTube, direct file URLs and local files are rejected: ask for a
  Drive or Dropbox link instead of trying them.
- No link yet: ask for one. That is the only question this skill needs.
- "Is my upload done?" without a workflow ID: find the recording with
  `list_projects(name=...)` and read its state; never ask for an ID.

## 2. Start the upload

`upload_video(video_url, idempotency_key, project_name=<optional>)`. Keep the
returned workflow_id. After an interrupted response, call again with the SAME
key and arguments; that returns the same run.

If a previous upload is still running and this one is refused for capacity,
read `get_upload_capacity` and show its `user_message`.

## 3. Wait for it

Poll `get_upload_status(workflow_id)` honoring `retry_after_seconds`, at most
10 times. Give short progress lines (downloading, checking the video,
analysing). `state` outranks transport `status`: stop on ready, blocked or
failed. If still running after 10 polls, say so and tell the user to ask
"is my upload done?" later; keep the workflow ID.

## 4. Report readiness

On `state=ready`, read `get_project` and `get_video_validation` and the first
page of `get_transcript`. Report in one or two lines:

- name, duration, orientation (as played), speech detected or not;
- a next step that fits the video:
  - under ~2 minutes: "Want me to turn it into a Short?" (one clip);
  - longer talking video: "Want the best clips, a summary, or posts from it?";
  - `ready_for_clipping=false` / transcript `no_usable_speech`: "This video has
    no usable speech. I can describe what's on screen; clips on silent footage
    aren't available here yet."

## Stops and recovery

Show `user_guidance` / `user_message` in the user's words. Never silently retry
a rejected file.

- **usage_limit_reached:** explain the allowance in minutes against the video's
  length. Offer: process the first part that fits
  (`upload_video(project_id, quota_action="process_part", idempotency_key=<NEW>)`)
  or the whole video after adding capacity (`quota_action="process_all"`, NEW
  key). Act only on the user's choice. Nothing is billed until analysis
  completes. Older (v1) uploads cannot resume or process a part.
- **link_not_readable / not_public / url_blocked:** give the sharing fix (Drive:
  Share, General access, "Anyone with the link") or ask for another link.
- **analysis_unavailable / processing_failed with retryable=true:** retry the
  same project_id with a NEW key; the stored file is reused.
- **too_short** (under 1 s), **no_video_stream** (audio only),
  **video_failed_checks / invalid_video** (re-export as MP4, H.264/AAC),
  **file_too_large / not_a_video:** explain and ask for a different file.
- **drive_rate_limited:** wait, or share a fresh copy.
- Download failed with nothing stored: fix the link and start a NEW upload
  with a new key. Do not resume a missing project.
- A thumbnail failure is cosmetic; say nothing unless asked.

Optional `clip_format` (9:16 default, 4:5, 16:9) is saved for later clip work;
a portrait source asked for 16:9 keeps its own shape. Source audio is kept as
uploaded.
