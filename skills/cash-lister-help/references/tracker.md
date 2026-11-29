# Tracker: syncing prices and quantities with Amazon

The Tracker (formerly "CSV Tracker") checks your active eBay listings one by one on Amazon. Then it adjusts price and quantity on eBay, or sets listings whose Amazon product can no longer be bought to quantity 0 or ends them. Uploading happens automatically as soon as a run has gone through completely.

Applies to accounts with the country USA: the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com". The Tracker checks on **amazon.com** and uploads to **ebay.com**. Cash Lister's own pages are in English for these accounts. Everything that's specific to US accounts is summed up in [section 28](#28-us-specifics-amazoncom--ebaycom).

> Note for the assistant: Passages marked **Not confirmed:** are open points. Tell the customer honestly "I don't know that for sure" and refer them to support instead of guessing. Labels are quoted exactly as they appear on the page (English interface). Some status texts contain technical parts that come from Chrome or are fixed codes (e.g. "Success", "Skipped", "ERROR_503", "Tab failed to load"). The titles of the eBay tabs that the Tracker opens itself (creating the report, uploading) are always in German; this file gives their meaning in parentheses. Customers with old versions (45.x) still know buttons like "Get Listings From Ebay" – the mapping is in [section 26](#26-new-in-version-460).

## Contents

1. [What the Tracker is for](#1-what-the-tracker-is-for)
2. [Key terms](#2-key-terms)
3. [Opening the Tracker and prerequisites](#3-opening-the-tracker-and-prerequisites)
4. [The page from top to bottom](#4-the-page-from-top-to-bottom)
5. [Loading listings: from eBay or as your own file](#5-loading-listings-from-ebay-or-as-your-own-file)
6. [The "Filters" card](#6-the-filters-card)
7. [A run: start, pause, resume, cancel](#7-a-run-start-pause-resume-cancel)
8. ["Parallel tabs": how many items are checked at the same time](#8-parallel-tabs-how-many-items-are-checked-at-the-same-time)
9. [The "Processed items" table and the status texts](#9-the-processed-items-table-and-the-status-texts)
10. [Prices and quantities: how the Tracker calculates](#10-prices-and-quantities-how-the-tracker-calculates)
11. [The "Upload settings" window](#11-the-upload-settings-window)
12. [Uploading to eBay](#12-uploading-to-ebay)
13. [The Tracker's files](#13-the-trackers-files)
14. [The eBay report pages (downloads and uploads)](#14-the-ebay-report-pages-downloads-and-uploads)
15. [Automation: "Repeat continuously" (24/7)](#15-automation-repeat-continuously-247)
16. [Protection against blocks and errors: "Hold on!" and emergency stop](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)
17. [The "Google Sheets" card (duplicate check)](#17-the-google-sheets-card-duplicate-check)
18. [Product reservation when loading listings](#18-product-reservation-when-loading-listings)
19. [The Tracker on the Dashboard](#19-the-tracker-on-the-dashboard)
20. [All Tracker messages](#20-all-tracker-messages)
21. [Typical workflows step by step](#21-typical-workflows-step-by-step)
22. [Frequently asked questions (general)](#22-frequently-asked-questions-general)
23. [Problems and solutions (general)](#23-problems-and-solutions-general)
24. [Default values at a glance](#24-default-values-at-a-glance)
25. [What isn't confirmed here](#25-what-isnt-confirmed-here)
26. [New in version 46.0](#26-new-in-version-460)
27. [New in versions 46.1 to 46.3](#27-new-in-versions-461-to-463)
28. [US specifics (amazon.com → ebay.com)](#28-us-specifics-amazoncom--ebaycom)

---

## 1. What the Tracker is for

The Tracker keeps the price and quantity of your eBay listings in line with Amazon. If a product has become more expensive on Amazon or is no longer available, it adjusts your listing so you don't sell at a loss or sell goods you can't deliver.

**Roughly how it works:**

1. The Tracker gets a list of your active eBay listings (a "report" from eBay as a CSV file).
2. From the SKU (custom label) of each listing it recognizes which Amazon product belongs to it.
3. For each listing it opens the Amazon product page in a background tab and reads: Is it available? Is it shipped by Amazon (Prime)? Is there free shipping? What does it cost?
4. From that it calculates your eBay price (with the markups from the Settings, "Prices & Listing" tab) and the quantity.
5. Once the run has gone through **completely**, it uploads the changes to eBay **automatically**. Listings whose Amazon product can no longer be bought are set to quantity 0 or ended (you choose which, [section 11](#11-the-upload-settings-window)).

**What the Tracker changes and what it doesn't:**

- On eBay it only changes **price** and **quantity** and ends listings if needed. It does **not** touch title, description, images, shipping etc.
- It only works on listings that Cash Lister itself created (recognizable by the SKU, see [section 2](#2-key-terms)). Listings you created by hand or with another tool are left alone.
- It does **not read a stock count** on Amazon. If a product is available, the eBay listing gets the fixed quantity from the "Fixed quantity" field ([section 11.4](#11-the-upload-settings-window)).
- It uploads **only** at the end of a complete run. There's no button for uploading by hand any more (since version 45.5), and since version 46.0 automatic uploading can't be turned off either ([section 12](#12-uploading-to-ebay)).

The Tracker works in the browser: the Tracker tab must stay open while it works, Chrome must be running, and in this Chrome profile you must be signed in to ebay.com and to amazon.com (with a US delivery address and dollar prices).

---

## 2. Key terms

- **ASIN**: Amazon's item number, 10 characters, e.g. `B0ABCDEFGH`. It's in the address of an Amazon product page after `/dp/`.
- **SKU / Custom label**: your own item number in an eBay listing. In the eBay report the column is called "Custom label (SKU)". When listing, Cash Lister enters its own identifier there (it ends in "=="). **That's how the Tracker recognizes the Amazon product. Don't change this SKU.** How exactly eBay labels the field in your seller account is up to eBay.
- **Item number (ItemID)**: the number of your eBay listing (in the eBay report "Item number").
- **Report (active listings report)**: a CSV file that eBay creates in its seller area (Seller Hub). The Tracker uses the report of **all active listings**.
- **CSV file**: a simple table file (opens in Excel or Google Sheets).
- **Buy Box**: the box on the right of an Amazon product page with "Add to Cart".
- **FBA / Fulfilled by Amazon / Prime**: the goods are in an Amazon warehouse and Amazon ships them. The Tracker checks whether a product is recognized as shipped by Amazon or as Prime.
- **Revise**: eBay command "revise listing" (here: price and/or quantity). Appears in the preview and in the upload file.
- **EndItem / End**: eBay command "end listing".
- **"Parallel tabs"** (formerly "Threads"): how many Amazon pages the Tracker checks at the same time, each in its own tab ([section 8](#8-parallel-tabs-how-many-items-are-checked-at-the-same-time)).
- **Run**: checking all loaded listings once, from the start (or from "Start at item") to the end.
- **Continuous mode (24/7)**: after each run and a pause, the next one starts by itself ([section 15](#15-automation-repeat-continuously-247)).
- **Product reservation**: a central reservation service keeps track of which customer lists which Amazon product, so two customers don't offer the same product ([section 18](#18-product-reservation-when-loading-listings)).
- **Background service**: the invisible part of the extension in Chrome that, among other things, opens the Amazon and eBay tabs for the Tracker. After an update it has to be refreshed (restart Chrome completely, see `account-and-installation.md`, section 17 "Closing Chrome properly and refreshing the background service").
- **Tracker profile**: the Chrome profile the Tracker runs in. Messages about the delivery address and currency on amazon.com use this word ([section 28](#28-us-specifics-amazoncom--ebaycom)).

---

## 3. Opening the Tracker and prerequisites

### How to open the Tracker

1. Click the Cash Lister icon in the Chrome toolbar. The **Dashboard** opens (the former small window no longer exists).
2. In the **sidebar** on the left, under "Work", click "**Tracker**" – or on the Dashboard under "Activity", click the "**Tracker**" card ("Syncs prices and quantity of active listings with Amazon and uploads them to eBay.").
3. The Tracker opens in **its own tab**. The tab is called "Cash Lister – Tracker"; at the top of the page it says "Tracker" and below it "Sync prices & quantities with Amazon".

**If the Tracker is already open**, a click doesn't open a second tab but **jumps** to the open Tracker tab (even in another Chrome window). That's intentional: a run only lives in its tab, and two Tracker tabs would overwrite each other's saved state.

If the "Tracker" entry in the sidebar or the card on the Dashboard is **grayed out**, you're not signed in, your account is disabled or your subscription is suspended (see `account-and-installation.md`, sections 5 and 7).

### Prerequisites

| Prerequisite | Why | Where to set it |
|---|---|---|
| You're **signed in on the Dashboard**, your account is active and your subscription isn't suspended. | Otherwise a window appears when you open the Tracker saying that you need a membership for the Tracker, and the page goes blank. | Dashboard → sign-in (`account-and-installation.md`, section 5; subscription: section 7) |
| Your version isn't older than the minimum version. | With a version that's too old you can't sign in – and without signing in the Tracker doesn't open. | Update with `update.bat` (`account-and-installation.md`, sections 12 and 15) |
| You're signed in to **ebay.com in the same Chrome profile**. | The Tracker gets the report and uploads changes through your eBay session. | simply sign in to ebay.com |
| In the same Chrome profile, amazon.com shows a **US delivery address** (a US ZIP code under "Deliver to") and **prices in dollars**. | Otherwise the Tracker pulls the emergency stop at the very first item ([section 28](#28-us-specifics-amazoncom--ebaycom)). | on amazon.com: "Deliver to" (top left) and "Language & Currency" |
| Your account's country is USA: the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com", and in the Tracker "eBay site" shows "Country: USA". | The country decides on which Amazon site the checks happen and to which eBay site the upload goes ([section 6.2](#6-the-filters-card)). | set by your account; only support can change it |
| Your prices are set **and saved**. | The Tracker calculates with the same markups as listing ([section 10](#10-prices-and-quantities-how-the-tracker-calculates)). | Settings → "Prices & Listing" tab → "Prices" card |
| Your upload settings are right. | At the end of every complete run, uploading happens **automatically**. | Tracker → "Upload settings" button ([section 11](#11-the-upload-settings-window)) |

**Older versions** (German interface, no "Marketplace: …" at the bottom of the sidebar): there the eBay country came from the "Domain" field in the Settings and from a selection at "eBay site" in the Tracker, and both had to be set to the same country. In that case, recommend an update ([section 26](#26-new-in-version-460)).

The Tracker only needs the Cash Lister server for the product reservation sync ([section 18](#18-product-reservation-when-loading-listings)). If the sidebar shows "Server unreachable", the Tracker still checks and still uploads; only the reservation sync then reports an error.

### Frequently asked questions

- **"Does the Tracker page have to stay open?"** – Yes. The Tracker only works while its tab is open and Chrome is running. If you close the tab, it stops. The Dashboard, on the other hand, does **not** have to be open.
- **"Can I open the Tracker twice?"** – Not via the Dashboard and the sidebar: the click always jumps to the open Tracker tab. Don't open a second Tracker some other way either (e.g. by duplicating the tab). Both would use the same saved settings and results and overwrite each other.
- **"Where do I set the prices for the Tracker?"** – Not in the Tracker, but in the Settings, "Prices & Listing" tab, "Prices" card (note there: "applies when listing and in the Tracker").

### Problems and solutions

| Problem | Solution |
|---|---|
| A window says you need a membership for the Tracker; after "OK" the page is blank | Despite the wording, this isn't about booking anything extra (there are no subscription tiers). It means: not signed in, account disabled or subscription suspended. Check the Dashboard (sign-in, "Your subscription" card), sign in, then close the Tracker tab and reopen it via the sidebar. If that doesn't help: refresh the background service (restart Chrome completely, or in `chrome://extensions` click the round arrow "Reload" on Cash Lister, `account-and-installation.md`, section 17). If it stays that way: ask support. |
| The "Upload settings" window shows "End listing" and "5" at "Fixed quantity", although you set something else | When it opened, the page got no answer from the background service and therefore didn't show your saved upload settings. In this state, changes in the window are **not saved**, and the preview doesn't show what would really be uploaded. Refresh the background service (see the row above), reopen the Tracker and only start a run once the window shows your values. |
| "Tracker" in the sidebar is grayed out | Not signed in, account disabled or subscription suspended. The bottom of the sidebar says what's wrong ("Not signed in", "Account disabled", "Subscription suspended"). Sort it out on the Dashboard. |

---

## 4. The page from top to bottom

| Area | What you see there | More |
|---|---|---|
| Sidebar on the left | "Cash Lister", the modules (the "Tracker" entry is highlighted), at the bottom the server status, "Marketplace: amazon.com → ebay.com" and the version (e.g. "Version 46.11") | `dashboard.md` |
| Header | "Tracker" / "Sync prices & quantities with Amazon", on the right the "**Upload settings**" button | [Section 11](#11-the-upload-settings-window) |
| Run card, first row | "**Load listings from eBay**" button, "or", a file field, on the right the display "**Report:** …" with a trash can (hover hint: "Clear loaded rows") | [Section 5](#5-loading-listings-from-ebay-or-as-your-own-file) |
| Run card, second row | "**Run time:** 00:00", "**Processed:** 0" (hint: "Items processed in this run"), on the right "**Parallel tabs**", "**Start at item**", "**Pause**", "**Start run**" | [Sections 7](#7-a-run-start-pause-resume-cancel) and [8](#8-parallel-tabs-how-many-items-are-checked-at-the-same-time) |
| Run card, third row | checkbox "**Repeat continuously**", field "**Pause** … **minutes**" | [Section 15](#15-automation-repeat-continuously-247) |
| "**Filters**" card ("Which listings from the report get checked") | "Supplier", "eBay site" (display "Country: USA"), "Price ends in (cents, comma-separated)" | [Section 6](#6-the-filters-card) |
| "**Google Sheets**" card ("Duplicate check against your shop sheets") | three fields for Google Sheets | [Section 17](#17-the-google-sheets-card-duplicate-check) |
| "**Processed items**" card with the count in parentheses, on the right "newest first · click “Status” to sort" | the results table; when it's empty it says "No items processed yet." | [Section 9](#9-the-processed-items-table-and-the-status-texts) |
| Messages at the bottom right | small boxes with the time, dark blue = information, red = problem | [Section 20](#20-all-tracker-messages) |

There are also three overlays that only appear when needed:
- the "Upload settings" window ([section 11](#11-the-upload-settings-window)),
- the "⏳ Hold on!" window when Amazon blocks ([section 16](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)),
- "Reading report… (count)" over the whole page while a report is being read in ([section 5](#5-loading-listings-from-ebay-or-as-your-own-file)).

**Saving is automatic.** There's no save button for the main page:
- "Supplier" and "Repeat continuously" are saved immediately when you change them, "Pause … minutes" already while you type.
- "Parallel tabs", "Price ends in …" and "Start at item" are saved as soon as you leave the field (for "Parallel tabs" also immediately when you click the small arrows in the field).
- Exception: "None" at "Supplier" only applies while the page is open. The next time you open it, "Amazon" is selected again ([section 6](#6-the-filters-card)).
- The three Google Sheets fields are saved while you type.
- The upload settings are saved immediately in their window ([section 11](#11-the-upload-settings-window)).
- The results table and the position ("Start at item") are kept after closing.
- The loaded report is **not** kept. After closing or reloading the Tracker page, it says "Report: none loaded" again, and you have to load the listings again.

---

## 5. Loading listings: from eBay or as your own file

Before the Tracker can check anything, it needs the list of your active eBay listings. There are two ways to get it. Only then does "Start run" become clickable.

### 5.1 Automatically: "Load listings from eBay"

**What happens when you click:**

1. In the background a tab opens with the eBay reports page for downloads (address `ebay.com/sh/reports/downloads`). For US accounts it's always ebay.com – the country comes from your account.
2. The extension closes any eBay welcome window, selects listings as the report type – **all active** ones – and has eBay create a new report. Meanwhile the tab title shows "Bericht wird erstellt…" (German for "creating report…"), at the end "Bericht fertig" ("report ready").
3. It waits until eBay has finished the report – **up to 10 minutes**. With many listings this can take a while.
4. The report is passed straight to the Tracker. The file field then shows a name like "eBay_active_listings_2026-10-26.csv". It is **not** saved in your Downloads folder.
5. The helper tab closes again – even if something went wrong.
6. The Tracker reads the file in: "Reading report… (count)" appears over the whole page, and a spinner turns above the "Report:" display. Afterwards it says e.g. "Report: 1,234 rows loaded", and "Start run" and "Pause" become clickable.
7. At the same time, loading also does this: the Google Sheets sync ([section 17](#17-the-google-sheets-card-duplicate-check)), the product reservation sync ([section 18](#18-product-reservation-when-loading-listings)), and the comparison values for "only upload changes" are set ([section 12.2](#12-uploading-to-ebay)). Messages about this appear at the bottom right. The Dashboard also remembers the size and time of the report ([section 19](#19-the-tracker-on-the-dashboard)).

Important:
- You must be signed in to ebay.com in the same Chrome profile.
- Every click has eBay create a **new** report. Each time, a new entry appears in your eBay report list (Downloads) – that's normal.
- Don't click several times in a row. Wait for the messages.
- Don't click **while a run is going** (click "Pause" first). Reading in again replaces the list the run is working through and can end the run early – then a partial result gets uploaded.

### 5.2 By hand: choosing your own CSV file

Next to "or" there's a file field (it only accepts `.csv`). With it you can choose a report you downloaded from eBay yourself.

1. On ebay.com in Seller Hub, under Reports → Downloads, create and download a report of **all active listings** ([section 14.2](#14-the-ebay-report-pages-downloads-and-uploads)).
2. In the Tracker, click the file field and choose the file.
3. The Tracker reads it in immediately (as above from step 6).

The Tracker looks for these columns in the file (headings spelled exactly like this):
- "Item number" (eBay item number) – without it nothing can be changed
- "Custom label (SKU)" (SKU) – without it no listing is taken over
- "Start price" (current price) – for the "only upload changes" comparison and the "Price ends in …" filter
- "Listing site" (marketplace) – to check that the listing belongs to your account's country
- a column with "Quantity" in its name (quantity) – for the "only upload changes" comparison

The Tracker detects by itself whether the columns are separated by commas or semicolons.

**Not confirmed:** what exactly the matching report is called in the eBay interface and whether eBay names the column headings exactly like this in every account. The safest way is "Load listings from eBay" – that gets you the right report automatically.

### 5.3 Which listings are taken over

While reading in, the Tracker filters. Only listings that meet **all** of these conditions are taken over:

1. **Supplier matches:** with "Supplier" = "Amazon", the SKU must look like a Cash Lister SKU (it ends in "=="). Listings with a different or empty SKU drop out – they're neither checked nor changed.
2. **Marketplace matches:** the "Listing site" column must belong to your account's country – for US accounts the USA (listings on eBay Motors count too). If not a single listing belongs to it, you get: "No listing in the report belongs to USA – the “Listing site” column contains: … Nothing will be checked."
3. **Price ending matches:** only if something is entered at "Price ends in …" ([section 6.3](#6-the-filters-card)).

If you change "Supplier" or "Price ends in …", the Tracker immediately reads the last loaded file in again – with the new filters. The sheet sync and the reservation sync run again too (you see their messages again). So only change the filters when **no run** is going.

### 5.4 The "Report" display and the trash can

- It shows how many listings are left after the filters: "Report: 1,234 rows loaded" or "Report: none loaded".
- The trash can next to it (hint: "Clear loaded rows") empties the loaded list and sets "Start at item" to 0. There's **no confirmation**. The results table is kept. Don't use it during a run.
- If "Start run" was clickable before clearing, the button stays clickable. If you click it, you get "No rows to process – load an active listings report first." Exception: if the table still has rows with "ERROR_503", the click only rechecks those rows and then uploads ([section 7.5](#7-a-run-start-pause-resume-cancel)).
- The loaded report is **not** saved. After closing or reloading the Tracker page it says "none loaded" again.

### Frequently asked questions

- **"How long does 'Load listings from eBay' take?"** – That depends on how fast eBay creates the report. The Tracker waits up to 10 minutes.
- **"Why does 'Report' show a smaller number than I have listings on eBay?"** – Because only listings that Cash Lister listed (SKU ends in "==") and that match the marketplace (and the price ending, if set) are taken over. Listings you created by hand are left out on purpose. The Dashboard, on the other hand, counts all rows of the report ([section 19](#19-the-tracker-on-the-dashboard)).
- **"Do I have to load again before every run?"** – For up-to-date numbers, yes: the Tracker compares with the quantities and prices from the report. An old report doesn't know about new sales. In continuous mode the Tracker gets a fresh report before every run by itself ([section 15](#15-automation-repeat-continuously-247)).

### Problems and solutions

All errors while loading appear as a red message that starts with "CSV download failed:". The reason follows after it:

| Reason after "CSV download failed:" | Cause and solution |
|---|---|
| "No eBay domain set (Settings → Prices & Listing → “Domain”)." | The extension has no country. In current versions your account sets the country when you're signed in (Settings → "Prices & Listing" tab → "Listing" card → "Country", formerly "Domain"; it shows "Set by your account"). Check that you're signed in on the Dashboard and that the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com". Reload the Dashboard or sign out and in again. If it stays: ask support. |
| "eBay redirected to another page (…) - you are probably not signed in there." | Sign in to ebay.com (in the same Chrome profile), then click again. |
| "eBay delivered an HTML page instead of the report (sign-in expired?)" | Your eBay sign-in has expired. Sign in to ebay.com again, click again. |
| "Timed out waiting for: new report row" | eBay didn't report the report as finished within 10 minutes. Try again later. Check on eBay under Reports → Downloads whether the report did finish after all – then you can download it and load it via the file field. |
| "Timed out waiting for: …" with "“Download” button in the banner", "“Source” selection", "“Source: Listings” option", "“Type” selection", "“All listings” option", "reports table" or "“Create report” button" | The extension didn't find a control on the eBay reports page. Often: not signed in, or eBay is showing a different page or a notice right now. Open `ebay.com/sh/reports/downloads` yourself and see what it shows. If it happens all the time, eBay has probably changed the page → inform support (with a screenshot). |
| "Fetching the report failed, status <number>", "The report from eBay came back empty" or "The report came back empty (no CSV in the eBay page’s answer)." | eBay didn't deliver the report. Try again; otherwise download the report by hand and load it via the file field. |
| "The eBay reports page isn’t responding (…).", "No answer from the eBay page within … s" or "The eBay page sent an empty answer" | The eBay page didn't respond. Try again. If it keeps happening: refresh the background service (restart Chrome completely). |
| "… (no response from the background)" or "The background replied, but without a result: …" | The extension's background service didn't respond. Restart Chrome completely, or click "Reload" on Cash Lister in `chrome://extensions`, then reopen the Tracker. |

| Problem | Cause and solution |
|---|---|
| After loading it says "Report: none loaded" | No listing got through the filters. Check: "Supplier" set to "Amazon"? Is something entered at "Price ends in …" (then clear it)? Did you choose the right file? Were the listings created with Cash Lister? If no listing belongs to the USA, a message names what the "Listing site" column contains instead ([section 5.3](#5-loading-listings-from-ebay-or-as-your-own-file)). **Not confirmed:** which values eBay enters in the "Listing site" column exactly. |
| "Start run" stays gray | No listings are loaded, or a run has just finished ([section 7.7](#7-a-run-start-pause-resume-cancel)). Click "Load listings from eBay" or choose a file. |

---

## 6. The "Filters" card

The "Filters" card is below the run card. Subtitle: "Which listings from the report get checked".

### 6.1 "Supplier"

| | |
|---|---|
| **What it does** | Sets which supplier the products come from. That's how the Tracker recognizes which listings belong to Cash Lister. |
| **Choices** | "None", "Amazon" |
| **Default** | "Amazon" |
| **Recommended** | Always "Amazon". |
| **Typical mistake** | "None" selected: then nothing is filtered when loading, but during the run **every** listing gets the status "Skipped" – nothing is checked and nothing is changed. |
| **Remembered** | "Amazon" yes. "None" only applies while the Tracker page is open: the next time you open it, "Amazon" is selected again. |

### 6.2 "eBay site"

In current versions there's no selection here, only the display "Country: USA" (hover hint: "The country comes from your account. Amazon checks, upload and links follow it.").

| | |
|---|---|
| **What depends on it** | Four things: (1) which listings are taken over from the report ("Listing site" column: USA, including eBay Motors), (2) **on which Amazon site** the checks happen: amazon.com, (3) **to which eBay site** the upload goes: ebay.com, (4) where the links in the results table lead: ebay.com and amazon.com. |
| **Who sets it** | Your account. Only support can change the country. |
| **If it changes** | A running run stops, and a report of the old country has to be loaded again ([section 28](#28-us-specifics-amazoncom--ebaycom)). |

**Older versions** (German interface): there "eBay site" was a selection of eBay countries (among them "USA") plus "None". If nothing had been chosen yet, the Tracker took the country from "Domain" in the Settings, otherwise "USA". The report came from the "Domain" country, but the upload went to the "eBay site" country – so both had to match. With "None" there was no filtering by marketplace; checks happened on amazon.com and uploads went to ebay.com. If you're still on such a version: update ([section 26](#26-new-in-version-460)).

### 6.3 "Price ends in (cents, comma-separated)"

| | |
|---|---|
| **What it does** | Only takes over listings whose current eBay price ("Start price" column in the report) ends in one of the cent endings entered. Separate several endings with commas, e.g. "99,95" (meaning: ending .99 or .95). The empty field shows "99,97,95,00,95,49" as an example. |
| **Default** | empty = no filter (all listings) |
| **When it applies** | As soon as you leave the field; the last loaded file is then read in again immediately. |
| **When useful** | If you only want to check part of your stock and your Cash Lister listings can be recognized by a special price ending. |
| **Typical mistake** | Something entered and forgotten → suddenly far fewer or no listings are loaded. If in doubt, leave it empty. |

**Endings with a zero at the end don't work.** The Tracker reads the price as a number, and a trailing zero drops off: 19.90 becomes 19.9, 20.00 becomes 20. Endings like "90", "50" or "00" (including the "00" from the example in the field) therefore find no listing. Endings like "99", "95" or "49" work. Purely mathematically, the input "9" matches the ending .90 and "5" matches .50 (because 19.90 becomes 19.9). For whole-dollar prices (.00) there's no matching input.
If the report writes the price with a comma instead of a dot (e.g. "19,99"), **no** ending matches and nothing at all is loaded.
**Not confirmed:** whether eBay writes prices in the report with a dot or a comma. So try the filter once and check whether "Report:" shows the number you expect.

---

## 7. A run: start, pause, resume, cancel

### 7.1 Starting a run

1. Load the listings ([section 5](#5-loading-listings-from-ebay-or-as-your-own-file)).
2. In the "Filters" card, check: "Supplier" = "Amazon", "eBay site" shows "Country: USA".
3. Set "Parallel tabs" (default 5).
4. Check "Start at item" – "0" for a complete run ([section 7.4](#7-a-run-start-pause-resume-cancel)).
5. "Upload settings" button: check whether "Set quantity to 0" or "End listing" is selected and whether "Fixed quantity" is right. **At the end of the run, uploading happens automatically.**
6. Click "Start run".

**Caution:** a new run **clears the "Processed items" table**. The table only stays in these cases:
- resuming after "Pause", after the "⏳ Hold on!" window or after the emergency stop (the run is in the middle of the list),
- "Start run" after a finished run when the table still has rows with "ERROR_503" – then only these rows are checked again ([section 7.5](#7-a-run-start-pause-resume-cancel)).

There's no way to save the results table as a file on the Tracker page any more (since version 45.5).

### 7.2 What happens with each item

1. The Tracker takes the next listing from the list.
2. It opens the Amazon product page (address like `amazon.com/dp/ASIN`) in a **background tab right next to the Tracker tab**. This work tab only loads the text of the page, without images and styling – that's why it looks "broken". That's intentional and saves time and memory.
3. The Tracker waits up to 45 seconds for the page to load, then up to 30 seconds for the data read from it.
4. It reads: available?, delivery time, shipped by Amazon/Prime, free shipping, price, brand, and whether the page really belongs to the ASIN.
5. After reading, the tab stays open for a short moment (fixed, under a second, not adjustable) and then closes. (If one does get stuck, the extension clears it away by itself after about 5 to 8 minutes.)
6. A row with the result appears at the top of the "Processed items" table (briefly highlighted in color).
7. The Tracker takes the next listing.

As many items as "Parallel tabs" says are checked in parallel ([section 8](#8-parallel-tabs-how-many-items-are-checked-at-the-same-time)).

When all listings are checked, the run is finished. Then the Tracker uploads the changes ([section 12](#12-uploading-to-ebay)) and – if "Repeat continuously" is on – schedules the next run ([section 15](#15-automation-repeat-continuously-247)).

### 7.3 The displays during the run

- **"Run time:"** counts the time of the run, e.g. "Run time: 12:34" (minutes:seconds; the minutes can go above 60, e.g. "Run time: 125:30").
- **"Processed:"** counts the items checked since the last click on "Start run".
- **"Start at item"** shows the current position in the list.
- **"Processed items (count)"** shows how many results are in the table.

With **every** start, "Run time" and "Processed" begin at 0 again – including when you resume with "Start run" after "Pause", and after an automatic block pause ([section 16.1](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)). That's normal; the results in the table are kept. How much has been done in total is shown by "Start at item" and the count at "Processed items".

**The run time doesn't stop at the end.** After a finished run and after the emergency stop, "Run time" keeps counting until you start the next run (or click "Pause"). You recognize that a run is finished by other signs ([section 7.7](#7-a-run-start-pause-resume-cancel)). With "Pause" and with "⏳ Hold on!" the run time stops.

### 7.4 "Start at item": where the run begins

| | |
|---|---|
| **Where** | Run card, second row, right next to "Pause" and "Start run" (highlighted in color). |
| **What it does** | The position in the loaded list from which the next run starts. Counting starts at 0: "0" = first listing, "500" = from the 501st listing. |
| **Default** | 0 |
| **Behavior** | The field counts along during the run and always shows where the Tracker is. The value is saved. A value you type in applies as soon as you leave the field (e.g. by clicking "Start run"). |
| **When useful** | If a run was interrupted partway and you want to continue at a certain point. |
| **Typical mistake 1** | After a pause or a cancel, there's a number from the middle of your stock here. If you load new listings and press "Start run", the Tracker **continues at this point** instead of from the start. |
| **Typical mistake 2** | Even after a **completely finished** run the number stays here (the number of listings checked last, e.g. "1000"). If you then load a new report with **more** listings (e.g. 1010), the next run starts at this point – only the last 10 listings get checked. Only if the new list is the same length or shorter does "Start run" start at 0 again by itself. |
| **Therefore** | **Before every complete run, enter "0" by hand** (and leave the field, e.g. by clicking "Start run"). In continuous mode you don't have to: there every automatic run starts at 0 by itself ([section 15](#15-automation-repeat-continuously-247)). |
| **Interaction** | The position refers to the filtered list. If you change filters, the listing at position 500 changes too. If the number entered is beyond the end of the newly loaded list, the Tracker sets it to 0 when starting – unless there are still rows with "ERROR_503" in the table (then see [section 7.5](#7-a-run-start-pause-resume-cancel)). |

### 7.5 Pausing and resuming

- **"Pause"** stops the run. Items currently being checked are still finished, then the Tracker stops. The run time stops. A scheduled run in continuous mode is canceled too.
- When pausing, **nothing is uploaded**.
- **"Start run"** continues at the current position ("Start at item") (hover hint: "After a pause, the run continues where it left off"). The table is kept. Items that couldn't be checked before because of an Amazon block (status with "ERROR_503") are checked again first. "Run time" and "Processed" start at 0 again.
- A change to "Parallel tabs" only takes effect with the next "Start run".
- If the resumed run goes to the end, uploading happens as normal – with all results in the table, including those from before the pause.
- **Special case after a finished run** (as soon as "Start run" is clickable again, [section 7.7](#7-a-run-start-pause-resume-cancel)): if the table still has rows with "ERROR_503", "Start run" does **not start a new run** but only checks these rows again. After that it uploads. If you want a completely new run instead: enter "0" at "Start at item" before clicking.
- This also applies right after opening the page: if saved results with "ERROR_503" are in the table, "Start run" is already clickable before you've loaded any listings, and then only checks these rows. Afterwards the **whole saved table** is uploaded (without a loaded report there are no comparison values, so all rows count as changed, [section 12.2](#12-uploading-to-ebay)). So it's better to load a fresh report with "Load listings from eBay" first.

### 7.6 Canceling

There's no separate stop button. Here's how you cancel a run:

1. Click "Pause" and wait until no more Amazon tabs open.
2. If you want to start from the beginning next time: enter "0" at "Start at item".

The results table can't be cleared by hand. It's cleared automatically with the next **new** run.

Closing the Tracker tab also ends the work. Results already checked and the position stay saved (saving happens every few seconds; the very last results can be missing). Nothing is uploaded then. How to continue afterwards is in [section 7.8](#7-a-run-start-pause-resume-cancel).

### 7.7 After the run: how you recognize the end

When a run is completely finished, you see:
- at the bottom right a message about the upload: "✅ Uploaded <count> changed rows to eBay.", "No price/quantity changes – upload skipped." or "Upload to eBay failed: …" ([section 12](#12-uploading-to-ebay)),
- with "Repeat continuously" on, also "Continuous mode on – next run at <time>." (e.g. "… next run at 6:30 PM."),
- "Processed" no longer rises, "Start at item" shows the number of loaded listings,
- "Start run" is **gray**, "Pause" is clickable,
- on the Dashboard, on the "Tracker" card: "done" or "next run <time>" ([section 19](#19-the-tracker-on-the-dashboard)).

"Start run" staying gray isn't an operating mistake on your part. Here's how to continue:

1. **Recommended:** click "Load listings from eBay" (or choose a file). Afterwards "Start run" is clickable again – and you have fresh numbers from eBay right away.
2. Enter "0" at "Start at item" ([section 7.4](#7-a-run-start-pause-resume-cancel)).
3. "Start run".

Alternatively, clicking "Pause" makes the "Start run" button clickable again. **But in continuous mode, don't click "Pause":** "Pause" cancels the next run that's already scheduled ([section 15.3](#15-automation-repeat-continuously-247)).

**Not confirmed:** whether "Start run" staying gray and "Run time" continuing to count after a finished run are intentional. It's only confirmed that it happens.

### 7.8 Resuming after a closed tab or a crash

If the Tracker tab was closed, Chrome was quit or the PC was restarted **while a run was going**, the Dashboard shows "interrupted" (e.g. "Interrupted at 370 of 1,000 – resume in the Tracker"). Results and position are saved, the loaded report isn't.

**To continue and keep the results so far:**

1. Open the Tracker (sidebar or the "Tracker" card on the Dashboard). The table shows the saved results, "Start at item" the saved position.
2. Click "Load listings from eBay" (or choose the same file as before) and wait until "Report:" shows the number.
3. Check "Start at item". The saved position should still be there.
4. **Click "Pause" once.** This is important: the run wasn't paused when the tab closed. Without this click the next start counts as a **new** run – it does continue at the saved position, **but it clears the results table first**, and the earlier results aren't uploaded.
5. "Start run". The Tracker first rechecks the rows with "ERROR_503" and then continues at the position. At the end, all results in the table count, including those from before the crash. As always, only what has changed compared with the freshly loaded report is uploaded ([section 12.2](#12-uploading-to-ebay)).

Notes:
- The items that were in progress when the tab closed (up to as many as "Parallel tabs" says) and the results of the last few seconds can be missing. They're checked again in the next complete run.
- If your list of listings has changed since then (new or ended listings), the position no longer matches exactly.

**Simpler, if you don't care about the old results:** "Load listings from eBay", enter "0" at "Start at item", "Start run" – a completely new run.

If the run was **paused** or stopped by the emergency stop when the tab closed (Dashboard: "paused" or "stopped"), you don't need step 4: load the report, check "Start at item", "Start run".

### Frequently asked questions

- **"How long does a run take?"** – It depends on the number of listings, "Parallel tabs", your computer and Amazon. **Not confirmed:** a reliable time per item.
- **"Can I keep working on the PC at the same time?"** – Yes. The Amazon tabs keep opening and closing in the Tracker's window, right next to the Tracker tab. If you happen to be dragging a tab with the mouse, Chrome briefly can't open new tabs – the item then gets a temporary error ("Tabs cannot be edited right now …") and is checked again next time. Tip: drag the Tracker tab into its own Chrome window; then the work tabs open there and not in the window you're working in.
- **"Does the Tracker keep running when the window is minimized?"** – **Not confirmed.** Safest: leave the window open and don't let the PC go to sleep.
- **"Why does the tab title say '⛔ Tracker stopped – …% without a result' or '⛔ Tracker stopped – 200 items in a row not buyable'?"** – The emergency stop was triggered ([section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)). The title stays until you reload the page. "⛔ Tracker stopped – Wrong country" means the emergency stop because of the delivery address or currency on amazon.com ([section 28](#28-us-specifics-amazoncom--ebaycom)).
- **"Can I look at a run before it uploads?"** – Yes: start the run, click "Pause" after a few dozen items, look at the table and the preview ("Upload settings"), then continue with "Start run". Uploading only happens at the end of the complete run.

### Problems and solutions

| Problem | Solution |
|---|---|
| Message "No rows to process – load an active listings report first." | Load listings first ([section 5](#5-loading-listings-from-ebay-or-as-your-own-file)). |
| The run starts in the middle of your stock or only checks a few listings at the end | "Start at item" wasn't at 0 (this can also happen after a finished run, [section 7.4](#7-a-run-start-pause-resume-cancel)). "Pause", enter "0", "Start run". Caution: a run that ended too early still uploads what it checked. |
| "Start run" is gray after a finished run | Normal, see [section 7.7](#7-a-run-start-pause-resume-cancel): click "Load listings from eBay", then the button is clickable again. |
| "Start run" only checks a few rows and then stops | The table still had rows with "ERROR_503"; "Start run" only rechecked those ([section 7.5](#7-a-run-start-pause-resume-cancel)). For a whole run: "Load listings from eBay", "Start at item" to "0", "Start run". |
| After a crash the table is empty when you start again | The run wasn't paused before closing. Next time, follow the steps in [section 7.8](#7-a-run-start-pause-resume-cancel) (click "Pause" once before "Start run"). |
| The run doesn't stop immediately after "Pause" | Normal: items in progress are still checked to the end (at most about 75 seconds per item: up to 45 seconds loading plus up to 30 seconds reading). |
| "Run time" keeps counting although the run is finished | Known behavior, not an error in the run ([section 7.3](#7-a-run-start-pause-resume-cancel)). |
| Many Amazon tabs open and close | Normal. One tab is open per item checked in parallel. Fewer at "Parallel tabs" = fewer tabs. |
| The Amazon tabs look broken (no images, no styling) | Normal – they only load the text of the page. |
| The computer gets slow | Reduce "Parallel tabs". During a run, the table only shows the newest 300 rows anyway. |

---

## 8. "Parallel tabs": how many items are checked at the same time

| | |
|---|---|
| **Where** | Run card, second row, "Parallel tabs" (formerly "Threads") |
| **What it does** | This many items are checked by the Tracker at the same time – each in its own Amazon tab. With 5, up to 5 Amazon tabs are open at once. |
| **Allowed** | 1 to 10 |
| **Default** | 5 |
| **More** | faster, but more load on your computer and more requests to Amazon – Amazon then responds more readily with block pages or security checks. |
| **Fewer** | slower, but gentler. |
| **When it takes effect** | with the next "Start run" (also after "Pause"). |
| **Remembered** | Yes. The next time you open the Tracker, the value is in the field again (at most 10). |
| **Interaction** | The same value also determines how many check tabs the Product Grabber opens at the same time with "Sold by Amazon only" (see `finding-products-and-database.md` and `settings.md`). There a change takes effect immediately. |

**Tip (not a fixed rule):** if you often get the "⏳ Hold on!" window or many statuses with "ERROR_503", set fewer, e.g. 2 or 3. **Not confirmed:** a "best" value – it depends on your computer, your internet connection and Amazon.

Only enter numbers from 1 to 10.

---

## 9. The "Processed items" table and the status texts

### 9.1 The columns

The newest results are at the top. Next to the heading, the number of results is shown in parentheses.

| Column | Content |
|---|---|
| "Action" | Always "Revise" in the table. What really happens when uploading (revise, quantity 0, end, leave out) is shown in the preview in the "Upload settings" window ([section 11.5](#11-the-upload-settings-window)). |
| "Item number" | your eBay item number. A click opens your active listings on ebay.com, searched for this number. |
| "SKU" | the listing's SKU (Cash Lister's identifier, ends in "=="). A click opens the Amazon product page on amazon.com. |
| "Price" | **the Amazon price**, not your eBay price! The Tracker only calculates the eBay price when uploading ([section 10](#10-prices-and-quantities-how-the-tracker-calculates)). |
| "Quantity" | "1" on success (the Tracker doesn't read a stock count). The actual eBay quantity comes from "Fixed quantity". |
| "Brand" | the brand read on Amazon |
| "Status ⬍" | the result of the check (see 9.2). A click on the heading sorts ([section 9.3](#9-the-processed-items-table-and-the-status-texts)). |

During a run, the table only shows the **newest 300 rows** so the page stays smooth. All results are still kept and all of them are uploaded. After sorting or reopening you see all rows again.

When the Tracker loads saved results on opening, each item number appears only once in the table (for duplicates, the newest is kept).

### 9.2 The status texts and what happens when uploading

Every status belongs to one of three groups. The group decides what the Tracker does on eBay.

**Group 1 – success**

| Status | Meaning | When uploading |
|---|---|---|
| "Success" | Product available on Amazon, price read | The price is recalculated, the quantity is set to "Fixed quantity" (Revise) |

**Group 2 – temporary (fetch problem, no verdict on the product)**

Here the Tracker couldn't read the Amazon page cleanly. So it doesn't know whether the product is available. That's why it **changes nothing** on eBay for this listing – it's left out when uploading and checked again in the next run.

| Status (examples) | Meaning |
|---|---|
| "Error: ERROR_503: IP blocked by Amazon" | Instead of the product page, Amazon showed a block or error page (e.g. error 503, or a page without a product but with Amazon's note about automated access). The Tracker also treats it this way when Amazon shows a note that no price is available instead of a price. |
| "Error: ERROR_503: Timed out fetching the product data (supplier amazon, ASIN …)" | The page didn't deliver data in time. |
| "Error: ERROR_503: Tab failed to load: net::ERR_…" | The tab couldn't load the page – internet briefly down, router reconnecting or similar. |
| "Error: Timeout: page in the tab did not finish loading" | The page took longer than 45 seconds to load. |
| "Error: Timeout: no response from the page in the tab." | The page delivered no data within 30 seconds, e.g. because Amazon shows a security check (captcha). |
| "Error: Network error while fetching the Amazon data" | Network problem. Practically never happens in today's process. |
| "Error: Tabs cannot be edited right now (user may be dragging a tab)." | You were dragging a tab; Chrome couldn't open a new one. |
| "The message port closed before a response was received.", "Could not establish connection. Receiving end does not exist.", "Unknown error" and similar | The connection to the extension's background service dropped briefly. If this happens on very many rows: refresh the background service (restart Chrome completely). |
| "Skipped" | Skipped because the listing doesn't match the selected supplier (practically only when "Supplier" is set to "None"). Not uploaded. |
| status with "ERROR_LAND" | amazon.com in the Tracker profile shows no US delivery address or no dollar prices. Triggers the emergency stop immediately ([section 28](#28-us-specifics-amazoncom--ebaycom)). |

Only statuses with "**ERROR_503**" count for the "⏳ Hold on!" block pause and are rechecked first when resuming ([sections 7.5](#7-a-run-start-pause-resume-cancel) and [16.1](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)). The other temporary errors are checked again in the next complete run.

**"ERROR_503: Timed out fetching the product data …" or "Timeout: no response from the page in the tab."?** Both arise in the same situation: the Amazon page has loaded but delivers no data within 30 seconds. The Tracker waits for two things at once, and both give up after 30 seconds. Which of the two texts appears only depends on which wait runs out first – you have no influence on that. For you both mean the same: the listing stays unchanged and is checked again next time. The only difference: only the text with "ERROR_503" counts for the block pause and is repeated first when resuming.

**Group 3 – final (the product can't be bought)**

The Tracker read the page and found that the product no longer fits your rules. When uploading, the listing is – depending on the "Sold-out / failed items" setting ([section 11.3](#11-the-upload-settings-window)) – set to **quantity 0** or **ended**.

| Status | Meaning |
|---|---|
| "Error: Item not available on Amazon" | Amazon doesn't show the product as available. This also includes: no readable price, Amazon page "not found" (the product no longer exists), and a **delivery time that's too long** (later than "Max. extended delivery time", see below). |
| "Error: Delivery time on Amazon extended" | Delivery time too long. Practically never appears: when the delivery time is too long, the Tracker already reports "Item not available on Amazon". |
| "Error: Item not Prime-eligible on Amazon" | According to the check, the product isn't shipped by Amazon or isn't recognized as Prime. |
| "Error: Item without free shipping on Amazon" | The Buy Box doesn't show free shipping. |
| "Error: ASIN mismatch: expected …, got …" | At that address Amazon shows a **different** product (different ASIN), e.g. because Amazon merged or redirected products. |
| any other text not listed here | **Caution:** the Tracker treats unknown error texts as final too. Check the preview ([section 11.5](#11-the-upload-settings-window)) and report unknown texts to support. |

Results saved by an older version can still show older texts: English ones from version 45.x (e.g. "Error: Item is not available on Amazon" or "Error: ERROR_503: IP is blocked on Amazon") or German ones from the time your interface was still German (e.g. "Error: Artikel bei Amazon nicht verfügbar"). They're classified exactly like the current texts. They disappear with the next new run.

**Delivery time limit:** how many days of delivery time are still OK is set in the Settings, "Product filters" tab, "Amazon filters" card, in the field "**Max. extended delivery time**" (in days, default 20). The Tracker **always** uses this number – even if the switch next to it is off (the switch only affects the Grabber). If the switch is off, the number field is grayed out; to change the number, briefly turn the switch on, change the number, then set the switch back the way you want it. A value that's too small makes many of your listings end up as "not available". Details in `settings.md`.

Only roughly confirmed: the Tracker recognizes "available" by the availability text on the product page. It compares it with a list of known "in stock" texts. On amazon.com, an availability text the Tracker doesn't know counts as in stock in current versions, as long as it doesn't clearly say the item is unavailable. "Free shipping" is recognized by certain words in the Buy Box. Cash Lister assumes you shop with Prime on amazon.com, so a Prime offer counts as free shipping ([section 28](#28-us-specifics-amazoncom--ebaycom)).
**Not confirmed:** whether this recognition is right on every Amazon page and with every page layout, the exact criteria for "shipped by Amazon/Prime", and which Amazon availability texts the Tracker doesn't recognize correctly. If a product is clearly available on Amazon but the Tracker reports "not available": send the link and the status to support.

**Security check (captcha) on Amazon:** if Amazon shows a security check, the Tracker usually can't read the page. The item then usually runs into a timeout and counts as a temporary error (group 2). If security checks happen often, set fewer "Parallel tabs" and take longer pauses.

### 9.3 Sorting

- Click the column heading "Status ⬍": a spinner turns briefly next to it, then the **whole** table is sorted by status.
- Another click reverses the order.
- That way you quickly see which statuses dominate (e.g. after an emergency stop).
- During a run, new results are still added at the top.

### Frequently asked questions

- **"Why does 'Price' show a much lower price than on eBay?"** – That's the Amazon price. Your eBay price is only calculated when uploading. Look at the preview in the "Upload settings" window.
- **"What does 'Failed / sold out in total' count?"** – This number in the "Upload settings" window counts all rows with "Error" in the status or with quantity 0 – so temporary **and** final ones. Of those, only the final ones are uploaded (as quantity 0 or end).
- **"Are 'ERROR_503' items ended?"** – No. Temporary errors don't change anything on eBay.
- **"How do I recheck only the failed items?"** – There's no separate button for that any more (since version 45.5). The Tracker rechecks rows with "ERROR_503" first by itself when resuming and after the block pause. All others are checked in the next complete run.

### Problems and solutions

| Problem | Solution |
|---|---|
| Almost all rows "IP blocked by Amazon" or "Timeout" | Amazon is throttling you. "Pause", fewer "Parallel tabs", try again later. See [section 16](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop). |
| Many "not available", although the products are available on Amazon | 1. Check amazon.com in the Tracker profile: US delivery address and dollar prices ([section 28](#28-us-specifics-amazoncom--ebaycom)). 2. Check "Max. extended delivery time" in the Settings (value too small). 3. Open an affected link yourself (click the SKU). 4. If it's still unclear: send examples (link + status) to support. Until then **pause** the run so nothing is uploaded, or choose "Set quantity to 0" in the upload settings so nothing is ended for good. |
| All rows "Skipped" | "Supplier" is set to "None". Set it to "Amazon", load the report again, "Start at item" 0, "Start run". |
| One item shows "IP blocked by Amazon" in every run, although others work | Possibly Amazon shows a note on this page that no price is available instead of a price – the Tracker treats that like a block and leaves the listing unchanged. Open the page yourself and check; if needed, adjust or end the listing by hand on eBay. |
| "ASIN mismatch" | Amazon redirects the ASIN to a different product. Open the link and check whether it's still the same product. The Tracker treats this as final. |
| Status "Success", but "Price" shows a negative number (e.g. "-99999") | Amazon didn't show a normal price in the Buy Box (e.g. only a button to all buying options). The Tracker doesn't upload such rows because of the price protection ([section 10.5](#10-prices-and-quantities-how-the-tracker-calculates)) – the listing stays unchanged on eBay. If needed, check it yourself and adjust it by hand. |

---

## 10. Prices and quantities: how the Tracker calculates

### 10.1 Where the prices come from

The Tracker has **no price settings of its own**. It takes the prices from the **Settings, "Prices & Listing" tab, "Prices" card** (note there: "applies when listing and in the Tracker") – the same ones that are used for listing:
- "% markup"
- "Fixed markup ($)"
- "Variable prices (by price range)" with rules ("Rule" button; per rule "from $ … to $ … → … % + $ …")
- "Price ending" with its switch

On US accounts, the "New: Other" switches and the "New: Other" checkbox in the price rules are hidden – on ebay.com everything is listed as "New". They only ever concerned listing anyway, not the Tracker.

If you change a price there, an open Tracker uses the new setting immediately for the next calculation. All fields in detail: `settings.md`.

### 10.2 The calculation

Only for rows with the status "Success":

1. **Markup:** sale price = Amazon price + (Amazon price × "% markup" ÷ 100) + "Fixed markup ($)"
   - If "Variable prices (by price range)" is on and the Amazon price falls within a rule ("from" to "to", limits included), that rule's percentage and fixed amount apply (the first matching rule counts). If no rule matches, the normal values above apply.
2. **Ending:** if the "Price ending" switch is on, the price is **rounded up** to the next whole dollar and then reduced just enough to get the ending you want. With price ending 0, the rounded-up whole dollar amount stays. If the switch is off, the price from step 1 stays (rounded to the cent).

All amounts are US dollars; nothing is converted.

**Example:** Amazon price $18.40, "% markup" 30, "Fixed markup ($)" 2, "Price ending" 0.99 (on):
- 18.40 + 5.52 + 2.00 = 25.92
- round up → 26.00 → ending 0.99 → **$25.99**

With price ending 0.49 that becomes **$25.49** – so slightly *below* the calculated price. How far below it can go depends on the ending: with 0.99 at most 1 cent, with 0.49 up to $0.51, with very small endings almost $1. Upwards it can be up to almost $1.

**Careful with the "Price ending" field (Settings):**
- Enter the ending as a dollar amount below 1, e.g. "0.99" – **not** "99". The field accepts larger numbers while you type. But then the Tracker calculates wrongly upwards: with "99" the price ends up about $98 above the rounded-up amount.
- If the field is empty and the switch next to it is on, the Tracker can't calculate a valid eBay price. The preview then shows "NaN" at "Price", and – as long as "Update price" is on – all successfully checked listings are left out when uploading (neither price nor quantity is changed). There's no separate message for this. Solution: enter an ending or turn the switch off (see `settings.md`).

### 10.3 One price table for every condition

Since version 46.0 there's only **one** price table. The former second price table with separate prices for "New: Other" no longer exists. On ebay.com Cash Lister lists everything as "New" anyway, so the one table applies to all your listings.

### 10.4 Quantity

The Tracker doesn't read a stock count on Amazon. For available products it sets the quantity from "Fixed quantity" ("Upload settings" window, default 1). If someone bought on eBay and the quantity went down, the next run fills it back up to this value – provided the loaded report is up to date.

### 10.5 Price protection

Rows that would end up with a price of $0 or less (or with no number at all, see "Price ending" above) are **never** uploaded by the Tracker. They're simply missing from the upload file; the listing stays unchanged on eBay.

This protection only checks the price that's sent along. If "Update price" is off, no price is sent – then such a row still goes out with the quantity.

### Frequently asked questions

- **"Can I use a different markup in the Tracker than when listing?"** – No. The Tracker always uses the prices from the Settings. The "Upload settings" window has no price fields of its own.
- **"Does the Tracker change the price if I change the markups in the Settings?"** – Yes, at the next upload all successfully checked listings get the price according to the new calculation. The price is only calculated when uploading – so rows that are already in the table get the new values too.

### Problems and solutions

| Problem | Solution |
|---|---|
| In the preview the prices are almost exactly the Amazon price (no markup) | The price settings may never have been saved. On a fresh installation the "Prices" card does show a value at "% markup" (e.g. "120"), but the price table is only saved for the Tracker once you change something in the "Prices" card (or restore settings from a file or from the server). Until then the Tracker calculates **without a markup** (only the Amazon price plus the price ending). Here's how: Settings → "Prices & Listing" tab → "Prices" card → type the value at "% markup" again (e.g. delete it and enter it again). Then look at the preview in the Tracker ("Upload settings" button). Only let a complete run happen once the prices are right. |
| Prices are slightly below the calculated value | Effect of the "Price ending" (see the example above). |
| The preview shows "NaN" at "Price" | The "Price ending" field in the Settings is empty, but its switch is on. Enter an ending (e.g. "0.99") or turn the switch off ([section 10.2](#10-prices-and-quantities-how-the-tracker-calculates)). Until then, successfully checked listings aren't updated. |
| Prices are far too high (about $98 too much) | "Price ending" probably says "99" instead of "0.99". Correct it and check the preview before a run finishes. |
| A price rule doesn't apply | Is the Amazon price really between "from" and "to" of the rule? Is "Variable prices (by price range)" switched on? Is there really a number at "to"? More in `settings.md`. |

---

## 11. The "Upload settings" window

**Open:** with the "**Upload settings**" button at the top right. **Close:** with "×" at the top right (hint "Close") or with "Save settings".

**Saving happens immediately** with every change. "Save settings" only closes the window.

The settings here apply to the **automatic upload** at the end of every complete run. The window no longer has a button for uploading or exporting (since version 45.5).

### 11.1 "Update quantity"

| | |
|---|---|
| **What it does** | On: the quantity is uploaded too. Off: the quantity column stays empty in the upload file – the idea is that eBay then doesn't change the quantity. **Not confirmed:** how exactly eBay treats an empty field. |
| **Default** | on |
| **Interaction** | If it's off, "Set quantity to 0" doesn't work either (the quantity isn't transferred). "End listing" still works. |

### 11.2 "Update price"

| | |
|---|---|
| **What it does** | On: the newly calculated price is uploaded. Off: the price column stays empty in the upload file – the idea is that eBay then doesn't change the price (**not confirmed**, as above). |
| **Default** | on |

**Important:** both checkboxes off is **not a test mode**. If "End listing" is selected, the Tracker still ends listings that can't be bought. And the other rows are then sent to eBay as empty revise rows. **Not confirmed:** how eBay treats empty revise rows. If you only want to look, stop the run before the end with "Pause" ([section 12.1](#12-uploading-to-ebay)).

### 11.3 "Sold-out / failed items"

What happens to listings whose Amazon product **finally** can't be bought (group 3 in [section 9.2](#9-the-processed-items-table-and-the-status-texts)). Temporary errors are **never** affected.

| Choice | Effect on eBay |
|---|---|
| "Set quantity to 0" | The listing gets quantity 0 (the price isn't changed). |
| "End listing" | The listing is ended (reason "NotAvailable"). |

- **Default:** "Set quantity to 0" (unless something else is saved, e.g. through "Import settings" or the server backup).
- Below it: **"Failed / sold out in total: count"** – counts all rows with "Error" in the status or with quantity 0 (this also includes temporary errors that aren't uploaded at all).

**Which is better?** That's your decision. All that's confirmed: with "End listing" the listing is gone, and the Tracker can't fill it up again later. With "Set quantity to 0" there's the possibility that the Tracker raises the quantity again when the product is available again.
**Not confirmed (eBay rules, please check on eBay):** what eBay does with a listing at quantity 0 – according to general knowledge, whether it stays active but hidden or gets ended depends on your eBay setting for out-of-stock items – and whether such listings still show up in the eBay report of all active listings, so the Tracker can fill them up again.

### 11.4 "Quantity" → "Fixed quantity"

| | |
|---|---|
| **What it does** | Every successfully checked listing gets this quantity on eBay. |
| **Default** | 1 (unless something else is saved) |
| **Sensible values** | A whole number from 1. An empty input and also "0" are saved as 1. |
| **Note** | There's no option to "use the actual quantity" – the Tracker doesn't read a stock count on Amazon. |

**Not confirmed (eBay rules):** whether and how higher quantities count against your selling limit on eBay ([section 12.5](#12-uploading-to-ebay)).

### 11.5 "Preview (first 3 items)"

Shows, for the **first three rows** of the results list (the ones checked first – the main table shows the newest at the top), what would be uploaded. Columns: "Action", "Item number", "SKU", "Price", "Quantity", "Status".

| "Action" in the preview | Meaning |
|---|---|
| "Revise" with price and quantity | The listing gets revised |
| "Revise" with quantity 0 and an empty price | finally not buyable, setting "Set quantity to 0" |
| "End" | finally not buyable, setting "End listing" |
| "Skip (fetch error)" | temporary error or "Skipped" – not uploaded |

"Price" shows the **calculated eBay price** here. If "Update price" or "Update quantity" is off, the respective column stays empty. Without results it says "No processed items yet."

The preview is recalculated when the window opens and with every change in the window. It shows all three rows, even if nothing has changed for them. Whether a row is really included when uploading also depends on "only changes" ([section 12.2](#12-uploading-to-ebay)).

Tip: because the preview shows the **first** results, you can look at it shortly after starting a run.

### Frequently asked questions

- **"Do I have to click 'Save settings'?"** – No, everything is already saved when you change it.
- **"Where is 'Update Listings To Ebay' or 'Export CSV'?"** – Neither button exists any more. Uploading happens automatically at the end of every complete run ([section 12](#12-uploading-to-ebay)).
- **"Why does the preview only show three rows?"** – It's just a sample. You see all rows in the "Processed items" table; what eBay did with each row is in the results file on eBay ([section 14.4](#14-the-ebay-report-pages-downloads-and-uploads)).

### Problems and solutions

| Problem | Solution |
|---|---|
| The window shows "End listing" and "5", although you set something else; changes aren't kept | The page didn't load your saved settings when it opened (no answer from the background service). Refresh the background service, reopen the Tracker ([section 3](#3-opening-the-tracker-and-prerequisites), problems). |
| The preview shows "No processed items yet." | The results table is empty. Start a run first. |
| The preview shows nothing or "NaN" at "Quantity" | "Fixed quantity" doesn't contain a valid number, or "Update quantity" is off. Enter a whole number from 1, or check the box. |

---

## 12. Uploading to eBay

### 12.1 When uploading happens

- **Automatically**, as soon as a run is **completely** finished – i.e. has gone through to the last listing. This also applies to the special case where "Start run" only rechecks the "ERROR_503" rows ([section 7.5](#7-a-run-start-pause-resume-cancel)).
- **Not** while the run is stopped (by "Pause" or the emergency stop), and not if the tab is closed before the end.
- After the "⏳ Hold on!" block pause, the run continues by itself and uploads as normal at the end.
- If you resume a paused run with "Start run" and it then goes to the end, uploading happens – with all results in the table.

Since version 46.0 there's no switch to turn uploading off, and since version 45.5 no button to upload by hand. If you don't want to upload, stop the run before the end with "Pause".

### 12.2 "Only changes"

The Tracker only sends rows that really change:
- "Revise" rows only if price or quantity are **different** from the last loaded eBay report or from the last upload attempt since then.
- End rows always.
- Rows without a comparison value always.

If nothing changes: message "No price/quantity changes – upload skipped."

If no report has been loaded since the Tracker page was opened, there are no comparison values – then all rows count as changed.

**Important:** the Tracker already remembers the comparison values while it puts the upload file together – even if the upload fails afterwards. If you check again **without** loading a fresh report first, the Tracker thinks these changes were already sent and leaves them out. So always click "Load listings from eBay" before a new run – that resets the comparison values to the real state on eBay.

### 12.3 What happens when uploading

1. The Tracker builds the file "update_<date>.csv" (it's not saved in your Downloads folder).
2. An eBay tab opens **in the foreground** with the eBay reports page for uploads (address `ebay.com/sh/reports/uploads`). The eBay site follows your account's country – for US accounts ebay.com. The page must load within 60 seconds.
3. There the extension clicks "Upload template", waits for "Choose file" and puts the file in. (These are the English labels on ebay.com; the extension also recognizes the German and Italian ones.)
4. The tab title shows the progress. These titles are always in German: "🔍 Suche Knopf „Vorlage hochladen“" (looking for the "Upload template" button), "🔍 Warte auf das Dateifeld" (waiting for the file field), "⚙️ Bereite CSV vor…" (preparing the CSV), "📤 Setze CSV ein…" (inserting the CSV), "📤 Lade Datei hoch…" (uploading the file), "🔍 Warte auf neue Zeile" (waiting for the new row), then "Warte auf Ergebnisse" (waiting for results) with a changing symbol in front (🔄, ⏳, ⌛). ("⏳ Hochladen startet" – upload starting – and "📂 Öffne Dialog…" – opening the dialog – only show for a moment.)
5. The extension waits until eBay shows the file in the list (up to about 6 minutes) and until eBay is done and offers "Download results" (up to about 18 minutes).
6. Done: title "✅ Hochladen fertig!" (upload done).
   - If that came within about 90 seconds, the tab closes by itself shortly afterwards, and the Tracker shows "✅ Uploaded <count> changed rows to eBay."
   - If it takes longer, the Tracker has already reported "Upload to eBay failed: unknown" before, although the upload continues ([section 12.4](#12-uploading-to-ebay)).
7. Error: title "❌ Hochladen fehlgeschlagen" (upload failed). The tab **stays open** so you can see what eBay shows (the extension only clears it away by itself about 25 to 28 minutes after it opened). If the error happens in the first 90 seconds, the Tracker shows "Upload to eBay failed: …" with the reason; for later errors the Tracker has already reported "… unknown".
   - Special case: if eBay still doesn't offer "Download results" after about 18 minutes, the title only shows "❌ Hochladen fehlgeschlagen" very briefly and then jumps back to "Warte auf Ergebnisse". So if "Warte auf Ergebnisse" has been showing for longer than about 18 minutes, the extension isn't really waiting any more – check the eBay upload page yourself ([section 14.4](#14-the-ebay-report-pages-downloads-and-uploads)).

**Important:** "✅ Uploaded … changed rows to eBay." means: the file arrived at eBay and was processed. Whether eBay accepted **every single row** is **not** checked by the Tracker. You only see that in eBay's results file ([section 14.4](#14-the-ebay-report-pages-downloads-and-uploads)).

### 12.4 "Upload to eBay failed: unknown" – often not a real error

The Tracker only waits **90 seconds** for the confirmation from the eBay tab. But the eBay tab only reports back once eBay has completely processed the file ("Download results" is there). If eBay takes longer, the Tracker reports "Upload to eBay failed: unknown" – but the eBay tab keeps working, and the upload usually goes through anyway. You can tell because the eBay tab later shows "✅ Hochladen fertig!". It then stays open and is closed automatically by the extension about 25 to 28 minutes after it opened (you can also close it yourself). In this case the Dashboard shows "not uploaded", because the confirmation is missing.

How to check:
1. Look at the eBay tab: does the title say "Warte auf Ergebnisse" (with 🔄, ⏳ or ⌛ in front) or "✅ Hochladen fertig!"? Then wait, or it worked. If it says "❌ Hochladen fehlgeschlagen", look in the tab at what eBay shows.
2. Or open `ebay.com/sh/reports/uploads` yourself: is there a new row with a file "update_<date>.csv"? Then the file arrived.
3. Only if nothing arrived there: see [section 12.6](#12-uploading-to-ebay).

### 12.5 eBay rejects rows (e.g. selling limit reached)

**Not confirmed (eBay rules, please check on eBay):** according to general knowledge, eBay limits for many accounts how many items or what total value you may list (selling limits), and when the limit is reached it rejects changes that would mean more quantity or value. The exact rules and your current limits are on eBay.

What's confirmed is what the Tracker does:
- The Tracker does **not** detect a selling limit and shows **no** message about it. The file counts as uploaded.
- Which rows eBay rejected and why is in eBay's results file ("Download results" on the upload page, [section 14.4](#14-the-ebay-report-pages-downloads-and-uploads)).
- **Not confirmed:** the exact wording with which eBay reports a reached selling limit in the results file.
- Possible way out (your decision): set "Fixed quantity" lower so less quantity counts against the limit, or ask eBay for a limit increase.

### 12.6 When uploading failed

You can't repeat the last upload by hand on the Tracker page. But the changes aren't lost:

- **In continuous mode:** the next run gets a fresh report, recalculates all changes and uploads them. You don't have to do anything. Exception: if getting the report fails before this run ("Continuous mode: report not available – running with the last data."), the Tracker thinks the failed changes were already sent and leaves them out ([section 12.2](#12-uploading-to-ebay)). They only come along again once a fresh report has been loaded.
- **By hand:** first check on `ebay.com/sh/reports/uploads` whether the file did arrive after all ([section 12.4](#12-uploading-to-ebay)). If not: "Load listings from eBay" (important, see 12.2), enter "0" at "Start at item", "Start run". At the end of this new run, uploading happens again.

### Frequently asked questions

- **"Are listings ended that couldn't be checked right now?"** – No. Only final results (group 3) lead to quantity 0 or ending.
- **"Can I upload without doing a run?"** – No. Uploading only happens at the end of a complete run.
- **"Can I turn off automatic uploading?"** – No, not any more. Stop the run before the end with "Pause" if you don't want to upload (yet).
- **"Why does an eBay tab suddenly open?"** – That's the upload after a finished run. Don't close it while the tab title shows it's still working ("… Warte auf Ergebnisse" etc.). If it says "✅ Hochladen fertig!", it's done: it then closes itself, or you close it.

### Problems and solutions

| Problem | Solution |
|---|---|
| "Upload to eBay failed: unknown" | See [section 12.4](#12-uploading-to-ebay) – usually it went through anyway. |
| "Upload to eBay failed: Timed out waiting for: “Upload template” button" | The extension didn't find the "Upload template" button on the eBay upload page. Are you signed in to ebay.com? Look at the open tab. The extension only recognizes the button by its English, German or Italian label. **Not confirmed:** whether uploading works if your ebay.com is shown in a different language → ask support. |
| "Upload to eBay failed: Timed out waiting for: hidden file field" or "… “Choose file” button" | eBay's upload window didn't open as expected (the extension also only recognizes "Choose file" in English, German and Italian). Look at the tab, send a screenshot to support. |
| "Upload to eBay failed: Error: Timeout: page in the tab did not finish loading" | The eBay upload page wasn't recognized as fully loaded within 60 seconds. Look at the open eBay tab, check your internet and your eBay sign-in. Uploading happens again with the next run ([section 12.6](#12-uploading-to-ebay)). |
| "Upload to eBay failed: …" (other text) | The eBay page looked different than expected, or the tab couldn't be opened. Look at the tab, send a screenshot to support. |
| The eBay tab stays open with "❌ Hochladen fehlgeschlagen" | Look in the tab at what eBay shows. Then [section 12.6](#12-uploading-to-ebay). |
| The eBay tab stays open with "✅ Hochladen fertig!" | The upload worked; only the confirmation reached the Tracker too late ([section 12.4](#12-uploading-to-ebay)). You can close the tab. |
| "No price/quantity changes – upload skipped.", although you expect changes | Either nothing really changes, or the report isn't up to date. Look at the preview. Were the prices in the Settings never saved? ([section 10](#10-prices-and-quantities-how-the-tracker-calculates), problems) |

---

## 13. The Tracker's files

### 13.1 The active listings report "eBay_active_listings_<date>.csv"

That's the name of the report that "Load listings from eBay" gets. The name is shown in the file field. The file is **not** saved in your Downloads folder. If you choose a file yourself, its name is shown there.

### 13.2 The upload file "update_<date>.csv"

This is the file in eBay's upload format that the Tracker uploads at the end of a run (only the changed rows). It isn't saved in your Downloads folder, but you see it on the eBay upload page.

| Column | Content |
|---|---|
| "Action" | "Revise" (revise) or "EndItem" (end) |
| "ItemID" | eBay item number |
| "StartPrice" | new eBay price; empty when ending, at quantity 0 and when "Update price" is off |
| "Quantity" | new quantity ("Fixed quantity" or 0); empty when ending and when "Update quantity" is off |
| "EndingReason" | "NotAvailable" when ending, otherwise empty |

Not included: rows with temporary errors, "Skipped" rows and rows with a price of $0 or less.

### 13.3 End file for duplicates "doppelte_beenden_<date>.csv"

Only created if the switch "**Create end-listing CSV for duplicates**" is on in the Settings, "eBay & Business Policies" tab, "Server & Product reservation" card (default off). The file name is German (it means "end duplicates"). Same columns as 13.2, all rows "EndItem" with "NotAvailable". It lands in your **Downloads folder** and is **not** uploaded automatically – you upload it to eBay yourself ([section 14.3](#14-the-ebay-report-pages-downloads-and-uploads)). More in [section 18](#18-product-reservation-when-loading-listings).

### 13.4 eBay's results file

After every upload, eBay offers "Download results" on the upload page. That file says for each row whether eBay accepted it. It comes from eBay; the Tracker doesn't evaluate it. **Not confirmed:** what the columns of this eBay file are called.

### 13.5 What no longer exists

The Tracker no longer creates the former files "processed_items_<date>.csv" (saving the results table) and "eBay_update_<date>.csv" ("Export CSV" button) (since version 45.5).

---

## 14. The eBay report pages (downloads and uploads)

The Tracker works with two report pages in eBay's seller area (Seller Hub). You can open both yourself too – the easiest way is to type the address from the table into the address bar.

**Not confirmed:** what the menu items for these pages are called exactly in Seller Hub (eBay changes its menus from time to time). The addresses work directly.

| Page | Address | What the Tracker does there | What you can do there yourself |
|---|---|---|---|
| Downloads | `ebay.com/sh/reports/downloads` | for "Load listings from eBay", has eBay create a report of all active listings and fetches it (background tab, closes by itself) | create/download reports yourself; see whether a report is finished |
| Uploads | `ebay.com/sh/reports/uploads` | uploads the change file at the end of a run (tab in the foreground, closes by itself when the confirmation comes in time) | upload files yourself ("Upload template"); view the results of every upload ("Download results") |

For US accounts the Tracker always uses ebay.com.

### 14.1 Which eBay site for what

- Downloads and uploads both use your account's country – for US accounts ebay.com ([section 28](#28-us-specifics-amazoncom--ebaycom)).
- In older versions, downloads used the country from "Domain" in the Settings and uploads the country from "eBay site" in the Tracker; both had to be the same.

### 14.2 Getting a report yourself

1. Open `ebay.com/sh/reports/downloads`.
2. Have a report of all active listings created and wait until it's finished.
3. Download it.
4. In the Tracker, choose it via the file field next to "or".

### 14.3 Uploading a file yourself

For "doppelte_beenden_<date>.csv":
1. Sign in to ebay.com.
2. Open `ebay.com/sh/reports/uploads`.
3. Click "Upload template" and choose the file.
4. Wait until the file appears in the list and eBay is done.
5. At its row, use "Download results" to check whether everything was accepted.

**Not confirmed:** what the steps in eBay's upload window look like in detail (eBay designs it, and it can change).

### 14.4 Checking the result of an upload

1. Open `ebay.com/sh/reports/uploads`.
2. Find the newest row (file name "update_<date>.csv" for the Tracker's uploads).
3. Click "Download results".
4. Look for rows with errors in the file. Typical reasons come from eBay itself (e.g. selling limits, listing already ended).

---

## 15. Automation: "Repeat continuously" (24/7)

**Where:** run card, third row.

| Control | What it does | Default |
|---|---|---|
| Checkbox "Repeat continuously" (hint: "After each run and the pause, the next run starts on its own (24/7)") | After every finished run, the Tracker automatically schedules the next one. Before every new run it gets a fresh eBay report. | off |
| "Pause … minutes" | **Pause in minutes between the end of one run and the start of the next** (not the interval from start to start). At least 1. An empty field or "0" counts as 60 minutes. Don't confuse it with the "Pause" button. | 60 |

### 15.1 What happens when you turn it on

- **No** run starts yet. You start the first run yourself with "Start run".
- Uploading happens after every complete run anyway. There's no separate upload checkbox any more.

### 15.2 How continuous mode works

1. You start the first run (load listings, "Start run").
2. Run finished → the changes are uploaded.
3. Message "Continuous mode on – next run at <time>." (e.g. "6:30 PM")
4. After the pause: "Continuous mode: fetching the current active listings report…" – the Tracker does the same as "Load listings from eBay".
5. "Continuous mode: new run starting (<count> rows)." – the results table is cleared, the run starts at item 0.
6. If getting the report fails: first "CSV download failed: …" with the reason, then "Continuous mode: report not available – running with the last data." – the Tracker then keeps checking with the last loaded report instead of stopping. (If there's no earlier report at all in this session, it tries again after the next pause.)
7. Continue at step 2.

Thanks to the fresh report before every run, the Tracker notices new sales and fills the quantity back up to "Fixed quantity".

### 15.3 What interrupts the automation

| Event | Result |
|---|---|
| "Pause" clicked | The scheduled run is canceled. Continue with "Start run". |
| "Repeat continuously" unchecked | The scheduled run is canceled. |
| Emergency stop ([section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)) | No upload, **no** next run. It only continues after you click "Start run". |
| "⏳ Hold on!" block pause | Only a short interruption; then it continues by itself. If you close the window with "×", the run stays paused – and no next run is scheduled either until you resume with "Start run" and the run gets to the end. |
| Tracker tab closed, Chrome quit, PC off or asleep | Everything stops. After reopening, the checkbox is still set, but nothing runs until you load listings and click "Start run". |
| Upload failed | The next run is still scheduled. |

If you change "Pause … minutes" while the automation is on, the new value applies from the next scheduling, i.e. after the next finished run.

### Frequently asked questions

- **"Does continuous mode run when Chrome is closed?"** – No. The Tracker page must be open, Chrome must be running, the PC must be on.
- **"What pause makes sense?"** – **Not confirmed:** a recommendation. Shorter = more up-to-date prices, but more requests to Amazon and eBay. Ask support if needed.
- **"Does continuous mode start by itself after a restart?"** – No. After reopening, click "Load listings from eBay" once, enter "0" at "Start at item" and click "Start run" ([section 21.3](#21-typical-workflows-step-by-step), step 6).
- **"Why is the results table suddenly empty?"** – Every new automatic run starts with an empty table.
- **"Can I run the Tracker around the clock on a separate computer (e.g. a rented server) and see it from my PC?"** – Yes, that's what "Server mode" in the Settings is for ("eBay & Business Policies" tab, "Server mode" card, switch "This device is a server" – turn it on on the computer where the Tracker runs). The Dashboard on your other devices then shows the status of that computer. You have to operate the Tracker on that computer yourself. See `dashboard.md` and `settings.md`.

### Problems and solutions

| Problem | Solution |
|---|---|
| Nothing happens at the announced time | Is the Tracker tab still open? Was "Pause" clicked in between? Did the emergency stop trigger (tab title "⛔ Tracker stopped …")? Was the PC asleep? |
| Every automatic run reports "report not available" | Check your ebay.com sign-in (probably expired). Click "Load listings from eBay" once by hand and read the error message ([section 5](#5-loading-listings-from-ebay-or-as-your-own-file)). |
| The message "Continuous mode on …" doesn't appear | It only appears after the end of a run, and only if the run wasn't paused or stopped by the emergency stop and "Repeat continuously" is on. |
| "Continuous mode: new run starting (0 rows).", then "No rows to process – load an active listings report first." – and then nothing happens any more | In the fresh report, no listing got through the filters. In this case the Tracker schedules **no** further run; continuous mode stops. Check the filters ([section 5](#5-loading-listings-from-ebay-or-as-your-own-file), problems), then by hand "Load listings from eBay" and "Start run". |

---

## 16. Protection against blocks and errors: "Hold on!" and emergency stop

### 16.1 Block pause "⏳ Hold on!"

**When:** if more than 10 items get an error with "**ERROR_503**" (block page, "Timed out fetching the product data", tab load error) **without any item succeeding in between**. Only a "Success" resets the count (as does every click on "Start run"); other results in between, e.g. "not available", don't reset it. Timeouts without "ERROR_503" (e.g. "… no response from the page in the tab.") don't count here – against many errors like that, only the second case of the emergency stop protects you (more than 70% without "Success", 16.2); they don't count for "200 items in a row not buyable".

**What you see:** a dark window over the whole page with
- "⏳ Hold on!"
- "Amazon has temporarily blocked your IP because of too many requests."
- "The Tracker waits a moment and then continues on its own."
- "Continuing in <number> seconds…" – a countdown, 120 seconds.

**What happens:**
1. The run is stopped.
2. After the countdown it continues **by itself** – at the same point. The items with "ERROR_503" are rechecked first.
3. "Run time" and "Processed" start at 0 again; the results are kept.

**"×" (top right, hint "Close"):** closes the window and stops the countdown. The run stays **paused** until you click "Start run".

During the countdown the window covers the whole Tracker page; you can't operate anything underneath it (only "×"). The small messages at the bottom right stay visible. During this time the Dashboard shows "waiting (Amazon block)".

Important: a tab load error (e.g. internet briefly down) counts here just the same. So if your internet is down for a longer time, "⏳ Hold on!" appears too, although Amazon isn't blocking at all. Blocked or unloaded items are **never** ended or set to 0.

### 16.2 Emergency stop

**When:** in two cases. (1) 200 items **in a row** count as not buyable (e.g. "not available"). A "Success" resets this count; "Skipped" and temporary errors (e.g. "ERROR_503", timeouts) don't count and don't reset it either. (2) At least 200 items have been rated and **more than 70%** of them have no "Success"; here "Skipped" doesn't count, all other non-successes do (including final ones like "not available"). For both cases: counting starts anew with every "Start run" (the automatic restart after "⏳ Hold on!" also starts the count anew), and rechecked "ERROR_503" rows don't count.

**What happens:**
- The run is stopped.
- **Nothing is uploaded** and **no** next run is scheduled.
- Message (red), depending on the case: "⛔ Emergency stop: 200 items in a row rated as not buyable. Run stopped, nothing uploaded." (case 1) or "⛔ Emergency stop: <X> of <Y> items without a usable result (<Z>%). Run stopped, nothing uploaded." (case 2)
- Tab title: "⛔ Tracker stopped – 200 items in a row not buyable" (case 1) or "⛔ Tracker stopped – <Z>% without a result" (case 2); it stays until the page is reloaded.
- On the Dashboard: "stopped", in the bell "Tracker stopped".

**Why:** if Amazon blocks silently or the pages look different, masses of healthy listings would otherwise be set to 0 or ended.

**What you should do:**
1. Look in the table at which statuses dominate (a click on "Status ⬍" sorts).
2. Many "ERROR_503"/"Timeout" → Amazon is throttling: wait, fewer "Parallel tabs", try again later.
3. Many "not available" → check amazon.com in the Tracker profile (US delivery address, dollar prices) and "Max. extended delivery time", open a few links yourself.
4. Only once it's clear that the results are right, continue with "Start run" (it continues at the same point and counts anew).
5. If more than 70% of your stock really isn't available, the emergency stop triggers in every run – and after every "Start run" again, as soon as another 200 items have been rated. Uploading only happens once a run gets to the end without an emergency stop. **Not confirmed:** a more convenient way for this case – ask support.

With fewer than 200 rated items (small stock), these two cases never trigger.

**Third case for US accounts (amazon.com → ebay.com):** if amazon.com in the Tracker profile shows no US delivery address or no dollar prices, the Tracker pulls the emergency stop at the very first affected item ([section 28](#28-us-specifics-amazoncom--ebaycom)).

### Frequently asked questions

- **"Is my IP blocked permanently now?"** – The message comes from the extension, not from Amazon. It means Amazon isn't delivering usable pages right now. **Not confirmed:** how long Amazon throttles each time. Try waiting and fewer "Parallel tabs".
- **"What can I do about the blocks?"** – Set fewer "Parallel tabs" and longer pauses between runs ("Pause … minutes"). There are no tips for getting around Amazon blocks.

---

## 17. The "Google Sheets" card (duplicate check)

**Where:** the "Google Sheets" card next to the "Filters" card (subtitle "Duplicate check against your shop sheets"). All fields are saved while you type.

What's it for? So you don't list products twice – neither in this shop nor in your other shops. For that, the Tracker keeps a list of your listed products in a Google Sheet, and the Product database doesn't even take in products that are in your sheets.

### 17.1 The fields

| Field | What it does |
|---|---|
| "Main sheet of this shop – web app URL" (example in the field: `https://script.google.com/macros/s/.../exec`) | The address of a Google Apps Script that writes into your main sheet. After every loading of listings, the Tracker sends the list of your listings there: per row the eBay item number and the Amazon link, together with the instruction to **clear** the sheet **first** and then fill it again. What exactly happens in the sheet is up to your script. |
| "Main sheet – read link" (example: `https://docs.google.com/spreadsheets/d/.../edit`) | The normal link to your main sheet. Through it, the extension reads which products you've already listed when products are added to the Product database. Below it says: "Sharing: “Anyone with the link – Viewer”." |
| "More shop sheets (one per line)" | Links to the sheets of your other shops, one per line. Products from these sheets don't go into the Product database either. Sharing here too: "Anyone with the link – Viewer". |

From each sheet, the tab named in the link is read (the "gid=…" part of the address); if the link doesn't name one, the tab with number 0 – usually the first one. Without a read link, the extension tries to read via the web app address. **Not confirmed:** whether that works with your script – it's best to enter the read link. If a sheet can't be read (not shared, no answer), it's skipped in the check – the products in it then don't count as duplicates.

You check whether your sheets can be read in the **Product database** with the "Check sheet sync" button (see `finding-products-and-database.md`).

The sheet addresses are backed up with your settings (file export and server backup, see `settings.md`).

### 17.2 What happens when listings are loaded

After every load (button, file, automatic run in continuous mode, and also after changing "Supplier" or "Price ends in …"):
1. The Tracker takes the loaded listings (after the filters).
2. For each listing with a readable SKU it sends a row "item number + Amazon link" to the web app.
3. The links point to the Amazon site of your account's country – for US accounts amazon.com.
4. If there isn't a single valid row, it sends **nothing** (so the sheet doesn't get emptied).

### 17.3 Setup

**Not confirmed:** how the Google Sheet and the Apps Script for it are set up. The script itself isn't part of the extension – ask support about it. Only the hints the Tracker gives on errors are confirmed:
- In Apps Script, under "Deploy → Manage deployments", click the pencil icon, set "Execute as: Me" and "Who has access: Anyone" (not "Anyone with Google account"), and save; the /exec address stays the same.
- If the deployment is outdated: in Apps Script, create a "New deployment" (access: Anyone) and enter the fresh /exec address.
- The read links need the sharing setting "Anyone with the link – Viewer".

### 17.4 Messages

| Message | Meaning / solution |
|---|---|
| "Sheet sync skipped: no main sheet (web app URL) set." (red) | No web app address is entered. Harmless if you don't use Google Sheets – the message then comes with every load. |
| "Sheet sync: the main sheet URL looks invalid (it must start with http/https)." | Check the address and paste it completely, with `https://`. |
| "Sheet sync: 0 valid rows out of <N> listings (<M> with an undecodable SKU). Nothing sent, so the sheet doesn’t get cleared." | None of the loaded listings has a Cash Lister SKU. Check the filters and the file. |
| "✅ Sheet updated: <N> rows sent. Script reports: …" | It worked. |
| "Sheet NOT updated: HTTP <number>. Response: …" | Google returned an error. Check the address and the deployment. |
| "Sheet NOT updated: Google requires a sign-in or authorization. …" | The web app isn't shared with everyone. For the steps see 17.3 (the text of the message describes them too). |
| "Sheet NOT updated – the script reports: …" | Your script reported a failure. Read the text; if it's unclear, ask support. |
| "Sheet NOT updated: Google returned a web page instead of a script response. …" | Usually an outdated or unshared deployment. Deploy again (17.3) and enter the new /exec address. |
| "Sheet update sent: the script ran but replied with an HTML page …" | Whether the rows arrived is unclear. Check the sheet. |
| "Sheet update sent, but the script returned nothing – …" | Whether the rows arrived is unclear. Check the sheet. |
| "Sheet NOT updated – the script reports an error: …" | Your script has an error. Ask support. |
| "Sheet update failed: …" | No connection, or no answer after 60 seconds. Try again later (e.g. "Load listings from eBay"). |

### Frequently asked questions

- **"Do I need Google Sheets for the Tracker?"** – No. The Tracker syncs prices and quantities without them too. The sheets only serve as protection against duplicate products.
- **"What do I enter if I have several shops?"** – In each shop, its own main sheet (web app URL and read link), and at "More shop sheets" the read links of the other shops.

---

## 18. Product reservation when loading listings

**What it is:** Cash Lister has a reservation service that prevents two customers from listing the same Amazon product. Products are already reserved for you when they're added to the Product database (see `finding-products-and-database.md`).

**What the Tracker contributes:** after every load of listings, it tells the reservation service which products you **actually offer on eBay** – from **all** listings in the report, regardless of the filters (listings from other eBay sites aren't reported). That way
- your reservations are **confirmed**,
- products you no longer offer are **released** for others.

Prerequisite: you're signed in. Without sign-in there's no sync – and no message about it.

**Using "Load listings from eBay" regularly (or continuous mode) keeps your reservations up to date.** **Not confirmed:** how long an unconfirmed reservation lasts – support sets that. Ask support if needed.

### Messages

| Message | Meaning / what to do |
|---|---|
| "✅ Product reservation synced: <N> items · <X> confirmed · <Y> new · <Z> released" | It worked. "confirmed" = your reservations now count as listed, "new" = products that weren't registered for you yet, "released" = products you no longer offer. |
| A message says that nothing was released | The reservation service released nothing as a precaution. **Not confirmed:** when exactly that happens. If the message doesn't ask you anything, there's nothing to do. |
| "Note on product reservation: <N> of <M> listings have no readable ASIN in the SKU and were NOT part of the sync. Their reservations stay unconfirmed and expire." | Some listings have a foreign, changed or no SKU at all (e.g. listings you created by hand). For the reservation service, they don't belong to you. For your own manual listings this note is normal. If these are Cash Lister listings: don't change the SKU on eBay. |
| "Product reservation: NO sync – <details>. Nothing was confirmed!" | The report didn't contain a single readable Cash Lister SKU. The details say how many listings were loaded and why none matched ("without SKU", "SKU unreadable", "no ASIN"; listings from other eBay sites are named separately as "not reported"). Right file? Were the listings created with Cash Lister? |
| "Product reservation: invalid API key." | Your sign-in wasn't accepted. Check the Dashboard (sign-in, "Your subscription" card), sign out and in again. If that doesn't help: ask support. |
| "Product reservation: sync failed (HTTP <number>)." | The reservation service had a problem or rejected the request. Check on the Dashboard that you're signed in and your subscription is active. Try again later ("Load listings from eBay"). If it stays: inform support. |
| "Product reservation: server unreachable." | No connection to the reservation service (or 60 seconds without an answer). Check your internet, try again later. If it stays: inform support. Checking and uploading still work. |
| "⚠️ <N> product(s) already taken by another user. Downloaded a file that ends <M> listing(s) – upload it to eBay." | Another customer had these products before you. The file "doppelte_beenden_<date>.csv" is in your Downloads folder. Upload it to eBay ([section 14.3](#14-the-ebay-report-pages-downloads-and-uploads)) so your duplicate listings end. Only appears if "Create end-listing CSV for duplicates" is on. |
| "⚠️ <N> duplicate product(s) found, but no ItemID for them." | Duplicate products were reported, but the loaded report has no eBay item number for any of them – e.g. because the "Item number" column is missing or empty in a file you chose yourself. So no end file could be created. Load the listings again with "Load listings from eBay". If the message still appears: ask support. |

If "Create end-listing CSV for duplicates" is off (default), there's **neither a file nor a message** for duplicates. The reservation service reports duplicates again with every sync – so with the switch on, you get the same file with every load.

The switch is in the Settings, "eBay & Business Policies" tab, "Server & Product reservation" card ("if another user had the product first"). More in `settings.md`.

---

## 19. The Tracker on the Dashboard

The Dashboard shows the Tracker's status, but it doesn't control the Tracker. You can only start, pause and resume in the Tracker itself. In detail: `dashboard.md`.

**Where the Tracker appears on the Dashboard:**
- Tile "**Tracker, last run**" with a progress bar:
  - during the run e.g. "37%" / "370 of 1,000 checked" (during the block pause with "· waiting" added),
  - after the run with an upload e.g. "25" / "changed and uploaded · today 6:12 AM" (the number = this many rows went to eBay),
  - after the run without a confirmed upload e.g. "1,000" / "checked, not uploaded · today 6:12 AM",
  - stopped e.g. "37%" / "paused at 370 of 1,000" (likewise "stopped …" or "interrupted …"),
  - before the first run "–" / "no run since the update".
- The "**Tracker**" card under "Activity", with a badge and a status line (e.g. "Done today 6:12 AM · 25 changed and uploaded"). A click opens the Tracker or jumps to its open tab. The line below says what the click does: "Tracker is open – click to go there" or "Click opens: Tracker". (If you have server devices, it says instead which device the status comes from, e.g. "This PC · …" or "<device name> · last report …".)
- The "Today" checklist, item "**Prices & quantity synced**".
- The bell with notices: "Tracker stopped", "Tracker run interrupted", "Tracker waiting".
- The "Active listings" tile: "per Tracker · report …" – counts **all** rows of the last report that was read in, no matter which filter is set in the Tracker.

**What the displays mean and what you do in the Tracker:**

| Dashboard shows ("Tracker" card) | Meaning | What you do in the Tracker |
|---|---|---|
| "running · 37%" | A run is checking. | nothing; leave the tab open |
| "waiting (Amazon block)" | The "⏳ Hold on!" window is counting down ([section 16.1](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)). | nothing; it continues by itself |
| "paused" | You clicked "Pause" (or "×" in the "⏳ Hold on!" window). | "Start run" (continues at the same point). If the tab was closed in between: load the report first ([section 7.8](#7-a-run-start-pause-resume-cancel)). |
| "stopped" | The emergency stop triggered ([section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)). | check the statuses, fix the cause, then "Start run" |
| "interrupted" | The run was still going, but the Tracker tab is closed (tab closed, Chrome quit, restart). | [Section 7.8](#7-a-run-start-pause-resume-cancel) |
| "done" | The last run is finished. The status line says whether uploading happened ("… changed and uploaded" or "not uploaded"). | nothing; start the next run by hand if needed |
| "next run 6:30 PM" | Run finished, "Repeat continuously" is on, the Tracker tab is open. | nothing; leave the tab open |
| "ready" | No run since the update yet. | start the first run |
| "not reporting" | Only for a server device (server mode): a run was going there, but the device hasn't reported for a while. | check on the server device (is Chrome running, is the Tracker tab open, is there internet?) |

"not uploaded" after a finished run means: the upload failed, or the confirmation didn't come in time ([section 12.4](#12-uploading-to-ebay)). If the status comes from a server device ("on <device name>"), you have to operate the Tracker **there**, not on this PC.

If you sign out on the Dashboard while the Tracker is running on this PC (or waiting in the block pause), the Dashboard asks first: "Currently running on this PC: Tracker." and "After you sign out, the modules lock. Sign out anyway?" (see `dashboard.md`). After signing out, the Tracker can no longer be opened.

---

## 20. All Tracker messages

Messages appear at the bottom right as small boxes with the time in front. Dark blue = information (disappears after about 12 seconds), red = problem (about 30 seconds). At most 6 are shown at the same time; if a seventh comes, the oldest disappears. A missed message can't be called up again on the page. These messages don't stop anything – continuous mode keeps running too.

Only one window with "OK" is left: the one that appears on opening and says you need a membership for the Tracker ([section 3](#3-opening-the-tracker-and-prerequisites)).

| Message | Where/when | Meaning | Section |
|---|---|---|---|
| Window saying you need a membership for the Tracker | on opening | not signed in / account disabled / subscription suspended | 3 |
| "Reading report… (<N>)" (over the whole page) | when loading a file or report | the file is being read in | 5 |
| "CSV download failed: …" | "Load listings from eBay" | report not received | 5 |
| "No listing in the report belongs to USA – the “Listing site” column contains: … Nothing will be checked." | after loading | no listing in the report belongs to your country | 5.3, 28 |
| "No rows to process – load an active listings report first." | "Start run" | no listings loaded | 5.4, 7 |
| "⏳ Hold on!" window | during the run | Amazon block, automatic pause | 16.1 |
| "⛔ Emergency stop: … Run stopped, nothing uploaded." | during the run | too many unusable results, or wrong delivery address/currency on amazon.com | 16.2, 28 |
| "No price/quantity changes – upload skipped." | end of the run | nothing changed | 12 |
| "✅ Uploaded <N> changed rows to eBay." | end of the run | file processed by eBay | 12 |
| "Upload to eBay failed: …" | end of the run | see 12.4 and the table in 12 | 12 |
| "Upload to eBay skipped: the country was changed during the run." | end of the run | your account's country changed during the run | 28 |
| "Continuous mode on – next run at <time>." | end of the run | next run scheduled | 15 |
| "Continuous mode: fetching the current active listings report…" | continuous mode | getting the report | 15 |
| "Continuous mode: new run starting (<N> rows)." | continuous mode | run starts | 15 |
| "Continuous mode: report not available – running with the last data." | continuous mode | report failed, the old data is used | 15 |
| "The country was changed, now: USA. …", "The loaded active listings report belongs to …", "The started run belongs to …" | when your account's country changes | load the report again | 28 |
| Messages with "Sheet" | after loading | Google Sheets sync | 17.4 |
| Messages with "Product reservation" / "taken" / "duplicate" | after loading | reservation sync | 18 |
| Tab title "⛔ Tracker stopped – <Z>% without a result", "⛔ Tracker stopped – 200 items in a row not buyable" or "⛔ Tracker stopped – Wrong country" | after the emergency stop | stays until the page is reloaded | 16.2, 28 |

The status texts in the table are in [section 9.2](#9-the-processed-items-table-and-the-status-texts), the (German) tab titles of the eBay upload tab in [section 12.3](#12-uploading-to-ebay).

---

## 21. Typical workflows step by step

### 21.1 The very first run (carefully)

Because uploading happens automatically at the end of every complete run, check things in between the first time:

1. Dashboard: signed in? Bottom of the sidebar: "Marketplace: amazon.com → ebay.com"? Settings → "Prices & Listing" tab: prices set in the "Prices" card (retype one value once so the price table is definitely saved). In the same Chrome profile: amazon.com with a US delivery address and dollar prices, signed in to ebay.com.
2. Sidebar → "Tracker".
3. "Filters" card: "Supplier" = "Amazon", "eBay site" shows "Country: USA", "Price ends in …" empty.
4. "Repeat continuously" **off**.
5. Click "Upload settings": choose at "Sold-out / failed items" (for a start, "Set quantity to 0" is more cautious), enter "Fixed quantity", "Update quantity" and "Update price" on, "Save settings".
6. Click "Load listings from eBay" and wait for the messages until "Report:" shows a number.
7. "Parallel tabs" e.g. 5, "Start at item" 0.
8. "Start run".
9. After a few dozen items, click "**Pause**".
10. Sort the table by "Status ⬍" and look at it. Open "Upload settings" → preview: are the prices right (eBay price, not Amazon price)?
11. If everything's right: "Start run" (it continues). At the end, uploading happens automatically.
12. If something's wrong: leave the run **paused**, correct the settings, then start over ("Start at item" 0, "Start run" – the table gets cleared).
13. Later, on `ebay.com/sh/reports/uploads`, check "Download results" for the newest row.

### 21.2 Daily run by hand

1. Open the Tracker (or use the Tracker tab that's already open).
2. Click "Load listings from eBay" and wait until "Report:" shows the number. (That also makes "Start run" clickable again after an earlier run, [section 7.7](#7-a-run-start-pause-resume-cancel).)
3. **Enter "0"** at "Start at item" – even if there's already a number there ([section 7.4](#7-a-run-start-pause-resume-cancel)).
4. "Start run".
5. At the end, the eBay tab opens and uploads. If "✅ Uploaded …" appears, everything's done. If "Upload to eBay failed: unknown" appears, see [section 12.4](#12-uploading-to-ebay).

### 21.3 Setting up continuous mode (24/7)

1. Do the first run as in 21.1 and check that the results are right.
2. Run card: turn on "Repeat continuously".
3. Set "Pause … minutes" (the pause between runs).
4. "Load listings from eBay", "Start at item" 0, "Start run".
5. Leave the Tracker tab open, don't let the PC go to sleep. Tip: drag the Tracker into its own Chrome window. In continuous mode, don't click "Pause" unless you want to stop (it cancels the next scheduled run).
6. After a restart of Chrome or the PC: open the Tracker, "Load listings from eBay", "Start at item" 0, "Start run". The "Repeat continuously" checkbox is still set; continuous mode carries on by itself after this run.

### 21.4 After an emergency stop

1. Sort the table by status and look for the cause ([section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop); for "Wrong country" [section 28](#28-us-specifics-amazoncom--ebaycom)).
2. Fix the cause (wait, fewer "Parallel tabs", or correct the settings, the delivery address or the currency).
3. Either continue with "Start run" (it continues at the same point, the table stays) or start over: "Load listings from eBay", "Start at item" 0, "Start run" (the table gets cleared).

### 21.5 Rechecking failed items

There's no separate button for that any more.
- The Tracker rechecks rows with "ERROR_503" first by itself when you resume after "Pause" and after "⏳ Hold on!". After a finished run, "Start run" (as soon as it's clickable) only checks these rows and then uploads ([section 7.5](#7-a-run-start-pause-resume-cancel)).
- All other failed items are checked again in the next complete run.

### 21.6 Resuming a run after a crash or a closed tab

See [section 7.8](#7-a-run-start-pause-resume-cancel). In short: open the Tracker, "Load listings from eBay", check "Start at item", click "Pause" once, then "Start run".

### 21.7 Uploading didn't work

1. Check on `ebay.com/sh/reports/uploads` whether the file arrived after all ([section 12.4](#12-uploading-to-ebay)).
2. If not: in continuous mode, just wait for the next run; otherwise "Load listings from eBay", "Start at item" 0, "Start run" ([section 12.6](#12-uploading-to-ebay)).

### 21.8 Around an update

1. Before the update, click "Pause" in the Tracker (a Chrome restart ends the run anyway).
2. Run the update with `update.bat` (on a Mac `update.command`), see `account-and-installation.md`, sections 12 and 13.
3. Restart Chrome **completely**, or click "Reload" on Cash Lister in `chrome://extensions` (refreshing the background service, `account-and-installation.md`, section 17).
4. Reopen the Tracker via the sidebar. Check whether the filters and upload settings are still right.
5. "Load listings from eBay", check "Start at item" or set it to "0", "Start run".

---

## 22. Frequently asked questions (general)

**"What exactly does the Tracker change on eBay?"**
Only price and quantity – and it ends listings if you've chosen "End listing". Title, description, images and shipping stay unchanged.

**"Does the Tracker also touch listings I created myself?"**
No. It only works on listings with a Cash Lister SKU (ends in "==").

**"Can I change the SKU of my listings?"**
Don't. Without the SKU the Tracker no longer recognizes the Amazon product, and product reservation no longer counts the listing as yours.

**"Does the Tracker read how many units Amazon has in stock?"**
No. Available → the fixed quantity from "Fixed quantity". Not available → quantity 0 or end.

**"What happens when something sold on eBay?"**
In the next run with a fresh report, the Tracker sets the quantity back to "Fixed quantity" (if the product is available on Amazon).

**"Is a listing ended if Amazon isn't reachable right now?"**
No. Fetch problems (block, timeout, internet down) don't change anything. Only if the Tracker has read the page and found "not buyable".

**"Why does 'Price' show the Amazon price?"**
The table shows what was read on Amazon. You see the eBay price in the preview in the "Upload settings" window.

**"Is uploading automatic?"**
Yes, always at the end of a complete run. Since version 46.0 there's no checkbox to turn it off, and since version 45.5 no button to upload by hand.

**"Can I save the results as a file?"**
Not on the Tracker page any more. What eBay did with each uploaded row is in the results file on the eBay upload page ([section 14.4](#14-the-ebay-report-pages-downloads-and-uploads)).

**"Can I track several eBay countries?"**
Only one country per run – your account's country (for US accounts ebay.com). **Not confirmed:** the recommended way for several countries or several eBay accounts. The Tracker works with the eBay account you're signed in to in this Chrome profile. Ask support how best to keep several shops apart.

**"Can I run the Tracker and the Browser Lister at the same time?"**
**Not confirmed.** Both open Amazon tabs; more requests at the same time make blocks more likely and put more load on the computer.

**"How often should I track?"**
**Not confirmed:** a recommendation. Ask support.

**"Are my Tracker settings backed up?"**
Yes. "Supplier", "Parallel tabs", "Repeat continuously" and "Pause … minutes", the upload settings, the sheet addresses and "Price ends in …" are included in "Export settings" and in the server backup (Settings, "Backup" tab, see `settings.md`). **Not** included are the results table and the position. After restoring settings, reload any open Tracker pages.

**"Do I have to save anything?"**
No. Everything in the Tracker is saved when you change it or leave the field.

**"What does 'Skipped' mean?"**
Skipped because the listing doesn't match the supplier – practically only with "Supplier" = "None". Nothing is changed.

**"Why is there no stop button?"**
"Pause" does that job. See [section 7.6](#7-a-run-start-pause-resume-cancel).

**"The sidebar shows 'Server unreachable' – is the Tracker still running?"**
Yes. Checking and uploading keep going. Only the product reservation sync then reports "Product reservation: server unreachable."

**"Where do I find the version number?"**
At the bottom of the sidebar, e.g. "Version 46.11".

---

## 23. Problems and solutions (general)

**The most important first:** shortly after an update of the extension the Tracker behaves strangely (buttons do nothing, all rows show "Could not establish connection …" or "message port closed", "Load listings from eBay" reports "no response from the background", the "Upload settings" window shows "End listing" and "5")? → **Refresh the background service:** close Chrome completely (also at the bottom right in the notification area) and start it again; if that doesn't help, click the round arrow icon ("Reload") on Cash Lister in `chrome://extensions` (steps in `account-and-installation.md`, section 17). Both interrupt a running Tracker run – click "Pause" first. Then reopen the Tracker.

| Problem | Possible cause | Solution |
|---|---|---|
| A window says you need a membership for the Tracker, then a blank page | not signed in, account disabled or subscription suspended | [Section 3](#3-opening-the-tracker-and-prerequisites) |
| "Tracker" in the sidebar grayed out | the same | sort it out on the Dashboard |
| "Start run" gray | no listings loaded, or a run has just finished | "Load listings from eBay" ([sections 5](#5-loading-listings-from-ebay-or-as-your-own-file) and [7.7](#7-a-run-start-pause-resume-cancel)) |
| The run only checks the last listings in the list | "Start at item" was still at the number from the last run | enter "0" before every run ([section 7.4](#7-a-run-start-pause-resume-cancel)) |
| Results table empty after a crash and a new start | the run wasn't paused before closing | [Section 7.8](#7-a-run-start-pause-resume-cancel) |
| "Upload settings" shows "End listing" and "5" instead of your values | settings not loaded when the page opened | refresh the background service ([section 3](#3-opening-the-tracker-and-prerequisites)) |
| "Report: none loaded" after loading | filters ("Supplier", "Price ends in …"), wrong file, no Cash Lister listings, no listings for the USA in the report | [Section 5](#5-loading-listings-from-ebay-or-as-your-own-file), problems |
| All rows "Skipped" | "Supplier" = "None" | set it to "Amazon" |
| Many "not available" although the products are available | amazon.com in the Tracker profile without a US delivery address or dollar prices, "Max. extended delivery time" too small, an Amazon text that isn't recognized | [Section 9](#9-the-processed-items-table-and-the-status-texts), problems; [section 28](#28-us-specifics-amazoncom--ebaycom) |
| Constant "⏳ Hold on!" | Amazon is throttling, or unstable internet | fewer "Parallel tabs", longer pauses, check your internet |
| Emergency stop | a block or wrong settings, really many unavailable products, or a wrong delivery address/currency on amazon.com | [Section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop), [section 28](#28-us-specifics-amazoncom--ebaycom) |
| Prices without a markup | price table in the Settings never saved | [Section 10](#10-prices-and-quantities-how-the-tracker-calculates), problems |
| Changes land on the wrong eBay site | only in older versions: "eBay site" ≠ "Domain", or "eBay site" = "None" | update; in current versions the country comes from your account |
| "Upload to eBay failed: unknown" | eBay needed longer than 90 seconds | [Section 12.4](#12-uploading-to-ebay) |
| The upload failed – how do I repeat it? | there's no button for that any more | [Section 12.6](#12-uploading-to-ebay) |
| eBay rejects rows | eBay rules, e.g. a selling limit | [Section 12.5](#12-uploading-to-ebay), check the results file |
| Continuous mode doesn't carry on | tab closed, "Pause", emergency stop, sleep mode, restart | [Section 15.3](#15-automation-repeat-continuously-247) |
| Results table suddenly empty | a new run or an automatic run clears the table | normal |
| "Run time" and "Processed" jump to 0 | every start resets them – also resuming after "Pause" and the automatic restart after the block pause | normal, [section 7.3](#7-a-run-start-pause-resume-cancel) |
| "Run time" keeps counting after the end | the display only stops at the next start or at "Pause" | normal, [section 7.3](#7-a-run-start-pause-resume-cancel) |
| Tab title "⛔ Tracker stopped …" stays | emergency stop; the title stays until the page is reloaded | To continue you don't have to reload – "Start run" is enough. If you do reload the page, results and position are kept, but the loaded report isn't (afterwards "Load listings from eBay"). |
| The run ends far too early and only uploads part | filters changed, report loaded again or the trash can at "Report" clicked during the run | Only use these controls when no run is going (click "Pause" first). Then do a new complete run. |
| Many red sheet messages | web app URL missing or script not shared | [Section 17.4](#17-the-google-sheets-card-duplicate-check) |
| A file "doppelte_beenden_…" comes with every load | "Create end-listing CSV for duplicates" is on | upload the file to eBay; turn the switch off if you don't want it |
| An unknown status text | – | it's treated as final; check the preview, report the text to support |
| The buttons "Get Listings From Ebay", "Retry Failed Listings", "Update Listings", "Export CSV" can't be found | "Get Listings From Ebay" has been called "Load listings from eBay" since version 46.0; the others have been gone since version 45.5 | [Section 26](#26-new-in-version-460) |
| The preview shows "NaN" at "Price", or the prices are about $98 too high | "Price ending" in the Settings empty (switch on), or "99" instead of "0.99" | [Section 10.2](#10-prices-and-quantities-how-the-tracker-calculates) |
| Continuous mode stops after "Continuous mode: new run starting (0 rows)." | no listing got through the filters | [Section 15](#15-automation-repeat-continuously-247), problems |

If none of this helps: contact support and send along: the version (bottom of the sidebar), what you did, the exact wording of the message or a screenshot (without passwords), the affected status texts with one or two example links, and whether the background service has already been refreshed.

---

## 24. Default values at a glance

| Setting | Default | Allowed / note |
|---|---|---|
| "Supplier" | "Amazon" | always use "Amazon" |
| "eBay site" | "Country: USA" (from your account) | display only; in older versions from "Domain" in the Settings, otherwise "USA" |
| "Parallel tabs" | 5 | 1–10 |
| "Start at item" | 0 | from 0 |
| "Repeat continuously" | off | – |
| "Pause … minutes" | 60 | at least 1; empty or 0 counts as 60 |
| "Price ends in (cents, comma-separated)" | empty | – |
| Google Sheets fields | empty | – |
| "Update quantity" | on | – |
| "Update price" | on | – |
| "Sold-out / failed items" | "Set quantity to 0" | unless saved otherwise |
| "Fixed quantity" | 1 | unless saved otherwise |
| Uploading | automatic after every complete run | can't be turned off |
| Wait per Amazon page | up to 45 s loading, then up to 30 s reading | fixed |
| Wait for the report | up to 10 minutes | fixed |
| Wait for the upload confirmation in the Tracker | 90 seconds | fixed |
| Loading the eBay upload page | up to 60 seconds | fixed |
| "⏳ Hold on!" block pause | after more than 10 "ERROR_503" errors without a "Success" in between, 120 s | fixed |
| Stuck Amazon work tabs | closed by themselves after about 5 to 8 minutes | fixed |
| eBay upload tab | closes by itself when the confirmation comes in time, otherwise after about 25 to 28 minutes | fixed |
| Emergency stop | 200 items in a row not buyable, or from 200 rated items more than 70% without success; also immediately if amazon.com shows no US delivery address or no dollar prices | fixed |
| Table during a run | newest 300 rows visible | all stay saved |
| "Max. extended delivery time" (Settings, "Product filters" tab) | 20 days | always applies in the Tracker, even with the switch off |
| "Create end-listing CSV for duplicates" (Settings, "eBay & Business Policies" tab) | off | – |

---

## 25. What isn't confirmed here

- What the eBay report of all active listings is called exactly in the eBay interface, and whether eBay names the column headings ("Item number", "Custom label (SKU)", "Start price", "Listing site") exactly like this in every account.
- Which values eBay enters in the "Listing site" column (important for matching your account's country).
- Whether eBay writes prices in the report with a dot or a comma (this decides whether "Price ends in …" works at all; endings with a zero at the end never work).
- Whether "Start run" staying gray and "Run time" continuing to count after a finished run are intentional.
- A reliable duration per item or per run.
- Whether the Tracker slows down when the window is minimized.
- A "best" value for "Parallel tabs" and a recommended pause between runs in continuous mode.
- Whether the recognition of "available", "shipped by Amazon/Prime" and "free shipping" is right on every Amazon page, and which Amazon availability texts the Tracker doesn't recognize correctly.
- In which cases Amazon shows a note that no price is available instead of a price (which the Tracker treats like a block).
- What the menu items for the eBay report pages (downloads, uploads) are called exactly in Seller Hub.
- The exact wording with which eBay reports a reached selling limit in the results file, and the columns of eBay's results file.
- How eBay treats empty fields in the upload file (empty quantity with "Update quantity" off, empty price with "Update price" off) and completely empty revise rows (both checkboxes off).
- Whether automatic uploading works if your ebay.com is shown in a language other than English.
- What the steps in eBay's upload window look like in detail.
- How the Google Sheet and the Apps Script are set up (the script isn't part of the extension), and whether reading via the web app address works.
- How long a product reservation lasts, and when the reservation service releases nothing as a precaution (that's decided by support or the reservation service).
- What eBay does with listings at quantity 0, whether they still show up in the report, and how exactly selling limits work (eBay rules).
- How long Amazon throttles each time.
- Recommendations for several eBay accounts or countries, and for running the Tracker and the Browser Lister at the same time.
- A more convenient way if the emergency stop triggers in every run because more than 70% of your stock really isn't available.

---

## 26. New in version 46.0

For customers who know the Tracker from version 45.x (the version number is now at the bottom of the sidebar). Some of these things were already missing in version 45.5.

1. **New name and a new way to get there.** "CSV Tracker" became "**Tracker**". The small window when you click the icon no longer exists – the Dashboard opens instead. You open the Tracker via the sidebar ("Tracker") or the "Tracker" card on the Dashboard. If it's already open, the click jumps to the open tab.
2. **New design, new labels.** Version 46.0 relabeled the page (in German at first); newer versions show it in English for US accounts (Settings → "Appearance" tab → "Language"). The most important renamings, from the old 45.x labels to today's English interface:

   | Before (45.x) | Today |
   |---|---|
   | page title "eBay CSV Processor" | "Tracker" / "Sync prices & quantities with Amazon" |
   | "Get Listings From Ebay" / "or" | "Load listings from eBay" / "or" |
   | "📄 Raw Items:" | "Report:" |
   | "Importing... (count)" | "Reading report… (count)" |
   | "Settings" / "Export Settings" window | "Upload settings" |
   | "▶ Running Time:" / "Processed Items During Runtime:" | "Run time:" / "Processed:" |
   | "Supplier:" ("None", "Amazon") | "Supplier" ("None", "Amazon") |
   | "Listing Site:" ("Germany" etc.) | "eBay site" (today only the display "Country: USA") |
   | "Threads:" | "Parallel tabs" |
   | "Start" / "Pause" | "Start run" / "Pause" |
   | "Enable continuous tracking (24/7)" / "Timeout (min):" | "Repeat continuously" / "Pause … minutes" |
   | "Price ends with …" (under "➕ Sonstiges", i.e. "Other") | "Price ends in (cents, comma-separated)" in the "Filters" card |
   | "Processed Items" (columns Action, ItemID, CustomLabel, StartPrice, Quantity, Brand, Status) | "Processed items" (columns Action, Item number, SKU, Price, Quantity, Brand, Status) |
   | "Update Stock Quantity" / "Update Price" | "Update quantity" / "Update price" |
   | "Out of Stock/Failed Items": "Set Quantity to 0" / "End Item" | "Sold-out / failed items": "Set quantity to 0" / "End listing" |
   | "Total Failed / Out of Stock:" | "Failed / sold out in total:" |
   | "Fixed Quantity" / "Preview (First 3 Items)" / "Save Settings" | "Fixed quantity" / "Preview (first 3 items)" / "Save settings" |
   | "⏳ Hold Tight!" window | "⏳ Hold on!" window |
   | "Continuous Tracking …" messages | "Continuous mode …" messages |

   The status texts were reworded too, e.g. "Error: Item not available on Amazon" instead of "Error: Item is not available on Amazon" ([section 9.2](#9-the-processed-items-table-and-the-status-texts)). The tab titles of the eBay tab while uploading have been German since 46.0 ([section 12.3](#12-uploading-to-ebay)).
3. **Uploading only automatically.** The "Upload to eBay after processing" checkbox is gone (new in 46.0): after every complete run, uploading always happens. The buttons "Update Listings", "Update Listings To Ebay" and "Export CSV" have been gone since version 45.5.
4. **Already removed in version 45.5:** "Retry Failed Listings", "Total Errors in Table:" and the icon buttons 📥 📤 🗑️ below the table (import results, save as CSV, clear). The Tracker rechecks "ERROR_503" rows by itself when resuming.
5. **The prices come from the Settings.** Instead of from the popup (card "💶 Preise", i.e. "Prices"), the markups now come from Settings → "Prices & Listing" tab → "Prices" card, and the eBay country for the report from the same page, "Listing" card (today "Country", set by your account). The second price table for "New: Other" no longer exists – one table for all conditions.
6. **The Dashboard shows the Tracker.** Progress, "paused", "stopped", "interrupted" and the next scheduled run are now also shown on the Dashboard ([section 19](#19-the-tracker-on-the-dashboard)).

Unchanged: the checks on Amazon, the price calculation, "only upload changes", continuous mode, the block pause, the emergency stop, Google Sheets and the product reservation sync. What changed after that in 46.1 to 46.3 regarding the emergency stop and the checks on Amazon is in section 27.

---

## 27. New in versions 46.1 to 46.3

Small changes in the Tracker after 46.0:

1. **A short pause per Amazon tab.** After reading, every Amazon tab stays open for a short moment (fixed, under a second, not adjustable) before it closes ([section 7.2](#7-a-run-start-pause-resume-cancel)). A run takes a little longer because of that. The "Pause (s)" field, which only existed in version 46.1, has been gone again since 46.2; a value entered there no longer has any effect.
2. **A second trigger for the emergency stop.** The emergency stop now also stops the run when 200 items in a row count as not buyable, with its own message and its own tab title ([section 16.2](#16-protection-against-blocks-and-errors-hold-on-and-emergency-stop)).

---

## 28. US specifics (amazon.com → ebay.com)

Applies when the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com" (overview in `account-and-installation.md`, section 21). Operating the Tracker and the way a run works are the same for every account. Here's what's specific to US accounts:

**The country comes from your account.** In the "Filters" card, "eBay site" has no selection, only "Country: USA" (on hover: "The country comes from your account. Amazon checks, upload and links follow it."). For US accounts that means:
- "Load listings from eBay" gets the report from ebay.com, checks happen on amazon.com, uploads go to ebay.com. The links in the table lead to ebay.com and amazon.com, the links for the Google Sheets sync to amazon.com.
- From the report, the Tracker takes the listings that belong to the USA according to the "Listing site" column (including listings on eBay Motors). If none belongs to it, you get: "No listing in the report belongs to USA – the “Listing site” column contains: … Nothing will be checked."
- In the Tracker profile you must be signed in to amazon.com with a US delivery address and dollar prices, and to ebay.com.
- Cash Lister assumes you shop with Prime on amazon.com; a Prime offer therefore counts as free shipping (`account-and-installation.md`, section 21).
- All amounts are US dollars: markups, price rules and the eBay prices the Tracker calculates. Nothing is converted.
- On amazon.com, an availability text the Tracker doesn't know counts as in stock in current versions, as long as it doesn't clearly say the item is unavailable ([section 9.2](#9-the-processed-items-table-and-the-status-texts)).

**Emergency stop on a wrong delivery address or currency.** If amazon.com in the Tracker profile shows no US delivery address, or prices in euros (or another foreign currency) instead of dollars, the Tracker pulls the emergency stop **at the very first affected item** – not only after 200 as in section 16.2:
- Message (red), depending on the case: "⛔ Emergency stop: amazon.com doesn’t deliver to a US address (deliver to: “…”) – in the Tracker profile, set a US ZIP code on Amazon at the top left under “Deliver to”. Run stopped, nothing uploaded." or "⛔ Emergency stop: amazon.com shows prices in euros instead of dollars – in the Tracker profile, set the currency to USD on Amazon under “Language & Currency”. Run stopped, nothing uploaded." (instead of "euros" it can say "a foreign currency").
- Tab title: "⛔ Tracker stopped – Wrong country".
- In the "Status" column, the affected rows start with "ERROR_LAND" ("Error: " can come before it). They count as temporary: nothing is set to 0 or ended, and nothing is uploaded.

**What to do after this emergency stop:**
1. In the Tracker profile on amazon.com, set a US ZIP code at the top left under "Deliver to", or the currency USD under "Language & Currency".
2. Open a product page on amazon.com and check that the delivery address and the dollar price are right.
3. Click "Start run". The run continues at the same point; the rows with "ERROR_LAND" are checked again.

**If the country changes** (a different account, or a change made by support), the Tracker adapts:
- If a run is going, it stops: "The country was changed, now: USA. Run paused. Please reload the active listings report."
- A loaded report of the old country doesn't start a run: "The loaded active listings report belongs to Germany, but your country is USA – please reload the report." (or the other way round). A started run of the old country isn't continued: "The started run belongs to …, but your country is … – please reload the active listings report."
- If the country changed during a run, nothing is uploaded at the end: "Upload to eBay skipped: the country was changed during the run."
- The solution each time: "Load listings from eBay" (or choose a report of the right country), then "Start run".

**Language:** the Tracker page, its messages and its status texts are in English for US accounts (Settings → "Appearance" tab → "Language"). The titles of the eBay tabs that create the report and upload the changes stay German ([sections 5.1](#5-loading-listings-from-ebay-or-as-your-own-file) and [12.3](#12-uploading-to-ebay)).
