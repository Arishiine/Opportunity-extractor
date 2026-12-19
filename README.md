# Opportunity Extractor

Paste a link or page text. Gemini reads it and the app adds a row to your Google Sheet
(opportunity, institution, deadline, benefits and the other columns).

Netlify Functions do not run Python, so the small server part is JavaScript (one file, no dependencies).

## Setup (about 15 minutes)

1. **Gemini key.** Create a free key at https://aistudio.google.com/apikey
2. **Google service account** (lets the app write to your sheet):
   - Google Cloud Console > create a project > enable "Google Sheets API"
   - IAM & Admin > Service Accounts > create one > Keys > Add key > JSON (downloads a file)
   - Open your sheet > Share > paste the service account's email (looks like name@project.iam.gserviceaccount.com) > Editor
3. **Put this folder on GitHub**, then in Netlify: Add new site > Import from Git.
   Build command: leave empty. Publish directory: `public`.
4. **Netlify > Site configuration > Environment variables.** Add everything from `.env.example`.
   For `GOOGLE_SERVICE_ACCOUNT_JSON`, paste the whole JSON file contents.
5. Redeploy, open the site, enter your password, paste links.

## Notes
- If Gemini returns a 404 for the model, set `GEMINI_MODEL` to a current Flash model from AI Studio.
- Free Gemini quotas are small and change. Do a handful of links at a time.
- Sites that block bots (LinkedIn, some university pages) fail with a clear message. Paste the text instead.
- Rows are marked "Auto-extracted. Check the official page." Always verify deadlines and amounts before applying.
- Duplicate links are skipped.
- To run locally: `npm i -g netlify-cli`, copy `.env.example` to `.env`, run `netlify dev`.
