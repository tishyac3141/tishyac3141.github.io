---
layout: project
type: project
image: img/study-spottah/home-preview.png
title: "Study Spottah"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Next.js
  - TypeScript
  - Prisma / PostgreSQL
  - Leaflet
  - Full-Stack Web Development
  - Team Collaboration
summary: "A study-spot discovery, transit, and scheduling app for the University of Hawaiʻi at Mānoa. I was the top contributor, building features across the full stack — from interactive map filtering and admin tooling to email notifications and UI accessibility improvements."
---

<img class="img-fluid" src="../img/study-spottah-1.png">
<img class="img-fluid" src="../img/study-spottah-2.png">

Study Spottah is a full-stack web application that helps the University of Hawaiʻi at Mānoa community find comfortable, reliable places to study, plan group sessions, and check campus transit options. I was the **leading contributor** (37 commits — nearly double the next teammate) on a five-person team, working across all three project milestones.

## The problem

Students at UH Mānoa often have to guess whether a study location is quiet, has power outlets, supports group work, or is close to food and transportation. There was no single resource that collected those details and let students coordinate study time around them.

## The solution

Study Spottah brings study-spot discovery, scheduling, and transit into one searchable, map-based interface built with **Next.js 16, React 19, TypeScript, Prisma, PostgreSQL, NextAuth, Bootstrap, and Leaflet**.

- **Spot discovery.** An interactive Leaflet map displays admin-approved study spots with filterable amenities (outlets, Wi-Fi, noise level, food nearby, etc.). Students can submit new spots, which enter a moderation queue before going public.
- **Scheduling.** Signed-in students pick an approved spot, choose a date and time, and invite other registered users. Invitees accept or decline; conveners can cancel upcoming meetings.
- **Transit.** A dedicated transit page shows TheBus and Rainbow Shuttle stops on campus with live HEA arrival estimates where available.
- **Admin dashboard.** Staff review pending spot submissions, edit details (including map coordinates), and approve or reject — with server-side validation and role enforcement.

## My contributions

I created or was assigned **the majority of the project's GitHub issues** and closed them across all three milestones. Key issues I owned:

| Issue | What I did |
|---|---|
| **#8** — Change transit stop icons on the map | Redesigned the Leaflet marker icons so bus and shuttle stops are visually distinct |
| **#9** — Let users select a spot from the map when scheduling | Wired the interactive map into the scheduling flow so users click a pin instead of picking from a dropdown |
| **#11** — Restructure the "create a new spot" form | Overhauled the submission form UX with appropriate radio buttons, checkboxes, and dropdowns for each amenity type |
| **#15** — Remove manual lat/lng entry from admin review | Added a map-click coordinate picker so admins no longer have to type raw latitude and longitude |
| **#16** — Clean up the admin dashboard | Condensed the admin listing to one-line-per-spot with expandable details and inline action buttons |
| **#19** — Add more admin dashboard functionality | Built admin controls for removing comments and managing user profiles |
| **#20** — Add email notifications for upcoming study sessions | Integrated Resend for automated session-reminder emails, with a protected cron endpoint |
| **#22** — Fix filters to be AND | Corrected the amenity filter logic so selecting multiple filters narrows results (AND) instead of widening them (OR) |
| **#30** — Group spot features by yes/no/unknown | Reorganized the spot detail page so amenity information is grouped by availability status |

Beyond individual issues, I also handled cross-cutting work: populating the database with real campus study spots (#14), running accessibility audits and applying UI fixes (#13), collecting and incorporating user feedback (#10), adding image display for spots (#17), fixing admin routing bugs (#18), and merging milestone branches into main (#1, #5, #6, #24, #26, #27, #28, #29).

## Tech stack

- **Frontend:** Next.js 16, React 19, TypeScript, React-Bootstrap, Leaflet
- **Backend:** Next.js API routes, NextAuth (authentication & role-based access), Prisma ORM
- **Database:** PostgreSQL
- **Email:** Resend API with cron-triggered reminders
- **Transit data:** TheBus HEA API integration
- **Testing:** Playwright end-to-end tests, ESLint, TypeScript strict mode
- **Deployment:** Vercel

## Outcome

The finished application covers the full study-session lifecycle — from discovering a quiet spot with the right amenities, to scheduling a group session there, to getting an email reminder before it starts. The project was developed across three milestones for ICS 314 at UH Mānoa.

Hosted app: <a href="https://study-spottah.vercel.app/">Study Spottah</a>
Source code: <a href="https://github.com/Consonant-Soup/Study-spottah">github.com/Consonant-Soup/Study-spottah</a> · Organization page: <a href="https://consonant-soup.github.io/">consonant-soup.github.io</a>