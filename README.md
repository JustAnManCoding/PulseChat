# PulseChat
PulseChat 2.1 update

Files:
- index.html: updated frontend
- pulsechat-worker.js: updated Cloudflare Worker

Install without CLI:
1. Cloudflare Dashboard -> Workers & Pages -> pulsechat-api -> Edit code.
2. Replace the Worker code with pulsechat-worker.js and Deploy.
3. In the GitHub repository, replace the site file index.html with this index.html and commit the change.
4. Refresh PulseChat. No D1 SQL migration is required.

New features:
- Settings button with password change.
- Password change requires an active signed-in session and a new password (8-128 characters).
- The current session is retained; all other sessions for that account are revoked.
- Light/dark theme changes smoothly and the preference stays saved in local storage.
