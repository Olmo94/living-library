# The Living Library · Singha Park

Parent guide for The Living Library nature trail at Singha Park Chiang Rai.
Scan a QR code, enter a nickname, and follow the missions at ST1–ST3 with your kids.

- Single static page: `index.html` (no build step, no server)
- Anonymous visit count only: date, language and a random phone ID are sent to the project's Google Sheet (set `LOG_URL`); the nickname is never sent
- Nickname and progress are stored only in the visitor's browser (localStorage)
- Deep links per station: `#st1`, `#st2`, `#st3`
