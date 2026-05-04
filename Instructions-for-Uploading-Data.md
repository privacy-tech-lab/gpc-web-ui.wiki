Once you have post-processed the data from a crawl, you must upload it to the UI repository for it to be displayed.

1. Go to the [Crawl_Results_Overall](https://drive.google.com/drive/u/0/folders/1Li5Ixlv3V8XrVYDK91Txag56Cun6tQ4j) folder, and open the google sheets document for your intended state (e.g. [Crawl_Data_CA](https://docs.google.com/spreadsheets/d/1xDz4RS5tlWBmAS33xVEOk2rqtc21lSkdInRv9J02ZFs/edit?gid=0#gid=0)).
2. Open up the sheet for the appropriate month and year.
3. Go to File -> Download -> Comma Separated Values (.csv)
4. Move the downloaded files into the `gpc-web-ui/client/public/{STATE}` folder for your state.
5. Open `gpc-web-ui/src/App.jsx`.
6. Update `const timePeriods = useMemo(...` with the key (e.g. Jan2026) and display label (e.g. January 2026).
7. Add the key (e.g. Jan2026) to the list of your state's keys in `const stateMonths = {...` (e.g. `CA: ['August2025', 'Jan2026']`).