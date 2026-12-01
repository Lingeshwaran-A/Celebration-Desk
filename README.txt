Celebration Desk - DEPLOY GUIDE (static site, no server, no build step)

FILES IN THIS ZIP
  index.html    the whole tool (open it by double click to test on your PC first)
  _headers      security headers (Cloudflare Pages / Netlify)
  netlify.toml  same headers, Netlify format
  README.txt    this guide

==========================================================
OPTION 1 - NETLIFY (easiest, about 2 minutes)
==========================================================
 1. Unzip this file. You get a folder "celebration-desk".
 2. Open https://app.netlify.com/drop in your browser (sign up free if asked).
 3. Drag the whole "celebration-desk" FOLDER onto the page.
 4. Wait few seconds. Netlify gives you a link like https://random-name-123.netlify.app
 5. Site settings > Change site name: set a good name, e.g. celebration-desk-azura.
    Your address becomes https://celebration-desk-azura.netlify.app
 6. Open the link, go to "Update database", add your Excel files.
 7. BOOKMARK this address. Always open the site from this same address.

TO UPDATE THE SITE LATER (new version)
 - Netlify: Site > Deploys > drag the new folder onto "Drag and drop your site folder here".
   The address stays the same, your data stays too.

==========================================================
OPTION 2 - CLOUDFLARE PAGES
==========================================================
 1. dash.cloudflare.com > Workers & Pages > Create > Pages > Upload assets.
 2. Project name: celebration-desk (this becomes celebration-desk.pages.dev).
 3. Drop the unzipped folder > Deploy site.
 4. Update later: project > Create deployment > upload the new folder.

==========================================================
OPTION 3 - GITHUB PAGES
==========================================================
 1. New repository (private repos need a paid plan for Pages, public is fine as data is not in the repo).
 2. Upload index.html. Settings > Pages > Deploy from branch > main / root.
 3. Address: https://<username>.github.io/<repo>/

==========================================================
VERY IMPORTANT - WHERE YOUR DATA LIVES
==========================================================
 Employee database, relieved log, history, fixes and photo marks are saved INSIDE THE BROWSER
 for that exact web address. Nothing is uploaded to any server.
 - Use ONE fixed address. A different address (or a renamed site) starts empty.
 - Use the same browser + same computer each time. Do not clear "site data / cookies".
 - Chrome and Edge are separate: data in Chrome is not visible in Edge.
 - After every monthly update: Update database > Backup > Download backup.
   Keep that .json file safe (email it to yourself / put on a drive).
 - New computer or browser: open the site > Update database > Backup > Restore from backup.

FIRST TIME MOVING FROM THE CLAUDE ARTIFACT PAGE
 The data you have in the Claude page is NOT automatically in the new website.
 1. In the Claude page: Update database > Backup > Download backup.
 2. Open your new website > Update database > Backup > Restore from backup > choose that file.
 3. Check Find people shows everyone. Done.

MONTHLY ROUTINE
 1. Update database > "This update is for" = the month > add the new Excel file(s) > Save.
 2. Check History and Relieved log.
 3. Download backup.

PRIVACY
 The page has noindex headers, but the address is public if someone knows it. The employee data
 is not on the server, so nobody can see it from the address alone. If only some people must open
 the page: Netlify (paid) site password, or Cloudflare Access (free for small teams).

TROUBLESHOOTING
 - "Excel reader could not load": needs internet for the Excel library (cdnjs). Reload the page.
 - Data looks empty: you opened a different address or browser. Restore from backup.
 - Download button does nothing: allow downloads / pop-ups for the site in the browser.
 - Old version still showing after update: hard refresh (Ctrl + Shift + R).
