CineSongi SEO + rebrand update
==============================

Upload/replace these files in the GitHub repository ROOT:
- index.html
- sitemap.xml
- robots.txt
- manifest.webmanifest

Keep these existing image assets in the same root (do not rename them):
- og.png
- icon-192.png
- icon-512.png

Keep the current APK in the same root with this exact name:
- CineSongi.apk

The HTML download button and SoftwareApplication structured data point to:
https://cinesongi.vercel.app/CineSongi.apk

IMPORTANT — Vercel domain setup:
The files now use https://cinesongi.vercel.app/ as the canonical host. Updating HTML does not itself claim or assign that Vercel hostname. In Vercel, open the project > Settings > General and rename the project to `cinesongi` (if the name is available). Then check Settings > Domains and ensure cinesongi.vercel.app is assigned to the Production environment. Verify that the new URL loads before treating the migration as complete.

The old domain https://dujone.vercel.app/ is not automatically redirected by these files. Keep it assigned temporarily and configure a permanent redirect to https://cinesongi.vercel.app/ if you want to preserve old links and consolidate search signals.

SEO notes:
- The title and description describe the actual Android app and its supported watch-together features.
- The JSON-LD describes the website, Android application, and visible FAQs. Structured data does not guarantee rich results or top ranking.
- Submit https://cinesongi.vercel.app/sitemap.xml in Google Search Console after the new hostname is live.
- Request indexing for the homepage in Search Console.

Do not upload any keystore or signing password to a public GitHub repository.
