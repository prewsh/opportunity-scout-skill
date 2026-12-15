# Set up the scout

Use a dedicated local project directory. Interview the user one question at a time unless they already supplied the answers. Ask about career stage, skills, evidence of work, target geography and remote preferences, goals, prioritized opportunity types, optional public profile links, and their time zone. Ask about strict constraints only when relevant, such as work authorization, student status, or deadlines. Never infer personal details or request credentials.

Create missing files from [the templates](../assets/). Keep the user's existing content. Leave optional fields blank if unspecified.

- Fill `PROFILE.md` from the interview and local sources the user approves.
- Initialize `POSITIONING.md` with the blank template. Run the positioning audit when the user wants it or supplies sources for it during setup.
- Create `inputs/` and `reports/`. Invite the user to put any optional résumés or exports into `inputs/` locally.
- Initialize `HISTORY.csv` with the packaged header only if it is missing.
- In a Git workspace, add the private-file patterns from [private-files.gitignore](../assets/private-files.gitignore) to the existing `.gitignore` without overwriting it. If the files are already tracked, tell the user that adding ignore rules does not remove them from Git.

Offer a manual test in the same workspace. Verify the official links, eligibility, deduplication and saved report before enabling any optional recurring run. If requested, use the host's scheduler with the workspace, user-selected time zone and schedule, invocation, and delivery mode. Check that an unattended run will have the required web access and file permissions.
