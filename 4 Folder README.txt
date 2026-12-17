CLIPPING AGENCY
===============
Ready to Post\<date>\   Finished vertical clips for YouTube Shorts and TikTok.
                        Each clip has: <name>.mp4, <name> cover.jpg, <name>.txt
                        (title, caption, hashtags and creator credit to paste).
Posted\                 Move clips here after you post them.
jobs\                   Clip plans Claude writes each hour (don't edit).
downloads\              Raw sections the downloader saves (cleaned up after a day).
log\                    clips_log.csv (every clip made) and downloader.log.
tools\                  setup.ps1, downloader.ps1, render_job.py.

Clip format (standing rule):
  Every clip is a full-screen vertical Short (1080x1920): the gameplay is cropped
  to fill the whole frame (no blurred bars), with word-by-word captions, hook text
  for the first 2.5 s and the creator credit. render_job.py does this by default.
  The old look (small game window on a blurred background) is --layout window.

How it runs:
1. Every hour Claude finds recent gaming live streams from US/Canada creators and
   asks for their captions (jobs\scout\); the downloader fetches only the captions,
   no video is opened or played. Claude then picks 3 moments from the transcript
   and writes a job in jobs\ (stops at 50 clips a day).
2. Every 10 minutes the Windows task "Clipping Agency Downloader" downloads
   just those sections with yt-dlp.
3. Next hour Claude renders them into Ready to Post\.
Your laptop must be on, signed in, with the Claude desktop app open.
To stop the downloader: Unregister-ScheduledTask -TaskName 'Clipping Agency Downloader'

Telegram (new clips sent to your phone):
  1. In Telegram, message @BotFather, send /newbot, pick any name, and copy the token.
  2. Open tools\telegram.json in Notepad and paste the token between the quotes
     after "bot_token". Save. (Keep the token private, it works like a password.)
  3. Open your new bot in Telegram and press Start (or send /start).
  Within 10 minutes the bot says "Clipping Agency connected", then every new clip
  arrives there with its title, caption and hashtags. Clips over 50 MB are sent
  as a 720p preview; the full-quality file stays in Ready to Post.
  Problems are logged in log\telegram.log. To stop: clear the token in telegram.json.
