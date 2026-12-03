<html><head></head><body><p>Once you have post-processed the data from a crawl, you must add it to the UI repository for it to be displayed.</p>
<h2>Add a crawl</h2>
<ol>
<li>Go to the <a href="https://drive.google.com/">Crawl_Results_Overall</a> folder, and open the Google Sheets document for your intended state (e.g. Crawl_Data_CA).</li>
<li>Open up the sheet for the appropriate month and year.</li>
<li>Go to File → Download → Comma Separated Values (.csv).</li>
<li>Check the name of the file is using the exact convention <code>Crawl_Data_[STATE] - [Month][Year].csv</code> (e.g. <code>Crawl_Data_CA - May2026.csv</code>). This naming is required, because the app reads the state and date from the filename:
<ul>
<li><code>[STATE]</code> is the uppercase state code: <code>CA</code>, <code>CO</code>, <code>CT</code>, or <code>NJ_NY</code>.</li>
<li>There is a space, a hyphen, and a space between the state and the period.</li>
<li><code>[Month]</code> is the standard 3-letter abbreviation, capitalized exactly like this: <code>Jan</code> <code>Feb</code> <code>Mar</code> <code>Apr</code> <code>May</code> <code>Jun</code> <code>Jul</code> <code>Aug</code> <code>Sep</code> <code>Oct</code> <code>Nov</code> <code>Dec</code>. Full names (<code>April</code>) and other spellings (<code>Sept</code>) are not accepted. For a crawl spanning multiple months, concatenate them in order with no spaces, e.g. <code>AugSepOct2025</code>. The site displays it as a range from the first to the last month ("Aug-Oct 2025").</li>
<li><code>[Year]</code> is the four-digit year, immediately after the month(s) with no space (e.g. <code>May2026</code>, not <code>May 2026</code>).</li>
</ul>
</li>
<li>Move the file into the <code>gpc-web-ui/client/crawl-data/</code> folder. (Not <code>public/</code>.)</li>
<li>Open a terminal in <code>gpc-web-ui/client/</code> and run:
<pre><code>npm install        # first time only
npm run add-crawl
</code></pre>
This converts every CSV in <code>crawl-data/</code> into the compressed files the site loads (in <code>public/</code>). It takes a few minutes. When it finishes it prints <code>Done.</code></li>
<li>Optional: run <code>npm run dev</code> to check the new period in the browser.</li>
<li>Commit and push <code>crawl-data</code>, <code>public</code> and <code>src/generated</code>. When the site is redeployed, the new period appears in the dropdown on its own, and the newest period becomes the default that loads at the root URL.</li>
</ol>
<p>No code changes are needed.*</p>
<p>*Except for a brand-new state (not CA, CO, CT or NJ_NY), which also needs a few code edits.</p>
<h2>Replace a crawl</h2>
<p>Delete the old CSV from <code>crawl-data/</code>, put the new one in, and run <code>npm run add-crawl</code>. Then commit and push as above.</p>
<h2>Remove a crawl</h2>
<p>Delete the CSV from <code>crawl-data/</code>, run <code>npm run add-crawl</code>, then commit and push.</p>
<h2>How it works</h2>
<p><code>npm run add-crawl</code> rebuilds everything in <code>public/</code> from the CSVs in <code>crawl-data/</code> every time. Data files whose CSV is no longer in <code>crawl-data/</code> are deleted, so the two always match. Other files in <code>public/</code> (the JSON files, images, privacy policy) are never touched. If anything fails, nothing is deleted.</p>
<p>You need Node 22.15 or newer (<code>node --version</code>).</p>
<h2>Troubleshooting</h2>

Message | What to do
-- | --
is not named correctly | Rename the CSV to match the convention in step 4. Most often this is a month spelled Sept or April instead of Sep or Apr.
Two CSVs are the same period | The same file is in crawl-data/ twice (e.g. in two subfolders). Delete one.
No crawl CSVs found | crawl-data/ is empty, so nothing was changed.
... is a raw CSV and is ignored (when running npm run dev) | A CSV is sitting in public/. Move it to crawl-data/.
missing expected column(s) | The CSV is missing a column the dashboard needs. Re-export it from the sheet.
no built-in zstd | Your Node is older than 22.15. It still works, but the files are about 2x larger. Please upgrade Node.

</body></html>Once you have post-processed the data from a crawl, you must add it to the UI repository for it to be displayed.