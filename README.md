# TRIAL: CPV dashboard with Old vs New SH

Trial only. Old vs New SH reads the workbook copy "Copy11", not the live December workbook. The live workbook, its script and the `CPV` repo are not changed.

All pages of the existing CPV dashboard, plus one new page: **Old vs New SH**.
This is a copy in its own repo. The original `CPV` repo is not changed.
A later change in the old repo must also be made here.

## Set up

1. In the CPV workbook that has the tab `Old_New_SH_Summary`, open **Extensions > Apps Script**.
2. Add a new script file `OldNewSH` and paste `OldNewSH.gs`. Leave the old files as they are.
3. In `WebApp.gs`, add this as the first line inside `doGet(e)`:
   `if (e && e.parameter && e.parameter.page === 'oldnew') return oldNewResponse_();`
4. Run `testOldNew` and check the log.
5. Deploy as a web app and paste the `/exec` URL into `OLDNEW_FEEDS` in `index.html`.
6. Upload `index.html` and `README.md` to the new repo and turn on Pages.

**Access:** the web app must be open to *Anyone* for GitHub Pages. The same address also serves the existing dashboard feed, which includes SH-level data.

## New month

Copy the workbook as usual; the tab and the script come with it. Deploy it, then add the month and its URL to `MONTH_URLS` and `OLDNEW_FEEDS`.
