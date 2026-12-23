# NEXUS — Personal Intelligence Hub

A responsive, local-first personal workspace deployed on Vercel.

## Current features
- Overview dashboard with task metrics and completion progress
- Task creation, priorities, completion, filtering and deletion
- Project creation, status updates and deletion
- Knowledge notes with local persistence
- JSON export/import backup
- Installable PWA shell and basic offline caching
- Responsive dark navy/cyan interface

## Important limitations
- Data is stored in the current browser only (localStorage); it does not sync across devices.
- No authentication or cloud database is configured.
- AI Studio is a prompt scratchpad only. It does not call an AI model and does not store API keys.
- The included starter data is demo content and can be removed from Settings.

## Run locally
Open `index.html` in a browser, or serve the directory with any static web server.

## Deploy
The app is static and can be deployed directly to Vercel.