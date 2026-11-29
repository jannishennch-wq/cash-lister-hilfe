# Sales overview (product overview) and CSV Lister

This section explains two Cash Lister tools:

- the **Sales overview**: it uses your eBay reports to find slow sellers, creates an end file for eBay and shows how long new listings take until their first sale.
- the **CSV Lister**: a lister that uploads products from your Product database to eBay as **one file**. Since version 46.0 all customers have it. The top of its page still says "new · in testing".

> Note for the assistant: Everything here reflects the current version of the extension as US customers see it (English interface, account country USA: amazon.com → ebay.com). Labels are quoted exactly as they appear on screen. Tab titles that the extension writes into eBay tabs stay German even in the English interface. Passages marked **Not confirmed:** are open points. Tell the customer honestly that you don't know for sure and refer them to support. Don't make anything up. Numbers in examples are just examples.

Some customers call the Sales overview "product overview". In the interface it's always called "Sales overview". If someone means the list of products that are still waiting to be listed when they say "product overview", they mean the **Product database** (see `references/finding-products-and-database.md`). If in doubt, ask briefly: "Do you mean the analysis of your eBay sales (Sales overview) or the list of your products that haven't been listed yet (Product database)?"

**Where everything is (short version):** You open both tools via the **sidebar** on the left, which is on every Cash Lister page: the Sales overview under "Analyze", the CSV Lister under "Work". You can also reach the CSV Lister via the **Dashboard** ("Activity" section). The Dashboard opens when you click the Cash Lister icon in Chrome (see `references/dashboard.md`).

## Contents

- [Part A: Sales overview](#part-a-sales-overview)
  - [A1. What it's for and where to find it](#a1-what-its-for-and-where-to-find-it)
  - [A2. Where the data comes from](#a2-where-the-data-comes-from)
  - [A3. Page layout](#a3-page-layout)
  - [A4. Importing reports – step by step](#a4-importing-reports--step-by-step)
  - [A5. What happens when importing (the rules)](#a5-what-happens-when-importing-the-rules)
  - [A6. The Last sold tab](#a6-the-last-sold-tab)
  - [A7. Creating an end CSV and uploading it to eBay](#a7-creating-an-end-csv-and-uploading-it-to-ebay)
  - [A8. The First sold tab](#a8-the-first-sold-tab)
  - [A9. Deleting the stored history](#a9-deleting-the-stored-history)
  - [A10. Where the data is kept](#a10-where-the-data-is-kept)
  - [A11. FAQ about the Sales overview](#a11-faq-about-the-sales-overview)
  - [A12. Problems and solutions for the Sales overview](#a12-problems-and-solutions-for-the-sales-overview)
  - [A13. US marketplace at a glance (Sales overview)](#a13-us-marketplace-at-a-glance-sales-overview)
- [Part B: CSV Lister](#part-b-csv-lister)
  - [B1. What the CSV Lister is](#b1-what-the-csv-lister-is)
  - [B2. Who sees the CSV Lister and how to open it](#b2-who-sees-the-csv-lister-and-how-to-open-it)
  - [B3. The shared Product database and “in progress”](#b3-the-shared-product-database-and-in-progress)
  - [B4. Requirements](#b4-requirements)
  - [B5. Settings the CSV Lister uses](#b5-settings-the-csv-lister-uses)
  - [B6. Layout of the CSV Lister page](#b6-layout-of-the-csv-lister-page)
  - [B7. The CSV Lister on the Dashboard and in the sidebar](#b7-the-csv-lister-on-the-dashboard-and-in-the-sidebar)
  - [B8. Daily quota](#b8-daily-quota)
  - [B9. What happens during a run](#b9-what-happens-during-a-run)
  - [B10. What goes into the listing (structure of the CSV file)](#b10-what-goes-into-the-listing-structure-of-the-csv-file)
  - [B11. Fee check with “List ONLY as New: Other” (not on ebay.com)](#b11-fee-check-with-list-only-as-new-other-not-on-ebaycom)
  - [B12. Images](#b12-images)
  - [B13. Upload to eBay and the result](#b13-upload-to-ebay-and-the-result)
  - [B14. Waiting products: fetch or forget](#b14-waiting-products-fetch-or-forget)
  - [B15. What happens to each product (overview)](#b15-what-happens-to-each-product-overview)
  - [B16. Canceling, stopping, page closed](#b16-canceling-stopping-page-closed)
  - [B17. Reports to support](#b17-reports-to-support)
  - [B18. Step by step: your first run](#b18-step-by-step-your-first-run)
  - [B19. FAQ about the CSV Lister](#b19-faq-about-the-csv-lister)
  - [B20. Problems and solutions for the CSV Lister](#b20-problems-and-solutions-for-the-csv-lister)
  - [B21. US marketplace at a glance (CSV Lister)](#b21-us-marketplace-at-a-glance-csv-lister)
- [What changed in version 46.0](#what-changed-in-version-460)
- [What this area doesn't know for sure](#what-this-area-doesnt-know-for-sure)

---

## Part A: Sales overview

### A1. What it's for and where to find it

The Sales overview answers two questions about your **currently active** eBay listings:

1. **"Last sold"** – Which listings haven't sold anything for a while (slow sellers)? You can select them and download them as an **end CSV** to end them on eBay all at once.
2. **"First sold"** – How many days does it take on average until a new listing makes its first sale (time to first sale)?

The page also has an "End worst listings" tab and a "Traffic report" row. **For ebay.com these two don't work yet** (see [A13](#a13-us-marketplace-at-a-glance-sales-overview)).

**How to open it:**

1. Click the Cash Lister icon in Chrome. The Dashboard opens.
2. Sign in if you haven't already (sign-in on the Dashboard, see `references/account-and-installation.md`). Without sign-in, the sidebar entries – except "Dashboard" and "Settings" – are grayed out and can't be clicked.
3. In the **sidebar** on the left, click "Sales overview" in the "Analyze" group.
4. The page opens in its **own tab**. The tab is called "Cash Lister – Sales overview", the top of the page says "Sales overview" and below it "Spot slow sellers, measure time to first sale, end your worst listings".
5. If the Sales overview is already open in a tab, the click jumps to that tab instead of opening a second one.

Good to know:

- The Sales overview is there for all signed-in customers; no special activation is needed.
- There's **no** card of its own for the Sales overview on the Dashboard. You always get there via the sidebar.
- If your subscription is suspended or your account is disabled, the entry is grayed out too (the bottom of the sidebar then says e.g. "Subscription suspended"). See `references/account-and-installation.md`.

### A2. Where the data comes from

The Sales overview only evaluates reports from eBay. You either let the page **get** them from eBay ("Get" button) or download them yourself in Seller Hub and import them ("Choose file" or drag and drop). Two reports are needed:

| Report | Row on the page | How the page recognizes it (column names in the header row) |
|---|---|---|
| **Active listings report** | "Active listings" (small next to it "Active listings CSV") | "Item number", "Custom label", "Available quantity", "Sold quantity", "Start date" |
| **Orders report** (sales) | "Orders report" (small next to it "365 days") | for ebay.com: "Sale Date", "Transaction ID", "Order Number" |

Important:

- The page recognizes a report **by its content (the header row)**, not by the file name and not by which row you drag it into. If you accidentally drag the orders report onto the active listings row, it's still imported correctly as an orders report.
- eBay's **upload templates for changes** (e.g. for price and quantity) have similar columns, but on purpose they are **not** accepted as an active listings report – otherwise they'd replace your stored listings.
- Use the file **exactly as eBay delivers it**. Don't open and save the reports in Excel first – Excel can change the separator or the character encoding, and then the page no longer recognizes the file.
- From the active listings report the page reads per listing: item number, title, custom label, available quantity, current price, start date and the total number of units sold ("Sold quantity").
- From the orders report the page reads per sold line item: transaction ID, sales record number, order number, item number, custom label, quantity and the "Sale Date" (or the payment date as a fallback).
- Sales and listings are matched via the **eBay item number** (not via the custom label).

The **custom label** (also called "SKU") is your own identifier for a listing. The **item number** is the number eBay gives each listing.

**Where you get the reports:** With "Get", the page fetches them from ebay.com itself – for that you have to be signed in to ebay.com in the same Chrome profile. Alternatively you download them yourself in ebay.com Seller Hub (in the reports area under Downloads).

**Not confirmed:** the exact labels of the selection fields and buttons on eBay's report pages, and exactly how you create the orders report there by hand. The extension doesn't prescribe that, and eBay changes its pages now and then. If you can't find a report, ask support – or simply use "Get".

### A3. Page layout

On the left is the sidebar (as on all Cash Lister pages). To the right of it, from top to bottom: the heading "Sales overview" with the line below it, then a row of tabs (round buttons):

- "Reports" (selected when you open the page)
- "Last sold"
- "First sold"
- "End worst listings" (not yet available for ebay.com, A13)

#### The "Reports" tab

- **Heading** "Reports" with the note "Get them from eBay automatically or drag a CSV here".
- **One row per report:**
  - "Active listings" (small next to it "Active listings CSV")
  - "Orders report" (small next to it "365 days")
  - "Traffic report" (small next to it "90 days") – doesn't work for ebay.com yet (A13)

  Each row has two buttons:
  - **"Get"** – gets the report from eBay automatically and imports it (tooltip: "Gets the report from eBay automatically and imports it"; for the orders report "Gets the orders report for the last 365 days from eBay automatically and imports it"). While eBay creates the report, it says e.g. "eBay is creating the active listings report… this can take a few minutes."
  - **"Choose file"** – opens the file selection; you can also choose **several** reports at once (e.g. active listings report and orders report together). The order doesn't matter, and the page recognizes each report by its content.

  Before the first import a row says "not imported yet". After importing, the row turns green and shows the report's date and the number of listings or orders. When you hover over it, you see the file name and "imported …" with date and time. This display stays after you close and reopen the page – so you always see which state is in there.
- **Drag and drop anywhere:** You can also drag reports anywhere onto the page. The page recognizes by itself which report it is.
- **Status line** below the rows: during the import it shows "Importing…", afterwards the result, e.g.
  - "Listings: … active" (if applicable with "· … orders for inactive listings discarded")
  - "Orders: … read, … of them for active listings · newest from …"
  - "Nothing imported."
  - When the page opens, it briefly says "Loading saved data…" – with big shops this can take a second or two.
- **Error line** (red) – errors when importing start with "Error:", usually followed by the file name. See [A12](#a12-problems-and-solutions-for-the-sales-overview).
- **Short overview** with three details:
  - "… active listings"
  - "… orders in history" (only orders that belong to currently active listings)
  - "Sales from … to …" (period of the stored sales; the end date is the "date of the sales data", see [A6](#a6-the-last-sold-tab)).
- **Footer of the card:** on the left the note "Only **one shop** is ever stored.", on the right the small red button **"Delete stored history"** (see [A9](#a9-deleting-the-stored-history)). After deleting, "History deleted." appears next to it.

#### The evaluation tabs

The tabs "Last sold" and "First sold" each show at the top a line "Data as of: Listings … · Orders through …" with the dates of the reports used ("missing" if a report is missing) and the button **"Update reports →"**, which takes you to the "Reports" tab. As long as a needed report is missing, there's a note instead of the table, e.g. "First get or import the active listings report and the orders report in the “Reports” tab."

### A4. Importing reports – step by step

**First import:**

1. In the same Chrome profile, be signed in to ebay.com (needed for "Get").
2. Open the Sales overview (sidebar → "Analyze" → "Sales overview"). The "Reports" tab is shown.
3. Click "Get" in the "Active listings" row and then in the "Orders report" row. Wait until eBay has created the report – this can take a few minutes.
   Or: download the current active listings report and the orders report in ebay.com Seller Hub yourself (don't change the files), click "Choose file" and select **both** files at once (or drag both onto the page).
4. Wait until the status line shows the result (instead of "Importing…").
5. Check the short overview: do the number of active listings and the period of the sales roughly match?
6. Switch to the "Last sold" tab.

**Updating later (recommended):**

1. Get a **fresh** active listings report and a **fresh** orders report – ideally on the same day.
2. Import both (with "Get" or "Choose file").
3. The sales history is **added to**, not replaced (see [A5](#a5-what-happens-when-importing-the-rules)).

**Rules when choosing several files:**

- At most **one** active listings report at a time. Otherwise you get: "Please import only one active listings report at a time – otherwise it’s unclear which one is current."
- **Several orders reports** at once are allowed (e.g. several periods). If they overlap, nothing is counted twice.
- First **all** chosen files are checked, then saved. If one file is broken, nothing at all is saved – you get an error message with the file name.
- While an import is running, the buttons are locked. If you choose more files during that time, it says: "An import is still running – please choose … again afterwards."
- You can choose the same file again at any time – it's then imported again.

### A5. What happens when importing (the rules)

**Basic rule: only currently active listings are shown.**

- **Active listings report:** It's a snapshot. The stored listings are **completely replaced** with every import. Stored orders for listings that are no longer in the new report (i.e. ended on eBay) are removed. The status line reports this as "… orders for inactive listings discarded".
- **Orders report:** All orders are saved – also those for listings that aren't (yet) in the stored active listings report. But only those for active listings are evaluated. The next active listings report clears away the rest.
- **Order doesn't matter:** You can import the orders report first and then the active listings report, or the other way round.
- **Nothing is counted twice:** Every sold line item has its own transaction ID at eBay. If you import the same report twice or two reports overlap, each line item counts only once. An order with several products stays complete.
- **The history keeps growing:** For active listings the page keeps older sales too that are no longer in a new orders report. So the stored history can reach further back than eBay's report. Consequence: if you delete the history and import again, you may then have **less** data than before.
- **One shop only:** The overview only ever stores one shop. If you import an active listings report that contains **not a single** one of the stored item numbers, the page asks (this only happens if orders are already stored – otherwise there's nothing to lose, and the new report is taken over without asking):

  > None of the … stored listings is in this active listings report – this is a different shop.
  >
  > The overview only ever stores one shop. Importing removes the stored sales history of the previous shop.
  >
  > Import anyway?

  - "Cancel" → nothing is imported ("Nothing imported.").
  - "OK" → the new shop replaces the old one; the sales history of the old shop is then gone. If not a single order is left, the "Orders report" row shows "not imported yet" again. Then import the orders report of the new shop.
  - Even **one** item number in common is enough for the page to treat the report as the same shop (even after a big cleanup).
- **Orders report without matches:** If an active listings report is already stored and not a single order from an orders report belongs to these listings, this appears (red):

  > Warning: no order from … belongs to the stored listings. Is the orders report from a different shop? If so, import the matching active listings report too.

  The orders are saved anyway.
- **After every successful import**, checkmarks you **set** by hand expire (a listing you checked back then may have sold again in the meantime). Checkmarks you **removed** by hand stay removed. See [A6](#a6-the-last-sold-tab).

### A6. The Last sold tab

Here you find slow sellers: listings that have sold at least once, but not for a certain number of days.

#### Controls

- **Heading** "Last sold", next to it the **count line**, e.g. "12 of 340 listings with 30+ days without a sale (counted up to 09/20/2026, the date of the sales data)".
- Below it the line "Data as of: …" with "Update reports →" (see A3).
- **"Suggest after [number] days without a sale"** – the threshold.
  - Default: **30**. Intended: 1 to 365.
  - The number is saved and is there again the next time you open the page. It's also one of the settings that go along with the export and the settings backup on the server.
  - When you change the number, the table is recalculated immediately.
- **"Create end CSV for selected" button** – see [A7](#a7-creating-an-end-csv-and-uploading-it-to-ebay).
- **"… selected"** – how many rows currently have a checkmark.
- Below that, if applicable, the orange warning box (see below) and, after creating the file, a gray note line.

#### The table

| Column | Meaning |
|---|---|
| "✓" | checkmark: should this listing go into the end CSV? |
| "Title" | title of the listing from the active listings report |
| "Item no." | eBay item number; a click opens the listing on ebay.com in a new tab |
| "Start" | start date of the listing |
| "Last sale" | date of the last stored sale |
| "Days without a sale" | days between the last sale and the **date of the sales data** (see below). From the threshold on, highlighted as a red badge. "Date unknown" (orange badge) if there are sales, but no readable date. |
| "Sales" | number of units sold in the **stored** history (not eBay's total) |
| "Quantity" | available quantity according to the active listings report; "0" is highlighted as an orange badge |

- **Sorting:** Clicking a column heading sorts by that column, a second click reverses the direction. Default: "Days without a sale", longest first. Listings with "Date unknown" are at the very top so you can look them up. The "✓" column can't be sorted.
- **Reddish rows** are the suggestions: listings with at least as many days without a sale as the threshold. They're checked automatically.
- **Who's missing from the table?** Listings that have **never** sold in the stored history. "Not sold since when" makes no sense with zero sales – you have to check such listings directly on eBay.
- **"Date unknown"** is never suggested (no automatic checkmark), so that a listing that just sold isn't ended by mistake.
- Long tables scroll in their own area; the column headings stay at the top.

#### Checkmarks by hand

- You can set or remove any checkmark. Your changes are saved and stay after sorting, changing the threshold, closing the page and restarting the browser.
- If you set a checkmark back to the suggestion, it no longer counts as a manual decision.
- After the next successful import of a report, checkmarks **set** by hand expire; ones **removed** by hand stay removed.

#### "Days without a sale" counts up to the date of the sales data – not up to today

This is the most common reason for confusion, so in detail:

- The **date of the sales data** is the date of the newest stored order – or the date in the file name of the orders report, if that's later. If you renamed the file, the page can't read this date; then only the newest order counts. **Not confirmed:** whether files from ebay.com always carry this date in their name.
- Example: orders report from 09/20, last order on 09/15 → counted up to 09/20 (up to then provably nothing more was sold).
- Why not up to today? Otherwise the number would grow every day on which you don't import a new orders report, and listings that sold in the meantime would look like slow sellers.
- The count line always says "(counted up to …, the date of the sales data)".
- For US accounts the page counts calendar days in the time zone in which ebay.com creates its reports (US West Coast).

#### Warning: sales data older than the active listings report

If the active listings report is **more than 2 days newer** than the date of the sales data, an orange box appears:

> The sales data only goes up to …, but the active listings report is from …. Sales in between are missing – please import the current orders report. Until then, nothing will be suggested for ending.

As long as this box is there, **no** row gets an automatic checkmark (even if the day count is marked red). Reason: otherwise running listings that sold in the missing period would be ended. Solution: import the current orders report.

The page takes the date of the active listings report from the file name; if the file was renamed, it takes the time of the import (only if the active listings report was imported after the orders report).

### A7. Creating an end CSV and uploading it to eBay

The end CSV is a file with which eBay ends all listings named in it as soon as you upload it in Seller Hub. **The Sales overview itself doesn't end anything.**

**Step by step:**

1. Make sure both reports are freshly imported and no orange warning box is shown.
2. In the "Last sold" tab, set the threshold (e.g. 30 days).
3. Check the reddish, pre-checked rows. Remove checkmarks for listings you want to keep; set checkmarks for others that should go.
4. Click "Create end CSV for selected".
5. Chrome downloads the file `beenden_YYYY-MM-DD.csv` (with today's date; "beenden" is German for "end"). The page says: "End file with … listing(s) downloaded – upload it to eBay; only then will they be ended."
6. In ebay.com Seller Hub, open the uploads page (Reports → Uploads; there's the "Upload template" button) and upload the file there.
7. Wait until eBay has processed the file. Only then are the listings ended. Check the result there ("Download results").
8. Afterwards get a **new active listings report** and import it. Only then do the ended listings disappear from the Sales overview too (along with their stored orders).

**What's in the file:** one line per selected listing with the action "End" (EndItem), the item number and the ending reason "not available anymore" (NotAvailable). It's the same format as the Tracker's end files.

**Notes:**

- If nothing is selected, you get "Nothing selected." and no file is created.
- Only real eBay item numbers (digits only) go into the file; each number only once.
- The end CSV doesn't change anything in your Product database or in product reservation.

**Not confirmed:** whether ebay.com accepts the end file unchanged in every case, which menu items in Seller Hub get you to the uploads page, and what exactly is shown there after uploading – that's eBay's page, not the extension's. Check the result after uploading and ask support if there are errors.

### A8. The First sold tab

Here you see how long new listings take until their first sale.

- **Key figures at the top:**
  - "Avg. … days to first sale" (average, with one decimal place, e.g. "Avg. 12.4 days")
  - "Median …" (the middle value: half the listings were faster, half slower – less sensitive to outliers than the average)
  - "Based on … listings" (how many listings go into the calculation)
  - If there are no reliable cases yet: "No reliable time to first sale yet."
- **Table:** "Title", "Item no." (link to the listing), "Start", "First sale", "Days to first sale". Sorted by days, fastest first. This table can't be re-sorted and has no checkmarks.

**Which listings count?** Only reliable cases:

- The page must know **all** sales of the listing. It checks this like so: eBay's "Sold quantity" (total over the whole run time) must not be larger than the number of stored sales. If it's larger, there were sales before your stored period – then the earliest stored sale isn't surely the first one, and the listing is left out.
- The first sale must not be before the start date.
- Uncertain cases are neither shown nor counted.

That's why the basis can be much smaller than the number of your listings, especially with old listings.

### A9. Deleting the stored history

- Small red button "Delete stored history" at the bottom right of the "Reports" tab.
- Confirmation: "Delete the entire stored history? Listings, orders and the traffic report will be removed."
- After "OK": all stored listings, orders and import states are gone, as are all your checkmark decisions (set and removed). Next to the button it says "History deleted.", the rows show "not imported yet" again.
- The threshold (e.g. 30 days) stays.
- While an import is running, this isn't possible: "An import is running – please delete afterwards."
- **Careful:** The stored history can reach further back than eBay's orders report. After deleting and importing again you may have less sales data than before. Only delete if you really want to start over (e.g. switching shops).

### A10. Where the data is kept

- Listings, orders and your checkmarks are kept **only in this Chrome profile on your computer**. Unlike the Product database, they're **not** on the server.
- They're **not** backed up with "Export settings" and **not** with the settings backup on the server. Only the threshold ("Suggest after … days without a sale") goes along.
- On another computer or in another Chrome profile the Sales overview is empty until you import the reports there.
- **Connection to the Dashboard:** The "Active listings" key figure on the Dashboard takes the more recent state from the Tracker and the Sales overview. If it comes from the Sales overview, it says "per Sales overview · as of …" below it, with the date of the active listings report you imported last (see `references/dashboard.md`).

### A11. FAQ about the Sales overview

**Where do I find the Sales overview now?**
In the sidebar on the left under "Analyze" → "Sales overview". The small window when clicking the icon no longer exists since version 46.0.

**Why can't I click "Sales overview" in the sidebar?**
You're not signed in, your account is disabled or your subscription is suspended. Which one it is says at the very bottom of the sidebar. Sign in on the Dashboard (see `references/account-and-installation.md`).

**Do I have to import both reports?**
For meaningful results, yes. Without the active listings report the page doesn't know which listings are active; without the orders report it doesn't know any sales.

**Does the order matter?**
No. You can also choose both files at the same time.

**Are sales counted twice if I import a report twice?**
No. Each line item counts only once via its transaction ID.

**Why is a listing missing from "Last sold"?**
It doesn't have a single sale in the stored history yet – or it's no longer active in the last imported active listings report.

**Why does "Days without a sale" show fewer days than have passed since the last sale until today?**
Because it counts up to the date of the sales data, not up to today. Import a current orders report, then the date moves forward.

**Why is nothing pre-checked?**
Either no listing has reached the threshold, or the orange box "The sales data only goes up to …" is shown. Then first import the current orders report.

**Can I evaluate several shops?**
Not at the same time. Only one shop is ever stored. If you switch shops, the old shop's history is dropped (with confirmation). **Not confirmed:** whether using separate Chrome profiles per shop is intended with your sign-in – if in doubt, ask support.

**Does the page end my listings?**
No. It only creates the end CSV. Listings are only ended when you upload the file to eBay.

**What does "Median" mean?**
The middle value of all reliable times to first sale. A few extremely slow listings distort it less than the average.

**Why is the "Based on" number for the time to first sale so small?**
Because only listings count whose sales are completely in the stored history (see [A8](#a8-the-first-sold-tab)).

**Do my checkmarks stay when I close the page?**
Yes. But after the next import, the checkmarks set by hand expire (the removed ones stay removed).

**Is my data still there after an update?**
The Sales overview stores in your Chrome profile; an update doesn't change that storage. **Not confirmed:** whether that's so in every single case (e.g. if the extension was reinstalled instead of updated for you – then local data can be missing). If in doubt, simply import the reports again.

**Does the Sales overview also show me listings that never sold?**
No, only listings with at least one stored sale.

**Can I use "End worst listings" or the traffic report?**
Not with ebay.com yet (see [A13](#a13-us-marketplace-at-a-glance-sales-overview)).

### A12. Problems and solutions for the Sales overview

Errors when importing appear in red below the rows and start with "Error:", usually followed by the file name, e.g. "Error: report.csv: no readable report recognized. Cash Lister can’t read traffic reports for ebay.com yet – a real sample file is still missing. Please report this to support." The status line then says "Nothing imported." The table below lists the part after the file name.

| Message / problem | Meaning | Solution |
|---|---|---|
| "Error: …: no readable report recognized. Cash Lister can’t read traffic reports for ebay.com yet – a real sample file is still missing. Please report this to support." | With your US account this is the message for **every** file the page doesn't recognize – not only for traffic reports. The header row of the file doesn't match an active listings report or an ebay.com orders report. Common causes: wrong file, opened and saved again in Excel, an eBay upload template for changes (e.g. price/quantity) instead of a report, or really a traffic report (A13). | Get the report fresh (e.g. with "Get") or download it from eBay and import it unchanged. If it's a traffic report: that doesn't work for ebay.com yet. |
| "Active listings report: header row not found (expected 'Item number', 'Custom label', 'Available quantity', 'Sold quantity', 'Start date')." | The active listings report doesn't have the expected columns. | Use an unchanged active listings report. |
| "Orders report: header row not found (expected 'Sale Date', 'Transaction ID', 'Order Number')." | The orders report doesn't have the expected columns of the ebay.com orders report. | Use an unchanged orders report from ebay.com. |
| "Active listings report: no data rows found." | The active listings report contains no listings. | Check that the right report was downloaded. |
| "Orders report: no order rows found." | No row with a valid item number. | Check the report period; download another report. |
| "Please import only one active listings report at a time – otherwise it’s unclear which one is current." | You chose two active listings reports at the same time. | Only import the newest one. |
| Confirmation "None of the … stored listings is in this active listings report – this is a different shop." | The report belongs to another shop. | "Cancel" if you chose the wrong shop by mistake. "OK" only if you really want to switch. |
| "Warning: no order from … belongs to the stored listings. …" | Orders report and active listings report don't match (different shop?). | Import the matching active listings report. |
| Orange box "The sales data only goes up to …" | The orders report is too old compared with the active listings report; nothing is suggested. | Import the current orders report. |
| "An import is still running – please choose … again afterwards." | An import is still running. | Wait and choose the file again afterwards. |
| "An import is running – please delete afterwards." | Deleting during an import. | Wait, then delete again. |
| "Database: …" | The storage in the browser can't be read or written. | Reload the page. If it stays, restart Chrome. **Not confirmed:** further causes – then ask support with the exact text. |
| "Nothing selected." | No row is checked for the end CSV. | Set checkmarks, then click again. |
| "Cash Lister can’t read the traffic report for ebay.com yet – a real sample file is still missing. Please report this to support." | Traffic report and "End worst listings" don't work for ebay.com yet (A13). | Use "Last sold" and "First sold"; report it to support if you need it. |
| A listing is still in there although I ended it | The overview only knows the last imported active listings report. | Import a new active listings report. |
| Numbers look "odd" after importing | Often: sales data and active listings report from different days or different shops. | Get both reports fresh on the same day and import them together. |
| The "Sales overview" entry in the sidebar is grayed out | Not signed in, account disabled or subscription suspended. | Sign in on the Dashboard; with "Subscription suspended" see `references/account-and-installation.md`. |
| I can't find the "Sales overview" button in the small window at the icon anymore | The small window no longer exists since 46.0. | Sidebar → "Analyze" → "Sales overview". |

### A13. US marketplace at a glance (Sales overview)

Applies to your account: the bottom of the sidebar says "Marketplace: amazon.com → ebay.com" (overview in `references/account-and-installation.md`, section 21).

- The Sales overview works with the reports from **ebay.com**.
- **Active listings report and orders report** from ebay.com are recognized – the orders report by its header row with "Sale Date", "Transaction ID" and "Order Number". "Get" works for both reports on ebay.com if you're signed in there in the same Chrome profile.
- **The traffic report and "End worst listings" don't work for ebay.com yet.** For the traffic report and in the "End worst listings" tab it then says, for example: "Cash Lister can’t read the traffic report for ebay.com yet – a real sample file is still missing. Please report this to support." This message can also appear if an imported file isn't recognized at all. Beyond this, this help doesn't describe these two parts. **Not confirmed:** when they'll come for ebay.com – ask support.
- **Stored reports from ebay.de:** Before importing, the page asks: "The stored reports are from ebay.de, but your account is set to ebay.com – this is a different shop. The overview only ever stores one shop. Importing removes the stored sales history from ebay.de. Import anyway?" With "OK" the stored sales history from ebay.de is dropped (the overview only ever stores one shop), with "Cancel" it stays ("The stored reports from ebay.de were kept.").
- If the country was changed while the page was open: "Your account is now set to ebay.com, but this page is still on ebay.de – please reload the page."
- For US accounts the page calculates calendar days ("today", days without a sale, the date in the file name) in the time zone in which ebay.com creates its reports (US West Coast).
- **End CSV:** **Not confirmed:** whether ebay.com accepts the end file unchanged in every case. After uploading, check the result in ebay.com Seller Hub (on the uploads page, "Download results") and ask support if there are errors.

---

## Part B: CSV Lister

### B1. What the CSV Lister is

The CSV Lister puts products from your **Product database** on eBay – but differently from the Browser Lister (formerly "Bulk Lister"):

- The **Browser Lister** fills in the eBay form in the browser for every product.
- The **CSV Lister** collects all products of a run, builds **one file** from them in eBay's upload format (CSV) and uploads it to eBay Seller Hub **by itself**. Afterwards it fetches eBay's results file and checks for every product individually whether it was listed or rejected.

**You don't have to build or upload a CSV file yourself.** The products come from your Product database (they get there via import, see `references/finding-products-and-database.md`). Since version 46.0 the Product database lives on the server for your account – how the CSV Lister handles this is in [B3](#b3-the-shared-product-database-and-in-progress).

With your US account (bottom of the sidebar: "Marketplace: amazon.com → ebay.com"), the CSV Lister builds the file for **ebay.com**: with eBay's upload template for ebay.com, dollar prices, English titles and item specifics, and the ebay.com category tree. Details in [B21](#b21-us-marketplace-at-a-glance-csv-lister).

The top of the page carries the note "CSV Lister **new · in testing**" and below it "Build listings from the database and upload them to eBay as a file". The Browser Lister and the CSV Lister exist side by side; you can choose which one you use, or let both run at the same time (see [B3](#b3-the-shared-product-database-and-in-progress)).

### B2. Who sees the CSV Lister and how to open it

**Since version 46.0 the CSV Lister is available to all customers.** You no longer need an access code.

**How to open it:**

1. Click the Cash Lister icon in Chrome – the Dashboard opens.
2. Sign in if you haven't already.
3. Either: in the **sidebar** on the left, click "CSV Lister" in the "Work" group.
   Or: on the **Dashboard**, in the "Activity" section, click the "CSV Lister" card.
4. The page opens in its **own tab** with the title "Cash Lister – CSV Lister". If it's already open, the click jumps to that tab.

**If you can't click or can't find the CSV Lister:**

- **Entry grayed out:** You're not signed in, your account is disabled or your subscription is suspended. Which one it is says at the very bottom of the sidebar ("Not signed in", "Account disabled" or "Subscription suspended"). See `references/account-and-installation.md`.
- **Entry missing entirely:** If clicking the icon still opens the small window instead of the Dashboard, or if there's no sidebar at all, you're still running an older version (the sidebar only exists since 46.0). Otherwise look at the very bottom of the sidebar for the version: it has to say "Version 46.0" (or higher). Update with `update.bat` (on a Mac `update.command`), then restart Chrome **completely** (close all Chrome windows) or click "Reload" on Cash Lister on `chrome://extensions`. If it's still missing afterwards, ask support.
- **The page only shows "This module is still in testing"** with the text "The CSV Lister is currently being tested with a few testers. You need an access code to open it." and an "Access code" field with the "Unlock" button: since version 46.0 this lock no longer appears. If you see it, the old state is still loaded – update as above and restart Chrome. If it stays, ask support.

### B3. The shared Product database and “in progress”

Since version 46.0 the Product database lives **on the server, per account**. All your devices (all Chrome profiles in which you're signed in with your account) see the same list. For the CSV Lister this means:

**Taking products instead of just reading them.** When a run starts, the CSV Lister **takes** the products for this run from the database and marks them as **"in progress"** for this device. As long as they're marked:

- **no other device** and **not the Browser Lister** gets them – each lister and each device gets different products. That's why you can run the CSV Lister on several devices, or the Browser Lister and the CSV Lister on the same PC, **at the same time**.
- they stay in the list in the Product database, with an entry in the "In progress" column, e.g. "CSV Lister (this device) until 2:32 PM". If the CSV Lister runs on a device with a device name (server mode), it says e.g. "Server-1 · CSV Lister until 2:32 PM".
- on the Dashboard they count as "in progress" under "Products in the database" (e.g. "250 ready · 30 in progress").

**Which products a run gets:** only free products (not in progress), in the order you set in the Product database under "Sort order" ("Oldest first" or "Newest first"). This sort order only applies to the device on which you set it (see `references/finding-products-and-database.md`).

**How long "in progress" lasts:**

- Products the run is still working on are held only **briefly** by the extension (about an hour), and this is extended continuously as long as the run is alive.
- A product for which a finished row was created waits for the upload and for eBay's result. It stays "in progress" for **up to 7 days** – that's how long eBay may take to process the file without another device listing the product a second time. As soon as the result is recorded, the product leaves the database (listed or rejected).

**What happens to the products after the run** (details in [B15](#b15-what-happens-to-each-product-overview)):

- **listed**, **rejected by eBay** or **skipped** → the product leaves the database.
- **not finished** (put back, canceled, not reached anymore, run stopped, upload surely didn't arrive at eBay, page or browser crashed) → the product goes **back into the database**: the "in progress" mark is removed, and it's free again for every one of your devices and both listers. Its reservation from the import stays in place.

**No server, no run.** Because the database is on the server, the CSV Lister doesn't start a run when the server is unreachable. Usually the start already fails when checking the daily quota ("Not started: Daily quota not available: Claims server unreachable …"), otherwise when taking the products ("Server unreachable – run not started. …"); see [B20](#b20-problems-and-solutions-for-the-csv-lister). Unlike the Browser Lister, it doesn't wait until the server is back – you simply start again later. The bottom of the sidebar then says "Server unreachable" and "Listers on hold".

**If the server goes down in the middle of a run:** The CSV Lister already took the run's products at the start. But the run stops at the next eBay request at the latest, because those also go through the server (the message usually starts with "Claims server unreachable"). If the page couldn't return products, it remembers this and catches up by itself the next time you open the page or start a run.

**Right after the update to 46.0:** The extension automatically transfers your previous (local) Product database to the server. With a large list this takes a while; the Dashboard then shows e.g. "… still being transferred to the server" under "Products in the database". Meanwhile the CSV Lister only takes the products that are already on the server.

**If a product is "taken away" from you:** If you delete a product in the Product database that's currently in progress (that only works after a confirmation), or if the CSV Lister page was paused so long (e.g. sleep mode) that its mark expired and another device took the product, the CSV Lister doesn't continue working on it. The table then shows "no longer assigned" or "discarded (other device)" with the reason "no longer assigned – the page was paused and another device has the product now (or it was deleted)". A finished row for such a product isn't uploaded – that way it isn't listed twice.

**"Delete all" in the Product database** leaves products that are currently in progress in place (see `references/finding-products-and-database.md`). So a running CSV Lister doesn't lose its products because of it.

### B4. Requirements

Before a run starts, everything here has to be met. Points 1 to 3 are checked by the status line at the top of the page (red items, see [B6](#b6-layout-of-the-csv-lister-page)). Everything from point 4 on is **not** checked by the status line – errors there only show up at the start, during the run or at the upload:

1. **Signed in** to Cash Lister (sign-in on the Dashboard). Without sign-in: no eBay requests, no Product database, no product reservation, no daily quota.
2. **Names of your three business policies** (shipping, payment, returns) in Settings – letter for letter as in ebay.com Seller Hub (see [B5](#b5-settings-the-csv-lister-uses)).
3. **Item location** (city or ZIP code) in Settings.
4. **Server reachable** and subscription active. The Product database, the daily quota and the eBay requests go through the Cash Lister server.
5. **Signed in to eBay** – in ebay.com Seller Hub, **in the same Chrome profile**. The upload runs through your Seller Hub.
6. **Signed in to amazon.com** in the same Chrome profile, with a **US delivery address** (ZIP code under "Deliver to") and **dollar prices** (currency USD under "Language & Currency"). Cash Lister assumes you shop with Prime. Without a US delivery address or with another currency, the run stops (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)). The country itself comes from your account – you don't have to set a "Domain" or "Country".
7. **Seller Hub in English.** The upload looks for the "Upload template" and "Choose file" buttons in Seller Hub (it also knows the German and Italian versions of these buttons). In other languages it doesn't find them.
8. **Your own AI key with credit** in Settings: "AI & Troubleshooting" tab → "AI" card → "OpenAI API key (for title generation)" (the AI provider and its key are explained in `references/settings.md`, section 15). The AI creates the title and fills in the item specifics. **Careful:** the status line does **not** check the key – "Ready to list" can be green although it's missing. If it's missing, invalid or the credit is used up, the AI title fails for every product; the products are then put back (see [B20](#b20-problems-and-solutions-for-the-csv-lister)).
9. **Free products in the Product database.** If it's empty, you get "The product database is empty."; if all are in progress, "All … products in the database are in progress right now – on this or another device, or they’re waiting for an eBay result."
10. **Daily quota not used up** (see [B8](#b8-daily-quota)).
11. **Price settings** on the "Prices & Listing" tab ("Prices" card) – the sale price comes from them. If no price results, the product is skipped ("no sale price from the price tiers").

### B5. Settings the CSV Lister uses

All settings are on the Settings page ("Cash Lister – Settings"). You get there via the sidebar ("System" → "Settings") or via the "Settings" button at the top right of the CSV Lister page. The Settings page opens with the first tab, "Prices & Listing" (if it was already open in a tab, Chrome jumps to that tab) – for the business policies you have to click the "eBay & Business Policies" tab. Every change is saved as soon as you leave the field; the "Save" button at the bottom only shows "Settings saved". All fields are explained in detail in `references/settings.md`.

#### Its own fields: "eBay & Business Policies" tab → "Business policies" card

Next to the heading the card carries the note "CSV Lister (new lister, in testing)". Above the fields it says: "The names must match Seller Hub **letter for letter**. As long as one is missing, the CSV Lister won't start a run."

| Field | What goes in | Default | Typical mistakes |
|---|---|---|---|
| "Shipping" | name of your shipping policy, exactly as in ebay.com Seller Hub (placeholder in the field: "exactly as in the business policies") | empty | typos, different upper/lower case, a different name than in Seller Hub |
| "Payment" | name of your payment policy | empty | as above |
| "Returns" | name of your return policy | empty | as above |
| "Item location (city or ZIP code)" | city or ZIP code you ship from | empty | left empty |

**Business policies** are templates saved at eBay for shipping, payment and returns. The CSV Lister only enters their **names** into the file; shipping method, shipping costs, handling time and return period come from these templates at eBay. The CSV Lister removes spaces at the start and end by itself.

**If a name doesn't match** (typo, different spelling): the CSV Lister doesn't notice; it only checks whether something is entered. Only eBay rejects the rows (according to support), and rejected products are then **no longer in the Product database** (see [B15](#b15-what-happens-to-each-product-overview)). So a wrong name costs all products of a run. That's why you should do the **first run with only 1 product** (see [B18](#b18-step-by-step-your-first-run)). **Not confirmed:** eBay's exact wording for this – it appears in the "Title / reason" column with "eBay: …".

#### Other settings that apply

| Where (tab → card) | Setting | Effect in the CSV Lister |
|---|---|---|
| "Prices & Listing" → "Prices" | "% markup", "Fixed markup ($)", "Variable prices (by price range)" with its rules ("from $ … to $ … → … % + $ …"), "Price ending" | produce the sale price, exactly as with the Browser Lister |
| "Prices & Listing" → "Listing" | "Country" (set by your account: "USA (amazon.com → ebay.com)") | decides the Seller Hub (ebay.com) for the upload, the eBay template and the language of the AI title (English) |
| "Product filters" → "When listing" (note "applies in the Browser Lister and the CSV Lister") | "FBA only" ("Amazon must be the shipper", default on), "Chinese sellers only" ("discards all others", default off) | pre-filters on the Amazon page. **The CSV Lister deletes skipped products from the Product database.** |
| "Product filters" → "When listing" | "List as unbranded" | Default **on**: the brand is "Unbranded". Off: the real brand (see [B10](#b10-what-goes-into-the-listing-structure-of-the-csv-file)). |
| "Product filters" → "Amazon filters" | "Min price" / "Max price" (each with its own switch) | If the Amazon price is outside, the product is skipped – and with the CSV Lister thereby deleted from the Product database: "Amazon: Amazon price too low (filter “Min price”)" or "Amazon: Amazon price too high (filter “Max price”)". **Careful:** if you still have "100" saved as the maximum price from an older version, the filter is on and more expensive products drop out. |
| "Product filters" → "Amazon filters" | "Max. extended delivery time" (in days) | If Amazon shows a delivery further in the future than this number of days, the product counts as not available: "Amazon: Product is out of stock". When listing only the number counts (empty = 20); the switch next to it doesn't apply here (details in `references/settings.md`). |
| "Product filters" → "Blacklist" | "My list" (one word or term per line) | A product with a word from your list is skipped ("Amazon: Product contains a blacklisted word: …") |
| "Description template" → "Description template (HTML)" | your own template (note: "leave empty = plain description from the product text") | empty = plain description (see [B10](#b10-what-goes-into-the-listing-structure-of-the-csv-file)) |
| "AI & Troubleshooting" → "AI" | "OpenAI API key (for title generation)" | needed for AI titles and AI item specifics |
| "AI & Troubleshooting" → "AI" | "OpenAI model (for item specifics)" | applies to filling in the item specifics; the title always runs with the default model "gpt-4o-mini" |
| "AI & Troubleshooting" → "AI" | "Amazon title instead of AI title" | On: Amazon's title as it is (with brand), shortened to at most 80 characters, instead of the AI title – according to the label for the Browser and the CSV Lister. Also turn off "List as unbranded" then (see `references/settings.md`, section 15.5). |

**FBA** means "Fulfillment by Amazon": Amazon stores and ships the product itself.

On ebay.com there's no VAT setting, no GPSR setting and no "New: Other" – for US accounts these settings are hidden on the Settings page (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)).

#### What the CSV Lister does **not** use

These settings apply to the Browser Lister or other parts; the CSV Lister doesn't read them:

- "Ad rate (%)" and "Submit listing automatically" ("Prices & Listing" tab) – the CSV Lister doesn't set up promotion and has no "submit".
- The switches in the "Item specifics (AI)" card ("Prices & Listing" tab, e.g. "Fill in required item specifics with AI") – the CSV Lister always lets the AI fill in the item specifics and fills empty required item specifics according to fixed rules (see [B10](#b10-what-goes-into-the-listing-structure-of-the-csv-file)).
- "Post even with an insertion fee" and "Upload only one image to eBay" ("eBay & Business Policies" tab → "When posting").
- "Image check against other sellers' listings" ("Product filters" tab).
- "Min. stars", "Min. reviews", "Min. stock quantity" and "Sold by Amazon only" ("Product filters" tab → "Amazon filters") – the CSV Lister doesn't check them when listing.
- The Browser Lister's thread count, success limit and timer. For this the CSV Lister has its own "in parallel" selection on its page.

**Quantity per listing:** There's no setting for this in the interface. Without a previously saved value, every listing is posted with **quantity 1**. **Not confirmed:** whether there's still a value from an older version saved for you that applies instead.

### B6. Layout of the CSV Lister page

On the left is the sidebar. At the top right next to it the heading "CSV Lister" with the badge "new · in testing" and the line "Build listings from the database and upload them to eBay as a file".

The page is deliberately plain: only what you need to start and follow along is visible. Technical things are in collapsed areas.

#### 1. Status card (top)

A line with a colored dot:

- "Checking…" (when opening)
- green "Ready to list"
- red "Still missing: Sign-in, Business policies, Item location" (only the items that are really missing)
- red "Not ready yet" (if something else is missing, e.g. the built-in template CSV)

Next to it:

- **"Details"** / **"Less"** – expands and collapses the check items. If something is missing, the list expands by itself.
- **"Settings"** (on the right) – opens the Settings page ("Prices & Listing" tab; the business policies are on the "eBay & Business Policies" tab).
- **"Check again"** – appears when the details are expanded; checks everything again. If you change one of the checked settings or sign in, the page checks again by itself anyway.

**The check items** (green ✓, red ✕ or yellow !):

| Item | Green | Red / yellow |
|---|---|---|
| "eBay requests (go through the server)" | "Signed in – the eBay keys are on the server, not in the extension" | red: "not signed in – no eBay requests without signing in (Dashboard → Sign in)" |
| "Business policies (shipping, payment, returns)" | shows your three names, separated by " · " | red: "missing: Shipping, Payment, Returns – no run starts without these three names" (only the missing ones) |
| "Item location" | shows your location | red: "missing – city or ZIP code for the *Location column" |
| "Sign-in (product reservation, server)" | "signed in as …" | yellow: "not signed in – product reservation and lister log are off" |
| "Template CSV" | e.g. "… columns, … of them item specific columns (template for ebay.com)" | red if the built-in template can't be read |
| "Product filters (Settings)" | e.g. "FBA only on · Chinese sellers only off · GPSR off (not available on amazon.com) (change: Settings)" | yellow if "Chinese sellers only" is on, with the addition "– products without a matching seller or without GPSR info are discarded and deleted" |
| "Browser Lister (old)" | "not running" or "running – that’s fine, each lister gets different products" | – (this item is always green) |

Yellow items are only notes and **don't prevent a start**. Red items prevent the start. If there's something red, the page shows "Fix the open items above first." and when you click start, "Fix the red items above first."

The "Template CSV" is a fixed built-in template in eBay's format. You can't and don't need to change anything in it. If the item is red, the installation is damaged – reinstall the extension or ask support.

**What the status line doesn't check:** AI key, eBay sign-in in Seller Hub, Amazon delivery address and currency, server reachability, free products, daily quota (see [B4](#b4-requirements)).

#### 2. Start area

| Element | Meaning | Default |
|---|---|---|
| "Products" (number field) | how many products from the Product database this run takes | 5, at least 1; at most what's left of today's quota |
| Quota display to the right | e.g. "300 of … left today" (see [B8](#b8-daily-quota)) | empty if there's no limit |
| "all" (checkbox) | all free products in the database, but at most what's left of today's quota; grays out the "Products" field | off |
| "in parallel" (selection 1–10) | how many products are processed in parallel (threads); each thread opens its own Amazon tab in the background. The choice is saved. | 1 |
| "Cancel" (red) | only appears during a run; tooltip: "Cancel run – finished rows are discarded, the products stay in the database" | – |
| "Start run" | starts the run | – |

**Threads ("in parallel"):** More threads make the run faster, but put more load on the computer and the internet connection. With a slow connection the image upload can take too long (message "… choose a lower number for “in parallel”"). If one thread runs into a technical error, **all** stop.

**"all" and other devices:** With "all" the run takes all free products (at most what's left of today's quota). While it's running, your other devices and the Browser Lister don't get these products.

During a run, "Products", "all", "in parallel", "Start run", "Fetch results from eBay" and "Forget waiting products" are locked.

#### 3. Progress

- **Bar.** As long as no product is finished yet, it runs striped (so the page doesn't look frozen). Green = done, orange = canceled.
- **Text on the left:** "Product … of …", "Uploading the file to eBay…", "Canceling – the current product will still be finished", "Running in another tab", "Canceled" or "Done".
- **Important:** A run that stopped by itself because of a technical error also ends with an orange bar and "Canceled" – although you didn't cancel anything. The red box then shows the reason (see below). In this case the finished rows were still uploaded (see [B16](#b16-canceling-stopping-page-closed)).
- **Number on the right:** "finished / total · … %".

#### 4. Result pills

As soon as the first product is finished:

- green "… rows" – products for which a finished row was created in the file
- orange "… skipped" – sorted out (see [B15](#b15-what-happens-to-each-product-overview))
- red "… open" or "… open, … put back"
- after the upload, green "… listed" and red "… rejected"
- orange "… with eBay warning" – listed, but eBay changed something
- gray "… with note" – e.g. reservation not confirmed yet, item specific left out without a column

Below them up to three warnings/notes in plain text ("ASIN: …"), with more: "… and … more (see Products in this run)".

**ASIN** is the Amazon Standard Identification Number, the ten-character identifier of a product at Amazon.

#### 5. Note line and red error box

- The **note line** (gray) shows the result of the last click (start, fetch, forget), e.g. "csv-lister-….csv uploaded: 12 listed · 1 rejected." or "Checking the daily quota…".
- The **red box** shows why a run was stopped or was interrupted (see [B20](#b20-problems-and-solutions-for-the-csv-lister)).

#### 6. Waiting products

Only visible when products are waiting for an eBay result or reservations aren't confirmed yet:

- text "… product(s) waiting for an eBay result" and/or "… reservation(s) not confirmed yet"
- button "Fetch results from eBay" (only when products are waiting for an eBay result)
- red button "Forget waiting products" (also only then)

See [B14](#b14-waiting-products-fetch-or-forget).

#### 7. Collapsed: "Products in this run"

Appears as soon as a run has products. At the top a summary line, e.g. "Done: 20 / 20 processed · 17 rows · 3 skipped · 2 in parallel · File: csv-lister-….csv · started …". Depending on the state it starts with "Running:", "Uploading:", "Canceling:", "Canceled:", "Done:" or "Running in another tab:". If there are open products, "· … open" is added, if applicable with "(… of them put back, they return to the database after the run)". The number with "in parallel" only appears if more than one thread ran.

Below it a table:

| Column | Content |
|---|---|
| "#" | running number |
| "ASIN" | Amazon identifier |
| "Step" | what's being worked on right now, or the end (see [B9](#b9-what-happens-during-a-run)) |
| "Category" | eBay category number and name |
| "Condition" | eBay condition number and name, on ebay.com always 1000 (New) |
| "eBay" | "in progress" (row finished, eBay result still missing), "listed" with the eBay item number, "rejected" or "forgotten" |
| "Title / reason" | for finished rows the title and "… item specifics"; otherwise the reason (e.g. why skipped) and notes |

Colored edge on the left: green = row finished, orange = skipped, red = open or rejected by eBay, blue = being processed right now.

#### 8. Collapsed at the very bottom: "Technical"

Next to it: "for troubleshooting: eBay access, category lookup". You don't need this area in everyday use.

- **"Latest eBay result"** – "None yet." or e.g. "eBay result (Upload …, date time): 12 listed · 1 rejected …". After fetching, instead of "Upload …" it says "… file(s) fetched from eBay". If an upload failed, its message is shown here.
- **"Connection to eBay"** with the button "Check server and eBay access" – checks whether the Cash Lister server currently has access to eBay. Output beforehand "Not checked yet.", during the check "Asking the server…". If everything is fine, the line about the category tree ends with "as expected." and the line about the image addresses with "HTTPS, OK."; at the very bottom it says "Duration: … ms". The output contains technical details for support – you don't need to understand them. If it says "WARNING" or "NO HTTPS", if a line starts with "Server has no eBay access" or "No eBay keys are set up on the server", or if the output is red: copy the text and send it to support – you can't fix that yourself.
- **"Category and item specifics for a title"** – field "Enter a product title" and button "Look up" (or Enter). Output beforehand "Not checked yet.", then "Getting a category suggestion…" and "Getting item specifics and conditions…". Result: "Category <number>: <category path>", "Item specifics: … (required: …)" and "Conditions: …" (or "Conditions (required): …" if the category requires a condition). Below it a table with "Item specific", "Type" ("required"/"recommended"/"optional"), "Input" ("selection only" or "free text", if applicable with "multiple" or "max. …") and "Allowed values" (the first 12; with more, followed by the total count). Without a title: "Please enter a title." Without a suggestion: "eBay suggests no category for this title – a product like this would be skipped." If there are problems (e.g. not signed in), it says "Error: …" in red. Handy for seeing in advance where a product would end up. This lookup doesn't use daily quota and doesn't take a product from the database.

There's no log on the page anymore since version 46.0. What happened in a run is shown in "Products in this run", in the note line, in the red box and under "Latest eBay result".

### B7. The CSV Lister on the Dashboard and in the sidebar

Even without opening the CSV Lister page you see some things (details in `references/dashboard.md`):

- **Dashboard → "Activity" → "CSV Lister" card:** a badge with the state ("ready", "running · … of …", "uploading to eBay", "interrupted", "done" or "canceled") and a line like "No run yet", "Running since …", "Run from … interrupted – the tab was closed" or "Last … · … rows, … skipped · … listed, … rejected". The bottom line of the card says "CSV Lister is open – click to go there" or "Click opens: CSV Lister". A click opens the CSV Lister or jumps to its tab. The card only shows the state of this PC (Chrome profile).
- **Bell on the Dashboard:** notes like "CSV Lister run interrupted", "CSV Lister: upload failed", "CSV Lister stopped" or "… products waiting for the eBay result" ("Fetch the results from eBay in the CSV Lister."). These notes only concern the PC you're sitting at.
- **"Listed today" key figure:** the small line below it says "CSV Lister …" with the number of listings created today with the CSV Lister; rows rejected by eBay count under "… failed".
- **"Products in the database" key figure:** shows how many products are "in progress" right now – including those the CSV Lister has taken.
- **Bottom of the sidebar:** "Server connected" / "Product reservation on" means the CSV Lister can take products. With "Server unreachable" it says "Listers on hold" below it – then no run starts.

### B8. Daily quota

Support sets for your account **how many products per day you may process with the CSV Lister**. You see the exact number next to the "Products" field. The quota applies to your account, i.e. to all your devices together.

**Displays next to the "Products" field:**

- "… of … left today" – you may still process this many products today.
- "Daily quota reached – available again after midnight" (orange) – nothing more today; the "Start run" button is locked.
- "Return of … product(s) pending – will be retried" – an earlier run hasn't booked back unused quota yet; this happens automatically. Starting is still possible.
- "0 of … left today – the rest is booked for the current run" – a run is in progress (here or in another tab).
- **empty** – there's no limit for you, or the state isn't available right now (then the start checks by itself).

**Rules:**

1. The "Products" field is automatically limited to what's left today. If you type a larger number, it's set to the remainder.
2. "all" takes at most what's left today.
3. At the start the run books exactly as many products as it got from the database (if there are fewer free products than requested, only those). **A running run normally never stops because of the quota.** Only exception: the CSV Lister page is open in two tabs and the two get in each other's way – then a run can stop with "This run’s daily quota was returned by another lister page – run stopped, please start again." or "This run’s daily quota is used up (… booked) – run stopped.". That's why you should always use only **one** CSV Lister tab.
4. **Every product the run starts counts as used** – even if it's skipped, put back or discarded on cancel afterwards.
5. What the run doesn't start anymore (e.g. after "Cancel" or a technical stop) is booked back automatically at the end. If that doesn't work right away, the page catches up by itself.
6. After midnight the quota is free again. The page notices this by itself (when you return to the tab or after 10 minutes at the latest) – you don't have to reload it.

**Messages at the start** (in the note line, usually with "Not started: " in front):

- "Checking the daily quota…"
- "Not started: daily quota reached – available again after midnight."
- "Not started: daily quota reached – Return of … products pending – will be retried. Please start again in a few minutes."
- "Not started: Daily quota reached (… products today) – available again after midnight." or "… – return of … products pending, will be retried. Please start again in a few minutes." – the same situation, only noticed when starting the run or booking (e.g. because another device booked shortly before); in parentheses is your daily amount.
- "Not started: Daily quota not enough – … of … products left today. Please start again." – between the check and the booking, something was booked elsewhere (e.g. on a second device). Simply start again; the "Products" field adjusts.
- "Not started: Daily quota not available: …" – e.g. because the server is unreachable (followed by "Claims server unreachable …") or your sign-in has expired ("not signed in or session expired – please sign in again on the Dashboard", "this account is disabled").
- "Not started: Daily quota couldn’t be booked: … – run not started, please start again later." – the booking didn't surely arrive because of a connection problem. Start again later; any amount that was booked after all is booked back by the page itself.
- "Daily quota: this run’s booking was returned by another lister page in the meantime (considered unanswered) – run not started, please start again." – happens when the CSV Lister page is open in two tabs. Simply start again (and only use one tab).
- Other messages of the form "Daily quota: … – run not started." (e.g. "Daily quota: server reports no usable amount – run not started.") – the server didn't accept the booking. Start again later; if it stays, ask support with the exact text.

If the start fails after the products were taken (e.g. when booking), the page returns the taken products to the database immediately.

**Tip:** Because every started product counts, "Cancel" isn't worth it to save quota – the products already started are used up, and their finished rows are discarded on cancel (see [B16](#b16-canceling-stopping-page-closed)).

**How high is my quota and can it be raised?** Support decides that. The current number is after "of" in the display.

### B9. What happens during a run

#### Before the first product

1. The page checks the requirements and the daily quota.
2. Unconfirmed product reservations from earlier runs are caught up on.
3. If products from earlier runs are still waiting for an eBay result, the run first fetches the results files from Seller Hub (in a background tab). If that doesn't work, the run continues anyway; the waiting products stay "in progress". At the end the note line then says in parentheses "(Results files not fetched: …)". If fetching brought something, it says "Before the run: … results file(s) fetched: …".
4. It checks whether the business policies and the item location are entered ("Settings missing: …").
5. It asks the server whether the images can be provided via a secure address (HTTPS). If not, it doesn't start ("The claims server returns image addresses without HTTPS …" – that's down to the server, not you).
6. It catches up on returns to the database that failed earlier.
7. It **takes** the products for the run from the Product database – only free ones, with the "in progress" mark for this device (see [B3](#b3-the-shared-product-database-and-in-progress)).
8. It books the quota for exactly this amount. Whatever goes beyond the usable remainder goes back to the database immediately.

#### Per product ("Step" column)

| Step in the table | What happens |
|---|---|
| "waiting" | not its turn yet |
| "Checking reservation" | Is the product still assigned to you? **Product reservation** prevents two customers from listing the same product. It was reserved for you when it was imported into the Product database; here this is checked again. If it's been assigned to another customer in the meantime, it's skipped ("already reserved by another user"). |
| "Amazon", "Amazon: Checking seller (… s)", "Amazon: AI title (… s)", "Amazon: Product data (… s)", "Amazon: working (… s)" | The Amazon product page is opened in the background. The same checks run there as with the Browser Lister (pre-filters, blacklist etc.), title, images and product info are read, the AI title is created and the sale price is calculated according to your price settings. The seconds show how long the intermediate step has been taking. |
| "Category" | eBay suggests a category for the title. |
| "Item specifics + conditions" | Which item specifics and conditions does the category allow? The condition is chosen. |
| "AI item specifics" | The AI fills in the item specifics from the product text (up to 5 attempts). |
| "Images" | The images are loaded from Amazon and provided for eBay (see [B12](#b12-images)). This step deliberately comes last, when everything else has worked. |
| "CSV row" | The description is built and the row for the file is put together. |
| "done" | Row finished. The product now stays "in progress" until eBay's result. |
| "discarding" → "skipped" | The product doesn't fit; reason in "Title / reason". It leaves the database. |
| "put back" | A technical problem only with this product; it goes back into the database after the run, the run continues. |
| "Error" | A technical problem that would hit all products; the run stops. |
| "Server throttling – waiting … s" | Too many eBay requests per minute; the run waits as long as the server says (at most 2 minutes per wait) and then continues with the same product. After 20 waits in a row the run stops. |
| "eBay rate limit – pause …/3" | eBay itself is throttling; the run waits one minute each time, at most three times. |
| "canceled", "not processed", "discarded (canceled)", "discarded (upload failed)", "Run interrupted (returned)" | see [B16](#b16-canceling-stopping-page-closed) and [B13](#b13-upload-to-ebay-and-the-result) |
| "no longer assigned", "discarded (other device)" | The product no longer belongs to this run (another device has it or it was deleted), see [B3](#b3-the-shared-product-database-and-in-progress) |

The Amazon step is monitored: if an intermediate step hangs too long (depending on the step 1.5 to 4 minutes without progress), the product is put back ("Amazon script stuck for … s at step “…”"). There are also two outer limits: 240 seconds until the Amazon page has loaded, and 300 seconds for the answer of the Amazon step.

#### After the last product

1. Unused quota is booked back.
2. Amazon tabs of the run that are still open are closed.
3. All unfinished products go back into the Product database.
4. All finished rows are put together into **one** file. It's called `csv-lister-<date>-<time>.csv`, e.g. `csv-lister-2026-10-24-13-05-22.csv`. **Careful:** the time in the name is UTC – several hours ahead of US time (e.g. 5 hours ahead of New York time in winter). That matters when you look for the file in Seller Hub.
5. The file is uploaded to Seller Hub automatically (see [B13](#b13-upload-to-ebay-and-the-result)).
6. eBay's result is recorded per product.

**The page has to stay open during the whole run.** The run runs in this page. If you close it in the middle of a run, Chrome asks whether you really want to leave the page. Also don't let the computer go to sleep – as long as the page is paused, nothing continues, and with a long pause products can go to other devices (see [B3](#b3-the-shared-product-database-and-in-progress)).

Only **one** run can run per Chrome profile at a time. If the page is open in a second tab, that tab shows "Running in another tab" and locks start, fetch and forget. On **different devices**, however, runs may run at the same time – each device gets different products.

### B10. What goes into the listing (structure of the CSV file)

The file follows eBay's upload template for ebay.com (comma as separator, UTF-8, one info line, one header row, then one row per product). The built-in **Template CSV** determines the columns. In eBay's template, required columns are marked with an asterisk (e.g. *Category, *Title, *ConditionID, *Description, *Format, *Duration, *StartPrice, *Quantity, *Location).

This is what the CSV Lister writes into every row:

| Content | Where from | Notes |
|---|---|---|
| **Action** | always "Add" (create a new listing) | The CSV Lister doesn't change existing listings. |
| **Custom label** | an identifier of Cash Lister's own (ends in "==") | exactly as with the Browser Lister; that's how the Tracker recognizes the listings later and the CSV Lister can match eBay's result |
| **Category** | eBay's category suggestion for the title (the first suggestion outside eBay Motors) | No suggestion → product skipped. Only eBay Motors suggested → see [B21](#b21-us-marketplace-at-a-glance-csv-lister). |
| **Title** | AI title (as with the Browser Lister), in English | The finds of the Competitor scanner are only processed by the Browser Lister; the CSV Lister only takes products from the Product database. Rare exception: if the Browser Lister in this Chrome profile recently took the same product from the Competitor scanner's finds, the eBay seller's title remembered there is used, without AI. Blocked words are removed (see below), then the title is shortened word by word to at most **80 characters**. If nothing is left after that: skipped ("title empty after the word filter"). With "Amazon title instead of AI title" on, Amazon's title is used instead (B5). |
| **Condition** | always "New" (1000) | see "Condition" below |
| **Images** | up to 12 images from Amazon | see [B12](#b12-images) |
| **Description** | your template or a plain description | see "Description" below |
| **Format** | fixed price | no auctions |
| **Duration** | "Good 'Til Cancelled" (GTC) | – |
| **Price** | sale price according to your price settings (in dollars) | No price → skipped ("no sale price from the price tiers") |
| **Quantity** | see [B5](#b5-settings-the-csv-lister-uses) | 1 without a saved value |
| **Item location** | your "Item location (city or ZIP code)" field | – |
| **Business policies** | your three names | shipping, returns, payment |
| **Item specifics** | AI, completed according to fixed rules | see "Item specifics" below; item specifics the template has no column for automatically get a column of their own |
| **Brand** | see "Brand" below | – |
| **Product identifier (UPC)** | a real number from Amazon or "Does not apply" | see "Product identifier" below |

**Promotion (Promoted Listings)** is **not** set in the file. There's **no VAT information and no GPSR details** in the file – they don't exist on ebay.com / amazon.com.

#### Condition

On ebay.com the CSV Lister lists in the condition **1000 = "New"**. There's no "New: Other" and no condition description for US accounts (the settings for it are hidden). The choice:

1. If the category allows "New" (1000) → **New**.
2. Otherwise → the first condition the category allows.
3. If the category allows no condition at all → skipped: "category offers no allowed condition".

#### Item specifics

- The AI gets the title, bullet points, description and product details from Amazon and fills in the item specifics of the category – in English.
- For item specifics where eBay **only accepts values from a list**, values outside the list are discarded.
- At most 30 values per multi-value item specific, at most 65 characters per value (or the limit eBay reports for the item specific). Single-value item specifics get only one value.
- **Never filled in** are item specifics about personalization, warranty and customer reviews (those aren't product properties), and the item specific for California's warning requirement ("Prop 65").
- The CSV Lister does **not** ask the AI for identifiers like EAN, UPC, GTIN or ISBN – an invented number could attach the listing to someone else's product.
- Blocked words are also removed from the item specific values.
- **Empty required item specifics** are filled in like this:
  - identifiers (UPC, EAN …) → "Does not apply"
  - only list values allowed → a neutral list value, if there is one (e.g. "Does not apply", "Not applicable", "Universal", "Unbranded"); if there's none → **skipped**
  - number or date required → **skipped**
  - free text → "Details In Description"

  It's then skipped with: "required item specific without a matching value (selection/number only): …".

#### Brand

- **"List as unbranded" on (default):** brand = "Unbranded". Exception: if eBay only accepts values from a fixed list for the brand in this category, a neutral value from that list is taken (e.g. "Unbranded" or "Does not apply", if present); if there's none, the real brand is entered so that eBay doesn't reject the row.
- **Off:** brand from the AI; otherwise the brand from the Amazon page; otherwise "Unbranded".
- If the category has no "Brand" item specific at all, no brand is entered.

#### Product identifier

- The CSV Lister only takes over a product identifier if there's **exactly one** valid number on the Amazon page. With branded goods that's often the case, with no-name goods rarely.
- A UPC is entered as a UPC, another valid number as an EAN.
- Without a number, the UPC column says "Does not apply" (eBay's value for "item has no identifier"). Empty required identifiers also get "Does not apply".
- **Consequence of a real number:** if it matches a product in the eBay catalog, eBay can switch the category to the catalog product's category and replace item specifics (including the brand) with the catalog values. The listing is still online; you see it as "with eBay warning".

#### Description

- **Your own template** ("Description template" tab → "Description template (HTML)"): it's filled in with the placeholders listed above the field. Images in the description (via the image placeholders) point to the image addresses at Amazon.
- **No template of your own (field empty):** a plain description without design: title in bold, below it the bullet points, product description, further details and table – empty parts are left out.
- On ebay.com there's **no toy warning** in the description.
- Blocked words are also removed from the description (only from the visible text).

#### Blocked words (word filter)

A fixed built-in list of marketing and risk terms is removed from title, item specifics and description – e.g. "Original", "Premium", "CE". That's **not** your blacklist from Settings: your blacklist ("My list") sorts out whole products, this word filter only removes single words.

### B11. Fee check with “List ONLY as New: Other” (not on ebay.com)

This check only exists for German accounts (ebay.de): there, with "List ONLY as “New: Other”" on, the CSV Lister checks whether eBay grants a reduced fee for "New: Other" in the category. **On ebay.com this doesn't apply:** the CSV Lister always lists as "New", the "New: Other" settings are hidden for US accounts, and there's no fee check. Messages like "no reduced eBay fee for “New: Other” – …" therefore don't appear with your account.

### B12. Images

- **Up to 12** images are taken from the Amazon page (in gallery order, in high resolution if possible).
- The images are loaded and provided briefly so that eBay can fetch them via a secure address (HTTPS). eBay takes them over onto its own servers shortly after listing.
- **One image can't be loaded** (network error, page not found) → the whole product is skipped: "image upload to the server fails: Image can’t be loaded (…)". Better no listing than one with gaps in the gallery.
- **One image is unsuitable** – not JPEG/PNG/WebP, empty or larger than 12 MB – or is rejected → only this image is **left out**, the product stays.
- **No image left** → skipped: "… no usable image (…)" or "no image accepted by the server (…)".
- **Images missing at Amazon entirely** → skipped: "Amazon: no images".
- **Image upload too slow** → the run stops: "Image server: Image upload took longer than … s (… MB) – upload too slow or server stuck; choose a lower number for “in parallel” – run stopped."
- **Image server unreachable or sign-in rejected there** → the run stops: "Image server: … – run stopped."

**After listing:** For listed items, the CSV Lister page checks on the public eBay page whether eBay has already taken over the images, and only then clears away the copies it provided. This runs every minute as long as the CSV Lister page is open, otherwise the next time you open it or start a run. You don't have to do anything for this; closing the page after the upload doesn't harm the listings – the cleanup then just happens later.

### B13. Upload to eBay and the result

#### Process

1. After the last product, a tab with the uploads page of your ebay.com Seller Hub opens **in the foreground**.
2. The extension clicks "Upload template" there, chooses the file and waits until eBay has processed it. You see the progress in the tab title (in German), e.g. "⏳ Hochladen startet" (upload starting), "🔍 Suche Knopf „Vorlage hochladen“" (looking for the "Upload template" button), "📂 Öffne Dialog…" (opening the dialog), "🔍 Warte auf das Dateifeld" (waiting for the file field), "⚙️ Bereite CSV vor…" (preparing the CSV), "📤 Setze CSV ein…" (inserting the CSV), "📤 Lade Datei hoch…" (uploading the file), "🔍 Warte auf neue Zeile" (waiting for the new row), "🔄 Warte auf Ergebnisse" (waiting for results) and at the end "✅ Hochladen fertig!" (upload done) or "❌ Hochladen fehlgeschlagen" (upload failed). It looks for the "Upload template" button for at most 15 seconds.
3. Meanwhile the CSV Lister page shows "Uploading: …" and "Uploading the file to eBay…". **Canceling isn't possible anymore now** – the file may already be at eBay.
4. When eBay is done, the extension fetches the results file, records it and closes the tab.
5. In total it waits up to 25 minutes.

**Don't close the Seller Hub tab during the upload.**

#### What eBay's result means

| eBay reports | Meaning | What happens to the product |
|---|---|---|
| Success | listing is online | "listed" with eBay item number; reservation is **confirmed**; the product leaves the Product database |
| Warning | listing is online, but eBay changed something (e.g. switched the category or took item specifics from the eBay catalog) | as success, plus "with eBay warning" and the text "eBay warning: …" – check the listing on eBay |
| Failure | eBay rejected the row | "rejected"; reason in "Title / reason" as "eBay: … [code]"; reservation is **released**; the product leaves the Product database; **no second attempt** |

If you still want to list a rejected product, you have to import it into the Product database again (that only works if it's still free then).

#### Possible outcomes of the upload

- **All good:** "csv-lister-….csv uploaded: … listed · … rejected." If applicable with additions like "· … of them from earlier runs", "· … row(s) don’t belong to any waiting product (ignored)", "· … reservation(s) not confirmed yet (will be retried)".
- **Upload accepted, result not readable:**

  > Upload accepted (job …), but the results file wasn’t readable … – the products are waiting for “Fetch results from eBay”.

  → click "Fetch results from eBay" later.
- **Upload surely didn't arrive:**

  > Upload failed: … – the products go back to the database and will be processed in the next run.

  The finished rows are discarded ("discarded (upload failed)"). The products are free again afterwards – also for your other devices. Common reasons:
  - "Not signed in to eBay – please sign in to Seller Hub in this Chrome profile and start the run again"
  - "Seller Hub unreachable – the Uploads page was redirected to …"
  - "Seller Hub page didn’t load within 60 s"
  - "Upload script unreachable … – are you signed in to Seller Hub?" (this message can also appear after "Upload result unclear: …", see below)
  - "Timed out waiting for: “Upload template” button" (or "… “Choose file” button") – the button wasn't found (Seller Hub in another language? page built differently?)
- **Unclear whether it arrived:**

  > Upload result unclear: …. The file may already have been handed to eBay (job …) – the products are waiting for the results file: via “Fetch results from eBay” or automatically when the next run starts.

  The products stay "in progress" so that nothing is listed twice.
- **"… built but not uploaded."** – the file was created, but not uploaded. That only happens in a very rare special case: when "Cancel" is clicked exactly in the short moment after the file is built and before the upload starts. The products are then "in progress" and wait for a result that never comes. Way out: first "Fetch results from eBay" (to be safe), then "Forget waiting products" – see [B14](#b14-waiting-products-fetch-or-forget).
- **"No rows created – see the reasons in the table."** – all products were skipped or stayed open; there was nothing to upload.

### B14. Waiting products: fetch or forget

**"In progress" with a finished row** means: a row has been uploaded (or maybe uploaded) for the product, but eBay's result isn't recorded yet. Such products stay "in progress" for **up to 7 days** – for all your devices and both listers. That way nothing is listed twice. After that they count as normal, free products of the database again.

**Important:** The list of waiting products and the fetching belong to the **Chrome profile in which the run ran**. "Fetch results from eBay" and "Forget waiting products" only work there. On another device you only see these products in the Product database as "in progress".

#### "Fetch results from eBay"

1. Click "Fetch results from eBay".
2. The page shows "Fetching results files from Seller Hub…" and opens the Seller Hub uploads page in a background tab.
3. There it looks for the results files of the CSV Lister files (file name contains "csv-lister") and records them.
4. Result in the note line, e.g.:
   - "… results file(s) fetched: … listed · … rejected …"
   - "No new results file found on eBay"
   - "· eBay is still processing … upload(s)" – try again later
   - "· … file(s) not readable"
   - "· … product(s) still waiting (CSV not uploaded yet or file renamed?)"
   - "No product is waiting for an eBay result."
   - "Not fetched: …" (e.g. not signed in to eBay)

Fetching also happens **automatically before every run**. You mainly need the button when no run starts (e.g. daily quota reached) or when an upload was unclear. Fetching doesn't find renamed files.

#### "Forget waiting products"

Only for cases where the file **surely didn't** arrive at eBay (e.g. after a crash before the upload). Confirmation:

> … product(s) waiting for an eBay result.
>
> Only forget them if their CSV was NOT uploaded to eBay (check: Seller Hub → Reports → Uploads). If it was uploaded after all, the result is no longer recorded and the products will be listed a second time.
>
> The products go back to the database and will be processed again – on this or another device. Continue?

Afterwards: "… waiting product(s) forgotten – they will be listed normally again." The table shows "forgotten" for these products. If it doesn't work: "Not forgotten: …".

**Careful:** "Forget waiting products" applies to **all** waiting products of this Chrome profile, also those from other runs. So always click "Fetch results from eBay" first, and only forget what's still waiting afterwards and surely wasn't uploaded. If in doubt, look on the Seller Hub uploads page to see whether there's a file "csv-lister-…".

#### "… reservation(s) not confirmed yet"

After successful listing, the product reservation is confirmed. If the server is briefly unreachable at that moment, the page remembers this and catches up on the confirmation automatically the next time you open the page or start a run. As long as it's missing, your claim to the product isn't finally secured. So open the CSV Lister page now and then when this line appears. The product then shows the note "Reservation not confirmed yet – will be retried automatically".

### B15. What happens to each product (overview)

| Result | Stays in the Product database? | Product reservation | When |
|---|---|---|---|
| **listed** (also with eBay warning) | no | confirmed | eBay created the listing |
| **rejected** | no | released | eBay rejected the row |
| **skipped** | **no – is deleted** | released (except with "already reserved by another user") | the product doesn't fit (see list below) |
| **put back** | yes – goes back after the run, free again for all devices | stays | technical problem only with this product |
| **open** after a technical stop ("Error", "canceled" with the reason "Run stopped (error in another thread)") | yes – back, free again | stays | the run was stopped |
| **not processed** | yes – back, free again | stays | the run didn't get to it anymore |
| **discarded (canceled)** / **canceled** | yes – back, free again | stays | you clicked "Cancel" |
| **discarded (upload failed)** | yes – back, free again | stays | file surely not at eBay |
| **Run interrupted (returned)** | yes – back, free again | stays | page/browser was closed or crashed |
| **in progress** (row finished) | yes, but locked for all devices (up to 7 days) | stays | file uploaded, result still missing |
| **no longer assigned** / **discarded (other device)** | now belongs to another device or was deleted | – | see [B3](#b3-the-shared-product-database-and-in-progress) |

**Important:** Skipped products are **immediately deleted from the Product database** – there's no second attempt. The reason is in the "Products in this run" table.

**Reasons for skipping** (text in "Title / reason"):

- "already reserved by another user"
- "Amazon: …" with the reason from the Amazon check, e.g.
  - "Amazon: Product is out of stock" (also when the delivery time is longer than "Max. extended delivery time")
  - "Amazon: Not shipped by Amazon (shipping: …)" (with "FBA only")
  - "Amazon: Not a Chinese seller" (with "Chinese sellers only")
  - "Amazon: Product contains a blacklisted word: …"
  - "Amazon: Product is used"
  - "Amazon: Product has no free shipping"
  - "Amazon: Product ships internationally"
  - "Amazon: Product has a minimum order quantity"
  - "Amazon: Amazon price too high (filter “Max price”)" / "Amazon: Amazon price too low (filter “Min price”)"
  - "Amazon: Product page doesn’t exist"
  - "Amazon: ASIN and address (URL) don’t match"
  - "Amazon: Product is already listed (duplicate)" (you've already listed the product successfully with the Browser Lister in this Chrome profile)
- "Amazon: no offer/shipper on the page (sold out?)"
- "Amazon: no title", "Amazon: no images"
- "no sale price from the price tiers"
- "title empty after the word filter"
- "no category suggestion from eBay"
- "category offers no allowed condition"
- "AI interface not responding: …" (the AI didn't deliver anything usable even after 5 attempts)
- "required item specific without a matching value (selection/number only): …"
- "required item specific without a column in the template CSV: …"
- "image upload to the server fails: …"
- "eBay rejects the request: … (also in an earlier run)" (see below)
- "only eBay Motors categories suggested (…) (also in an earlier run)" (see [B21](#b21-us-marketplace-at-a-glance-csv-lister))

**Reasons for putting back** (the product goes back into the database after the run, the run continues):

- "Amazon page didn’t load within 240 s"
- "Amazon script didn’t respond within 300 s"
- "Amazon script stuck for … s at step “…”"
- "Amazon tab was closed" – don't close the run's background tabs by hand
- "Amazon script returned no result", "Amazon script returned no product data"
- "Amazon script: …" with a failed AI title (e.g. "Amazon script: AI title is empty" or "Amazon script: Title creation failed")
- "Chrome won’t open a tab right now: …"
- the first eBay rejection of a product (see below)
- the first time eBay only suggests eBay Motors categories (see [B21](#b21-us-marketplace-at-a-glance-csv-lister))

#### When eBay rejects the request for a product

Sometimes eBay already rejects the category/item specifics request for a product ("eBay rejects the request: …"). Usually that's down to the product, sometimes to a disruption. So:

1. **First rejection:** the product is only **put back** and stays in the database. Text: "… – put back; if eBay rejects it again in a later run (at least 10 minutes later), it will be discarded".
2. **Rejected again in a later run, at least 10 minutes after the first:** finally **skipped** (deleted from the database) with "… (also in an earlier run)".
3. **Rejected again less than 10 minutes after the first:** only put back again (text: "… – put back: first rejection less than 10 minutes ago …").
4. **In the same run** nothing is ever deleted because of a rejection.
5. **5 first rejections in a row** (without a success in between): the run stops – then something is probably disrupted at eBay or on the server. Message: "eBay rejected the requests for 5 products in a row (last: …) – probably a disruption at eBay or on the server, run stopped. Products rejected for the first time stay in the database – please report this."
6. If eBay later does answer the request for a previously rejected product, the earlier rejection is forgotten.
7. A remembered first rejection expires after 7 days.

The remembered rejections apply per Chrome profile.

### B16. Canceling, stopping, page closed

#### You click "Cancel"

1. It says "Cancel requested – the current product will still be finished."
2. Running waits are ended immediately; no new product is started. A product being processed is usually interrupted at the next waiting point and then appears in the table with "canceled" and the reason "Run canceled".
3. **All finished rows of this run are discarded – nothing is uploaded.** The products go back into the database (free again, also for your other devices) and come up again in the next run. Message: "Canceled – … finished row(s) discarded, the products go back to the database."
4. Products already started count toward the daily quota; the rest is booked back.
5. During the upload "Cancel" is locked.

#### The run stops by itself (technical error)

With errors that would hit every further product in the same way (e.g. Amazon captcha, sign-in gone, AI credit used up, server unreachable, no US delivery address or wrong currency on amazon.com), the run stops:

- The red box shows the reason.
- **Finished rows are uploaded anyway.**
- Started, unfinished and not yet started products go back into the database.
- Fix the cause and start again.

#### Page or browser closed / crashed during the run

The next time you open the CSV Lister page:

1. It may say "Checking whether the last run is still going in another tab… (up to 25 s)". The page waits briefly, because a run is often still alive after sleep mode.
2. If the run is really dead, the page cleans up: open products go back into the database, orphaned Amazon tabs are closed, unused quota is booked back.
3. The red box then says, e.g.:

   > Run was interrupted (page or browser closed) – … open product(s) returned to the database – … finished row(s) saved, see “Download last CSV”

   **Careful:** there's **no** "Download last CSV" button on the page – the hint in the message leads nowhere. The "saved" rows were **not** uploaded to eBay; but their products are "in progress" and would stay locked for all your devices for up to 7 days. What you can do:
   1. Click "Fetch results from eBay" (records everything that really was uploaded).
   2. If products are still waiting afterwards and you're sure no file was uploaded since the crash: "Forget waiting products". The products then go back into the database and come up again in the next run.
4. If it was interrupted **during the upload**, it says: "Run was interrupted during the upload – if eBay accepted the file, please import the results file." There's no manual import on the page; use "Fetch results from eBay".

**If you don't open the page again after a crash:** The briefly held products become free again by themselves after about an hour. Products with a finished row stay "in progress" for up to 7 days – open the CSV Lister page on **the device on which the run ran** to clean up.

### B17. Reports to support

When you're signed in, the CSV Lister also reports **problems** to support: skipped and put-back products (with reason), eBay rejections, eBay warnings, pauses of the page, upload errors, interrupted runs and runs that ended with an error. Successful listings aren't reported. That way support can trace errors. If reporting doesn't work, that doesn't slow down the run.

For a question to support it helps if you send the ASIN, the exact text from "Title / reason" or from the red box and the time of the run (ideally as a screenshot).

### B18. Step by step: your first run

1. **Check the version:** the bottom of the sidebar has to say "Version 46.0" (or higher).
2. **Sign in:** sign in on the Dashboard with your account. The bottom of the sidebar should say "Server connected" and "Marketplace: amazon.com → ebay.com".
3. **Open Settings** (sidebar → "System" → "Settings"):
   1. "Prices & Listing" tab: set up the "Prices" card (markups in dollars). In the "Listing" card, "Country" shows "USA (amazon.com → ebay.com)" – nothing to set there.
   2. "eBay & Business Policies" tab: in the "Business policies" card, enter the names of your three business policies ("Shipping", "Payment", "Returns") – exactly as in ebay.com Seller Hub – and the "Item location (city or ZIP code)".
   3. "AI & Troubleshooting" tab: enter your "OpenAI API key (for title generation)" (if you haven't already).
   4. "Product filters" tab: check the filters, "List as unbranded", "Min price"/"Max price" and your blacklist.
   5. Optional, "Description template" tab: your own template or leave it empty.
4. **Sign in to eBay and Amazon:** in the same Chrome profile, open ebay.com Seller Hub and sign in. On amazon.com, be signed in, with a US ZIP code under "Deliver to" and the currency USD under "Language & Currency".
5. **Import products:** bring products into the Product database (see `references/finding-products-and-database.md`). Check there that products are free (not all "in progress").
6. **Open the CSV Lister:** sidebar → "Work" → "CSV Lister" (or Dashboard → "Activity" → "CSV Lister").
7. **Check the status:** at the top it has to say "Ready to list" in green. Otherwise open "Details" and fix the red items.
8. **First run with 1 product:** set "Products" to 1 (the default is 5), "in parallel" to 1. Reason: if a business policy name isn't exactly right, eBay rejects the rows, and rejected products are then out of the Product database. With 1 product you lose at most one.
9. **Click "Start run".** Leave the page open; Amazon tabs open and close in the background.
10. **Upload:** at the end the Seller Hub tab opens. Don't close it, wait.
11. **Check the result:** look at the "listed"/"rejected" pills, expand "Products in this run", read the reason for "rejected", look at the listing on eBay for "with eBay warning".
12. If the one product is "listed", you can raise the number of products and "in parallel" step by step. If it's "rejected", first read the reason and compare the business policy names with Seller Hub.

### B19. FAQ about the CSV Lister

**Can I use the CSV Lister?**
Yes. Since version 46.0 it's available to all customers (sidebar → "Work" → "CSV Lister"). You no longer need an access code. See [B2](#b2-who-sees-the-csv-lister-and-how-to-open-it) if it's missing for you.

**Why does it still say "new · in testing"?**
That's how the page is labeled. What that means for you (e.g. whether processes will still change) is decided by support – ask them if in doubt.

**Do I have to create a CSV file myself?**
No. The CSV Lister builds the file from your Product database and uploads it itself.

**Can I have my own CSV file uploaded?**
No. The page has no field for that; it only processes products from the Product database.

**Can I look at or download the file before uploading?**
There's no button for that on the page. [B10](#b10-what-goes-into-the-listing-structure-of-the-csv-file) describes the content of every row.

**What's the difference to the Browser Lister?**
The Browser Lister fills in the eBay form for every product; the CSV Lister uploads all products of a run as one file and evaluates eBay's result per product. Both use the same Product database and the same Amazon checks.

**Can I let the Browser Lister and the CSV Lister run at the same time?**
Yes. Since version 46.0 each lister gets different products from the database ("in progress" mark). The "Browser Lister (old)" check item then shows "running – that’s fine, each lister gets different products".

**Can I let the CSV Lister run on two computers at the same time?**
Yes, with the same account. Each device gets different products. But the daily quota applies to your account as a whole. On **one** computer (Chrome profile), on the other hand, only one run ever runs, and you should only have one CSV Lister tab open.

**What does "in progress" mean in the Product database?**
A lister (on this or another device) has just taken the product. For the CSV Lister it says e.g. "CSV Lister (this device) until 2:32 PM". See [B3](#b3-the-shared-product-database-and-in-progress).

**Why doesn't the CSV Lister start when the server is gone? The Browser Lister waits, after all.**
The CSV Lister takes all products of a run from the server at the start. Without the server it doesn't get any – so it doesn't start at all. Start again later.

**What happens to my products when I cancel?**
They go back into the database and are free again immediately – for this and your other devices. The finished rows of this run are discarded.

**How many products can I list per day?**
As many as your daily quota allows – see the display next to "Products". Support sets the number.

**Do skipped products count toward the quota?**
Yes. Every product the run starts counts.

**Why was my product deleted?**
Skipped products and products rejected by eBay leave the Product database immediately. You find the reason in "Products in this run" in the "Title / reason" column.

**Can I get a deleted product back?**
Only by importing it into the Product database again – provided it's still free then.

**What does "put back" mean?**
A technical problem only with this product. It goes back into the database after the run and comes up again in one of the next runs (on any of your devices).

**What does "with eBay warning" mean?**
The listing is online, but eBay changed something – usually the category or item specifics from the eBay catalog (often triggered by a real UPC/EAN). Look at the listing on eBay.

**Why is the brand "Unbranded"?**
Because "List as unbranded" is on by default. You can turn it off in Settings on the "Product filters" tab ("When listing" card).

**Does the CSV Lister set up promotion (Promoted Listings)?**
No. The "Ad rate (%)" only applies to the Browser Lister.

**Which quantity does each listing get?**
1 without a previously saved value. There's no setting for it.

**Can I list auctions?**
No. The CSV Lister only lists at a fixed price with the duration "Good 'Til Cancelled".

**Why always "New" and never "New: Other"?**
On ebay.com the CSV Lister always lists as "New"; the "New: Other" settings don't exist for US accounts (see [B10](#b10-what-goes-into-the-listing-structure-of-the-csv-file)).

**Does the CSV Lister work for ebay.co.uk or other eBay sites?**
No. With your US account it builds the file for ebay.com and uploads it to ebay.com Seller Hub.

**Are listed products recognized by the Tracker?**
The custom label contains the same identifier as with the Browser Lister (ends in "=="); via it the Tracker finds the Amazon product for the listing.

**Can I close the page after the upload?**
Yes. After the upload the run is done. Clearing away the image copies happens while the page is open, otherwise the next time you open it.

**What happens if I close my laptop during the run?**
As long as the page is paused, nothing continues. Afterwards the run usually simply continues. If the pause was long, individual products may have gone to another device in the meantime ("no longer assigned"). If the run is dead when you come back, the page cleans up the next time you open it (see [B16](#b16-canceling-stopping-page-closed)).

**How many products should I process at the same time ("in parallel")?**
Start with 1. If everything runs, raise it step by step. If there are messages about slow image uploads or many "put back", lower it again.

**Why does the Amazon step take so long?**
The checks and the AI title run there. In the "Step" column you see what's being worked on and for how many seconds.

**Will my CSV Lister settings be lost on a new computer?**
The business policy names, the item location and the number for "in parallel" are among the settings that go along with "Export settings" and with the backup on the server ("Backup" tab). Your **AI key** only goes along in the export file, **not** via the backup on the server – so on a new computer you have to enter it again if you only use "Fetch settings from server". The **Product database** is on the server and is the same on every device with your sign-in. Not moving along: the list of waiting products, remembered eBay rejections and the state of the last run – they belong to the respective Chrome profile.

**At the top it says "Ready to list", but all products are "put back" – why?**
The status line doesn't check everything. If the products show "Amazon script: AI title is empty" or "Amazon script: Title creation failed", the AI couldn't create a title – usually the AI key is missing, it's invalid or the credit is used up. If it says "Amazon page didn’t load within 240 s" or "Amazon script stuck …", it's more likely the internet connection or too many products at the same time. Each put-back product still uses daily quota – fix the cause first, then start again.

**My subscription is suspended – what about the CSV Lister?**
Then the sidebar entry is grayed out, and a running run stops (e.g. with "Signed out (session expired or account disabled) – run stopped.", "This account has been disabled." or "Not signed in or session expired – please sign in again on the Dashboard."). The bottom of the sidebar then says "Subscription suspended" – or, if the CSV Lister noticed the suspension first, just "Not signed in". If you sign in again on the Dashboard, the sign-in shows whether the subscription is suspended. How to get the subscription unlocked again is in `references/account-and-installation.md`.

### B20. Problems and solutions for the CSV Lister

Most messages at the start appear in the note line with "Not started: " in front.

#### Start doesn't work

| Message | Solution |
|---|---|
| "Fix the red items above first." / "Fix the open items above first." | Open "Details", fix the red items (sign-in, business policies, item location). |
| "Settings missing: Shipping policy, … (Settings → eBay & business policies)" | Fill in the missing fields in Settings on the "eBay & Business Policies" tab → "Business policies" card. |
| "The product database is empty." | Import products first. Right after the update to 46.0: check on the Dashboard whether it still says "… still being transferred to the server" – then wait a bit. |
| "All … products in the database are in progress right now – on this or another device, or they’re waiting for an eBay result." | No free product. In the Product database, check the "In progress" column to see who has them. If this device's products are waiting for eBay: "Fetch results from eBay"; if the files were surely never uploaded: "Forget waiting products". Otherwise import new products or wait until the other run is done. |
| "Server unreachable – run not started. The product database is on the server, please start again later." (if applicable with "(HTTP …)") | Check your internet connection, start again later. If it stays, notify support. |
| "Product database: not signed in or session expired – run not started (Dashboard → Sign in)." | Sign in again on the Dashboard. |
| "Product database: … Run not started." | The server rejected the request. Try again later; if it stays, ask support with the exact text. |
| Message starts with "Claims server unreachable" | The Cash Lister server is unreachable right now. Check your internet connection, try again later; if it stays, notify support. |
| "A run is already in progress." | Wait until the run is done. |
| "A run is in progress in another tab (heartbeat …)." | Use the other tab or wait there. Always open only one CSV Lister tab. |
| "Results files are being fetched – please wait a moment." | Wait a moment, then start again. |
| "Daily quota reached – available again after midnight." or "Daily quota reached (… products today) – available again after midnight." | Wait until after midnight. You can still record waiting products with "Fetch results from eBay". |
| "Not started: daily quota reached – Return of … products pending – will be retried. Please start again in a few minutes." | Wait a few minutes, then start again. The page books back unused quota from earlier runs by itself. |
| "Daily quota not enough – … of … products left today. Please start again." | Simply start again. |
| "Daily quota not available: …" / "Daily quota couldn’t be booked: …" | Sign in again on the Dashboard; check your internet connection; try again later. If it stays, ask support. |
| "Daily quota: this run’s booking was returned by another lister page in the meantime (considered unanswered) – run not started, please start again." | The CSV Lister page is open in two tabs. Close one tab, then start again. |
| Message starts with "The claims server returns image addresses without HTTPS …" | That's down to the Cash Lister server, not you. Notify support. |
| "The server has this account set up for ebay.com, but the extension is set to ebay.de – run not started. …" | Reload the Dashboard or sign out and in again so the extension picks up your account's country (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)). |
| Other messages at the start ending with "– run not started. Please report this." (e.g. "Category tree doesn’t match: …") | Not your fault – copy the text and send it to support. |
| "Start run" button gray | Either a run is in progress, a start is still being processed, or the daily quota is reached. |
| "CSV Lister" entry in the sidebar grayed out | Not signed in, account disabled or subscription suspended (see the bottom of the sidebar). |

#### Run stops (red box)

| Message | Meaning and solution |
|---|---|
| "Amazon shows a captcha or sign-in page – run stopped. Please solve it in the browser and start again." | Open an Amazon page in the same Chrome profile, solve the captcha or load the page normally, then start again. The run's products go back into the database; finished rows are uploaded anyway. |
| "amazon.com doesn’t deliver to a US address (deliver to: “…”) – in the Lister profile, set a US ZIP code on Amazon at the top left under “Deliver to”" or a message that amazon.com shows prices in euros or another currency instead of dollars | In this Chrome profile, set a US ZIP code on amazon.com under "Deliver to" or the currency USD under "Language & Currency", then start again. The product stays in the Product database (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)). |
| "Signed out (session expired or account disabled) – run stopped." | Sign in again on the Dashboard. If the bottom of the sidebar says "Subscription suspended", see `references/account-and-installation.md`. If it doesn't work, ask support. |
| "Amazon script: not signed in – run stopped (check sign-in/membership)." | Sign in again on the Dashboard. |
| "Not signed in – please sign in on the Dashboard (eBay requests go through the server)." / "Not signed in or session expired – please sign in again on the Dashboard." | Sign in again on the Dashboard. |
| "This account has been disabled." | Your account is suspended – or your subscription (the CSV Lister shows the same text for both). Look at the bottom of the sidebar; if it only says "Not signed in", sign in again on the Dashboard – the sign-in then shows whether the subscription is suspended. With "Subscription suspended" see `references/account-and-installation.md`, otherwise contact support. |
| "AI interface: No OpenAI API key set (Settings page)." | Enter the OpenAI key in Settings on the "AI & Troubleshooting" tab → "OpenAI API key (for title generation)". (Without a key the AI title usually already fails – then instead of this message you see many "put back", see below.) |
| "AI interface: OpenAI: API key invalid or expired – please check it (Settings → AI → “OpenAI API key”)." | Check the key on the "AI & Troubleshooting" tab or enter it again. |
| "AI interface: OpenAI credit used up: …" | Top up your credit at OpenAI. |
| "AI interface temporarily unavailable: … – run stopped, start again later." | The AI is overloaded or not answering; the run already paused. Start again later, perhaps with fewer products at the same time. |
| "Amazon: no shipper found for 15 products in a row – page layout probably changed, run stopped. Please report this." | Either many sold-out products in a row or Amazon changed its page. Report it to support. |
| "Image server: Image upload took longer than … s (… MB) – upload too slow or server stuck; choose a lower number for “in parallel” – run stopped." | Choose a lower number for "in parallel"; check your internet connection. |
| other messages starting with "Image server:" and ending with "– run stopped." | The image service isn't reachable or rejected the sign-in. Sign in again on the Dashboard, try again later; if it stays, notify support. |
| "Server is still throttling eBay requests after 20 waits – run stopped, please start again later." | Start again later, perhaps with fewer products at the same time. |
| Message starts with "eBay rate limit reached …" | eBay is throttling right now. Start again later. |
| Message starts with "The server’s eBay access is disrupted …" or "No eBay keys are set up on the server …" | A problem on the Cash Lister server. The products go back into the database. Notify support. |
| "This run’s daily quota is used up (… booked) – run stopped." / "This run’s daily quota was returned by another lister page – run stopped, please start again." | Practically only happens when the CSV Lister page is open in two tabs. Close one tab and start again. Finished rows were uploaded anyway. |
| "eBay rejected the requests for 5 products in a row …" | Probably a disruption. The products stay in the database. Report it to support; try again later. |
| Message starts with "Claims server unreachable" | The Cash Lister server is unreachable right now. Check your internet connection, try again later; if it stays, notify support. The page catches up on returning the products by itself. |
| "Run stopped (error in another thread)" (for single products) | Another thread had a technical error; the actual reason is in the red box. |
| "Run was interrupted (page or browser closed) – …" | See [B16](#b16-canceling-stopping-page-closed). |

#### Single products

| Problem | Solution |
|---|---|
| Many "skipped" with "Amazon: Not shipped by Amazon …" | That's the "FBA only" filter. If intended, all is well. |
| Many "skipped" with "Amazon: Not a Chinese seller" | The "Chinese sellers only" filter is on (yellow item in the details). Turn it off on the "Product filters" tab if not intended – but careful: skipped products are already deleted. |
| Many "skipped" with "Amazon: Amazon price too high (filter “Max price”)" | Check "Max price" on the "Product filters" tab → "Amazon filters". Often there's still a 100 from an older version; change the number or turn off the switch next to it. |
| Many "skipped" with "Amazon: Product is out of stock" | Either really not available, or the delivery time is longer than "Max. extended delivery time" ("Product filters" tab → "Amazon filters"). |
| Many "no category suggestion from eBay" | eBay finds no category for the title. With "Category and item specifics for a title" (under "Technical") you can test titles. |
| Many "put back" with "only eBay Motors categories suggested …" | eBay only suggests eBay Motors categories for these titles; the CSV Lister avoids them (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)). If it happens again in a later run, the product is sorted out. |
| "required item specific without a matching value (selection/number only): …" | The category requires an item specific for which neither the AI nor a neutral value fits. The product can't be listed automatically in this category. |
| Many or all products "put back" with "Amazon script: AI title is empty" (or "… Title creation failed") | The AI couldn't create a title. Most common cause: the AI key is missing, invalid or the credit is used up. Check the key on the "AI & Troubleshooting" tab, check the credit, then start again. The products go back into the database, but use quota with every run. |
| Many "skipped" with "Amazon: Product is already listed (duplicate)" | You've already listed these products with the Browser Lister in this Chrome profile. They're deleted from the Product database; that way the same product isn't in your shop twice. This is only remembered in this Chrome profile – products you listed differently or on another computer aren't recognized by this check. |
| The same product is "put back" again and again | It uses quota with every run. Check the reason. With "Amazon page … didn’t load" or "stuck": internet connection, fewer products at the same time. **Not confirmed:** all causes of "Amazon script returned no product data" – if it happens again and again with one product, delete the product in the Product database or ask support. |
| Product shows "no longer assigned" or "discarded (other device)" | The page was paused, and in the meantime another device has the product – or it was deleted in the Product database. Nothing to do; that way it isn't listed twice. |
| "rejected" with "eBay: …" | eBay's own reason. The product is already out of the database. If the same reason comes up often (e.g. business policy, UPC, item specific), check the settings and tell support the exact text. |
| "with eBay warning" | Open the listing on eBay and check category/item specifics; correct by hand on eBay if needed. |
| A listing has no images on eBay | **Not confirmed:** cause and solution. Report it to support with the eBay item number. |

#### Upload and result

| Problem | Solution |
|---|---|
| "Upload failed: Not signed in to eBay – …" | Sign in to ebay.com Seller Hub in the same Chrome profile, then start again. The products are back in the database. |
| "Upload failed: Timed out waiting for: “Upload template” button" (or similar) | Seller Hub looked different than expected – e.g. a language other than English, a welcome window or a disruption at eBay. Open Seller Hub by hand once, check the language, then start again. |
| "Upload failed: The file is built for ebay.de, this account is now set to ebay.com – not uploaded." | The file was built for the old country. The products go back into the database; start a new run (see [B21](#b21-us-marketplace-at-a-glance-csv-lister)). |
| "Upload result unclear: …" | Don't restart to "help it along". First "Fetch results from eBay". If that reports "eBay is still processing … upload(s)": try again later. |
| "Upload accepted …, but the results file wasn’t readable …" | Click "Fetch results from eBay". |
| "… product(s) still waiting (CSV not uploaded yet or file renamed?)" | Check whether the file was uploaded in Seller Hub. If not, and surely not: "Forget waiting products". |
| "Not fetched: Seller Hub unreachable … – are you signed in to eBay?" or "Not fetched: Not signed in to eBay – please sign in to Seller Hub in this Chrome profile …" | Sign in to ebay.com in the same Chrome profile, fetch again. |
| "Not fetched: Seller Hub didn’t respond within 120 s" / "Not fetched: Seller Hub page didn’t load within 60 s" | eBay was slow right then. Click "Fetch results from eBay" again later. |
| "Not fetched: A run or a fetch is in progress." / "… A run is in progress in another tab – please wait for it there." | Wait. |
| "… waiting product(s) come from a run for ebay.de, this account is now set to ebay.com – not fetched. …" | See [B21](#b21-us-marketplace-at-a-glance-csv-lister). |
| "Run was interrupted … see “Download last CSV”" | The button doesn't exist. Procedure see [B16](#b16-canceling-stopping-page-closed). |
| Products stay "in progress" on another device because a run crashed there | Open the CSV Lister page on **the device on which the run ran** – it then cleans up. Briefly held products become free again after about an hour anyway; products with a finished row only after "Fetch results from eBay" / "Forget waiting products" on that device or after up to 7 days. |

#### Other

| Problem | Solution |
|---|---|
| "Template CSV" status red | Installation damaged. Reinstall the extension or ask support. |
| "Check server and eBay access" shows "WARNING", "NO HTTPS" or red output | Not your fault. Copy the text and send it to support; don't start a run until then. |
| The page shows "Running in another tab" although no other tab is open | Wait one or two minutes – then the page recognizes the old run as finished and cleans up. Afterwards reload the page if needed. |
| The quota display stays at "reached" after midnight | Click into the tab (the page checks again when you return) or wait up to 10 minutes. |
| Amazon tabs stay open after the run | At the end of the run the page closes open Amazon tabs of the run itself. If some remain anyway, you can close them by hand. |
| The CSV Lister is missing from the sidebar or shows "This module is still in testing" | Old version loaded. Update with `update.bat` (on a Mac `update.command`), restart Chrome completely (or "Reload" on `chrome://extensions`). If it stays, ask support. |
| The "Settings" button opens "Prices & Listing", I'm looking for the business policies | At the top of the Settings page, click the "eBay & Business Policies" tab. |

### B21. US marketplace at a glance (CSV Lister)

Applies to your account: the bottom of the sidebar says "Marketplace: amazon.com → ebay.com" (overview in `references/account-and-installation.md`, section 21). Operation, status card, daily quota and process are the same as for German accounts. What's specific to ebay.com:

**Requirements**
- The upload goes to **ebay.com** Seller Hub. You have to be signed in there in the same Chrome profile.
- The names of your business policies (shipping, payment, returns) letter for letter as they're called in ebay.com Seller Hub.
- In the Lister profile, be signed in to amazon.com, with a US delivery address and dollar prices (see below). Cash Lister assumes you shop with Prime.
- There's no "Domain" to set: the country comes from your account.

**The file**
- The CSV Lister builds the file according to eBay's upload template for **ebay.com** (comma as separator). In the status card, the "Template CSV" item shows e.g. "… columns, … of them item specific columns (template for ebay.com)".
- The AI writes **title and item specifics** in English.
- **Condition:** always "New", without a condition description. The "New: Other" settings don't exist for you, so there's no fee check either (B11).
- **Brand:** "Unbranded". The "List as unbranded" switch otherwise works as described in B10.
- **Identifier:** If the CSV Lister finds a valid number on the Amazon page, it enters it – a UPC as a UPC, otherwise as an EAN. Without a number the UPC column says "Does not apply". Empty required identifiers also get "Does not apply".
- **No VAT, no GPSR details, no toy warning.** In the status card the "Product filters (Settings)" item says "GPSR off (not available on amazon.com)".
- The CSV Lister never fills in the item specific for California's warning requirement ("Prop 65").

**eBay Motors is avoided.** If eBay suggests categories from eBay Motors for the title, the CSV Lister takes the first suggestion outside of it. If eBay suggests **only** eBay Motors categories:
1. The product is **put back** and stays in the Product database. The "Products in this run" table shows "put back" with the reason "only eBay Motors categories suggested (…) – put back; if eBay suggests only eBay Motors again in the next run, it will be discarded".
2. If eBay suggests only eBay Motors again in a **later** run, the product is **sorted out** and leaves the Product database. Reason: "only eBay Motors categories suggested (…) (also in an earlier run)". In the same run nothing is ever sorted out.

**Amazon shows no US delivery address or no dollar prices:** The run stops as with a technical error (B16). The red box shows e.g. "amazon.com doesn’t deliver to a US address (deliver to: “…”) – in the Lister profile, set a US ZIP code on Amazon at the top left under “Deliver to”". The product stays in the Product database. Set the delivery address or the currency (USD, under "Language & Currency") correctly on Amazon and start again.

**If the country changes:**
- A finished file for the old country isn't uploaded: "The file is built for ebay.de, this account is now set to ebay.com – not uploaded."
- "Fetch results from eBay" doesn't fetch waiting products from a run for the other country: "… waiting product(s) come from a run for ebay.de, this account is now set to ebay.com – not fetched. Check the result in the ebay.de Seller Hub; if the file was never uploaded, use “Forget waiting products”."
- "The server has this account set up for ebay.com, but the extension is set to ebay.de – run not started. Please reload the Dashboard or sign in again so the extension picks up your account’s country.": do exactly that.
- Other messages at the start that end with "– run not started. Please report this." (e.g. "Category tree doesn’t match: …"): not your fault – copy the text and send it to support.

---

## What changed in version 46.0

What customers who had version 45.5 before now find different (most US customers started with a newer version – then this section is only background):

**General**

- **The small window when clicking the icon is gone – the Dashboard opens.** The former "🧰 Werkzeuge" (tools) area with the buttons for the Sales overview and the CSV Lister no longer exists. You open both via the sidebar on the left (Sales overview under "Analyze", CSV Lister under "Work"), the CSV Lister also via the Dashboard card under "Activity".
- New design and new name "Cash Lister" on both pages; sign-in on the Dashboard instead of in the small window.
- Each module opens in its own tab; if it's already open, the click jumps there.
- What used to be set in the small window (e.g. prices) is now on the Settings page on the "Prices & Listing" tab.

**Sales overview**

- New labels for the cards, fields and the threshold ("Suggest after … days without a sale").
- The "Active listings" key figure on the Dashboard can take its state from the Sales overview ("per Sales overview · as of …").
- Process, rules, saved data, threshold and checkmarks stayed unchanged with the update.
- Later versions added the "Reports" tab with "Get" and "Choose file" and the "End worst listings" tab (not yet for ebay.com, A13).

**CSV Lister**

1. **For all customers:** no access code anymore; entry in the sidebar and card on the Dashboard for everyone.
2. **Shared Product database:** the CSV Lister takes its products from the server and marks them as "in progress". Several devices, and the Browser Lister and the CSV Lister at the same time, are now possible; the "Browser Lister (old)" check item is always green.
3. **No run starts without the server** ("Server unreachable – run not started. …", usually already before that "Daily quota not available: …").
4. **Unfinished products go back into the database** (after cancel, stop, crash, failed upload) and are free again immediately for all devices. New texts: "… the products go back to the database", "Run interrupted (returned)", "… open product(s) returned to the database".
5. New message when nothing is free: "All … products in the database are in progress right now – on this or another device, or they’re waiting for an eBay result."
6. New steps "no longer assigned" and "discarded (other device)".
7. **Settings in new places:** business policies and item location on the "eBay & Business Policies" tab ("Shipping", "Payment", "Returns", "Item location (city or ZIP code)"); prices on the "Prices & Listing" tab; filters and "List as unbranded" on the "Product filters" tab. There's one price table for all conditions.
8. Sign-in notes now say "Dashboard → Sign in" (they used to refer to the small window at the icon).
9. The log under "Technical" is no longer visible.
10. New on the Dashboard: "CSV Lister" card under "Activity", notes in the bell, CSV Lister numbers under "Listed today".

**If you come from version 45.4 or older**, these have also been new for testers since 45.5: the daily quota with the "… of … left today" display; first eBay rejections only put a product back instead of stopping the run; unsuitable images are left out instead of letting the product fail; "Server throttling – waiting … s"; without a description template of your own, a plain description is created from the product text.

---

## What this area doesn't know for sure

These points are marked **Not confirmed** in the text or deliberately left open. Don't answer with guesses here; say openly that it isn't known for sure and refer to support:

- The menu items and labels in eBay Seller Hub that take you to the reports and to the uploads page, and exactly how the orders report is created by hand there. (Confirmed are only the "Get" button on the page, the "Upload template" button and "Download results" on the uploads page.)
- Whether ebay.com writes the end date of the report period into the file name of the orders report.
- Whether separate Chrome profiles per shop are intended for the Sales overview with your sign-in.
- Further causes for the "Database: …" message in the Sales overview, and whether its data survives an update in every single case (e.g. with a reinstall instead of an update).
- When the traffic report and "End worst listings" will come for ebay.com.
- Whether ebay.com accepts the end file of the Sales overview unchanged in every case.
- How high your daily quota is and whether it can be raised (support decides; the number is next to "Products").
- Whether the server implements the "in progress" periods (about an hour for running products, up to 7 days for products with a finished row) exactly like that in every case – these are the values the extension requests.
- What "new · in testing" means for you in practice (e.g. whether processes will still change).
- Whether an old saved quantity per listing still applies for a customer (otherwise 1).
- What exactly eBay does when the name of a business policy doesn't match.
- All causes of "Amazon script returned no product data".
- Cause and solution when a listed item has no images on eBay.
- There's no description of the auction/Buy It Now check here – contact support with questions about it.
