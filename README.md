# 集中タイマー (FocusTimer)

A Pomodoro-style focus timer for iOS with a study log.

## Features
- Presets: 25 min focus / 5 min break / 50 min focus / 10 min break, plus custom minutes
- Remaining time is computed from the end time, so the timer stays correct in the background and across relaunches
- Completion notification (scheduled at start, fires in the background)
- Session log with today's and this week's total focus minutes; sessions stopped early are kept if they ran at least 1 minute
- Data stored on-device as JSON

## Tech
- SwiftUI (iOS 17+), UserNotifications, Codable JSON persistence

## Status
Personal project. Not distributed — this repository is a showcase only.
