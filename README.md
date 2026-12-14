# Exclusive Preview 🔒

A one-page GitHub Pages prank. Visitors see an "exclusive preview" card. When they tap **Unlock preview**, a Rick Roll plays full screen and loops.

Video: https://www.youtube.com/watch?v=xvFZjo5PgG0

## Deploy on GitHub Pages

1. Create a new **public** repository on GitHub, for example `exclusive-preview`.
2. Upload `index.html` and this `README.md` to the root of the repo. You can use **Add file → Upload files**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**. Pick branch `main` and folder `/ (root)`, then click **Save**.
5. After about a minute the site is live at `https://<your-username>.github.io/exclusive-preview/`.

## Notes

- Browsers only allow video to autoplay with sound after a click, so the unlock button is there for a reason.
- The link preview in WhatsApp, Teams and similar apps uses the `og:` tags in `index.html`. Change the title and description there if you want different bait text.
- To use a different video, change `VIDEO_ID` in the script.
