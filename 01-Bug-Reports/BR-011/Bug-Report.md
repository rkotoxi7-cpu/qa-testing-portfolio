BR-011: Instagram Reel Resumes Playback After Network Recovery Despite Being Paused

Application: Instagram
Feature: Reels
Platform: Android 16
Category: Playback / Media Control
Status: Observed – Not Reported

Bug Description

An Instagram Reel resumes playing automatically after network connectivity improves, even though the user has manually paused it.

The issue occurred after repeatedly pausing and resuming a Reel during unstable network connectivity. After manually pausing it again, the Reel unexpectedly started playing when the internet connection improved.

Steps to Reproduce

1. Open Instagram.
2. Navigate to the Reels section.
3. Play a Reel while experiencing unstable network connectivity.
4. Pause and resume the Reel multiple times.
5. Manually pause the Reel again.
6. Wait until network connectivity improves.
7. Observe whether the Reel resumes playback automatically.

Actual Result

The Reel starts playing automatically after network connectivity improves, despite having been manually paused by the user.

Expected Result

The Reel should remain paused until the user manually resumes playback, regardless of changes in network connectivity.

Frequency

Observed during the described occurrence.

Evidence

Gameplay Recording:

"Watch Screen Recording" (https://github.com/user-attachments/assets/1b21de4f-7a06-428d-bb7c-0c7a05ca090d)
