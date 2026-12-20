# 2027 Life OS

An all-in-one life planner in a clean Apple style: tasks, time blocking, habits, health, money, journal, goals and insights on one dashboard. Built as a single, dependency-free HTML app.

**Live demo:** [personal-planner-2027.vercel.app](https://personal-planner-2027.vercel.app)

## Features

- **Dashboard**: greeting and clock, level and XP, streaks, today's tasks, Fitness-style activity rings, focus timer, check-in, money, goals, countdowns, vision board, year in pixels
- **Tasks**: one task system with an Inbox, dates, deadlines, projects (`#project`), priorities (`!`, `!!`, `!!!`), subtasks and notes
- **Planning**: Today with a 15-minute time grid (drag to move, drag to resize, drop tasks onto it), Week, Month and a priority matrix
- **Routines**: guided morning plan and evening shutdown
- **Tracking**: habits with weekly targets and a streak freeze, health (sleep, workouts, weight, meals), money (budget limits, subscriptions, recurring income, savings rate), journal
- **Growth**: goals with milestones, quarterly focus, vision board, 27-for-2027 bucket list, insights and a year-in-pixels view
- **Power features**: ⌘K command bar with search, focus mode with generated ambient sound, keyboard shortcuts, JSON/CSV export, light/dark/automatic themes with accent colours

## Demo vs. full version

This demo saves data in your browser only (localStorage). The full version runs inside Claude, where it adds cross-device sync, an AI planner (plan my day, smart capture, weekly reviews, insights), Google Calendar sync, photo uploads and a Mac app with reminders.

## Tech

Vanilla JavaScript and CSS in one file, no build step. Lucide icons are embedded inline; [Motion](https://motion.dev) adds entrance animations. Field-level merge with per-field timestamps keeps edits from two devices from overwriting each other.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```
