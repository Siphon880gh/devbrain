Platform: Grokbot

Prompt:
- Adjust the URL

```
Download the video at `https://www.youtube.com/....`. The file will be put on Google Drive. 

Tools you could use (use other tools if these fail you):
- yt-dlp
- ffmpeg (for converting files if needed)

Grab the 1080p H.264 + AAC MP4 version directly from YouTube so any on-video text stays legible and Google Drive can preview it cleanly. If you hit an error, try alternate download settings without sacrificing legible text. And if YouTube keeps rejecting it, try upgrading `yt-dlp` before re-attempting. If that doesn't work, then the last resort is to download the raw high quality file (eg. 4k file) then convert it to 1080p H.264.

Then check if the file is too large for Drive's web player: If it is, then split it into parts in a folder. Try to split it at reasonable parts of the video if possible.
```

Subsequent Prompts:
You can ask it to upload to Google Drive to an appropriate folder or create a folder that's appropriate. It will ask for your credentials if not connected.