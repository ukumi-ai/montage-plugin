# montage-plugin

The **Montage** plugin for Claude Code, ChatGPT / Codex, Cursor and Grok Bot. Import recordings
into Montage, find and export the best clips, schedule posts, or use transcripts and visual analysis
for evidence-backed writing and research in the assistant.

## Install

**Claude Code**

```bash
claude plugin marketplace add ukumi-ai/montage-plugin
claude plugin install montage@montage
```

Or in a session: `/plugin marketplace add ukumi-ai/montage-plugin` then
`/plugin install montage@montage`.

**Codex / ChatGPT desktop**

```bash
codex plugin marketplace add ukumi-ai/montage-plugin
codex plugin add montage@montage
```

Both hosts read the same `.claude-plugin/marketplace.json`.

**Cursor / Grok Bot**

Install Montage from the Grok marketplace once it is listed. Until then, test
locally by cloning this repo into `~/.cursor/plugins/local/montage` and
restarting. Cursor and Grok Bot read `.cursor-plugin/plugin.json`, which points
at the same `skills/`, `agents/` and `.mcp.json`.

## What you get

| Component | Name |
|---|---|
| Skill | `start-here` — see what Montage can do with your videos and pick a next step |
| Skill | `import-video` — import a video from a Google Drive or Dropbox link and report when it's ready |
| Skill | `find-clips` — find the best clips for Shorts, Reels, TikTok or LinkedIn and save them as editable clips |
| Skill | `export-clips` — render clips into downloadable files, optionally with a public share link |
| Skill | `schedule-posts` — write captions and schedule clips on your social accounts through an approval you confirm |
| Skill | `repurpose-recording` — turn one recording into posts, a blog, a newsletter, show notes or a summary |
| Skill | `research-recordings` — answer a question across recordings with timestamped quotes |
| Agent | `clip-scout` — read-only scout that proposes clip segments |
| MCP server | `montage` → `https://mcp.montage.app/mcp` |

No credentials to configure. The MCP server speaks OAuth 2.1 with dynamic client
registration, so the host prompts you to sign in on the first tool call.

## AI models behind Montage

Some Montage tools send your request to AI models that Montage runs on its
servers, and those models write part of the answer you get back. Claude then
reads that output and writes the reply you see. Tools that do this:

| Tool | What the model writes | Model | Operator |
|---|---|---|---|
| `generate_post_copy` | Draft captions and titles for social posts | Claude Sonnet | Anthropic |
| `edit_clip` | Adjusted clip boundaries from your instruction | Claude Sonnet | Anthropic |
| `get_video_analysis`, `upload_video` | Scene descriptions, clip candidates, reframe instructions | Seed (vision) | BytePlus ModelArk (ByteDance); Google Gemini as fallback when BytePlus fails or the file is too large |
| `upload_video`, `get_transcript` | Speech-to-text transcript | Nova | Deepgram |

Montage, built by Ukumi Inc., calls these providers under its own accounts.
They do not get your Claude conversation, only the video, transcript or clip
text the tool needs. See the [Montage privacy policy](https://montage.app/privacy)
for how that data is handled.

## Relationship to montage-skills

| Repo | Holds | For |
|---|---|---|
| **montage-plugin** (this one) | the plugin: manifests, `skills/`, `agents/`, `.mcp.json` | Claude Code and Codex plugin installs |
| [montage-skills](https://github.com/ukumi-ai/montage-skills) | the plain skills collection | `npx skills add ukumi-ai/montage-skills` |

Both repositories carry byte-for-byte copies of the canonical Montage MCP
skills. Updates require a commit in each repository. Plugin manifests, agents,
and MCP config belong here.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for adding a skill or an agent, the MCP
auth model, local testing, and releases.

## Publishing to the ChatGPT app directory

Not done yet. It needs the MCP server registered in ChatGPT developer mode and
the resulting `asdk_app_…` ID pasted into `.app.json` — see the "ChatGPT wiring"
section of CONTRIBUTING.md.
