---
layout: project
type: project
image: img/study-spottah-1.png
title: "Study Spottah"
# All dates must be YYYY-MM-DD format!
date: 2026-11-04
published: true
labels:
  - Next.js
  - TypeScript
  - Prisma / PostgreSQL
  - Leaflet
  - Full-Stack Web Development
  - Team Collaboration
summary: "A study-spot discovery, transit, and scheduling app for the University of Hawaiʻi at Mānoa. I was the top contributor on a five-person team, building features across the full stack including interactive map filtering, admin tooling, email notifications, and UI accessibility improvements."
---

<img class="img-fluid" src="../img/study-spottah/home-preview.png">

Study Spottah is a full-stack web application that helps the University of Hawaiʻi at Mānoa community find reliable places to study, plan group sessions, and check campus transit options. I worked on a five-person team across three project milestones and ended up as the top contributor with 37 commits, roughly double the next teammate.

## The problem

Students at UH Mānoa often have to guess whether a study location is quiet, has power outlets, supports group work, or is close to food and transportation. There was no single resource that collected those details and let students coordinate study time around them.

## The solution

Study Spottah brings study-spot discovery, scheduling, and transit into one searchable, map-based interface built with Next.js 16, React 19, TypeScript, Prisma, PostgreSQL, NextAuth, Bootstrap, and Leaflet.

- Spot discovery: An interactive Leaflet map displays admin-approved study spots with filterable amenities (outlets, Wi-Fi, noise level, food nearby, etc.). Students can submit new spots, which enter a moderation queue before going public.
- Scheduling: Signed-in students pick an approved spot, choose a date and time, and invite other registered users. Invitees accept or decline, and conveners can cancel upcoming meetings.
- Transit: A dedicated transit page shows TheBus and Rainbow Shuttle stops on campus with live HEA arrival estimates where available.
- Admin dashboard: Staff review pending spot submissions, edit details including map coordinates, and approve or reject with server-side validation and role enforcement.

## My contributions

I created or was assigned the majority of the project's GitHub issues and closed them across all three milestones. Here are the key issues I worked on:

| Issue | What I did |
|---|---|
| #8 | Redesigned the Leaflet marker icons so bus and shuttle stops are visually distinct on the transit map |
| #9 | Wired the interactive map into the scheduling flow so users click a pin instead of picking from a dropdown |
| #11 | Overhauled the "create a new spot" submission form UX with appropriate radio buttons, checkboxes, and dropdowns for each amenity type |
| #15 | Added a map-click coordinate picker to admin review so admins no longer have to type raw latitude and longitude |
| #16 | Condensed the admin dashboard listing to one line per spot with expandable details and inline action buttons |
| #19 | Built admin controls for removing comments and managing user profiles |
| #20 | Integrated Resend for automated session-reminder emails, with a protected cron endpoint |
| #22 | Corrected the amenity filter logic so selecting multiple filters narrows results (AND) instead of widening them (OR) |
| #30 | Reorganized the spot detail page so amenity information is grouped by availability status (yes, no, unknown) |

I also handled cross-cutting work: populating the database with real campus study spots (#14), running accessibility audits and applying UI fixes (#13), collecting and incorporating user feedback (#10), adding image display for spots (#17), fixing admin routing bugs (#18), and merging milestone branches into main.

## Tech stack

Next.js 16, React 19, TypeScript, React-Bootstrap, Leaflet, NextAuth, Prisma ORM, PostgreSQL, Resend (email), TheBus HEA API, Playwright (testing), Vercel (deployment).

## Outcome

The finished application covers the full study-session lifecycle, from discovering a quiet spot with the right amenities, to scheduling a group session there, to getting an email reminder before it starts. The project was developed across three milestones for ICS 314 at UH Mānoa.

Hosted app: <a href="https://study-spottah.vercel.app/">Study Spottah</a>
Source code: <a href="https://github.com/Consonant-Soup/Study-spottah">github.com/Consonant-Soup/Study-spottah</a> · Organization page: <a href="https://consonant-soup.github.io/">consonant-soup.github.io</a>