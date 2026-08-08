Once you have post-processed the data from a crawl, you must upload it to the UI repository for it to be displayed.

1. Go to the [Crawl_Results_Overall](https://drive.google.com/drive/u/0/folders/1Li5Ixlv3V8XrVYDK91Txag56Cun6tQ4j) folder, and open the Google Sheets document for your intended state (e.g. [Crawl_Data_CA](https://docs.google.com/spreadsheets/d/1xDz4RS5tlWBmAS33xVEOk2rqtc21lSkdInRv9J02ZFs/edit?gid=0#gid=0)).
1. Open up the sheet for the appropriate month and year.
1. Go to File → Download → Comma Separated Values (.csv).
1. Name the file using the exact convention Crawl_Data_[STATE] - [Month][Year].csv (e.g. Crawl_Data_CA - May2026.csv). This naming is required — the app reads the state and date from the filename, so it must match exactly:
   * [STATE] is the two-letter uppercase code (e.g. CA, CO, CT, NJ).
   * There is a space, a hyphen, and a space (-) between the state and the period.
   * [Month] is a month name or abbreviation (Jan/January, Feb/February, …). For a crawl spanning multiple months, concatenate them in order with no spaces, e.g. AugSeptOct2025.
   * [Year] is the four-digit year, immediately after the month(s) with no space (e.g. May2026, not May 2026).
5. Move the file into the gpc-web-ui/client/public/[STATE]/ folder for your state (e.g. gpc-web-ui/client/public/CA/). Create the [STATE] folder if it does not exist yet.
6. That's it — no code changes are needed. The list of available periods is generated automatically at build time by scanning the CSV files in client/public/, then sorted by date. When the site is rebuilt/redeployed, the new file appears in the dropdown on its own, and the newest period becomes the default that loads at the root URL.
Why the naming matters: the app derives the date from the filename and sorts periods by it. As long as files follow the Crawl_Data_[STATE] - [Month][Year].csv convention, the sorting stays correct and "latest" always resolves to the most recent crawl automatically. A file that doesn't match the pattern is skipped (with a build warning), so it won't show up in the UI. Once you have post-processed the data from a crawl, you must upload it to the UI repository for it to be displayed.