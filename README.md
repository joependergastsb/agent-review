# Outreach Agent Review: setup

Do these once. Total time is about 20 minutes.

## 1. Firebase console (https://console.firebase.google.com, project: outreach-agent-review)

1. **Authentication > Sign-in method**
   - Email/Password: turn on, and also turn on **Email link (passwordless sign-in)**. Save.
   - Google: turn on (choose a support email). Save. You, the admin, will sign in with this.
2. **Firestore Database > Rules**: replace everything with the contents of `firestore.rules`, then click **Publish**.
3. **Authentication > Settings > Authorized domains**: after step 2 below you will know your GitHub address, which looks like `yourusername.github.io`. Add that domain here.

## 2. GitHub Pages

1. On github.com click **New repository**. Name it, for example, `agent-review`. Choose **Public**. Click **Create repository**.
2. Click **uploading an existing file**. Drag in `index.html` and `.nojekyll` from this folder (and `firestore.rules`, optional). Click **Commit changes**.
   Do NOT upload `iterable_hub_export.json`. It holds client content and the repository is public.
3. **Settings > Pages**. Under Build and deployment choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your site appears at `https://yourusername.github.io/agent-review/`. Add `yourusername.github.io` to Firebase Authorized domains (step 1.3).

## 3. First sign-in and data

1. Open your site and click **Continue with Google**, using joependergast.outreachtest@gmail.com. You land in the Command Center.
2. On the home screen open **Import data from the old Command Center**, paste the contents of `iterable_hub_export.json`, and click Import.
3. Open the client, check the reviewers' emails, click **Publish to reviewers**.

## 4. Test before inviting anyone

1. Click **Preview as reviewer** (top bar) and complete one output. Your preview scores are not counted.
2. In a private window, sign in with a second email that is NOT on the reviewer list. It must say "No review found for this email".
3. Add that email as a reviewer and save. Reload the private window. The review should now open.
4. In the Firebase console, **Firestore > Rules > Rules playground** can simulate reads too.

## Notes

- Reviewers enter their email on the page and receive a one-time sign-in link. They must open it in the same browser. Sign-in emails can land in spam.
- Access is enforced by the database rules, which compare the signed-in verified email with the client's reviewer list. Emails are matched in lowercase.
- Free plan limits: https://firebase.google.com/pricing
