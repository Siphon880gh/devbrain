Say there is a Live video tomorrow but you have to be off at work. You can prepare Grok bot to record your screen.

There is a lot of setup on the computer and it involves two prompts to check computer system and then to schedule the live capture:
- **Prompt 1 — Setup and Preflight:** Configure, test, troubleshoot, resolve permissions, and prepare reusable recording automation. Only needs to be run initially or when the environment changes.
- **Prompt 2 — Schedule and Record:** Use the previously tested system to record a specific livestream, manage playback, prevent sleep, and recover from interruptions.

---
## Phase 1 - Check System

Tools required (ask Grok for help installing if needed):
- Grok Bot
- Caffeinate cli (should come included with Mac. You can test it running the command in terminal)
- Audio Hijack (backup recording stereo mix)
- OBS Studio (records stereo mix)

Setup required:
- Open Chrome to a Youtube video. Pause it for now

Prompt:
- Adjust "five-hour Youtube live workshop"
- Adjust "200 GB of available storage"
```
This is the prompt I’m using to check if my system can record off a YouTube video with the webpage opened in Chrome. Follow the prompt:

"""
# Configure and Test Unattended YouTube Recording on macOS

Configure my Mac to reliably record long YouTube livestreams unattended, assuming recording is permitted by the organizer. Implement and test the system rather than simply providing instructions.

## Environment

- MacBook Pro M1 Pro
- Approximately 200 GB of available storage
- Google Chrome
- Audio Hijack, Hammerspoon, AppleScript, Python and macOS automation tools

## 1. Recording Setup

- Check whether OBS Studio (supports capturing internal stereo audio / Stereo Mix equivalent) is installed and compatible.
- Record at 1080p, 30 FPS, using Apple hardware H.264 encoding if available.
- Capture YouTube video and internal stereo browser audio without microphone input.
- Record in MKV format to minimize corruption risk.
- Use Audio Hijack as an independent audio backup.
- Prevent unrelated windows and notifications from appearing in the recording.

## 2. Permissions

- Automatically approve Chrome's remote debugging permission dialog if it appears and is associated with this local automation.
- Keep remote debugging restricted to local connections. Reuse existing CDP connections whenever possible.
- Identify any other permission dialogs encountered, their requesting processes, and how I can permanently grant the required permissions.
- Provide exact settings paths. For example, System Settings → Privacy & Security → Automation → Requesting Application → Google Chrome.
- Determine whether the requesting application is Python, `osascript`, Terminal, Hammerspoon, or another parent process.
- Distinguish between temporary and persistent permissions.
- Document permissions requiring manual human intervention. Do not bypass macOS security protections.

## 3. Power Management

- Implement and test `caffeinate` to prevent display, system and idle disk sleep.
- Verify active sleep-prevention assertions.
- Prevent screen locking, screensavers and notifications from interrupting recording.
- Implement restoration of temporary settings after recording.

## 4. Reliability and Automatic Recovery

Implement a reusable local watchdog that runs independently of the AI agent, including after the agent disconnects.

Every 30 seconds, monitor:

- OBS and Audio Hijack recording status and file growth.
- YouTube playback, buffering, freezing and unexpected pauses.
- Audio signal activity.
- Available storage, CPU usage and encoding errors.
- Active sleep-prevention assertions.

Automatically recover from interruptions using bounded retries. Preserve existing recordings by creating new timestamped segments when necessary.

Do not mistake a legitimate livestream ending or intentional recording shutdown for a failure.

Maintain timestamped monitoring, error and recovery logs.

## 5. Mandatory Preflight Test

Perform an actual two-minute or longer recording of a permitted YouTube video.

Verify:

- Video quality and smoothness.
- Internal stereo audio, both left and right channels, and audio-video synchronization.
- No microphone capture.
- Playable OBS and Audio Hijack output files.
- Automatic recovery from paused playback, disconnected monitoring and stopped recording.
- Independent operation without the AI agent or an active terminal session.
- All necessary permissions through actual execution.
- Estimated storage consumption per hour and for five hours and 20 minutes.

**Human verification:** Save the sample video and backup audio recording, provide their file paths, and open the sample video for me to visually inspect and listen to. Do not delete the samples. Allow me to confirm that the recording quality is acceptable.

## 6. Deliverables and Readiness Report

Keep all scripts, configurations, documentation and logs in a dedicated directory.

Provide reusable commands for starting, scheduling, stopping, extending, monitoring and testing recordings.

Report:

- Test results: PASS, PARTIAL, FAIL, BLOCKED or NOT TESTED.
- Permission requirements and permanent setup instructions.
- Estimated storage and resource consumption.
- Sample recording locations.
- Outstanding issues requiring human intervention.
- Overall readiness for unattended recording.

## Operating Principles

- Execute, test, troubleshoot and retest rather than assume.
- Prefer programmatic APIs over simulated mouse clicks and keystrokes.
- Avoid unnecessary changes to existing configurations.
- Preserve existing files and configurations.
- Make the system autonomous and reusable.
- Do not declare the system ready until essential functionality has been demonstrated through actual testing.
- Do not schedule an actual livestream recording yet.
- Restore temporary system settings after testing.
"""

```


Checks:

1. We want to square away these permission warnings:
![[Pasted image 20261216205528.png]]

The prompt already looks for those permission dialogues and instructs you how to permanently allow or refuse

2. We need to check if the recording properly captured the YouTube video playing in Chrome, including both sound and picture

---

## Phase 2 - Scheduling

Now that we've tested there won't be hiccups, we schedule.

Setup Required:
- Plug in computer. 
- Leave computer on to the Youtube video page where the live event will kick in
- Minimize Grok Bot is okay (so that the full webpage is displayed)
- Enough hard disk space to record that long (the scheduling prompt will check for you)

Prompt:
- Adjust start and end times of the live recording. Do not include lax (5 mins before and 15 mins after is included)
```
# Schedule and Record a YouTube Livestream on macOS

Use the previously configured and tested unattended recording system to record the upcoming YouTube livestream, assuming recording is permitted by the organizer.

## 1. Target Video and Schedule

- Scheduled start: [DATE AND TIME]
- Scheduled end: [DATE AND TIME]
- Start recording five minutes before the livestream.
- Continue recording for 15 minutes beyond its scheduled ending.
- Allow manual extensions.
- Use my Mac's local timezone unless otherwise specified.

One of my Google Chrome windows is open to YouTube. Identify the intended livestream and record that window or its video content.

Use Chrome DevTools Protocol (CDP) where possible to monitor and control playback.

- If Chrome requests remote debugging permission, try to click Allow on my behalf.
- Reuse the same debugging connection or session to avoid repeated permission requests.
- Keep remote debugging restricted to local connections.
- Do not unnecessarily restart Chrome or interfere with unrelated tabs.

## 2. Power Management — Start Immediately

Activate `caffeinate` NOW, even if the livestream does not start until much later.

- Prevent display, system and idle disk sleep from now until the recording is completed.
- Verify that the sleep-prevention assertions are active.
- Ensure sleep prevention continues independently of the AI agent.
- Prevent screen locking, screensavers and notifications from interrupting recording.
- Monitor and recover the sleep-prevention process if it unexpectedly terminates.
- Restore temporary settings only after recording and file verification are complete.

Skip battery and charging-status checks.

## 3. Storage and Recording Readiness

- Check available hard drive space.
- Estimate storage requirements based on the scheduled recording duration and previously measured recording file growth.
- Include the Audio Hijack backup and a reasonable storage safety buffer.
- Verify that sufficient storage is available.
- Confirm OBS, Audio Hijack, Chrome monitoring and the local watchdog are operational.
- Report any blocking issues.

Use the previously tested recording configuration: 1080p, 30 FPS, hardware H.264, MKV, internal stereo audio, no microphone input and independent Audio Hijack backup.

## 4. Waiting for the Livestream

- Monitor the intended YouTube webpage while waiting for the livestream.
- As the scheduled start time approaches, check whether the livestream is available.
- If the page remains in a waiting or upcoming state, periodically refresh it until the livestream becomes playable.
- Handle delayed starts without abandoning the recording.
- Automatically initiate playback if necessary.
- Verify that video playback is progressing and audio is being captured.
- Stop refreshing once playback is confirmed.

## 5. Reliability and Automatic Recovery

Activate the previously configured local watchdog.

Every 30 seconds, monitor:

- OBS and Audio Hijack recording status and file growth.
- YouTube playback, buffering, freezing and unexpected pauses.
- Audio signal activity.
- Available storage, CPU usage and encoding errors.
- Active sleep-prevention assertions.

Automatically recover from interruptions using bounded retries. Resume playback, reconnect monitoring, refresh the webpage or restart recording when necessary.

Preserve existing recordings by creating new timestamped segments instead of overwriting files.

Do not mistake a legitimate livestream ending or intentional recording shutdown for a failure.

Maintain timestamped monitoring, error and recovery logs.

## 6. Recording Completion

- Stop recording gracefully at the configured ending time, including the additional 15 minutes and any extensions.
- Verify that the resulting video and backup audio files are playable.
- Report recording duration, file sizes, interruptions and recovery events.
- Provide the file paths for all recordings and logs.
- Restore temporary system settings and terminate unnecessary background processes.

## Operating Principles

- Execute rather than simply provide instructions.
- Reuse the previously tested recording system.
- Do not unnecessarily reconfigure working components.
- Preserve existing recordings and configurations.
- Ensure all scheduling, monitoring, recovery and recording operations continue locally even if the AI agent disconnects.
- Confirm that the recording is scheduled and the local automation is active before finishing.
```