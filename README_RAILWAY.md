# GIXSS GLORY V5 — Railway

This package is based on the uploaded GIXSS GLORY V5 Pterodactyl project and keeps its existing aiohttp application and Telegram-related files. It is configured to run on Railway.

## Deploy

1. Upload/deploy the project to Railway.
2. Set `ADMIN_PASSWORD` in Railway Variables to a strong private value.
3. Set `DATA_DIR=/data`.
4. Attach a Railway Volume mounted at `/data`.
5. Generate a public domain and deploy.

Railway provides `PORT` automatically. The app also retains `SERVER_PORT` compatibility for Pterodactyl.

## CRAFLAND tab

The dashboard includes a CRAFLAND tab for authenticated per-user `accounts.json` upload. The file can contain a JSON array of account objects or `uid:password` lines. Maximum file size is 2 MB. Account values are not sent back to the browser.

The source archive's standalone Follow/Unfollow execution is not connected in this build; the integrated part is the authenticated upload/storage UI only.
