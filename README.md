# SLEEP BATTLE
Phone app that takes sleep data and gamifies the struggle of maintaining good sleep by pitting your sleep against your friends

Tag:
A mobile app that turns sleep into friendly competition. Users battle friends on sleep quality, with handicaps based on each person's own baseline. Only users who track sleep with a health device or health app can use it.

## Platforms:
- iOS and Android from one Flutter codebase.
- Adults only (18+), self-declared at signup.

## Eligibility:
- Users must track sleep with a supported device or health app.
- Sleep data must come from a supported source (Apple Health, Health Connect, and popular wearable apps such as Whoop, Oura, Garmin, and Fitbit, subject to confirmation of integration support).
- Users who don't track sleep can't use the app.

## Requirements:
- compatible for ios and android
- only works for users that track their sleep data
- whoever has better sleep wins daily/weekly
- should adjust handicaps based on each person's baseline
- supports battles between 2 or more people
- can also battle against yourself
- each group has a leaderboard
- solo players have a leaderboard for top 5 sleeps

## Stack:
- **Frontend:** React Native with TypeScript, run through Expo. Expo handles builds, simulators, and deploys for iOS and Android.
- **Backend:** Supabase (Postgres, auth, realtime, storage, and edge functions for scheduled jobs). `supabase-js` is used in the app.
- **Health integration:** Apple HealthKit on iOS and Health Connect on Android, through React Native libraries. Wearable APIs (Whoop, Oura, Garmin, Fitbit) are added only where they work with the chosen sources. Library maintenance and platform support need checking before launch.
- **Scheduling:** Supabase cron or edge functions for daily and weekly jobs (score calculation, handicap updates, notifications).
- **Notifications:** Push through APNs and FCM, using Expo notifications or React Native Firebase.
- **Builds and distribution:** Expo Application Services (EAS) for cloud builds, TestFlight for iOS beta, and Google Play internal testing for Android.

## Functionality:
- Data is synced automatically from health sources.
- Manual entry is disabled.
- A failed sync is retried 3 times. If it still hasn't succeeded by the next day, the night counts as a failure.
- Late successful syncs update scores for live battles only. Completed battles are not changed.
- Users can delete their nights for compliance (privacy law). Deleting a calibration night extends calibration by one night and counts as a miss in the calibration window.
- A user who deletes more than 5 nights (lifetime) has their scores defaulted to 50/100 until the reset rule applies. 
- **Accounts and onboarding**
	- Signup with a username (real name not required).
	- Self-declared age gate (18+). No retry after failure.
	- Eligibility check: user must confirm a supported sleep tracking source.
	- Calibration starts at signup.
- **Calibration**
	- 1 week of sleep data to build a baseline.
	- Consistency is switched on after 7 days of recorded sleep scores.
	- Window: 7 recorded nights within a rolling 14-day window. Every night counts, hit or miss.
	- A miss pauses the streak. Pauses use up the window and don't extend it.
	- 3 misses in a row reset the streak and the window. A new window starts after the next recorded night.
	- If the window expires without 7 hits, the streak resets.
	- Calibration nights do not count toward the fallback.
	- Failed nights count as misses.
	- Users can join battles during calibration, but their fallback score is 50/100 until calibration finishes.
	- Users can skip calibration, but consistency is not included until the baseline is established.
- **Scoring**
	- Score is based on consistency, duration, and sleep stages, in that order of priority.
	- Weights are adjustable as the app develops.
	- Consistency is only included once it's switched on.
	- Fallback: when a night is missing or failed, the score is the average of the previous 4 nights.
	- If there aren't enough previous nights for the average, the score is 50/100.
	- Fallback applies when a night is missing due to a failure or deletion.
	- Users are notified every time a fallback changes a score, with the reason.
	- After 1 week of clean syncing (7 days in a row or 1 weekly battle), the fallback penalty resets.
- **Handicaps**
    - Based on each user's personal baseline.
    - Updated weekly to reduce drift and spiralling.
	- Applies to battles across daily, weekly, and monthly formats.
- **Battles**
	- Formats: daily, weekly, and monthly (per leaderboard).
	- Groups of 2 to 10 people, with a cap that can change later.
	- Self-battles compare against your own records. No comparison until records exist.
	- Ties are possible when two people's sleep is naturally even (threshold to be defined).
	- Users who join mid-battle get full battle-period data.
	- A user who leaves or is removed is removed from the battle completely, and their scores disappear.
	- Missed nights are the user's responsibility.
- **Groups and invites**
	- Each group has a GUID and a manual join code.
	- The join code is 8 characters, alphanumeric (a clear font distinguishes O/0 and I/1).
	- A new join code is generated at the start of each battle. It is valid for the battle's duration and reusable until the group is full.
	- Anyone in the group can generate a new code.
	- Groups persist between battles.
	- A full group shows an error message in-app.
- **Leaderboards**
	- Group leaderboards for daily, weekly, and monthly battles.
	- Solo leaderboard: top 5 sleeps for the battle duration.
	- Solo leaderboards can be displayed publicly (user's choice).
	- Daily notifications summarise leaderboard updates, late sync changes, and fallback changes.
- **Privacy and compliance**
	- Usernames are used publicly. Real names are not required.
	- Users choose what information is shown publicly.
	- Users can delete their data (see Deletion).
	- Health data is sensitive, so consent and disclosure need to be clear at signup.

## Sleep definition
- A sleep night is a recorded main sleep period that includes light and deep sleep (see Open items for the exact medical definition).
- Naps are excluded.

Notes:
- https://dart.dev/effective-dart/usage
- Health data can't be edited by the user, which keeps data integrity, but deletion is still allowed for privacy law.
- Apple and Google restrict how health data can be used, including for advertising and sharing. Check these before launch.
- Public leaderboards with health-based rankings may need extra disclosure in the privacy policy and store listings.
- Under-18 users are excluded at launch.    
- Lying about age: the account should be suspended and data deleted if discovered. Confirm the exact steps with legal advice.
- Calibration length of 1 week is the shortest period that supports reliable regularity measurement.
