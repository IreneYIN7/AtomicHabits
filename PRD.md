# Atomic Habit — MVP Product Requirements Document (PRD)

> One-line positioning: a **low-pressure, high-feedback** habit-building app. It helps you focus on a few good habits per cycle and keeps you motivated through check-ins, animations, quotes, and milestone rewards — without using the anxiety of "never breaking a daily streak" to force you.

Platform: mobile app (iOS / Android). Scope of this phase: **single-user experience**. Community features are on the later roadmap.

---

## 1. Product Philosophy (based on the four laws of *Atomic Habits*)

The core of James Clear's *Atomic Habits* is not "forcing yourself for 21 days," but making a habit **obvious, attractive, easy, and satisfying**. Our design maps to each law:

| Law in the book | How we implement it |
|---|---|
| ① Make it obvious (Cue) | Fixed-time reminders + calendar view, so you "see" when a habit is due |
| ② Make it attractive (Craving) | Daily quotes + mood/reflection logging, giving the habit meaning |
| ③ Make it easy (Easy) | No daily requirement — set "N times per week"; one-tap check-in in under 2 minutes |
| ④ Make it satisfying (Reward) | Instant 🎉 animation on check-in + milestone reviews/rewards, making consistency feel good |

**A note on "21 days":** research (Lally et al., 2009) shows habit formation takes about 66 days on average; 21 days is just a popular myth. So we don't treat 21 days as "habit achieved," but as a **comfortable focus cycle** — finishing it feels rewarding, can be reviewed, and can be renewed, avoiding premature "success/failure" judgments.

**Key pressure-reducing design:** habits are measured by a **weekly target frequency** rather than "must do every day." For example, "exercise 4 times a week" — do it on any day, with a Weekly Check on Sunday. This keeps tracking while avoiding collapse over a single missed day. We also build in the book's "**never miss twice**" principle — missing once isn't failure; only missing twice in a row triggers a gentle nudge back on track.

---

## 2. MVP Core Feature List

### P0 (must-have for MVP)
1. **Cycle / habit setup**: create a 21-day cycle, add 1–3 good habits, each with a weekly target frequency.
2. **Fixed-time reminders**: set a reminder time or specific weekdays per habit; local push at the set time.
3. **One-tap check-in + celebration animation**: tap once when done; a 🎉 confetti/stamp animation pops up.
4. **Calendar tracking view**: a month calendar showing daily check-ins, so streaks are easy to see.
5. **Daily motivational quote**: a famous quote pushed each day on app open.
6. **Mood + notes**: after check-in, optionally pick today's mood (emoji) and write a one-line reflection.
7. **Milestone review**: hitting a milestone (e.g., 7 days, 21 days, consistent target) triggers a review animation + encouragement/reward (treat).

### P1 (right after)
8. **Weekly Check**: every Sunday, summarize each habit's completion for the week with encouragement or adjustment suggestions.
9. **Habit template library**: presets for common habits (water, reading, exercise…) + suggested reminder times, lowering the setup barrier.
10. **Stats**: completion rate, longest streak, mood trend curve.

### P2 (later — explicitly not in MVP)
11. **Community**: share habits in progress, encourage each other, learn from others' habit lists.

---

## 3. Key User Flows

### 3.1 Onboarding
Launch → brief intro to the philosophy ("small habits, big change") → choose/create your first habit (can pick from a template) → set weekly frequency + reminder time → set an identity goal (optional, e.g., "I want to become an early riser," matching the book's "identity-based habits") → home screen.

### 3.2 Daily Core Loop (most important)
Open app → **today's quote** at the top of home → see today's habit cards → tap "check in" → **🎉 animation** → mood picker + one-line reflection input (skippable) → card switches to completed, today lights up on the calendar.

### 3.3 Reminder Trigger
At the set time → local push "time to do XX" → tap the notification to jump straight to the check-in page.

### 3.4 Milestone Review
Hitting a milestone (7/14/21 days or consistent target) → auto-pop a **review page**: cycle stats + selected mood/reflections + celebration animation + a "reward" (unlock a badge / encouragement / suggestion to give yourself a real treat) → option to "start the next cycle."

### 3.5 Weekly Check
Sunday reminder → enter the weekly review → each habit's completion X/target for the week → encouragement + option to adjust next week's frequency.

---

## 4. Information Architecture (pages)

Four bottom tabs:

1. **Today (Home)**: quote banner + today's habit cards + check-in entry.
2. **Calendar**: month check-in view + tap a day to see that day's notes/mood.
3. **Insights**: cycle progress ring, stats, milestones, mood trends.
4. **Profile**: habit management, reminder settings, badges, (later) community entry.

---

## 5. Data Model (simplified)

- **User**: id, name, identity goal
- **Cycle**: id, start date, length (default 21 days), status
- **Habit**: id, cycleId, name, icon, weekly target frequency, reminder time/weekdays
- **CheckIn**: id, habitId, date, mood, notes
- **Quote**: id, content, author
- **Milestone**: id, cycleId, type, celebrated flag

---

## 6. Motivation System Design Notes

- **Instant feedback**: the animation fires with zero delay on check-in; faster feedback is more addictive (the book's "immediate reward").
- **Visualized continuity**: lit-up calendar + streak count turns "I don't want to break it" into positive drive rather than pressure.
- **Milestone rewards**: small celebration at 7 days, big celebration at 21 days; rewards can be virtual badges, and users are encouraged to give themselves a real treat.
- **Gentle safety net**: missing once doesn't break the streak (shown as a "flexible rest"); only missing twice in a row shows a gentle "back on track" nudge — never shaming the user.
- **Quote strategy**: one per day, related to consistency/growth, can be favorited.

---

## 7. Development Roadmap (suggested)

| Phase | Goal | Main content |
|---|---|---|
| Sprint 1 | Get the core loop working | Habit creation, check-in + animation, calendar view, local storage |
| Sprint 2 | Motivation & reminders | Daily quotes, reminder push, mood + notes |
| Sprint 3 | Sense of progress | Milestone review animation, Weekly Check, stats |
| Sprint 4 | Polish | Template library, badges, animation & UX refinement |
| Later | Community | Habit sharing, mutual encouragement |

Tech suggestion (for fast MVP validation): cross-platform with **React Native / Flutter**; local-first storage (usable without login, lowering the barrier), with cloud sync and a community backend added later.

---

## 8. Success Metrics (MVP phase)

- Next-day retention / 7-day retention
- Average weekly active check-in days per user
- Share of users who complete a full 21-day cycle
- Share of check-ins that include a mood/note (reflecting emotional engagement)

---

*This document is an MVP design draft; the companion interactive prototype is clickable directly in a phone/browser.*
