# Kindle Household Dashboard

A static, browser-based household dashboard designed for a landscape Kindle Fire. It can show:

- A three-day Google Calendar agenda from up to three separately authorized Google accounts
- Google Tasks due today or overdue, with the ability to mark a task complete in its original account
- Current weather for the Wolverine, Michigan area
- An optional rotating slideshow from a folder in the personal Google Drive account
- Adjustable text size

The site is hosted as static files on GitHub Pages. It does not use Apps Script, a database, a server, or a paid hosting service.

## Important privacy and security notes

- The GitHub Pages site and repository are public. Anyone with the site URL can open the dashboard page.
- Google Calendar, Tasks, and Drive data are requested directly from Google after a visitor signs in. The site does not send that data to GitHub or store it on a server.
- OAuth access tokens are held only in the current browser page memory. Reloading the page clears them, so connect the accounts again after a reload or browser restart.
- The Google OAuth **client ID is not a client secret**. Never put a client secret, password, refresh token, or API key with unrestricted permissions in this repository.
- Anyone who visits the public page can authorize their own Google account in their browser. They do not gain access to your accounts or data.
- Your school or consulting Google Workspace administrator may restrict third-party OAuth apps or access to Calendar, Tasks, or Drive. If authorization is blocked, an administrator may need to approve the app.

## 1. Add your Google OAuth client ID

Open `index.html` in a text editor such as Notepad. Near the beginning of the JavaScript, find:

```js
const GOOGLE_CLIENT_ID = 'PASTE_YOUR_GOOGLE_OAUTH_CLIENT_ID_HERE';
```

Replace the placeholder with your existing Google OAuth 2.0 **Web application client ID**, keeping the single quotes. It normally ends in `.apps.googleusercontent.com`.

Do not paste a client secret into this file.

## 2. Configure the Google Cloud project

Use the Google Cloud project that owns that OAuth client ID:

1. Open https://console.cloud.google.com/.
2. Select the correct project.
3. Under **APIs & Services → Library**, enable:
   - Google Calendar API
   - Google Tasks API
   - Google Drive API
4. Open **Google Auth Platform → Clients** (or APIs & Services → Credentials, depending on the console layout).
5. Edit the existing OAuth client. Confirm its application type is **Web application**.
6. Under **Authorized JavaScript origins**, add the GitHub Pages origin. Replace `YOUR-GITHUB-USERNAME` with your GitHub username:

   `https://YOUR-GITHUB-USERNAME.github.io`

   The origin must not include `/kindle-household-dashboard/` or any other path.
7. Save the client.
8. In **Google Auth Platform → Audience**, if the app is in Testing mode, add each Google account you intend to connect as a test user. This includes the personal Gmail, school Workspace, and consulting/work account.

This dashboard uses Google's browser token flow. It does not require an Authorized redirect URI. Do not add `script.googleusercontent.com`.

Google may display an unverified-app warning because this is a personal OAuth project. Only proceed if the app is your own and the requested permissions match this dashboard. Workspace administrators can still block access.

## 3. Create the GitHub repository

1. Sign in at https://github.com/.
2. Select **New repository**.
3. Name it `kindle-household-dashboard`.
4. Set it to **Public**. GitHub Pages on the free plan requires a public repository for this setup.
5. Choose **Add a README file** if GitHub offers that option, then create the repository.

## 4. Upload the dashboard files

1. Open the new repository.
2. Choose **Add file → Upload files**.
3. Upload `index.html` and `.nojekyll` from this folder. You can also upload `README.md`.
4. Make sure `index.html` is in the repository's top-level folder, not inside another folder.
5. Select **Commit changes**.

## 5. Turn on GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`.
4. Save.
5. Wait a minute or two. GitHub will show the published address, usually:

   `https://YOUR-GITHUB-USERNAME.github.io/kindle-household-dashboard/`

Open that address in Chrome on your computer first. Once it works there, open the same address on the Kindle Fire.

## 6. Connect your accounts

1. Open the dashboard.
2. Select **Connect** beside Personal Gmail. Choose the personal account and approve the requested permissions.
3. Repeat for School Workspace and Consulting / Work, choosing the correct account each time.
4. Use **Refresh** if the calendars or tasks do not appear immediately.

The consulting calendar will show only the event details that account is permitted to see. If it is shared as free/busy only, events may appear as “Busy.” The dashboard cannot bypass the calendar owner's sharing permissions.

Google Tasks are separate for each account. The dashboard requests each account's task lists and lets you check off tasks in that same account.

## 7. Add your Google Drive photo folder (optional)

1. Open the photo folder in your personal Google Drive.
2. Copy the folder ID from the URL. It is the long value after `/folders/`.
3. In the dashboard, open **Settings**.
4. Paste the folder ID and choose **Save**.
5. Make sure your personal Google account is connected.

The folder must contain image files that the connected account can read. The dashboard rotates through up to 30 images.

## 8. Use it on the Kindle Fire

1. Open Silk Browser.
2. Visit the GitHub Pages address.
3. Rotate the device to landscape orientation.
4. Use Settings to adjust text size and optionally add the photo folder.
5. For a dashboard-style display, keep the browser open and prevent the tablet from sleeping if its settings allow it.

If Google sign-in does not open on the Kindle, first connect and test the accounts in a current desktop Chrome browser. Older Silk versions may not fully support Google's sign-in library.

## Troubleshooting

- **“Origin is not allowed”**: Add the exact origin `https://YOUR-GITHUB-USERNAME.github.io` to the OAuth client's Authorized JavaScript origins. Do not include the repository path or trailing slash.
- **“Access blocked” or administrator policy message**: The school or consulting Workspace administrator may need to allow the OAuth app or requested Google APIs.
- **Calendar loads but Tasks do not**: Confirm Google Tasks API is enabled and that the account granted the Tasks permission.
- **Drive photos do not load**: Confirm Drive API is enabled, the folder ID is correct, and the personal account has access to the images.
- **You refreshed the page and accounts show disconnected**: This is expected. Tokens are deliberately kept in memory only. Reconnect the accounts.
- **Changes do not appear after uploading a new file**: Wait for the GitHub Pages deployment to finish, then hard-refresh the browser.

## Current limitations

- Tokens are not persisted between page loads. This is intentional for a static site without a secure backend.
- The dashboard displays tasks due today or overdue, not tasks with future due dates.
- The dashboard is a personal-use tool, not a managed multi-user application.
