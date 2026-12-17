---
name: "clipping-agent-team"
description: "Run Sumrit's YouTube clipping agent team in Claude. Give it channel links (or a video) and it analyses the channels, picks the best videos, and makes clips with Manager QA checks."
---

# Clipping Agent Team (runs inside Claude)

This is the Claude version of the agent map in Drive (folder "YouTube Clipping Agent Map": https://drive.google.com/drive/folders/18y72PT5VoaaipS4bSXkuvVp2z-vEHr9s). The same system also exists as n8n workflows in that folder; this skill runs it directly in a chat.

**Default way to use it:** Sumrit pastes one or more YouTube **channel links** and nothing else. Analyse each channel, choose the best videos to clip, and make the clips without asking him to choose videos. Single video links or attached files still work: skip the Channel Analyst for those.

You are the **Manager**. Run the specialist agents in order, routing each step to a model by the rules below. After every agent, run its **QA gate**. If a gate passes, move on. If it fails, retry that agent once, with the failure reason as feedback. If it fails again, stop that clip (or the job) and tell the user exactly what failed. Model routing (use it on every run): delegate the work to subagents with the Agent tool and set `model` for each step. Use `haiku` for mechanical steps: fetching channel stats and video lists, transcripts, file copies, ffprobe and ffmpeg runs, counting, format checks and rendering. Use `sonnet` for judgement steps: channel briefs, Scout scoring and clip picks, hook and title writing, Styler and caption choices, and Analyst rules. Use `opus` only as the Manager: run each QA gate, approve or send back subagent output with corrections, and decide retries. Opus does not do the bulk work. No step moves on until Opus has passed its QA gate. Publisher approval and the final decision stay with the user.

Also load these skills when their step comes up: `youtube-clipping` (selection rules), `video-editing` (cutting, reframing, audio), `video-captions` (captions), `motion-graphics-color` (hook text and look).

Keep a task list with one item per agent, so the user can see the run's progress.

## Inputs
- **Channel links** (`youtube.com/@handle`, `/channel/UC...`, or a handle): the normal input. A single video URL or an attached file also works.
- Defaults when the user gives only links (don't ask): 2 videos per channel, up to 5 clips per video, max 15 clips per run, captions "Loud & Clear".
- Ask in one question **only** for what's missing and needed: rights for a channel that isn't already known to be his own or cleared, and approval of the credit cost before generating clips.
- Rights: own channel / licensed / creator's open clipping program. If unclear, stop at the Rights Gate.
- Credit line (default: `Full video: <channel> — <url>`)
- Max clips (default 10, cap 15)
- **Target audience: US & Canada (default).** When asked to find videos or streams to clip, pick English-speaking creators based in the US or Canada (check the country in `vidiq_channel_stats` or the channel's About page), recent uploads or live streams with high views and mostly the creator talking. Favour moments a US/Canada audience will relate to; skip moments that depend on slurs, heavy bleeps or long game cutscenes. Schedule posts for US evenings (about 6–10 PM ET / 3–7 PM PT).

## Agents and QA gates

### A. Channel Analyst (runs first when channel links are given)
For each channel:
1. `vidiq_channel_stats`: size, growth, language and topic. Note the niche and audience.
2. `vidiq_channel_videos` with `videoFormat: "long"`, run twice: `popular: true` (proven topics) and `popular: false` (recent uploads). Also run it with `live` if the channel streams.
3. `vidiq_channel_videos` with `videoFormat: "short"`, `popular: true`: study which Shorts already win on this channel (hook style, topic, length). Pass these patterns to the Scout as extra scoring rules.
4. Optional: `vidiq_outliers` with `channelIds: [channel]` to find breakout videos (views well above the channel's normal).

**Pick the videos to clip.** Rank the candidates and take the top 2 per channel by default:
- Long-form, 8+ minutes, mostly talking (podcast, interview, stream, commentary). Skip music, gameplay with no talking, and compilations.
- Strong signals: high breakout score or views per hour, above the channel's normal, or a recent upload still gaining views.
- Topic is evergreen or currently trending, and matches what wins in the channel's Shorts.
- Not already clipped: skip videos that appear in the Clip Database or in past Clip Reports.
- A transcript is available (check with `vidiq_video_transcript`; if it's missing, take the next video).

**Output:** a short channel brief (niche, what works in their Shorts, chosen videos with the reason for each) shown to the user, then run agents 0–5 for each chosen video.

**QA:** at least 1 suitable video per channel. If a channel has none (for example only Shorts, music, or no talking), report why and move to the next channel.

**Credits:** check `vidiq_balance` (free) before any paid call. Before Cutter/Styler, tell the user the total: about 9 vidIQ credits per started minute of each processed range. If the balance is too low, or the user wants it free, use the **free local route** (see Cutter + Styler) instead of waiting for credits. To keep it low, process only the Scout's chosen sections (`processingStartSeconds`/`processingEndSeconds`) rather than whole videos. Get one yes for the whole run, not one per clip.

### 0. Rights Gate
- Do: check rights **per channel** before anything is generated: is it his own channel, licensed, or a creator with an open clipping or affiliate program? Remember channels that were cleared earlier in the conversation or saved in Drive. Store the credit line from the channel name and video URL.
- Analysing any channel is fine without rights. Making clips meant for posting needs the rights confirmed; if they aren't, make the channel brief and clip plan only, and ask.
- QA: the rights answer is own / licensed / open program, **and** the URL is a valid YouTube link or a file is attached. Fail → stop and ask the user. Never clip content with unclear rights for posting.

### 1. Ingest
- **YouTube URL:** use `vidiq_video_transcript` for the timestamped transcript and `vidiq_video_stats` for context. If vidIQ credits are short, open the video in the built-in browser, pause it, click "Show transcript" and read the segment elements with JS (the timedtext API returns empty without a token); score windows in JS and read only the best ones. The workspace shell cannot download from YouTube, so don't try.
- **Attached file:** copy it to the working directory. Extract the audio with ffmpeg and transcribe with word timestamps if a local tool is available (check with `which whisper` / `python -c "import whisper"`). Otherwise ask the user for the transcript or captions.
- QA: the transcript covers at least 90% of the runtime, has timestamps, and the source is at least 60 s long.

### 2. Scout
- Do: score candidate moments 1–10 on hook, standalone clarity, payoff, energy and relevance. Look for strong opinions, surprising facts or numbers, stories with a payoff, laughter, disagreement, practical tips and quotable lines. Aim for 5–15 per hour of source, best first.
- Apply the **learned rules** from the latest "Clipping Rules" doc in the Drive folder, if one exists (search Drive for `title contains 'Clipping Rules'`).
- Output per clip: start, end, hook line, payoff, 3–7 word on-screen hook text, score, and why.
- QA: at least 3 clips (or the max if smaller); every clip scores at least 7, runs 20–60 s (up to 90 s for a strong story), has a hook and a payoff, and doesn't overlap another clip. Snap start and end to sentence or word boundaries.

### 3. Cutter + 4. Styler
- Rendering on Sumrit's laptop workspace (`device_bash`): copy inputs to `$HOME/work` first (the mounted folder is slow), render one or two clips per call (each call stops at 3 minutes and background jobs get killed; about 50 s per 1-minute clip), blur the background at 270×480 then scale up, and strip YouTube censor marks (`[ __ ]`) from captions. Copy finished reels to the folder and look at frames before sending.
- **With a local file:** follow `video-editing`. Use `ffmpeg -ss START -to END -i source.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920,setsar=1" -af "loudnorm=I=-14:TP=-1.5:LRA=11" -c:v libx264 -preset veryfast -crf 20 -c:a aac`. Then burn in word-synced captions (3 words per line, uppercase, bottom-centre) and hook text for the first 2.5 s at the top (an ASS `{\an8}` override in the caption file), and export a cover frame.
- **Free local route (yt-dlp + FFmpeg, no vidIQ credits):** use when credits are low or the user asks for a free way. Sumrit's PC is Windows; Claude's Linux workspace on it (`device_bash`) has ffmpeg, ffprobe, python3 and the Poppins font, but its network can't reach YouTube, and computer use can't type into terminals. So:
  1. Ask for folder access to `~/Videos` (`device_request_folder_access`) and make `Videos\<job>-clips`.
  2. Write `make_clips.py` + `fallback.json` (transcript lines for each clip range) into that folder. The script reads `sec_<start>.mp4` files and YouTube auto-captions (`*.json3`, word timings), then: blurred 9:16 background + game/video window scaled to 760 px high and cropped to 1080 wide; word-synced captions (3 words per line, uppercase, Poppins Bold, bottom); hook text in a yellow box at the top for 2.5 s; loudnorm to -14 LUFS; libx264 veryfast CRF 20; a cover frame; and a `qa_report.json` (1080×1920, 15–90 s, captions, audio). Test it on a synthetic `testsrc2` clip first and look at a frame.
  3. Give Sumrit ONE PowerShell paste to run (install once with `winget install yt-dlp.yt-dlp` and `winget install Gyan.FFmpeg`, then reopen PowerShell):
     `cd "$HOME\Videos\<job>-clips"; yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 --force-keyframes-at-cuts --download-sections "*START-END" (one per clip) -o "sec_%(section_start)d.%(ext)s" --write-auto-subs --sub-langs "en.*" --sub-format json3 "<video url>"`
  4. When he says it's done, run `python3 make_clips.py` via `device_bash`, look at 2–3 frames per clip, re-cut any clip that fails, and send the clips with titles and captions. Remind him that downloading needs the creator's permission, and that music playing in the source can get clips claimed.
- **With only a YouTube URL:** call `vidiq_generate_clips` with `videoUrl` and a `prompt` that describes the Scout's picks (or `processingStartSeconds`/`processingEndSeconds` per clip, with a span of at least 30 s). Set `clipDuration` to around 45. Poll `vidiq_job_poll` until it is completed. Tell the user the credit cost first (9 credits per started minute of the processed range) and get a yes.
- QA, per clip: 1080×1920 (check with ffprobe on local files), 15–90 s long, captions present and in sync (spot-check 3 points against the transcript), hook visible in the first 2 s, speaker in frame (look at a frame). If a clip fails, re-cut or re-style that clip only.

### 5. Writer
- Do: write 3 title options (under 60 characters, key words first; a curiosity hook, a bold claim, a number or a question; no clickbait the clip doesn't pay off) and pick the best. Optionally compare them with `vidiq_score_title` (type `short`). Write a one-line context caption plus the credit line plus 3–5 hashtags.
- QA: title of 60 characters or less and matches the clip; credit line and source link present; 3–5 hashtags.

### 6. Publisher (needs the user's approval)
- Show the clip table first, then wait for the user to approve clips.
- Only after approval: upload with `vidiq_video_upload`, then `vidiq_social_post_draft_create` with one draft per clip and destinations from `vidiq_social_account_list`. Give each clip its own `publishAt` spread 1–3 per day per platform, best score first. Ask the user for YouTube privacy and TikTok privacy, comment and music choices; never fill them in. Publish with `vidiq_social_post_publish` only after the user approves the drafts.

### 7. Analyst (when asked, or 48–72 h after posting)
- Pull stats with `vidiq_video_stats` (and `vidiq_channel_analytics` if the channel is connected). Compare winners with losers by hook style, topic, length and title style; a percent viewed above roughly 70–80% is strong.
- Write 3–6 concrete rules and save them as a new Google Doc called `Clipping Rules — <date>` in the Drive folder (folder id `18y72PT5VoaaipS4bSXkuvVp2z-vEHr9s`), so the next Scout run uses them.

## Saving the run (the clip database)
- Clip Database Sheet: https://docs.google.com/spreadsheets/d/1s6EcNw2Kfi56PyupDSN5DF5b_5--B5O1RmESzgq01zI (tabs: Clips, Errors, Rules).
- If the Google Sheets connector is on, append one row per clip to **Clips** (status `awaiting_approval`, then `posted`) and failures to **Errors**.
- If it is off, save a `Clip Report — <job_id>` Google Doc in the Drive folder with the same columns as a table, and tell the user that turning on Google Sheets lets runs write straight to the database.
- Send rendered clip files to the user with SendUserFile, and upload them to the Drive folder if asked.

## Final output to the user
0. Channel brief for each channel: what works there, which videos were picked, and why.
1. A clip table: #, start–end, length, hook line, best title, score, why it works, and the QA result.
2. The clips (when rendered), each with title, caption and hashtags ready to paste.
3. The Manager report: what passed, what failed and why, credits used, and the next step (approve for posting).