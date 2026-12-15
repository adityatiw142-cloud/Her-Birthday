# Birthday surprise (static site for Vercel)

- `/` her game. `/admin` your dashboard. `content.json` + `media/` hold all content.

## Deploy
1. Put this folder in a GitHub repo, then in Vercel: Add New > Project > import it.
   Framework preset: Other. No build command, no output directory.
   (Or run `npx vercel --prod` inside this folder.)
2. Open `your-site.vercel.app/admin`, fill in names, photos, questions and songs.
3. Click "Download update (zip)", unzip, and copy `content.json` + the `media` folder
   into this project (replace the old ones). Push to GitHub (or `npx vercel --prod`).
   Her page at `/` now shows your content.

## Notes
- The dashboard saves drafts in your browser only; it cannot change the live site.
- Keep songs short (trimmed mp3, ideally under 5 MB each). Music starts after she taps the gift.
- Don't share the /admin link: it shows the answers. Answers are also visible in content.json.
