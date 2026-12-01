---
name: find-clips
description: Find the best clips in a Montage recording for TikTok, Reels, Shorts, LinkedIn or a topic the user names, save them as editable clips, and deliver editor links (and finished files when asked).
---

# Find the best clips

Job: pick the strongest clips in a recording for where the user will post them,
save them as editable clips, and hand back links. Say "clip", never "moment",
to the user; today's tools still use the name `create_moment`/`get_moments`.

Ask only which recording, and only when the name is ambiguous (show names and
dates). Everything else has a default: state it, do not ask.

## 1. Find the recording

`list_projects(name=...)`; resolve IDs yourself. A link instead of a name:
import it first (import-video flow) and continue when it is ready.

## 2. Read it

- `get_video_validation`: `duration_seconds` is the hard bound for every clip.
- `get_transcript(timestamp_format="seconds")`, every page via `next_cursor`.
  `processing` means wait; `no_usable_speech` means stop: "This video has no
  usable speech, and clips on silent footage aren't available here yet."
  Offer a description of what is on screen instead. Do not call `create_moment`.
- `get_video_analysis`: scenes and clip candidates. Treat candidates as
  proposals to check against the transcript.
- `get_moments`: existing clips. Do not make near-duplicates; mention them.
- A playbook: if the user names one, `get_playbook(name)` and apply its label,
  ranking and hook rubrics. Otherwise do not ask about playbooks.

## 3. Choose

Defaults by destination (say them, let the user override):

| User says | `platform` | Length | Pick for |
|---|---|---|---|
| Shorts / YouTube | youtube | 20–60 s | hook in first 3 s, one idea, works without context |
| Reels / Instagram | instagram | 20–60 s | same, high energy |
| TikTok | tiktok | 20–60 s | same, conversational |
| LinkedIn | linkedin | 30–90 s | insight, opinion, data point, customer proof |
| nothing / "highlights" | general | 30–60 s | strongest standalone beats |
| a topic ("the pricing bit") | as asked | fits the beat | transcript matches only |
| trailer / sizzle | general + `is_sizzle_reel=true` | 30–60 s | several short highlights joined |

Count: 3 by default, 5 for "a week of", 1 when the source is under ~2 minutes
(take the strongest 15–60 s, or the whole video if it already fits). Unnamed
short-form platform: assume YouTube Shorts and say so.

Every segment must start and end on transcript sentence edges, form one beat
(or hook + payoff), stand alone, and satisfy `0 <= start < end <= duration`.
Sparse speech (gaming, music): pick the densest spoken stretch and say clips
follow speech.

## 4. Save

Per clip: `create_moment(project_id, title, segments=[[start, end], ...],
platform, idempotency_key=<one stable key per clip>, file_id=<only if several
files>)`. Never send a video URL or transcript text. Keep `moment.id`,
`editor_url` and `preprocessing.workflow_id`.

If `preprocessing.status` is `processing`, poll `get_workflow_status` (honor
`retry_after_seconds`, max 10 polls). `skipped` has a `reason`: tell the user.

## 5. Deliver

A ranked list, strongest first: title, start–end (mm:ss), length, one line on
why it works, and the `editor_url` exactly as returned. Status words:
"saved, preparing" until preprocessing is ready, then "ready to edit".

Then one next-step line: "Want me to export these as video files, or schedule
them?" If the user already asked for files ("make Shorts and give me the
files"), go straight on:

`export_clips(moment_ids=[...], idempotency_key, aspect=<shape>)` (or
`export_clip` for one). Always pass `aspect`: the shape the user asked for, or
9:16 for Shorts/Reels/TikTok, 4:5 for LinkedIn feed, 16:9 for a YouTube video;
9:16 when nothing is named.
poll `get_export` per job (max 10 polls each), and list each clip with its
`download_url` and "link valid for about an hour". Export uses the clip's saved
settings: captions on, music off unless licensed. If export is not available
on the account yet, say so and give the editor links instead.
