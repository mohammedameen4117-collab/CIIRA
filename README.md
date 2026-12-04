# CAIRA – Robot Dashboard

A single-page dashboard for the CAIRA AI-powered autonomous robot project.

## Run
Open `index.html` in any browser. No build step or server needed.

## Tabs
- Dashboard: status, animated face, voice chat, obstacle radar, room inspection, module health
- Control: manual drive pad, command log, camera placeholder
- Project: objectives, working principle, hardware, software, applications, future work

## Note
All readings are simulated demo data. To connect a real robot, run a small Flask/FastAPI
server on the Raspberry Pi and replace the simulated functions in the script
(sensors(), drive(), startInspect(), ask()) with fetch() calls to it.
