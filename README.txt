2026 CHISLEHURST CHRISTMAS QUIZ — WEBSITE FILES

CONTENTS
- index.html                 The landing page
- assets/quiz-sign.jpeg      Your supplied quiz artwork

BEFORE PUBLISHING
1. Open index.html in a text editor.
2. Find the two href values:
      href="full-version.html"
      href="audio-only.html"
3. Replace each with the real destination for that quiz version.
   This can be a relative filename in this repository, or a full https:// URL.
4. Save the file.

If you keep the links as relative filenames, put those quiz files in the same
folder as index.html. If they are hosted elsewhere, use their full public URL.

GITHUB PAGES FILE STRUCTURE
Put index.html and the assets folder in the publishing folder (normally the
repository root, or /docs if GitHub Pages is configured to publish /docs).

Example:
  repository/
    index.html
    assets/
      quiz-sign.jpeg
    full-version.html       (optional, if hosted in this repository)
    audio-only.html         (optional, if hosted in this repository)

The landing page does not preload either quiz. The larger Full Version is only
requested after a visitor clicks its link.

PUBLISHING
In the repository on GitHub.com:
Settings > Pages > Build and deployment
Source: Deploy from a branch
Branch: main
Folder: /(root)   (or /docs if you placed the site files there)
Save.

After deployment, use the Pages URL shown in Settings > Pages.
Google Sites: Insert > Embed > By URL, paste the GitHub Pages URL, Insert,
resize the embed, then Publish the Google Site. If the embed is awkward on
mobile, use a Google Sites Button linking to the Pages URL instead.
