# DevOps Week 02

## Overview
A sample project used to practice Git branching, merging, conflict resolution,
and pull requests as part of a DevOps Week 02 hands-on activity.

## Project Structure
- `src/app.js` — main application entry point
- `src/config.js` — app configuration
- `docs/notes.md` — project notes
- `.env.example` — sample environment variables
- `.gitignore` — files excluded from version control

## Setup
1. Clone the repository.
2. Run `node src/app.js` to start the app.

## Git Workflow Used
- Created two feature branches (`feature-app-update`, `feature-config-update`) from `main`.
- Made independent changes in each, including an overlapping edit to `src/app.js`.
- Merged `feature-app-update` cleanly into `main`.
- Merging `feature-config-update` produced a merge conflict in `src/app.js`, which was
  resolved manually by combining both changes.
- Opened and merged a Pull Request for a final documentation update.

## Author
Tejas Revankar — Devops Week 02 Project 
