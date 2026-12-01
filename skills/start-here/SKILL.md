---
name: start-here
description: Show what Montage can do with the user's videos and suggest the best next step — import, find clips, write posts, research across recordings, export or schedule.
---

# Start here

Job: in under a minute, show the user three useful things Montage can do for
them right now and start the one they pick. Say "clip", never "moment".

1. Call `get_capabilities` and `list_projects(limit=5)`. For the newest
   recording, read `get_video_validation` (`duration_seconds`) to tell a short
   video from a long one; do not read every project.
2. Suggest exactly three next steps that fit what they have:
   - **No recordings:** "Send me a Google Drive or Dropbox link to a video and
     I'll import it." Then two examples of what comes after (clips, posts).
   - **Short videos (under ~2 minutes):** turn one into a Short or Reel;
     export it as a file; schedule it.
   - **Longer talks, podcasts, webinars, calls:** find the best clips for a
     platform; write posts, a blog or show notes; answer a question across
     recordings with quotes.
   - **Clips already saved:** export them as files; schedule them on social
     accounts; write posts to go with them.
   Name their actual recordings in the suggestions.
3. Keep it to three short lines and one question: "Which one?"
4. When they pick, follow that flow: import-video, find-clips,
   repurpose-recording, research-recordings, export-clips or schedule-posts.

Do not list tools, IDs or plan details unless asked.
