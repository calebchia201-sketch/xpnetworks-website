# XP NETWORKS website

A responsive, static landing page for XP Networks Remote.

## Preview
Open `index.html` in a browser.

## Publish for free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository named `xpnetworks-website`.
3. Upload `index.html` to the repository's main/root folder.
4. Open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Choose branch `main`, folder `/ (root)`, then Save.
7. GitHub will show the public website address after it publishes.

## Connect the access request form
1. Create a Google Form with only the information you genuinely need (for example: contact email, channel name, and a short description of the user's setup).
2. Do not ask for passwords, OBS WebSocket keys, pairing codes, or other secrets.
3. In `index.html`, find `ADD_YOUR_GOOGLE_FORM_LINK_HERE` and replace it with your Google Form's public responder link.
4. Add a clear privacy notice explaining who receives the information, why it is collected, how long it is kept, and how applicants can request deletion. Get help from a parent/responsible adult before collecting real people's personal data.

## Important before public release
This is a static marketing page, not a complete application-management system. The application form is not connected until you add your own form link. It has no admin login, email automation, or private download system. Do not publish XP Networks Remote for public use until its security, authentication, pairing, and update process have been reviewed and tested. Never expose OBS WebSocket or the local bridge directly to the public internet.
