# Listing on eBay – the Browser Lister

This section explains how to use the **Browser Lister** to post products from your product database or from the Competitor scanner as listings on ebay.com automatically. It covers every setting, every button and every step on Amazon and eBay, how the Browser Lister works with your account's shared product database ("In progress", several devices, server outages), and every message you can see along the way.

Applies to accounts with the country USA: the sidebar shows "Marketplace: amazon.com → ebay.com". Products come from **amazon.com** and are listed on **ebay.com**. Cash Lister's own pages are in English for these accounts.

> Note for answering: wherever this text says **Not confirmed:**, the point is not settled. Tell the customer that openly and refer them to support if needed. Don't make anything up.

## Contents

1. [Key terms](#1-key-terms)
2. [What the Browser Lister does – in one paragraph](#2-what-the-browser-lister-does--in-one-paragraph)
3. [Before you start: checklist](#3-before-you-start-checklist)
4. [Opening the Browser Lister and page layout](#4-opening-the-browser-lister-and-page-layout)
5. [Every control in detail](#5-every-control-in-detail)
6. [The product database while listing: taking products, In progress, server outages](#6-the-product-database-while-listing-taking-products-in-progress-server-outages)
7. [Step-by-step guides](#7-step-by-step-guides)
8. [What happens during a run](#8-what-happens-during-a-run)
9. [Checks on the Amazon page before listing (Buy Box/FBA and more)](#9-checks-on-the-amazon-page-before-listing-buy-boxfba-and-more)
10. [Title](#10-title)
11. [Description](#11-description)
12. [Item specifics](#12-item-specifics)
13. [Custom label (SKU)](#13-custom-label-sku)
14. [Images](#14-images)
15. [Price when listing](#15-price-when-listing)
16. [Condition: always New](#16-condition-always-new)
17. [Other things that happen in the eBay form](#17-other-things-that-happen-in-the-ebay-form)
18. [Submitting, insertion fees and success](#18-submitting-insertion-fees-and-success)
19. [Product reservation while listing](#19-product-reservation-while-listing)
20. [Avoiding duplicate listings](#20-avoiding-duplicate-listings)
21. [eBay selling limits](#21-ebay-selling-limits)
22. [Security checks (captcha) on Amazon and eBay](#22-security-checks-captcha-on-amazon-and-ebay)
23. [The status report and all messages](#23-the-status-report-and-all-messages)
24. [Tab titles and tab icons while listing](#24-tab-titles-and-tab-icons-while-listing)
25. [FAQ](#25-faq)
26. [Problems and solutions](#26-problems-and-solutions)
27. [What changed in version 46.0](#27-what-changed-in-version-460)
28. [What this section can't answer for sure](#28-what-this-section-cant-answer-for-sure)
29. [US marketplace at a glance (amazon.com → ebay.com)](#29-us-marketplace-at-a-glance-amazoncom--ebaycom)

---

## 1. Key terms

- **ASIN**: Amazon's ten-character product number (e.g. `B09HGQQ5B6`). Every Amazon product has one. It appears in the Amazon link after `/dp/`.
- **Buy Box**: The box on the right of the Amazon product page (with "Add to Cart"). It shows who sells and who ships.
- **FBA** ("Fulfillment by Amazon"): A merchant sells on Amazon, but Amazon stores and ships the item. For the Browser Lister, "Amazon sells and ships itself" also counts as shipped by Amazon.
- **Prime**: On amazon.com, Cash Lister assumes you shop with Prime. A Prime offer therefore counts as free shipping (see [9.7](#97-free-shipping-international-used-minimum-quantity)).
- **SKU / Custom label**: Your own ID that every eBay listing can have. On eBay the field is called "Custom label (SKU)". The Browser Lister enters its own ID there; it ends in "==" (see [section 13](#13-custom-label-sku)).
- **VeRO**: eBay's program that lets brand owners have listings with their brands removed. The extension has no VeRO check of its own (any more).
- **"Parallel tabs"** (formerly "Thread Count"): How many products the Browser Lister works on at the same time. Each of these parallel passes lists one product after another.
- **Item specifics**: The fields in the eBay form such as Brand, Color, Material and so on.
- **Promoted listing / ad rate**: Paid ad placement on eBay. When an item sells through the ad, eBay takes a percentage.
- **Product-matching page**: The eBay page between the search field and the listing form, where eBay suggests matching products and the condition is chosen.
- **Product database**: Your list of collected products waiting to be listed. Since version 46.0 it is stored **on the server, per account**. All devices where you are signed in with the same account see the same list.
- **"In progress"**: A product from the product database that a device (or the CSV Lister) has just taken for listing. Other devices don't get it in the meantime.
- **Dashboard**: Cash Lister's home page. It opens when you click the Cash Lister icon in Chrome. You sign in there.
- **Sidebar**: The bar on the left of every Cash Lister page with the modules (e.g. "Browser Lister", "Product database", "Settings"), and at the bottom the server status and the version number.
- **Status report**: The list with the result of every product of the current or last run.
- **Run**: One pass of the Browser Lister, from clicking "Start" until it ends.

## 2. What the Browser Lister does – in one paragraph

You tell the Browser Lister **where** to take products from (Product database or Competitor scanner) and **how many listings** you want in the end. Then you click "Start". The Browser Lister takes one product after another from the chosen source. With the product database, the product is then "In progress" and no other device gets it. For each product it opens an amazon.com tab in the background (checks, data, images, price, AI title) and then an ebay.com tab, where it fills in the form and posts the listing. Failed products don't count: the run keeps taking new products until the number you want is reached or the source is empty. The result of every product appears in the "Status report". If the server can't be reached, the Browser Lister waits and continues on its own as soon as the server answers again.

## 3. Before you start: checklist

1. **Signed in on the Dashboard?** Click the Cash Lister icon in Chrome. The Dashboard opens. If it shows "Not signed in" and the sign-in form, sign in with "Username" and "Password" using "Sign in". Once signed in, the bottom of the sidebar shows "Server connected" and "signed in as …". Without signing in, the modules in the sidebar are grayed out and "Start" reports "Not signed in or account disabled - please sign in on the Dashboard." More about signing in: `references/account-and-installation.md`.
2. **Subscription OK?** Cash Lister is a monthly subscription. If your subscription is suspended, the sidebar shows "Subscription suspended" and "Start" doesn't start a run. You can see the status on the Dashboard in the "Your subscription" card. Everything about the subscription: `references/account-and-installation.md`.
3. **Country USA?** The bottom of the sidebar should show "Marketplace: amazon.com → ebay.com". In Settings, tab "Prices & Listing", card "Listing", the field "Country" (small text below: "The Amazon and eBay sites you work on") shows "USA (amazon.com → ebay.com)". While you are signed in, the field is grayed out with "Set by your account" below it: your account determines the country, and only support can change it. It decides that products open on amazon.com and are listed on ebay.com.
4. **Signed in to Amazon and eBay in the same Chrome profile?**
   - **amazon.com**: signed in, with a **US delivery address** (top left under "Deliver to", a US ZIP code) and prices in **US dollars** (under "Language & Currency", currency USD). Cash Lister assumes you shop with Prime. If amazon.com shows no US delivery address or prices in another currency, the run stops right away (see [9.9](#99-delivery-address-and-currency-on-amazoncom)).
   - **ebay.com**: signed in with the eBay account the listings should go to. The extension doesn't sign in to eBay by itself, and there's no separate "not signed in to eBay" message. Products then usually run out after 15 minutes with "Timed out: no feedback from the listing for 15 minutes".
5. **Products available?** On the Browser Lister page, right next to "Products from", you can see how many products are available (e.g. "2,340 available · 12 in progress").
6. **Prices set?** Settings, tab "Prices & Listing", card "Prices" (see [section 15](#15-price-when-listing)). All amounts are US dollars.
7. **AI key entered?** Settings, tab "AI & Troubleshooting", card "AI", field "OpenAI API key (for title generation)". Without a valid key, every product from the product database fails, because the title and the item specifics come from the AI (see [section 10](#10-title)). AI costs are charged to your own OpenAI account. The key is not backed up on the server; on a new computer you have to enter it again (or bring it along in a settings file). If you chose "Claude (Anthropic)" under "AI provider" in the same card, the same applies to the field "Claude API key (from platform.claude.com)".
8. **"Submit listing automatically" on?** Settings, tab "Prices & Listing", card "Listing". Only when this switch is on does the extension click eBay's list button itself. Default: on.
9. **Filters checked?** Settings, tab "Product filters" (cards "When listing" and "Amazon filters"). On the Browser Lister page, the line "Currently: …" shows the state of the three listing filters. Check "Max price" in particular (see [9.4](#94-min-price-and-max-price)).
10. **Shipping, payment and returns set up on eBay?** The Browser Lister doesn't fill these in itself; whatever eBay pre-fills in the form applies (for example your business policies). **Not confirmed:** what eBay pre-fills for you – check a finished listing.

## 4. Opening the Browser Lister and page layout

**How to open it** (two ways):

- On the **Dashboard**, in the "Activity" area, click the "Browser Lister" card (text below: "Lists in the browser via Amazon and eBay tabs, with an optional timer.").
- In the **sidebar** on the left, in the "Work" group, click "Browser Lister".

The Browser Lister opens in its own tab. **If it's already open, the click jumps to that tab** – no second one is created. Without signing in, the card and the sidebar entry are grayed out.

The tab is called "Cash Lister – Browser Lister". At the top is the heading "Browser Lister", below it "Lists products via Amazon and eBay tabs until the number of listings you want is reached." The "Status report" button is at the top right.

**Layout from top to bottom:**

1. **Header:** heading and, on the right, the "Status report" button.
2. **Large card for the run:**
   - First row: "Products from" (selection), next to it the product count (e.g. "1,204 available · 3 in progress") and the "Manage" button; on the right "How many listings" (number field) and "Parallel tabs" (selection 1 to 10).
   - Second row: "Pause" and "Resume" on the left, "Stop & reset" and the main "Start" button on the right.
   - Below that the progress bar and the line "Progress …%" with "… listed successfully" and "… failed".
   - After a run, a summary line appears below.
3. **"Tabs and filters" card:** the "Close error tabs" switch and the "Product filters" line with the current state and the "Change" button.
4. **"Timer" card:** the "Timer on" checkbox, the field "then pause … hours, then continue", a short help text and (when the timer is on) the status line.

**Important:** Keep the Browser Lister tab open during the run. Before each new product, the run checks whether this tab still exists. If it's closed, the run takes no new products and ends once the products currently being worked on are done. During a timer pause, it only ends after the pause (each parallel pass then lists one more product). The Dashboard then warns with "Browser Lister tab closed".

## 5. Every control in detail

### 5.1 Products from

- **Where:** First row of the large card, far left.
- **What it does:** Sets which source the run takes its products from. Each run has exactly one source; they're never mixed.
  - "Product database": your collected or imported products. The list belongs to your account and is stored on the server (see [section 6](#6-the-product-database-while-listing-taking-products-in-progress-server-outages)).
  - "Competitor scanner": finds from the Competitor scanner. They come with the competitor's eBay title, which is used as the title – the AI doesn't write one (see [section 10](#10-title)). These finds are stored only in this Chrome profile, not on the server. On a US account, the Competitor scanner only uses ebay.com seller pages, so the Browser Lister only gets US finds.
- **Default:** "Product database".
- **Order:** The run takes products **from the top**. For the product database, the "Sort order" on the "Product database" page decides this ("Oldest first" or "Newest first"). This sort order only applies to the device you set it on.
- **During a run** the selection is locked (grayed out) so the source can't change mid-run. After "Pause" you can change it again. A change then applies from the next product taken.
- What happens to a taken product afterwards (success, failure, cancel): [6.3](#63-what-happens-to-the-product-after-listing).

### 5.2 The count next to Products from

To the right of the selection you see how much the chosen source still has. The count is fetched again when the page opens, when you switch the source and after every product during a run.

| Display | Meaning |
|---|---|
| "…" | loading |
| "1,204 available" | this many products are free and can be listed |
| "1,204 available · 12 in progress" | in addition, 12 products are "In progress" right now – on another device, in the CSV Lister or in this run. They don't count as available. |
| "⚠ Server unreachable – Lister paused, it continues on its own." | A running run is waiting for the server (see [6.5](#65-when-the-server-cant-be-reached-pause)). Instead of the period at the end, it can also say "(product database not ready yet)." or "(HTTP …).". |
| "not signed in – please sign in on the Dashboard" | You're not (or no longer) signed in. |
| "Server unreachable – count currently not available" | No run is waiting, but the product database can't be reached right now. |
| "? available" | The extension got no answer. Reload the page (F5). |

For the Competitor scanner it only says "… available" (or "? available"), without "in progress".

### 5.3 Manage

- **Where:** Next to the count.
- **What it does:** Opens the page of the chosen source: "Product database" or "Competitor scanner". If that page is already open in a tab, the click jumps there.

### 5.4 How many listings

- **Where:** First row of the large card, on the right.
- **What it does:** The number of **successfully posted** listings after which the run stops. Failed products don't count; the run takes replacements from the source.
- **Default:** 100. Minimum 1.
- **Example:** You enter 50 and 10 products fail → the run takes 60 products and ends with 50 listings (if the source has enough).
- **With several parallel passes ("Parallel tabs"):** The run already counts products that are in progress. That way no more listings are created than you set.
- **With the timer:** The number is then not the end of the run but the amount **per round** (see [5.13](#513-timer-card)).
- **Locked during a run.** After "Pause" the field can be edited again; a changed number applies right after "Resume" (the run checks it before every new product).
- **Typical mistakes:** Field empty or 0 → message "Please enter above how many listings should be created." and the run doesn't start. Source smaller than the number → the run ends early with "Source used up - …".

### 5.5 Parallel tabs

- **Where:** First row of the large card, far right. Up to version 45.5 this field was called "Thread Count".
- **What it does:** How many products are worked on at the same time.
- **Values:** 1 to 10. **Default:** 1.
- **Effect:** Each parallel pass opens an Amazon tab for its product and then an eBay tab, both to the right of the Browser Lister tab in the same window. With 5 in parallel, up to 10 working tabs can be open (with "Chinese sellers only", briefly one extra tab each for the seller page). With the product database, that many products are "In progress" at the same time.
- **More in parallel** = faster, but more load on your computer and more simultaneous requests to Amazon, eBay and your OpenAI account.
- **When does a change take effect?** The number is read when a run starts. A change during a run only applies at the next start.
- **Not confirmed:** There's no recommended number. If images often fail to upload to eBay or security checks appear, a smaller number is the first thing to try.

### 5.6 Start

- **Where:** Second row of the large card, far right (the highlighted button). Up to version 45.5 it was called "Opti-List".
- **Tooltip:** "The AI writes the title and item specifics (item specifics depending on Settings → Prices & Listing → “Item specifics (AI)”), plus a collage image when there are four or more photos".
- **What it does:** Starts a run. This is the only start button. **For products from the product database, the title comes from the AI** (unless you switched on "Amazon title instead of AI title", see [10.1](#101-where-the-title-comes-from)). A start without AI ("Standard-List", "Start without AI") no longer exists. Exception: products from the Competitor scanner take the competitor's eBay title.

**What is checked when you click (start check, in this order):**

1. **Signed in and unlocked?** Otherwise: "Not signed in or account disabled - please sign in on the Dashboard." This also appears if your account is disabled or your subscription is suspended.
2. **Is there a number above 0 in "How many listings"?** Otherwise: "Please enter above how many listings should be created."
3. **Only with the source "Product database": can the product database be reached?**
   - "Not signed in or session expired - please sign in on the Dashboard, then start." – your sign-in is no longer valid. Sign in again on the Dashboard.
   - "Server unreachable - the product database is on the server. Please start again later." – the server isn't answering right now.
   - "Product database not available: …" – another error; the reason follows the colon.
4. **Does the source have anything?** Only **free** products count, not those "In progress".
   - "The Competitor scanner hasn’t found anything yet."
   - "All … products in the database are in progress right now - on another device or in the CSV Lister. Start again later." – there are products, but all of them are "In progress" on another device or in the CSV Lister right now. (Since version 46.0 all customers see the CSV Lister in the sidebar, see `references/sales-overview-and-csv-lister.md`.)
   - "The product database is empty - collect products first."

In all these cases the run doesn't start.

**Reset at start:** "listed successfully", "failed", the progress and the status report (it's cleared). The timer round is **not** reset by a normal start.

**Requirement:** a valid AI key (see [checklist](#3-before-you-start-checklist), item 7). Without it, every product from the product database fails with "AI title is empty". Products from the Competitor scanner don't need an AI title.

### 5.7 Pause and Resume

- **"Pause":** Holds the run. Products currently being worked on finish. After that, each parallel pass waits before working on the next product. Each pass has usually already taken its next product from the source and keeps it ready; it gets listed after "Resume".
  - With the product database, such a product kept ready stays "In progress" for this device during the pause. Other devices don't get it.
  - If more than about a minute has passed since it was taken (e.g. after a pause), the extension asks the server before listing whether the product still belongs to this device. If it no longer does, it is **not** listed and stays in the product database. If this can't be checked right now (server gone), it's also not listed unless the device is still sure it owns it. The status report shows no row for such a product.
- **"Resume":** Continues a paused run.
- **States:** Without a run, "Pause" is grayed out. During a run, "Resume" is grayed out. After "Pause", "Pause" is grayed out and "Resume" is active; "Products from" and "How many listings" can be changed again.
- **Typical mistake:** Clicking "Resume" when no run is going. The page then remembers "running", and after the next reload "Start" is grayed out. Fix: "Stop & reset".
- "Pause"/"Resume" doesn't shorten a timer pause.
- The Dashboard also shows the "paused" state on the "Browser Lister" card.

### 5.8 Stop & reset

- **Where:** Second row of the large card, to the left of "Start". Up to version 45.5 it was called "Reset & Terminate".
- **Tooltip:** "Stop the run, reset the counters, status report and timer round, and reopen the page. Listings already created stay on eBay."
- **What it does:**
  - The run takes no new products.
  - Products from the product database that were taken but aren't being worked on yet (including those kept ready during a pause) go **straight back into the product database** and are free again – also for your other devices.
  - "listed successfully" and "failed" go to 0, progress to 0%.
  - The status report is cleared.
  - The timer round is reset (a running timer pause ends).
  - If the run is waiting for the server, that wait also ends immediately.
  - The Browser Lister tab is closed and reopened in the same place (it looks like a reload).
- **What it does NOT do:** It doesn't close Amazon or eBay tabs that are being worked on. Products already in progress finish and can still be posted. Their results then no longer count in the (freshly reset) counters. They still count under "Listed today" on the Dashboard.
- **Starting again afterwards:** Wait until all working tabs of the canceled run have closed (or stay open on errors) before starting a new run. Otherwise passes that still had a product in progress when you canceled may keep working in the new run – then more passes run than you set, and the target number can be exceeded.
- **When to use it:** When you want to cancel a run, or when "Start" is grayed out although no run is going (see [Problems and solutions](#26-problems-and-solutions)).
- **Careful after a pause:** See [7.4](#74-canceling-a-run).

### 5.9 Status report

- At the top right of the page. Opens the "Status report" page with the result of every product. If the status report is already open, the click jumps to that tab – **then press F5**, because the page doesn't refresh by itself. Details in [section 23](#23-the-status-report-and-all-messages).

### 5.10 Progress, counters and the summary line

- **Bar and "Progress …%":** Successful listings divided by "How many listings" (with the timer: by the amount per round). The percentage is a whole number, rounded down (99.6% still shows "99%").
- **"… listed successfully":** listings successfully posted in this run.
- **"… failed":** failed products in this run (any reason, including "already reserved" or a filter).
- **Summary line** (below the progress, after a run ends):
  - "Done: X of Y listed."
  - "Source used up - X of Y listed. Collect new products first, then start again." (orange). This also appears when the product database still has products but none is free (all "In progress").
  - "X of Y listed. Browser Lister stopped: … Then start it again." (orange) – the run ended early, e.g. because your sign-in expired (see [6.6](#66-signed-out-account-disabled-or-subscription-suspended-during-a-run)).
- **Message box** "Done - the set number of listings has been reached." – appears when the target number is reached (not with the timer on).
- The summary line disappears as soon as you change "Products from" or "How many listings" or start a new run.

### 5.11 Tabs and filters card: Close error tabs

- **Where:** "Tabs and filters" card, switch on the right. Small text below: "Close the Amazon and eBay tab of a failed listing". Up to version 45.5 it was called "Close Errored Listings".
- **What it does:** If a product fails after an eBay tab was already open, the extension closes that product's Amazon and eBay tabs.
- **Default:** on.
- **Off:** Failed tabs stay open so you can see where it got stuck. With many errors, lots of tabs pile up.
- Successful products: both tabs are always closed.
- If a product already fails on the Amazon page (before an eBay tab was open), the Amazon tab is always closed – regardless of this switch.

### 5.12 Tabs and filters card: Product filters and Change

- Text: "Product filters", small text below: "FBA only, Chinese sellers only, GPSR – set in Settings, they also apply to the CSV Lister".
- Below that the current state, e.g. "Currently: FBA only on · Chinese sellers only off · GPSR off". The line updates by itself when you change something in Settings. GPSR has no effect on ebay.com (see [9.3](#93-copy-gpsr-details-not-on-ebaycom)).
- **"Change" button:** Opens Settings. The Settings page opens on the first tab, "Prices & Listing" – click the "Product filters" tab there. The switches are in the "When listing" card. If the Settings page is already open in a tab, Chrome brings that tab to the front; it then shows the tab you last chose there.
- What the filters do: [section 9](#9-checks-on-the-amazon-page-before-listing-buy-boxfba-and-more).

### 5.13 Timer card

- **Where:** "Timer" card: checkbox "Timer on", number field between "then pause" and "hours, then continue". Up to version 45.5 this was called "Listing-Timer".
- **Help text on the page:** "One round is the number under “How many listings”. Once it’s reached, the run rests and then continues with the next round."
- **What it does:** Spreads listing over rounds. The number under "How many listings" becomes the amount **per round**. Once that amount has been posted successfully in a round, the run rests for the hours you set and then continues with the next round – until the source is empty or you press "Stop & reset".
- **Example:** "How many listings" 100, timer on, 24 hours → after the 100th successful listing a 24-hour pause, then the next 100, and so on.
- **Default:** checkbox off. Hours: 24. The field works in steps of 0.25 hours (15 minutes); the arrows don't go below 0.25.
- **Hours empty or 0:** Then the timer counts as off even if the checkbox is ticked – the status line doesn't appear, and the run ends at the number under "How many listings" as without the timer. Enter a number above 0.
- **The hours field** is grayed out while the checkbox is off.
- **When does the pause start?** Only once the round's amount is reached – not while listing. Only **successful** listings count.
- **Several in parallel:** With the timer, the run doesn't count products in progress in advance. Products already in progress when the round's amount is reached still finish. So a round can produce a few more listings than set (at most about as many as set under "Parallel tabs").
- **Status line** (appears below the help text when the timer is on):
  - "⏱ Timer: X of Y listed this round. Then a Z pause." – the round is running (or no run is going at all; the line is deliberately neutral). Z is the pause length you set.
  - "😴 Sleeping – quota reached (X of Y). Continuing in …." – the pause is running, with the time left (e.g. "3 h 12 min", "4 min 30 s" or "25 s").
- **Progress bar:** With the timer on, the bar shows the progress of the **current round**, not of the whole run.
- **Round counter:**
  - Set to 0 when you **tick** the checkbox.
  - Set to 0 by "Stop & reset".
  - **Not** reset by a normal start. If you end a run with the timer and start again later, you continue in the same round. If the round was full, a new run first waits out the rest of the pause.
  - Only counts while the timer is on.
- **When the target number is reached** with the timer on, the message "Done - the set number of listings has been reached." does **not** appear, because the run continues.
- **Chrome and the Browser Lister tab must stay open during the pause.** A closed browser doesn't resume the run by itself.
- The Dashboard shows a running pause on the "Browser Lister" card as "Paused until HH:MM".
- **Don't confuse:** The timer spreads out your runs. A time at which eBay puts a listing online ("Schedule Listing Time") no longer exists since version 46.0.

### 5.14 Which buttons work when

| State | "Start" | "Pause" | "Resume" | "Products from" / "How many listings" |
|---|---|---|---|---|
| Page freshly opened, no run | active | grayed out | active | editable |
| Run in progress | grayed out | active | grayed out | locked |
| After "Pause" | grayed out | grayed out | active | editable |
| After "Pause" and reloading the page (F5) | active | grayed out | active | editable |
| Run finished (page not reloaded) | stays grayed out | stays active | grayed out | locked |
| After "Stop & reset" (page reopens) | active | grayed out | active | editable |

When a run has ended by itself, the page doesn't update the buttons on its own: reload the page (F5), then "Start" is active again.

**Careful after "Pause" and reloading:** "Start" is active again although the paused run still exists. To continue, use "Resume", not "Start". Clicking "Start" begins a new run (counters and status report are cleared), and the passes of the paused run also start up again – as described in [7.4](#74-canceling-a-run), item 6. **Not confirmed:** what effect this has in each individual case.

## 6. The product database while listing: taking products, In progress, server outages

Since version 46.0 the product database is stored **on the server, per account**. How to collect, import and delete products is in `references/finding-products-and-database.md`. This section is about what happens to it while listing.

### 6.1 One list for all your devices

- All devices where you're signed in with the same account see and use the **same** product database.
- "Device" here means a Chrome profile with Cash Lister. Two Chrome profiles on the same computer count as two devices.
- No server, no product database: without signing in or during a server outage, the Browser Lister takes no products from it.

### 6.2 Taking products one by one and In progress

- The Browser Lister takes **one product at a time**, only as many as it needs for the target number. It takes products from the top, in this device's "Sort order".
- From the moment it's taken, the product is **"In progress"** for this device. On the "Product database" page it then shows in the "In progress" column; the count in the Browser Lister lists it under "in progress".
- Other devices (and the CSV Lister) don't get a product that's "In progress". That way two of your devices never list the same product at the same time.
- As long as the device holds the product (also during "Pause"), it checks in with the server regularly so the product stays "In progress".

### 6.3 What happens to the product after listing

| Result | What happens to the product |
|---|---|
| Listed successfully | It leaves the product database. The product reservation stays confirmed for you (see [section 19](#19-product-reservation-while-listing)). |
| Failed (any reason, including a filter like "FBA only") | It also leaves the product database, and the reservation is released – the product is then free for other customers again. You'll find the Amazon link in the status report (see [7.5](#75-trying-failed-products-again)). |
| Taken but not being worked on yet ("Stop & reset", Browser Lister tab closed, target number reached, run finished) | It goes **back into the product database** and is free again right away. |
| Chrome crashed or was closed while the product was "In progress" | It stays "In progress" for this device until the time after "until" in the "In progress" column of the product database, and then becomes free by itself – for the Browser Lister after about half an hour (`references/finding-products-and-database.md`, section 10.9). **Not confirmed:** whether the server always applies exactly this time. |
| Success or failure, but the server couldn't be reached at that moment | The extension remembers the report and sends it later (also after a Chrome restart, once you're signed in with the same account again). Until then the product stays "In progress". |

### 6.4 Listing on several devices at once

- You can run a Browser Lister on several devices at the same time, all from the same product database. Thanks to "In progress", each device gets different products.
- Each device has its own run, its own counters and its own status report.
- When the database is almost empty, a device can report "All … products in the database are in progress right now - …" at start although the list isn't empty: the other devices have all the remaining products right now.
- Under "Listed today", the Dashboard counts the listings of this device and of all devices that have "This device is a server" switched on in Settings (tab "eBay & Business Policies", card "Server mode") (e.g. "36 of them on Server-1"). Your Dashboard also shows what's currently running on those devices. Devices without this switch don't appear on the other devices' Dashboards. More in `references/settings.md`.

### 6.5 When the server can't be reached (pause)

- If the server doesn't answer during a run, **the Browser Lister pauses** and **continues on its own** as soon as the server answers again. You don't need to do anything.
- Each parallel pass tries again about every 30 seconds. Products already being worked on finish.
- **How you can tell:**
  - Count next to "Products from": "⚠ Server unreachable – Lister paused, it continues on its own." (possibly with "(product database not ready yet)." or "(HTTP …)." at the end).
  - Status report: a row with status "Note" and the same message; when it continues, a second row "Server reachable again – Lister continues (pause about N min)."
  - Dashboard: "Browser Lister" card with "waiting for the server" and "Server unreachable since … – resumes on its own · … listed"; in the notifications (bell) "Server unreachable".
  - Bottom of the sidebar: "Server unreachable" and "Listers on hold".
- **"Stop & reset"** ends the wait immediately.
- **Without the server, the Browser Lister lists no products from the product database** – not even without a reservation.
- If the outage lasts long, contact support.

### 6.6 Signed out, account disabled or subscription suspended during a run

If the server finds, when a product is taken, that you're no longer signed in, **the run ends** (waiting wouldn't help here). Products currently being worked on finish. The status report shows a "Note" row, and the summary line shows the reason:

| Message | What to do |
|---|---|
| "Browser Lister stopped: Not signed in – please sign in on the Dashboard. Then start it again." | Sign in on the Dashboard, then start again. |
| "Browser Lister stopped: Session expired – please sign in again on the Dashboard. Then start it again." | Sign in again on the Dashboard, then start again. |
| "Browser Lister stopped: Account disabled – please contact support. Then start it again." | Contact support. |
| "Browser Lister stopped: Subscription suspended – please check the Dashboard. Then start it again." | Check the "Your subscription" card or the sign-in area on the Dashboard and settle the open payment (see `references/account-and-installation.md`). |
| "Browser Lister stopped: … rejects the request (HTTP …) – please update the extension or contact support. Then start it again." | Update the extension (update.bat, then restart Chrome completely); if that doesn't help, contact support. |

### 6.7 Coming from a version before 46.0

Only relevant if you used Cash Lister before version 46.0, when the product database was stored only in your Chrome profile:

- After the update, the extension uploads this old list to the server **by itself** as soon as you're signed in. You don't need to do anything.
- Products already marked as listed in your Google Sheets aren't uploaded. Products that belong to another customer don't go into your list either.
- With a large old list this takes a while. The Dashboard then shows e.g. "… products are still being transferred to the server".
- More: `references/finding-products-and-database.md`.

### 6.8 Other things to know

- **No importing without the server:** If the server can't be reached, "Add to database" fails with a message. Details: `references/finding-products-and-database.md`.
- **"Delete all"** on the "Product database" page leaves products that are "In progress" right now – including the ones your running Browser Lister is working on.

### 6.9 The Competitor scanner as a source

- The Competitor scanner's finds are stored **only in this Chrome profile**, not on the server. There's no "In progress" there.
- On a US account the Competitor scanner only accepts ebay.com seller pages and searches on amazon.com, so the Browser Lister only gets finds for the US.
- The run takes finds from the top of the list and removes them – even if listing fails afterwards. A find is only put back if you cancel exactly between taking it and working on it.
- Before each find, the Browser Lister checks the product reservation (see [section 19](#19-product-reservation-while-listing)).

### 6.10 Product database vs. Competitor scanner

| | "Product database" | "Competitor scanner" |
|---|---|---|
| Where the products are stored | on the server, shared by all devices of your account | only in this Chrome profile |
| "In progress" | yes | no |
| Server can't be reached | run pauses, continues on its own | only list with "Server connected" (see [section 19](#19-product-reservation-while-listing)) |
| Title | AI title in English without brand or company names, at most 80 characters | competitor's eBay title (no AI), at most 80 characters |
| Search term on eBay's listing start page | the Amazon title | the Amazon title |
| AI fills item specifics | yes, if "Fill in required item specifics with AI" is on | no |
| Collage image | attempted (see [section 14](#14-images)) | no |
| Needs an AI key | yes | no |

## 7. Step-by-step guides

### 7.1 Your first run

1. Go through the [checklist](#3-before-you-start-checklist).
2. Open the Browser Lister: the "Browser Lister" card on the Dashboard or "Browser Lister" in the sidebar.
3. Choose the source under "Products from" and check that the count shows more than 0 "available".
4. Enter a small number under "How many listings", e.g. 3, to test it.
5. Leave "Parallel tabs" at 1 to begin with.
6. Leave "Timer on" off.
7. Switch "Close error tabs" **off** for the test. The tabs of failed products then stay open and you can see what happened.
8. Click "Start".
9. The working tabs open to the right of the Browser Lister tab. Each tab title shows the current step (see [section 24](#24-tab-titles-and-tab-icons-while-listing)).
10. When it's done, open the "Status report" (top right) and look at the new listings via the "eBay link" column or in your eBay Seller Hub.
11. Check a finished listing: title, price, images, description, condition, shipping. If everything is right, you can start larger runs and switch "Close error tabs" back on.

### 7.2 Run with the timer (e.g. 100 listings a day)

1. Open the Browser Lister.
2. Set "How many listings" to the amount per round, e.g. 100.
3. In the "Timer" card, tick "Timer on" (this sets the round counter to 0).
4. Enter the hours under "then pause … hours, then continue", e.g. 24.
5. Click "Start".
6. The status line shows "⏱ Timer: … of 100 listed this round. …". After the 100th success it switches to "😴 Sleeping – …" with the time left.
7. Keep the computer, Chrome and the Browser Lister tab open.
8. The run only ends when the source is empty or you press "Stop & reset". New products you add to the source in the meantime (also from another device) are picked up in later rounds.

### 7.3 Pausing and resuming a run

1. Click "Pause".
2. Wait until the products currently running are done (the working tabs close, or stay open on errors).
3. To continue, click "Resume".

### 7.4 Canceling a run

1. Click "Stop & reset".
2. The Browser Lister tab reopens; counters and status report are empty.
3. Products from the product database that weren't being worked on yet are free again in the product database right away.
4. Open working tabs still finish. If you don't want a product to be posted, close its eBay tab yourself. The pass that belongs to it still waits up to 15 minutes for a response before it records the product as failed and ends.
5. Only start a new run once all working tabs of the old run are closed (see [5.8](#58-stop--reset)). If you closed an eBay tab yourself, wait out the 15 minutes – or close Chrome completely and reopen it; that reliably ends all old passes.
6. **Careful if you pressed "Pause" before:** Each parallel pass is then already holding its next product.
   - Source "Product database": these products go back into the product database when you stop and are free again. Nothing is lost.
   - Source "Competitor scanner": these finds (at most one per pass) are no longer in the Competitor scanner's list after canceling. Better: press "Resume" first, wait until the working tabs for these products open, and then press "Stop & reset".
   - A run that was paused and ended only with "Stop & reset" may briefly start up again at the next start, in addition to the new passes. **Not confirmed:** exactly what effect this has in each case. Closing Chrome completely reliably ends all old passes; after that, press "Stop & reset" once in the Browser Lister and start again.

### 7.5 Trying failed products again

There's no "Retry" button. Failed products aren't put back into the source automatically either.

1. Open the "Status report" (or reload the open status report with F5).
2. In the rows with status "failed", read the "Message" column and fix the cause (see [section 23](#23-the-status-report-and-all-messages)).
3. Copy the Amazon link from the "Amazon link" column.
4. In the Browser Lister, choose "Product database" under "Products from" and click "Manage" (or "Product database" in the sidebar).
5. There, paste the link into the "Add links" card and click "Add to database". This only works when the server can be reached. Use the amazon.com link – links from amazon.de are not accepted on a US account.
6. Start a new run.

For products with "Product already reserved by another user" this isn't worth it – they belong to another customer.

### 7.6 Test run where you click eBay's list button yourself

1. In Settings, tab "Prices & Listing", card "Listing", switch off "Submit listing automatically".
2. In the Browser Lister, set "How many listings" to 1 and "Parallel tabs" to 1.
3. Click "Start".
4. Wait until the eBay tab's title shows "Bereit zum Einstellen!" (German for "ready to post!"; see [section 24](#24-tab-titles-and-tab-icons-while-listing)).
5. Switch to the eBay tab, check everything and click eBay's list button yourself. The extension notices the click and reports success or error to the Browser Lister.
6. If you don't click within 15 minutes, the product counts as failed ("Timed out: no feedback from the listing for 15 minutes").
7. Afterwards switch "Submit listing automatically" back on.

Note: If eBay shows an insertion fee above 0 and "Post even with an insertion fee" is off, the product is reported as failed right away ("Not listed: eBay charges insertion fees …") – in this test run too. If you click yourself anyway after that, the Browser Lister doesn't learn about it.

### 7.7 Listing on two devices at once

1. On both devices (or Chrome profiles), sign in on the Dashboard with the **same** Cash Lister account.
2. On both, check that the sidebar shows "Marketplace: amazon.com → ebay.com", that amazon.com shows your US delivery address and dollar prices, and that you're signed in to ebay.com – with the eBay account the listings should go to.
3. On both, open the Browser Lister, set "Products from" to "Product database", enter the target number and click "Start".
4. Each device takes different products; the ones being worked on show on the "Product database" page as "In progress" with the device.
5. Each device has its own status report. If you also want to see on one device's Dashboard what the other is listing, switch on "This device is a server" on the other device in Settings (tab "eBay & Business Policies", card "Server mode"); it then also counts under "Listed today".

**Not confirmed:** whether eBay treats several simultaneous runs on one eBay account differently (e.g. with more security checks).

## 8. What happens during a run

### 8.1 Order of steps for each product

1. **Taking the product:** A parallel pass takes the top free product from the source. With the product database, it's "In progress" from now on.
2. **Product reservation (Competitor scanner only):** The extension checks whether the product can be reserved for you (see [section 19](#19-product-reservation-while-listing)). If it's already reserved by another customer, the product ends here. Products from the product database have been reserved for you since the import.
3. **Amazon tab:** The amazon.com product page opens in the background. The checks from [section 9](#9-checks-on-the-amazon-page-before-listing-buy-boxfba-and-more) run there. Then the extension calculates the price, has the title created and loads the title image.
4. **eBay tab, listing start page (search field for the product):** The extension enters a search term (the Amazon title) and clicks Continue.
5. **eBay's product-matching page:** If switched on, the image check (duplicates), then condition "New", take eBay's category suggestion, Continue.
6. **eBay listing form:** images, title, item specifics, price, custom label, brand, description, ad option and so on (sections 10–17).
7. **Submitting:** fee check, then a click on eBay's list button (if "Submit listing automatically" is on).
8. **Result:** Success or error goes into the status report, the counters move on, the tabs are closed (always on success, on errors depending on "Close error tabs"). With the product database, the product leaves the list (see [6.3](#63-what-happens-to-the-product-after-listing)).

### 8.2 Time limits

- **Amazon part:** The Amazon page may take up to about 4 minutes to load. After that, the extension waits up to about another 4 minutes for the result of the checks, the title and the title image. If nothing arrives by then, the product counts as failed ("Listing failed – no usable answer from the Amazon page" or a specific AI error, see [section 23](#23-the-status-report-and-all-messages)).
- **eBay part:** If the eBay tab reports neither success nor error within 15 minutes, the product counts as failed ("Timed out: no feedback from the listing for 15 minutes").

### 8.3 Where the tabs open

All working tabs open in the background to the right of the Browser Lister tab, in the same window. You can click them and watch. Don't close them by hand while they're working – otherwise the product fails.

### 8.4 The Browser Lister on the Dashboard

On the Dashboard, the "Browser Lister" card in the "Activity" area shows the status. Clicking the card opens the Browser Lister (or jumps to its tab). Everything else about the Dashboard itself is in `references/dashboard.md`.

| Tag at the top right of the card | Meaning |
|---|---|
| "ready" | no run; below it e.g. "37 listed today, 4 failed" and possibly "· Timer: 100 at a time, then 24 hr pause" |
| "running · X of Y" | run active; below it "Running since … · X listed, Z failed" |
| "paused" | after "Pause" |
| "waiting for the server" | server pause (see [6.5](#65-when-the-server-cant-be-reached-pause)) |
| "Paused until HH:MM" | timer pause |
| "Paused until HH:MM – tab closed" | timer pause, but the Browser Lister tab is closed; the run ends after the pause |
| "Tab closed" | The Browser Lister tab is closed; below it "Tab closed – the run ends after the current product" |
| "ending" | after "Stop & reset", the last products are still finishing |
| "not reporting" | only for another device in server mode that hasn't reported for a while |

Also on the Dashboard:
- The "Listed today" figure with the history of the last 14 days (this device plus devices in server mode, see [6.4](#64-listing-on-several-devices-at-once)).
- In the "Today" box, the items "Enough products in the database" (e.g. "… ready · a Browser Lister run aims for 100") and "Products listed".
- In the notifications (bell), e.g. "Browser Lister tab closed" with "The run ends after the current product." or "The run ends after the pause."
- If you sign out on the Dashboard while the Browser Lister is running, the Dashboard asks first ("Currently running on this PC: Browser Lister. … Sign out anyway?").

## 9. Checks on the Amazon page before listing (Buy Box/FBA and more)

On the Amazon page, the extension checks each product in order. **The first check that fails ends the product** – it's skipped (counts under "failed") and the message goes into the status report. The German tab titles of the Amazon tab sometimes contain "ZUM LISTEN BESTÄTIGEN" ("confirm to list"); in the Browser Lister that means nothing: the product is simply skipped, you don't need to confirm anything.

| Order | Check | Can be switched off? | Message in the status report |
|---|---|---|---|
| 1 | Amazon shows a security check | – | (none of its own; see [section 22](#22-security-checks-captcha-on-amazon-and-ebay)) |
| 2 | The page is a real product page (with an image area) | no | "Product page doesn’t exist" |
| 3 | The product has already been listed successfully from this Chrome profile | no | "Product is already listed (duplicate)" |
| 4 | A word from your blacklist in the title, description, bullet points or values of the product information | via the list (empty = no check) | "Product contains a blacklisted word: …" |
| 5 | The page's ASIN matches the link (Amazon didn't redirect to another product) | no | "ASIN and address (URL) don’t match" |
| 6 | Minimum order quantity greater than 1 | no | "Product has a minimum order quantity" |
| 7 | In stock (and delivery time not too long) | no | "Product is out of stock" |
| 8 | No item with "free international delivery" | no | "Product ships internationally" |
| 9 | Shipped by Amazon (Buy Box) | yes: "FBA only" | "Not shipped by Amazon (shipping: …)" or "Shipper not recognizable on the product page" |
| 10 | Free shipping in the Buy Box (on amazon.com judged by Prime) | no | "Product has no free shipping" |
| 11 | Not a used offer | no | "Product is used" |
| 12 | Amazon price not above "Max price" | yes: switch next to "Max price" | "Amazon price too high (filter “Max price”)" |
| 13 | Amazon price not below "Min price" | yes: switch next to "Min price" | "Amazon price too low (filter “Min price”)" |
| 14 | Seller is based in China/Hong Kong | yes: "Chinese sellers only" (default off) | "Not a Chinese seller" |

Then come the title and image – errors there: see [section 10](#10-title) and [23](#23-the-status-report-and-all-messages).

**On amazon.com the extension also checks the delivery address and currency.** If they're wrong, the whole run stops – see [9.9](#99-delivery-address-and-currency-on-amazoncom).

Where the switches are: Settings, tab "Product filters". Card "When listing" (small text next to the heading: "applies in the Browser Lister and the CSV Lister") with "FBA only", "Chinese sellers only", "List as unbranded" and "Image check against other sellers' listings" ("Copy GPSR details" is hidden on US accounts). "List as unbranded" decides whether the brand is "Unbranded" or the real brand from Amazon (see [section 12](#12-item-specifics)). Card "Amazon filters" (small text: "each filter has its own switch") with "Max. extended delivery time", "Min. stars", "Min. reviews", "Min. stock quantity", "Min price", "Max price" and "Sold by Amazon only". Card "Blacklist".

### 9.1 FBA only – the Buy Box check

- **Where:** Settings → tab "Product filters" → card "When listing" → "FBA only" (small text below: "Amazon must be the shipper").
- **Default:** on.
- **What is checked:** Who **ships** according to the Buy Box:
  - Amazon ships, a merchant sells → passes.
  - Amazon ships and sells → passes.
  - The merchant ships itself → fails: "Not shipped by Amazon (shipping: <merchant>)".
- If the extension finds no shipper information on the page, it reports "Shipper not recognizable on the product page" and skips the product.
- **Off:** No shipping check; products are listed regardless of the shipper.
- This is about Amazon shipping, **not** about Prime (Prime matters for the free-shipping check, see [9.7](#97-free-shipping-international-used-minimum-quantity)).

### 9.2 Chinese sellers only

- **Where:** Settings → tab "Product filters" → card "When listing" (small text below: "discards all others").
- **Default:** off.
- **What happens:** The extension briefly opens the Amazon seller page of the Buy Box seller in its own tab and reads the country of the business address. Only "CN" or "HK" passes.
- If Amazon sells itself, that counts as **not** Chinese → "Not a Chinese seller".
- Together with "FBA only", both conditions must be met.
- If the seller page can't be read, the seller counts as not Chinese.

### 9.3 Copy GPSR details (not on ebay.com)

- GPSR is an EU product safety rule. On US accounts, the "Copy GPSR details" switch is **hidden** in Settings, and Cash Lister enters no GPSR details on ebay.com – even if the switch was on before. Products aren't skipped because of missing GPSR details.
- The line "Currently: …" on the Browser Lister page may still show "GPSR on" or "GPSR off"; on ebay.com this has no effect.

### 9.4 Min price and Max price

- **Where:** Settings → tab "Product filters" → card "Amazon filters" → "Min price" and "Max price" (each "in $"), each with its own on/off switch on the right. When the switch is off, the number field is grayed out.
- **What is checked is the Amazon price** (your purchase price), not your later eBay price. All amounts are US dollars.
- Both limits also apply when collecting with the Product Grabber.
- **The switch decides whether the limit applies.** A value of 0 or an empty field means: no limit.
- **After restoring settings** (file import or "Fetch settings from server", e.g. on a new computer): the on/off switches of the Amazon filters aren't transferred, only the numbers. Until you open the Settings page, every transferred price above 0 counts as a limit. Open Settings once afterwards and check the switches.

### 9.5 Stock and delivery time (Product is out of stock)

- The extension compares the availability text on the page with a list of known in-stock texts. On amazon.com, an availability text the extension doesn't know counts as in stock in current versions, as long as it doesn't clearly say the item is unavailable.
- A **delivery time that's too long** also leads to "Product is out of stock": if the delivery date shown is further in the future than the number under "Max. extended delivery time" (Settings → tab "Product filters" → card "Amazon filters", "in days", default 20), or if "Extended delivery time" appears on the page.
- As things stand, the listing check uses the number under "Max. extended delivery time" even when the switch next to it is off (if nothing is entered, 20 days apply). The switch definitely affects the Product Grabber. If you want to allow longer delivery times when listing, raise the number – switching the switch off isn't enough. **Not confirmed:** whether this is intended – ask support if in doubt.
- If you see "Product is out of stock (stock text not recognized: “…”)": older versions skipped products whose availability text on amazon.com wasn't recognized. Update Cash Lister. If it keeps happening with products that are clearly available, send support the text in the quotation marks.

### 9.6 What is NOT checked when listing

These settings in the "Product filters" tab, card "Amazon filters", only apply when collecting with the Product Grabber, **not** when listing in the Browser Lister:
- "Min. stars"
- "Min. reviews"
- "Min. stock quantity"
- "Sold by Amazon only" (small text below: "Product Grabber: only takes products sold and shipped by Amazon itself")

When listing, only "Min price", "Max price" and the number under "Max. extended delivery time" from this card count. Shipping by Amazon is checked when listing via "FBA only" (see [9.1](#91-fba-only--the-buy-box-check)).

### 9.7 Free shipping, international, used, minimum quantity

These checks are always active and have no switch:
- "Product has no free shipping": no free delivery found in the Buy Box. On amazon.com, Cash Lister assumes you shop with Prime: unconditional free delivery (e.g. "FREE delivery") or a Prime offer passes. An offer without the Prime badge that only ships free above a minimum order value ("over $…") passes only if the Amazon price reaches that value.
- "Product ships internationally": the delivery is marked "free international delivery".
- "Product is used": the Buy Box is a used offer.
- "Product has a minimum order quantity": Amazon requires a minimum order quantity above 1.

### 9.8 Your blacklist

- **Where:** Settings → tab "Product filters" → card "Blacklist" (small text: "your own list, one word or term per line") → field "My list". One word or phrase per line. Below it "Words: …" with the count. Saved automatically as you type.
- **What is checked:** title, description, bullet points and the **values** of the product information (not their labels) on the Amazon page.
- **How:** Whole words only, upper/lower case doesn't matter. An entry "cap" matches "Cap", but not "Capsule".
- **Result:** The product is skipped ("Product contains a blacklisted word: <entry>").
- Not to be confused with the built-in word filter, which only **removes** words (see [10.4](#104-built-in-word-filter)).

### 9.9 Delivery address and currency on amazon.com

- If amazon.com shows no US delivery address, or prices in euros (or another foreign currency) instead of dollars:
  - The Amazon tab title starts with "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - " ("warning: no US delivery address on Amazon") or "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - " ("warning: Amazon shows euros instead of dollars").
  - The run stops immediately. The message starts with "Browser Lister halted: amazon.com doesn’t deliver to a US address …" or "Browser Lister halted: amazon.com shows prices in euros instead of dollars …" (or "… in a foreign currency instead of dollars …") and tells you what to set ("Deliver to" or "Language & Currency"). It ends with "Then start it again."
  - The product does **not** count as failed. It goes back into the product database (a Competitor scanner find goes back into the "Found products" list). In the status report it appears with "Note".
- **What to do:** In the Chrome profile you list with, set a US ZIP code on Amazon (top left under "Deliver to") or the currency USD (under "Language & Currency"), and start the Browser Lister again.

## 10. Title

### 10.1 Where the title comes from

- **Products from the product database:** **The AI.** On ebay.com it writes the title in English, without brand or company names, with at most 80 characters.
  - If the AI fails, the extension tries several times. If it still doesn't work: "AI title is empty".
  - With OpenAI, titles always use the model gpt-4o-mini, regardless of what is set under "OpenAI model (for item specifics)".
  - Exception: if "Amazon title instead of AI title" is switched on (Settings → tab "AI & Troubleshooting" → card "AI"), the Amazon title is used as it is (with the brand), shortened to at most 80 characters. The small text below the switch says to also turn off "List as unbranded" in that case, because eBay doesn't allow "Unbranded" for branded goods. The AI still fills in the item specifics, so you still need the AI key.
- **Products from the Competitor scanner:** The competitor's eBay title, cut to 80 characters. No AI.

### 10.2 Length

eBay allows 80 characters. If a title is longer, the extension cuts it to 77 characters and adds "...".

### 10.3 Title contains the word error

If the finished title contains the word "error" (also as part of a word), the extension stops: "Title creation failed".

### 10.4 Built-in word filter

The extension has a built-in list of words and phrases that can cause problems on eBay (e.g. "Original", "Premium", "CE"). These are removed from the **title, description and item specifics** (whole words only, upper/lower case doesn't matter) – the product is still listed. The extension also removes "IP", "CE" and "cert" (any case) when no letter follows – so the word on its own and things like "IP67" or "CE-certified". You can't edit this list yourself.

### 10.5 Changing a title later

The Browser Lister doesn't change existing listings. Change titles directly on eBay.

## 11. Description

### 11.1 Your own template or a plain description

- **Where:** Settings → tab "Description template" → card "Description template (HTML)" (small text: "leave empty = plain description from the product text"). A large text field for HTML code. More about the template in `references/settings.md`.
- **Empty field:** The extension builds a plain description without design: the title in bold, the bullet points as a list, the product description from Amazon.
- **With your own template:** Your template is used and the placeholders are replaced.
- There's no AI description in the Browser Lister; the description always comes from the template and the Amazon data. (The German tab title "Trage KI-Beschreibung ein" – "entering AI description" – is just a name.)

### 11.2 Placeholders

| Placeholder | is replaced by |
|---|---|
| `_TITLE_` | the eBay title |
| `_ORIGINAL_TITLE_` | the original Amazon title |
| `_MAIN_IMAGE_` | the link to the first image already uploaded to eBay |
| `_FEATURES_CONTENT_` | the bullet points from Amazon as a list |
| `_DESCRIPTION_CONTENT_` | the product description from Amazon |
| `_SECTIONS_CONTENT_` | further product info – in the Browser Lister this placeholder currently stays empty |
| `_BEGIN_IMAGE_LIST_` … `_END_IMAGE_LIST_` | an image list; the part between `_BEGIN_IMAGE_ITEM_` and `_END_IMAGE_ITEM_` is repeated for every uploaded image, with `_IMAGE_URL_` as the image link |
| `_BEGIN_x_SECTION_` … `_END_x_SECTION_` | a block that disappears completely when its content is empty (for x: `FEATURES`, `DESCRIPTION`, `SECTIONS`, and also `TABLE`) |
| `_TABLE_CONTENT_` | not listed in the field label; meant for the product information table – but in the Browser Lister it currently also stays empty (so a block `_BEGIN_TABLE_SECTION_` … `_END_TABLE_SECTION_` disappears) |
| `_SPIELZEUG_WARNUNG_` | the place for the toy warning; on ebay.com there is no toy warning, so this placeholder is simply removed (see [11.3](#113-toy-warning-not-on-ebaycom)) |

Example: `_BEGIN_FEATURES_SECTION_<h3>Features</h3>_FEATURES_CONTENT__END_FEATURES_SECTION_` – if the product has no bullet points, the heading disappears too.

The images in the description are the images already uploaded to eBay (eBay image links), not the Amazon images.

### 11.3 Toy warning (not on ebay.com)

- On ebay.com, Cash Lister adds **no** toy warning to the description.
- If `_SPIELZEUG_WARNUNG_` is in your template, the placeholder is simply removed.
- There's no switch for this.

### 11.4 Other rules

- The built-in word filter ([10.4](#104-built-in-word-filter)) also runs over the description.
- If the description is empty after filtering, or can't be written into eBay's editor, the extension aborts the product so no listing goes online without a description: "Description couldn’t be written into the eBay editor: … - listing aborted so it doesn’t go live empty."

## 12. Item specifics

The extension fills in the item specifics in this order:

0. **Clean up pre-filled item specifics:** If eBay has already pre-filled item specifics that contain a word from the built-in word filter ([10.4](#104-built-in-word-filter)), the extension empties those fields first. Tab titles meanwhile: "⏳ Leere Merkmal: …" ("clearing item specific"), then "✅ Sperrbegriffe aus den Artikelmerkmalen entfernt" ("blocked terms removed from the item specifics").
1. **Take eBay's own suggestions:** If eBay shows item specifics in the form that it recognized from the title itself, the extension takes all of them.
2. **AI item specifics** (products from the product database only, only if "Fill in required item specifics with AI" is on): The AI fills matching item specific fields in the form (required fields and further fields; the extension excludes some fields from the start) based on the product data. It doesn't have to fill a field the product text says nothing about. The AI doesn't make up numbers such as UPC, EAN, GTIN, ISBN, MPN or manufacturer part numbers. Tab title: "⏰ KI erstellt die Artikelmerkmale … bitte warten …" ("AI is creating the item specifics … please wait …").
3. **Empty required fields:** If required fields stay empty, the extension enters "Details In Description" (in a field labeled "MPN" with underscores: "Details_In_Description").
4. **Item specifics from the Amazon page:** The product information from Amazon is entered until about 43 item specifics are filled in total. Words from the built-in word filter are removed; item specifics with problematic labels are dropped.
5. **Brand:** While "List as unbranded" is on (Settings → tab "Product filters" → card "When listing"; default on), the extension enters "Unbranded" as the brand. If you switch it off, the real brand from Amazon is entered (small text under the switch: "off = real brand from Amazon as item specific · Browser and CSV Lister"); if Amazon shows no recognizable brand, it stays "Unbranded".
6. **UPC:** "Does not apply".
7. **California warning (Prop 65):** The extension never fills in this item specific.

The extension doesn't fill in fields about personalization or customer reviews itself.

**The switch** is in Settings, tab "Prices & Listing", card "Item specifics (AI)":
- "Fill in required item specifics with AI" – default: on. Turns on filling by the AI (step 2).

For products from the Competitor scanner the switch has no effect; empty required fields always get "Details In Description" there.

**Which AI model:** For the item specifics, the extension uses the model from Settings (tab "AI & Troubleshooting", card "AI", "OpenAI model (for item specifics)", default "gpt-4o-mini — default, low cost"). Only the title always runs on gpt-4o-mini.

## 13. Custom label (SKU)

- **What is entered:** In the eBay field "Custom label (SKU)" the extension enters **its own ID**. It always ends in "==".
- **Why:** That's how the extension later recognizes which Amazon product belongs to your eBay listing – for example the Tracker when it syncs price and quantity.
- **Don't change the custom label of your listings**, otherwise the extension can no longer match the listing to an Amazon product.
- **Field hidden?** If the SKU field is hidden in your eBay form, the extension switches it on itself (tab title "Schalte SKU-Feld ein" – "turning on SKU field"). If that doesn't work, the listing goes online without a custom label – without a message. The extension can't match such a listing to an Amazon product later.
- **Magnifier on the eBay item page:** When you open one of your own listings on eBay, there's a small purple magnifier in front of the title ("Open Amazon product"). Clicking it opens the matching product on amazon.com. The magnifier only appears if eBay shows you the custom label on the page (eBay only shows it to the seller).

## 14. Images

- **Title image (image 1):** The first main image of the Amazon page that can be loaded (large version preferred). If no image at all can be loaded, the Amazon part doesn't reach a result and the product fails after the waiting time ([8.2](#82-time-limits)) with "Listing failed – no usable answer from the Amazon page".
- **More images:** The other main images of the Amazon page (large versions; only if there are fewer than two large ones but more than two small ones, the small ones). The title image isn't uploaded twice. Images that can't be loaded are skipped. Images that are too small are brought up to at least 500 × 500 pixels. The extension sets no fixed maximum; with very many Amazon images it leaves out one or two at the end. **Not confirmed:** how many images eBay accepts in each case.
- **"Upload only one image to eBay"** (Settings → tab "eBay & Business Policies" → card "When posting", default off): only the title image is uploaded.
- **Collage image:** The tooltip on the "Start" button says "plus a collage image when there are four or more photos". For products from the product database with at least four images, the extension tries to create a collage of four product images as image 2. It needs a watermark image for this, and there's no field for it in the interface. Without a watermark, the collage is skipped without an error message. A watermark could only come from an earlier version, an older settings file or a backup. **Not confirmed:** whether one is stored in your installation – ask support if in doubt.
- **Failed uploads:** If eBay reports an upload error on an image, the extension removes the failed images using eBay's option for removing photos with errors and uploads them again – up to two rounds. If images still have errors after that, the listing goes online anyway with the remaining images.

## 15. Price when listing

### 15.1 The calculation

The selling price is based on the **Amazon price** on the product page:

1. **Markup:** selling price = Amazon price + Amazon price × (% markup ÷ 100) + fixed markup.
2. **Price ending:** If the switch next to "Price ending" is on, the price is **rounded up** to the next whole dollar and then (1 − ending) is subtracted.

**Where to set it:** Settings → tab "Prices & Listing" → card "Prices" (small text: "applies when listing and in the Tracker"):
- "% markup" and "Fixed markup ($)".
- "Variable prices (by price range)" – switch it on, then add rules with the "Rule" button. Each rule has the form "from $ … to $ … → … % + $ …"; you delete it with the "Remove rule" button (×) at the end. The rules only apply while the "Variable prices (by price range)" switch is on. If a rule applies to the Amazon price (from–to, both inclusive), it replaces the % and fixed markup. If no rule matches, the general values apply.
- "Price ending" with a number field (default 0.99, allowed 0 to 0.99) and a switch next to it (default on). When the switch is off, the number field is grayed out.

Every change is saved immediately and also takes effect in a running Tracker. One price table applies to all listings.

On a fresh installation, "% markup" starts at 120.

**No currency conversion:** All amounts are US dollars. The extension takes the Amazon price as a number and only adds your markups.

### 15.2 Examples

- Amazon $10.00, 50% markup, $2 fixed → 10 + 5 + 2 = 17.00 → price ending 0.99: round up to 17, minus 0.01 → **$16.99**.
- Amazon $10.00, 50%, $0 fixed → 15.00 → price ending 0.99 → **$14.99**.
- Amazon $12.40, 0% → 12.40 → price ending 0.49: round up to 13, minus 0.51 → **$12.49**.
- Amazon $12.60, 0% → 12.60 → price ending 0.49: round up to 13, minus 0.51 → **$12.49** – so **below** the markup price. With an ending below 0.99, rounding can lower the price slightly.
- Price ending 0 → it only rounds up to whole dollars (12.60 → 13.00).
- Switch next to "Price ending" off → the markup price is used with two decimal places (12.60 → 12.60).

### 15.3 Sales tax and VAT

- The VAT settings ("Show VAT in the listing", "VAT rate") are hidden on US accounts and have no effect on ebay.com, even if they were on before.
- Cash Lister doesn't enter any tax information in the listing. US sales tax is a general eBay matter and not part of Cash Lister.

### 15.4 What is not changed

The Browser Lister doesn't include eBay fees in the price – only your markups count. It doesn't enter a quantity (eBay's pre-filled value applies). **Not confirmed:** which quantity eBay pre-fills for you.

**If Amazon shows no price** (e.g. when the Buy Box only points to other buying options instead of a price): the extension can't calculate a selling price, and the price field in the eBay form stays empty. If "Min price" is switched on, such a product is already skipped on the Amazon page with "Amazon price too low (filter “Min price”)". **Not confirmed:** which message eBay shows when the form is submitted without a price.

### 15.5 Promoted listings (ads)

- If your eBay form offers the option for promoted listings, **the extension always switches it on** and sets the ad rate.
- **Rate:** Settings → tab "Prices & Listing" → card "Listing" → "Ad rate (%)" (default 2.3, field from 2 to 99).
- There's no switch in the extension to turn promoting off completely.

## 16. Condition: always New

### 16.1 How the condition is chosen

- On eBay's product-matching page, the extension always chooses the condition **"New"** on ebay.com.
- **Condition tiles** (e.g. fashion categories with condition tiles instead of a list): the extension chooses the tile "new with tags" or "new with box" and clicks Continue. If it finds neither: "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)".

### 16.2 New: Other settings (hidden on US accounts)

- "New: Other" is not used on ebay.com. The switches "List as “New: Other” (default)" and "List ONLY as “New: Other”", the "New: Other" checkbox in each price rule and the whole "New: Other" card are hidden on US accounts.
- Values saved there earlier stay stored but have no effect on ebay.com.

### 16.3 Condition description

No condition description is entered on ebay.com.

### 16.4 Category

You don't pick the category yourself: the extension takes the first category suggestion eBay offers. **Not confirmed:** which category eBay suggests in each case and whether eBay matches the listing to a catalog product.

## 17. Other things that happen in the eBay form

- **Advanced shipping options:** If eBay shows the button "Switch to advanced options", the extension clicks it.
- **Shipping, payment and return details:** The Browser Lister doesn't set these itself; eBay's pre-filled values apply (for example your business policies). **Not confirmed:** what eBay pre-fills for you – check a finished listing.
- **No scheduled listing time:** The former option "Schedule Listing Time" (put the listing online only at a set time) no longer exists since version 46.0. Listings go online immediately when they're submitted.
- **Listing format check (auction/Buy It Now):** There's no description of this check – contact support if you have questions.
- **No GPSR details and no VAT:** see [9.3](#93-copy-gpsr-details-not-on-ebaycom) and [15.3](#153-sales-tax-and-vat).

## 18. Submitting, insertion fees and success

### 18.1 Insertion fees

- **Where:** Settings → tab "eBay & Business Policies" → card "When posting" → "Post even with an insertion fee" (small text below: "submit automatically even if eBay shows insertion fees above 0"). **Default:** off.
- If eBay shows a fee above 0 in the form summary, the listing is **not** posted while the switch is off. Message: "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)" (the message names the switch slightly differently; it means "Post even with an insertion fee"). This also applies when "Submit listing automatically" is off.
- Switch on: the extension posts even when a fee is shown – you pay the fees to eBay.

### 18.2 Submit listing automatically

- **Where:** Settings → tab "Prices & Listing" → card "Listing". **Default:** on.
- **On:** The extension clicks eBay's list button itself.
- **Off:** The form is filled in completely (tab title "Bereit zum Einstellen!" – "ready to post!") and waits for your click. The extension notices your click and reports the result. Without a click within 15 minutes: "Timed out: no feedback from the listing for 15 minutes". So leave it on for normal runs.

### 18.3 How success is detected

- After the click, the extension waits up to about 20 seconds for eBay to show the success message in the form tab. In addition, eBay's own success page reports success to the extension. Whichever report arrives first counts.
- **Success:** status "listed", message "Listed successfully!", tab title "Angebot eingestellt!" ("listing posted!"), green tab icon. If the extension detects success in the form tab, it reads the link to the new listing and writes it into the "eBay link" column. If the report comes from eBay's success page first, it contains no link – the "eBay link" column then stays empty. So an empty field isn't an error; you'll find the listing in your eBay Seller Hub. **Not confirmed:** how often which of the two ways arrives first.
- **No success:** The extension reads eBay's visible error messages from the page and writes them, together with the page address, into the status report. If it finds none, it says "Listing failed, eBay gives no reason: <address>". Tab title "Einstellen fehlgeschlagen!" ("posting failed!"), red tab icon.

## 19. Product reservation while listing

**Why:** The product reservation prevents several customers from listing the same Amazon product on eBay and competing with each other. If a product is already reserved by another customer, you can't list it. (This is different from "In progress", which prevents two of **your own** devices from listing the same product at the same time, see [section 6](#6-the-product-database-while-listing-taking-products-in-progress-server-outages).)

**Products from the product database:**
1. They're reserved for you as soon as they're imported into the product database. Products that already belong to another customer don't get into your list at all.
2. When listing, the Browser Lister doesn't check each one again – the product is already reserved and "In progress".
3. If the listing is posted successfully, the reservation is confirmed for you.
4. If listing fails, the reservation is released – the product is then free for others again.

**Products from the Competitor scanner:**
1. Finds are reserved for you as soon as the Competitor scanner finds them.
2. When listing, the Browser Lister checks each find again. If it has since been assigned to another customer, the Browser Lister doesn't open any tabs. The status report then shows "failed" with "Product already reserved by another user". It counts under "failed" and is removed from the list.
3. Success confirms, failure releases – as above.
4. Only list scanner finds when the bottom of the sidebar says "Server connected". Without a connection, the product reservation can't check whether another customer already has the product.

**Where you can see the state:**
- **Bottom of the sidebar:** "Product reservation on" (all fine) or "Product reservation off" (not signed in, account disabled or subscription suspended).
- **Settings → tab "eBay & Business Policies" → card "Server & Product reservation"** (small text: "prevents duplicate listings"): a status line, e.g. "● Product reservation: ON (via your sign-in)" (all fine) or "● Product reservation: OFF – no server address set." – **despite the wording, in practice this means: you're not signed in.** Then sign in on the Dashboard and reload the Settings page; don't enter an address yourself. (The text "● Product reservation: OFF – not signed in. NOTHING is being reserved!" also exists, but in current versions it hardly ever appears.) Use the "Check connection" button to test the connection; if it works, it shows "OK – signed in as “…”, … products reserved.". Below it the note "Attention: without sign-in, product reservation is completely off." – so always sign in before you import or list. Only change the "Server address" field if support tells you to.

**If you're unsure whether the product reservation is working:** check it with "Check connection". If the check reports a problem, contact support.

## 20. Avoiding duplicate listings

There are four independent safeguards:

1. **Own duplicate list ("Product is already listed (duplicate)"):** The extension remembers in your Chrome profile the products it has posted successfully. If the same product comes up again, it's skipped. This list only applies to this Chrome profile, you can't view or clear it in the interface, and it's included neither when you export your settings nor in the backup. A product is only added when the extension detects the success itself in the eBay form tab (see [18.3](#183-how-success-is-detected)). **Not confirmed:** whether some successful listings are therefore missing from this list.
2. **Product reservation** against duplicate listings between different customers ([section 19](#19-product-reservation-while-listing)).
3. **"In progress"** against listing the same product on two of your devices at the same time ([section 6](#6-the-product-database-while-listing-taking-products-in-progress-server-outages)).
4. **Image check (optional):** Settings → tab "Product filters" → card "When listing" → "Image check against other sellers' listings" (small text below: "skips products someone else already offers on eBay"). **Default:** off.
   - **How it works:** On eBay's product-matching page, eBay shows comparable listings from other sellers. The extension compares the Amazon main image with up to 8 of these images. If one is (almost) identical, the product is skipped: "Skipped: someone else already offers this Amazon product on eBay (image match, distance N)".
   - **How strict:** The allowed image distance has been fixed since version 46.0 (15; the smaller, the more similar the images must be). There's no field for it any more.
   - If eBay shows no comparable listings or the comparison doesn't work, the product is listed.

In addition, the product database checks against your stored Google Sheets when importing (see `references/finding-products-and-database.md`).

## 21. eBay selling limits

- The Browser Lister **doesn't** show your eBay selling limits (how many listings or what value you've used and how much is allowed).
- If eBay refuses to post, the extension copies eBay's visible error text into the "Message" column. **Not confirmed:** the exact text eBay uses to report a reached selling limit.
- The timer ([5.13](#513-timer-card)) helps spread listing over the day or several days. It only counts successful listings.
- Questions about eBay's limits themselves are answered by eBay; that's general eBay knowledge, not part of Cash Lister.

## 22. Security checks (captcha) on Amazon and eBay

- **Amazon:** If Amazon shows a security check, the extension **can't** solve it for you. Solve it yourself in the Amazon tab: the extension sends its step again as soon as the page has finished loading afterwards, and then continues. This has to happen within the waiting time of the Amazon part ([8.2](#82-time-limits)); otherwise the product counts as failed ("Listing failed – no usable answer from the Amazon page"). With several parallel passes and many checks, that's hardly doable – a smaller number under "Parallel tabs" is better then. **Not confirmed:** whether it always continues after you solve it.
- **eBay:** If eBay shows a security page, solve it yourself in the eBay tab. The extension sends its step again after the page reloads. **Not confirmed:** whether it always continues after that; after 15 minutes at the latest, the product counts as failed.
- If security checks pile up: use a smaller number under "Parallel tabs".

## 23. The status report and all messages

### 23.1 The page

- **Opening it:** In the Browser Lister, click "Status report" at the top right. The tab is called "Cash Lister – Browser Lister status report"; the heading is "Status report", below it "Browser Lister · every product of the current or last run with its result". If the status report is already open, the click jumps there.
- **The list doesn't refresh by itself.** For new entries, reload the page (F5) – also after jumping to the tab that was already open.
- **Empty:** If there's nothing in it yet, the page shows "No entries yet – they appear as soon as a run processes products."
- **"Clear" button** (at the bottom): clears the list immediately (without asking) and reloads the page.
- **It's also cleared** whenever a run starts and by "Stop & reset". Until then it's kept, even after a browser restart.
- The status report only covers this device. Runs on other devices don't appear there.

### 23.2 The columns

| Column | Content |
|---|---|
| "#" | running number |
| "Amazon link" | the product's Amazon link (clickable; long links end with "…", the click still opens the full link) |
| "Status" | "listed" (green) = posted; "failed" (red) = not posted; "Note" = not a product row but a note about the run (e.g. server pause) |
| "Message" | the message or reason |
| "eBay link" | the link to the new eBay listing, if it could be read |

Some rows have an addition to the message with "· format checked: …" or "· format check: no feedback". There's no description of this check – contact support if you have questions.

### 23.3 All messages: meaning and what to do

If you chose Claude as the AI provider, the AI messages below start with "Claude" instead of "OpenAI".

**Success**

| Message | Meaning | What to do |
|---|---|---|
| "Listed successfully!" | Listing is posted | nothing |

**Notes about the run** (status "Note", without an Amazon link)

| Message | Meaning | What to do |
|---|---|---|
| "Server unreachable – Lister paused, it continues on its own." (possibly with "(product database not ready yet)." or "(HTTP …).") | The run is waiting for the server | nothing; if it takes long, contact support ([6.5](#65-when-the-server-cant-be-reached-pause)) |
| "Server reachable again – Lister continues (pause about N min)." | The pause is over | nothing |
| "Browser Lister stopped: … Then start it again." | Run ended early (signed out, session expired, account disabled, subscription suspended, request rejected) | see the table in [6.6](#66-signed-out-account-disabled-or-subscription-suspended-during-a-run) |
| "Browser Lister halted: amazon.com doesn’t deliver to a US address … Then start it again." | amazon.com shows no US delivery address | set a US ZIP code under "Deliver to" on Amazon, start again ([9.9](#99-delivery-address-and-currency-on-amazoncom)) |
| "Browser Lister halted: amazon.com shows prices in euros instead of dollars … Then start it again." (or "… in a foreign currency …") | amazon.com doesn't show dollar prices | set the currency USD under "Language & Currency" on Amazon, start again ([9.9](#99-delivery-address-and-currency-on-amazoncom)) |

**Before the tabs open**

| Message | Meaning | What to do |
|---|---|---|
| "Product already reserved by another user" | Another customer has this product (only for Competitor scanner finds) | nothing; the product isn't for you |
| "Aborted: …" | An unexpected error while opening the tabs or during the process; the reservation was released | import the product again and retry; if it happens often, contact support |

**On the Amazon page** (see also [section 9](#9-checks-on-the-amazon-page-before-listing-buy-boxfba-and-more))

| Message | Meaning | What to do |
|---|---|---|
| "Product page doesn’t exist" | Not a real product page (product gone, page didn't load, error page) | open the link in the browser and check |
| "Product is already listed (duplicate)" | Already listed successfully from this Chrome profile | nothing; intended |
| "Product contains a blacklisted word: …" | A word from your blacklist was found | check the list in Settings if the word wasn't meant |
| "ASIN and address (URL) don’t match" | Amazon redirected to another product/variation | check the link; if needed, import the right variation again |
| "Product has a minimum order quantity" | Minimum order quantity above 1 | nothing |
| "Product is out of stock" | Out of stock, or delivery time longer than "Max. extended delivery time" | try again later if needed; check the limit in Settings |
| "Product ships internationally" | International delivery | nothing |
| "Not shipped by Amazon (shipping: …)" | The merchant ships itself, "FBA only" is on | nothing, or switch off "FBA only" |
| "Shipper not recognizable on the product page" | The extension finds no shipping information in the Buy Box | look at the page yourself; if it happens with many products, contact support |
| "Product has no free shipping" | No free shipping in the Buy Box (on amazon.com: no Prime offer and no free delivery for this price) | nothing |
| "Product is used" | The Buy Box is a used offer | nothing |
| "Amazon price too high (filter “Max price”)" | Amazon price above "Max price" | check the "Max price" switch/value ([9.4](#94-min-price-and-max-price)) |
| "Amazon price too low (filter “Min price”)" | Amazon price below "Min price" (or Amazon shows no price) | check the "Min price" switch/value |
| "Not a Chinese seller" | "Chinese sellers only" is on, the seller isn't from CN/HK | nothing, or switch off the filter |
| "not signed in" (plus, in the Amazon tab, the box "Not signed in - please sign in on the Dashboard.") | Your sign-in was lost during the run (also: account disabled, subscription suspended) | sign in again on the Dashboard, start the run again |
| "AI title is empty" | The AI didn't deliver a title even after several attempts | check your OpenAI key, OpenAI credit and account ([26](#26-problems-and-solutions)) |
| "Title creation failed" | The title contained the word "error" | try again |
| "Listing failed – no usable answer from the Amazon page" | The Amazon tab didn't deliver a result within the waiting time ([8.2](#82-time-limits)) (page doesn't load, no image could be loaded, security check not solved, AI too slow, unexpected error) | open the link yourself and check; try again |
| "OpenAI credit used up: there is no credit left on the OpenAI account. Please top up under Billing at platform.openai.com." | appears instead of the message above when this AI error occurred shortly before | top up your OpenAI credit |
| "OpenAI: API key invalid or expired – please check it (Settings → AI → “OpenAI API key”)." | same, wrong key | enter the key again in Settings |
| "OpenAI: rate limit (too many requests) – wait a moment and try again." | same, too many requests | smaller number under "Parallel tabs", try again later |
| "OpenAI did not answer within 90 seconds." | same, no answer | try again later |
| "OpenAI unreachable: …" / "OpenAI <number>: …" | same, other AI error | check your internet connection, try again later |

**On eBay**

| Message | Meaning | What to do |
|---|---|---|
| "Skipped: someone else already offers this Amazon product on eBay (image match, distance N)" | The image check found an identical listing | nothing; or switch off "Image check against other sellers' listings" |
| "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)" | With condition tiles, neither "new with tags" nor "new with box" was found | nothing; the product doesn't fit ([16.1](#161-how-the-condition-is-chosen)) |
| "Not listed: error while filling in the eBay form (step “…"): …" | Something went wrong while filling in the form; the step is named in the message | try again; if it happens often at the same step, send the message to support |
| "Description couldn’t be written into the eBay editor: … - listing aborted so it doesn’t go live empty." | Description empty or not accepted | check the template (empty after the word filter?); try again |
| "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)" | eBay shows an insertion fee above 0 | check the fee on eBay; if needed, switch on "Post even with an insertion fee" in Settings ([18.1](#181-insertion-fees)) |
| Other messages starting with "Not listed:" that mention the listing format, "auction" or "Buy It Now" | There's no description of this check – contact support if you have questions. | contact support |
| eBay's own error text + page address | eBay refused to post | read the text; look in the eBay tab (switch off "Close error tabs" for that) |
| "Listing failed, eBay gives no reason: <address>" | No success page after the click, no readable error text | look for the listing in your eBay Seller Hub (it may have been posted after all, or saved as a draft); try again |
| "eBay error page - listing not created" | eBay showed an error page of the listing form | try again |
| "eBay server error (upstream connect error) - listing not created" | eBay page with a connection error | try again later |
| "Timed out: no feedback from the listing for 15 minutes" | The eBay part reported no result for 15 minutes | see [Problems and solutions](#26-problems-and-solutions): eBay sign-in, security check, "Submit listing automatically" |

### 23.4 Old messages (up to version 45.5) and their current names

Since version 46.0 the messages are worded differently. If someone sends you a screenshot from an older version, this table helps:

| Up to 45.5 | Current |
|---|---|
| "itemListed" / "itemFailed" (Status column) | "listed" / "failed" |
| "Item Listed Successfully!" | "Listed successfully!" |
| "Page doesnt exist" | "Product page doesn’t exist" |
| "Item is duplicate" | "Product is already listed (duplicate)" |
| "Item contains blacklisted word: …" | "Product contains a blacklisted word: …" |
| "ASIN and URL are not the same" | "ASIN and address (URL) don’t match" |
| "min order qty item" | "Product has a minimum order quantity" |
| "Item is not in stock" | "Product is out of stock" |
| "Item is international" | "Product ships internationally" |
| "Item doesnt have free shipping" | "Product has no free shipping" |
| "Item is used" | "Product is used" |
| "Price is too high" / "Price is too low" | "Amazon price too high (filter “Max price”)" / "Amazon price too low (filter “Min price”)" |
| "Not a Chinese seller" | "Not a Chinese seller" |
| "Title is undefined" | "AI title is empty" |
| "Title generation error" | "Title creation failed" |
| "Auto listing failed" | "Listing failed – no usable answer from the Amazon page" |
| "Condition Grading Error, not supported" | "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)" |
| "insertion fees" | "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)" |
| "Item Failed to List! <address>" | "Listing failed, eBay gives no reason: <address>" |
| "Ebay Error Page" | "eBay error page - listing not created" |
| "upstream connect error or disconnect/reset before headers. …" | "eBay server error (upstream connect error) - listing not created" |
| "timeout: no response after 15 minutes" | "Timed out: no feedback from the listing for 15 minutes" |

## 24. Tab titles and tab icons while listing

The title of the working tabs shows where the extension is right now. That helps you find a step that's stuck. **These tab titles are always in German**, even when Cash Lister's own pages are in English. The tables below give the meaning. When you tell support where a run got stuck, copy the tab title as it is.

**Amazon tab – warnings as soon as the page loads:**
As soon as an Amazon product page loads (even when you're browsing yourself), the extension puts notes in front of the tab title:

| Tab title starts with | Meaning |
|---|---|
| "WARNUNG! KEIN PRIME - ZUM LISTEN BESTÄTIGEN -" | no Prime |
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" | out of stock |
| "WARNUNG! LIEFERZEIT VERLÄNGERT - ZUM LISTEN BESTÄTIGEN -" | extended delivery time |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN -" | no free shipping |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN -" | used |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN -" | international shipping |
| "WARNUNG! MINDESTBESTELLMENGE … - ZUM LISTEN BESTÄTIGEN -" | minimum order quantity |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN -" | ASIN doesn't match the address |
| "⚠️ BLACKLIST-WORT GEFUNDEN: …" | blacklist word found (briefly, the tab title may show only the word found) |
| "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - " | no US delivery address on amazon.com – the run stops ([9.9](#99-delivery-address-and-currency-on-amazoncom)) |
| "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - " | amazon.com shows euros instead of dollars – the run stops ([9.9](#99-delivery-address-and-currency-on-amazoncom)) |

Apart from the last two, these notes alone don't mean the product will be skipped – "KEIN PRIME", for example, isn't a separate listing check. What counts is what the status report says.

**Amazon tab – during the checks and afterwards:**

| Tab title | Meaning |
|---|---|
| "Prüfe chinesischen Verkäufer..." | checking the seller (with "Chinese sellers only") |
| "Auto-Listing - <ASIN>" | the checks up to the seller check have passed |
| "Auto-Listing - KI-Titel wird erstellt...- <ASIN>  KI-Titel wird erstellt..." | the AI title is being created |
| "Auto-Listing - <ASIN>  Erstelle Bild..." | the title image is being loaded |
| "Wird bei eBay gelistet: <title> - <ASIN>  ..." | Amazon part done, eBay part starting (tab icon: arrow) |

**Amazon tab – titles where the product is skipped** (each with a warning icon, a skull for the blacklist; "ZUM LISTEN BESTÄTIGEN" means nothing here, you don't need to confirm anything):

| Tab title starts with | Message in the status report |
|---|---|
| "WARNUNG! SEITE EXISTIERT NICHT" | "Product page doesn’t exist" |
| "WARNUNG! SCHON GELISTET (DUPLIKAT) - ZUM LISTEN BESTÄTIGEN -" | "Product is already listed (duplicate)" |
| "⚠️ WARNUNG! PRODUKT ENTHÄLT BLACKLIST-WÖRTER (…) - ZUM LISTEN BESTÄTIGEN -" | "Product contains a blacklisted word: …" |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN -" | "ASIN and address (URL) don’t match" |
| "ÜBERSPRUNGEN! Mindestbestellmenge" | "Product has a minimum order quantity" |
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" | "Product is out of stock" |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN -" | "Product ships internationally" |
| "WARNUNG! NICHT FBA - ZUM LISTEN BESTÄTIGEN -" | "Not shipped by Amazon (shipping: …)" or "Shipper not recognizable on the product page" |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN -" | "Product has no free shipping" |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN -" | "Product is used" |
| "WARNUNG! PREIS ZU HOCH - ZUM LISTEN BESTÄTIGEN -" | "Amazon price too high (filter “Max price”)" |
| "WARNUNG! PREIS ZU NIEDRIG - ZUM LISTEN BESTÄTIGEN -" | "Amazon price too low (filter “Min price”)" |
| "WARNUNG! KEIN CHINESISCHER VERKÄUFER - ZUM LISTEN BESTÄTIGEN -" | "Not a Chinese seller" |
| "Auto-Listing - <ASIN>  FEHLER! Titel ist leer!" | "AI title is empty" |
| "Auto-Listing - <ASIN>  FEHLER! Titel-Erstellung fehlgeschlagen!" | "Title creation failed" |
| "Auto-Listing - <ASIN>  FEHLER! Nicht angemeldet!" | "not signed in" |

**eBay tab:**

| Tab title | Meaning |
|---|---|
| "eBay-Produktsuche", "eBay-Produktsuche - Start", "eBay-Produktsuche - Start - Suchbegriff wird ermittelt", "eBay-Produktsuche - Suchbegriff eingetragen", "eBay-Produktsuche - fertig" | listing start page; the search term is being entered |
| "eBay-Produktsuche - Titel fehlt im Suchfeld, neuer Versuch" | the first attempt didn't take; the extension enters the title again |
| "eBay: Produkt zuordnen" | product-matching page (image check, condition, category) |
| "Skript eingefügt" | filling in the form is about to start |
| "⏳ Leere Merkmal: …", "✅ Sperrbegriffe aus den Artikelmerkmalen entfernt" | pre-filled item specifics with filtered words are being emptied |
| "Lade ausgewähltes Bild hoch", "Lade Bilder hoch", "Lade Sammelbild hoch!", "Lade Bild x/y zu eBay hoch", "Bilder hochgeladen" | images are being uploaded (including the collage) |
| "Produkt wird eingetragen", "Knopf „Mehr anzeigen“ gefunden" / "… geklickt" | the form is being opened up ("show more" button) |
| "Trage Titel ein" | entering the title |
| "Trage Artikelmerkmale ein", "⏰ KI erstellt die Artikelmerkmale … bitte warten …", "⏳ Merkmal „…“: …" / "✔️ Merkmal „…“: …" / "❌ Merkmal „…“: …", "⏳ Eigenes Merkmal „…“: …" | item specifics (in progress / done / failed, custom item specific) |
| "⏳ Schließe Dialoge" / "⏳ Dialoge noch offen" / "✔️ Dialoge geschlossen" | closing eBay dialogs |
| "Trage UPC/EAN ein" | entering the UPC |
| "Trage Preis ein" | entering the price |
| "Schalte SKU-Feld ein", "Trage SKU ein" | turning on and filling in the custom label (SKU) |
| "Trage KI-Beschreibung ein", "Beschreibung: warte auf eBay-Speicherung", "Beschreibung: geschrieben" | description (the name says "AI description", but the description comes from your template, not from the AI) |
| "Richte Anzeige ein (Promoted Listing)" | setting up the promoted listing |
| "Wechsle zu den erweiterten Versandoptionen" | switching to the advanced shipping options |
| "Bereit zum Einstellen!" | filled in completely, ready to post |
| "Angebot eingestellt!" (green icon) | posted |
| "Einstellen fehlgeschlagen!" (red icon) | not posted (also on eBay's error page of the form) |
| "Beschreibung fehlgeschlagen", "Abgebrochen: Fehler beim Ausfuellen" | aborted |
| "Nicht eingestellt: kein Sofort-Kaufen" | belongs to the listing format check ("not posted: no Buy It Now"). There's no description of this check – contact support if you have questions. |

While the extension is working, the tab shows an animated icon.

## 25. FAQ

**Where is the Bulk Lister?**
Since version 46.0 it's called "Browser Lister". You open it from the Dashboard ("Browser Lister" card) or the sidebar ("Browser Lister" in the "Work" group).

**How many products can I list at once?**
As many as are free in the source. Under "How many listings" you set the number of successful listings; there's no fixed upper limit in the Browser Lister. How much eBay allows you depends on your eBay account.

**Why did products disappear from my product database?**
Every product the run works on leaves the product database – successful ones because they're now on eBay, failed ones because they couldn't be listed (you'll find those in the status report). Products the run only took but hadn't worked on yet go back when you stop or when the run ends. If a Browser Lister is running on another of your devices, it takes products too, of course.

**What does "In progress" mean?**
A device (or the CSV Lister) has just taken the product for listing. Other devices don't get it in the meantime. See [section 6](#6-the-product-database-while-listing-taking-products-in-progress-server-outages).

**Can I list on several computers at the same time?**
Yes, with the same account and the same product database. Each device gets different products. See [7.7](#77-listing-on-two-devices-at-once).

**What happens if the server goes down while I'm listing?**
The Browser Lister pauses and continues on its own as soon as the server is back. See [6.5](#65-when-the-server-cant-be-reached-pause).

**Why did the run use up more products than listings were created?**
Failed products don't count as listings; the run takes replacements until the number is reached.

**Where are "Standard-List (0.2)" and "Start without AI"?**
They no longer exist since version 46.0. There's only "Start"; for products from the product database the title comes from the AI (or, with "Amazon title instead of AI title", from Amazon – see [10.1](#101-where-the-title-comes-from)).

**Can I list without AI?**
Only products from the Competitor scanner: they take the competitor's title. Products from the product database always need an AI key – even with "Amazon title instead of AI title", the AI still fills in the item specifics.

**Does listing cost anything?**
Cash Lister charges nothing per listing; it's a monthly subscription. AI costs go through your own OpenAI account; eBay fees are paid to eBay. For the Cash Lister subscription see `references/account-and-installation.md`.

**Do I need an OpenAI key?**
For products from the product database, yes (or a Claude key, if you chose Claude as the AI provider). For Competitor scanner finds, no.

**Is there a toy warning in my listings?**
No. On ebay.com, Cash Lister adds no toy warning. A `_SPIELZEUG_WARNUNG_` placeholder in your template is simply removed.

**Can I switch off promoted listings?**
Not in the extension. If eBay offers the option, the extension switches it on and sets the rate from "Ad rate (%)".

**Which brand is entered?**
With "List as unbranded" on (default): "Unbranded". With the switch off: the real brand from Amazon, if one can be recognized. See [section 12](#12-item-specifics).

**Why is there such a strange string in the custom label?**
That's Cash Lister's ID (it ends in "=="). The extension needs it to match your listing to the Amazon product. Don't change it. See [section 13](#13-custom-label-sku).

**Can I choose the category myself?**
No. The extension takes eBay's first category suggestion.

**Can I set the quantity?**
Not in the Browser Lister; eBay's pre-filled value applies.

**Why "New" and never "New: Other"?**
On ebay.com, Cash Lister always lists in the condition "New". The "New: Other" settings are hidden on US accounts. See [section 16](#16-condition-always-new).

**Where are "Schedule Listing Time" and "Optimize for slow computers"?**
Both no longer exist since version 46.0. Listings go online immediately. To spread listing over the day, use the timer ([5.13](#513-timer-card)). If your computer is too slow, set a smaller number under "Parallel tabs".

**Where do I set the "allowed image distance" for the image check?**
Nowhere any more – it's been fixed since version 46.0. You switch the image check itself on or off in Settings ([section 20](#20-avoiding-duplicate-listings)).

**Does it keep going if I close Chrome?**
No. The run ends and doesn't restart by itself. The next time you open it, "Start" is usually grayed out because the page remembered "running": press "Stop & reset" in the Browser Lister and start again. Products from the product database that were "In progress" when you closed Chrome become free again by themselves after a while ([6.3](#63-what-happens-to-the-product-after-listing)). **Not confirmed:** what happens if the computer goes to sleep during a run.

**May I reload the Browser Lister page (F5) during a run?**
Yes. The run continues as long as the tab itself stays open. Only closing it stops new products from being taken. If the run was paused, "Start" is active again after reloading – still use "Resume" to continue (see [5.14](#514-which-buttons-work-when)).

**Can I work on the computer during a run?**
Yes, but leave the Browser Lister tab and the working tabs alone. Ideally use a separate Chrome window for the Browser Lister.

**Can I run several Browser Lister tabs at the same time?**
Not in the same Chrome profile. The extension only knows one run at a time there: counters, status report and settings exist only once. That's why clicking "Browser Lister" jumps to the tab that's already open. To list faster, raise "Parallel tabs" – or list on a second device ([7.7](#77-listing-on-two-devices-at-once)).

**Are my Browser Lister settings backed up?**
Source, "How many listings", "Parallel tabs", the timer (checkbox and hours) and "Close error tabs" are among the settings that are included when you export to a file and that are backed up on the server when you're signed in (Settings → tab "Backup"). Counters and the status report aren't backed up. The AI key only goes into the export file, not to the server.

**Is the listing put online immediately?**
Yes, if "Submit listing automatically" is on and eBay doesn't show an insertion fee (or "Post even with an insertion fee" is on).

**Why do I so often get "Amazon price too high (filter “Max price”)" although I didn't set a limit?**
Check the switch and the value next to "Max price"; after restoring settings, every transferred price counts as a limit until you open the Settings page once. See [9.4](#94-min-price-and-max-price).

**What happens with a product another customer already has?**
Products from the product database don't get into your list in the first place. Finds from the Competitor scanner aren't even opened: "Product already reserved by another user".

**Can I have failed products retried automatically?**
No, see [7.5](#75-trying-failed-products-again).

**How do I see my eBay selling limits?**
Not in the Browser Lister at all – only on eBay itself.

**Can I list a single product directly from the Amazon product page?**
No. Listing is done through the Browser Lister. For a single product: paste the amazon.com link or the ASIN into the "Add links" card on the "Product database" page, click "Add to database", then start the Browser Lister with "How many listings" set to 1. Make sure the product is at the top of the order ("Sort order" "Newest first"), otherwise the run takes another one. If another device or the CSV Lister is currently working from the same product database, it may already be "In progress" there – then your run gets a different product.

**Do "Min. stars", "Min. reviews" and "Min. stock quantity" also apply when listing?**
No, only when collecting with the Product Grabber. See [9.6](#96-what-is-not-checked-when-listing).

**Do I have to click "Save" in Settings?**
No. Every change is saved as soon as you leave the field (switches immediately, the blacklist as you type). "Save" only shows the message "Settings saved".

**Why are Cash Lister's pages in German?**
Settings → tab "Appearance" → "Language": choose "Automatic (by country)" (English for a US account) or "English". Tabs that are already open switch after a reload. The titles of the Amazon and eBay working tabs stay German ([section 24](#24-tab-titles-and-tab-icons-while-listing)).

**Which version do I have?**
The bottom of the sidebar shows "Version …".

## 26. Problems and solutions

**"Start" is grayed out although no run is going.**
The page thinks a run is still going (e.g. after a browser crash or after "Resume" without a run). Solution: click "Stop & reset". If the run has just ended normally, reloading (F5) is enough.

**Clicking "Start" – message "Not signed in or account disabled - please sign in on the Dashboard."**
You're not signed in, your account is disabled or your subscription is suspended. Look at the bottom of the sidebar ("Not signed in", "Account disabled" or "Subscription suspended") and sign in on the Dashboard or sort out the subscription. If signing in doesn't work, contact support. Note: a version that's too old can't sign in – update with update.bat first and restart Chrome completely (see `references/account-and-installation.md`).

**Message "Not signed in or session expired - please sign in on the Dashboard, then start."**
Your sign-in is no longer valid. Sign in again on the Dashboard, then click "Start" again.

**Message "Server unreachable - the product database is on the server. Please start again later."**
The server isn't answering right now. Try again later. If it stays that way, contact support.

**Message "All … products in the database are in progress right now - …"**
All remaining products are currently on another of your devices or in the CSV Lister. Wait until they're done there, or collect new products. On the "Product database" page, the "In progress" column shows which device has them.

**Message "The product database is empty - collect products first." or "The Competitor scanner hasn’t found anything yet."**
The chosen source is empty. Import or scan products first, or choose the other source under "Products from".

If you do see products on the "Product database" page but "? available" appears next to "Products from": the extension got no internal answer, and "Start" currently still reports "empty". Reload the page (F5) and start again; if that doesn't help, restart Chrome completely.

**Next to "Products from" it says "⚠ Server unreachable – Lister paused, it continues on its own."**
The run is waiting for the server. You don't need to do anything; it continues by itself. If it takes long, contact support. See [6.5](#65-when-the-server-cant-be-reached-pause).

**The run ended with "Browser Lister stopped: …".**
See the table in [6.6](#66-signed-out-account-disabled-or-subscription-suspended-during-a-run): sign in again or sort out the subscription, then start again.

**The run ended with "Browser Lister halted: amazon.com …".**
amazon.com shows no US delivery address or no dollar prices in this Chrome profile. Set a US ZIP code under "Deliver to" or the currency USD under "Language & Currency" on Amazon and start again. See [9.9](#99-delivery-address-and-currency-on-amazoncom).

**Nothing happens after starting, no tabs open.**
1. Check whether "listed successfully"/"failed" go up, and look at the status report (reload the page).
2. Is there a server message next to "Products from"? Then the run is waiting for the server ([6.5](#65-when-the-server-cant-be-reached-pause)).
3. If the first Competitor scanner finds were recorded right away as "Product already reserved by another user", the extension opens no tabs for them.
4. Is the timer in a pause right now (status line "😴 Sleeping – …")? Then the run is waiting.
5. Otherwise: reload the page, "Stop & reset", start again.

**Every product fails with "Timed out: no feedback from the listing for 15 minutes".**
Common causes:
1. You're not signed in to ebay.com in this Chrome profile → sign in to ebay.com. There's no separate message for this.
2. "Submit listing automatically" is off and nobody clicks → switch it on in Settings.
3. eBay shows a security check → solve it in the eBay tab, use a smaller number under "Parallel tabs".
4. The account's country isn't USA → check that the sidebar shows "Marketplace: amazon.com → ebay.com" and that you're signed in to ebay.com (not another eBay site). If the country is wrong, contact support.
5. eBay shows a general error page in the working tab (not the form's error page) – there's no separate message for that either, only the timeout. Look in the tab and try again later.
6. To see where it's stuck: switch off "Close error tabs", list 1 product with "Parallel tabs" set to 1 and watch the eBay tab's title ([section 24](#24-tab-titles-and-tab-icons-while-listing)). Tell support the last tab title.

**Every product fails with "AI title is empty".**
The AI isn't delivering a title. In Settings (tab "AI & Troubleshooting", card "AI") check "OpenAI API key (for title generation)", your credit and your OpenAI account. Typical after switching computers or after "Fetch settings from server": the key isn't backed up on the server and is then missing – enter it again. Without a working AI you can only list finds from the Competitor scanner.

**Many products fail with "Listing failed – no usable answer from the Amazon page".**
The Amazon part isn't delivering a result. Open one of the links from the status report yourself: does Amazon show a security check, an error page, or does the page load very slowly? Use a smaller number under "Parallel tabs". If it stays that way, contact support.

**Many products fail with "Not shipped by Amazon (shipping: …)".**
That's the "FBA only" filter (default on). Either import products shipped by Amazon, or switch the filter off in Settings (tab "Product filters").

**Many products fail with "Shipper not recognizable on the product page".**
The extension finds no shipping information in the Buy Box. Open a link yourself and see whether the Buy Box looks normal (e.g. whether there's a buy box at all). If it happens with almost all products, Amazon's page layout may have changed – contact support.

**Many products fail with "Product has no free shipping".**
The extension finds no free delivery in the Buy Box. On amazon.com, Prime offers count as free; an offer without Prime that only ships free above a minimum order value only passes if its price reaches that value ([9.7](#97-free-shipping-international-used-minimum-quantity)). Make sure you're signed in to amazon.com with a US delivery address. This check can't be switched off. **Not confirmed:** whether what Amazon shows depends on your delivery address or your Amazon sign-in in every case.

**Many products fail with "Product is out of stock" although they look available.**
Check the delivery time: if the delivery date is more days in the future than "Max. extended delivery time" (default 20), the product counts as not in stock. Raise the number in Settings. See [9.5](#95-stock-and-delivery-time-product-is-out-of-stock).

**Many products fail with "Amazon price too high (filter “Max price”)".**
See [9.4](#94-min-price-and-max-price): open Settings, tab "Product filters", card "Amazon filters", check the switch next to "Max price", adjust the value or switch it off.

**Fashion items fail with "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)".**
In categories with condition tiles, the extension looks for the tile "new with tags" or "new with box". If neither exists, the product fails. See [section 16](#16-condition-always-new).

**Many products fail with "Product is already listed (duplicate)" although they're not (or no longer) on eBay.**
The extension's duplicate list permanently remembers successfully posted products in your Chrome profile, even if you've ended the listing on eBay. The list can't be cleared in the interface. **Not confirmed:** how to remove individual entries – contact support.

**"Not listed: eBay charges insertion fees …" on every product.**
eBay shows an insertion fee (e.g. because your free listings are used up). Either sort it out with eBay, or switch on "Post even with an insertion fee" in Settings (tab "eBay & Business Policies", card "When posting") – then you pay the fees.

**Listings have fewer images than on Amazon.**
Images that still have errors on eBay after two retries are dropped; the listing goes online anyway. Use a smaller number under "Parallel tabs". Also check "Upload only one image to eBay" in Settings.

**No collage image is created although the "Start" button promises one.**
For the collage, the extension needs a watermark image, and there's no field for it in the interface. See [section 14](#14-images). Contact support if you have questions.

**The description looks different than expected / is very plain.**
If the field in the "Description template" tab is empty, the extension builds a plain description. Paste your own template there.

**Words are missing from my description.**
The built-in word filter removes terms like "Original", "Premium", "CE" ([10.4](#104-built-in-word-filter)). This can't be switched off.

**The price on eBay doesn't match my calculation.**
Check in Settings (tab "Prices & Listing"): does a variable price rule apply to this Amazon price? Is the price ending switched on, and which ending is set (with endings below 0.99, rounding can lower the price slightly, see [15.2](#152-examples))? Has the Amazon price changed since listing?

**The brand on my listings is "Unbranded" although the product has a brand (or the other way round).**
That depends on "List as unbranded" (Settings → tab "Product filters" → card "When listing"). On = "Unbranded", off = the real brand from Amazon, if one can be recognized. See [section 12](#12-item-specifics).

**The status report shows no new entries.**
The page doesn't refresh by itself – reload it (F5). That also applies if clicking "Status report" only jumped to the tab that was already open.

**The status report is suddenly empty.**
It's cleared at every start and by "Stop & reset", or someone pressed "Clear". Runs on another device only appear in that device's status report.

**"Change" next to the product filters opens Settings, but I don't see the filters.**
The Settings page opens on the "Prices & Listing" tab. Click the "Product filters" tab.

**The timer already shows "… of 100" at start although nothing has been listed yet.**
The round counter carries over between runs. To reset it, untick and re-tick "Timer on", or press "Stop & reset".

**The run waits after restarting although I've only just started.**
The previous timer round was full; the rest of the pause is still running. "Stop & reset" ends the pause.

**A listing was still posted after "Stop & reset".**
Products that were already in the eBay form finish. Close the eBay tab yourself if you don't want that to happen.

**A product stays "In progress" in the product database although no Browser Lister is running.**
This can happen after a Chrome crash or when a report hasn't been sent yet ([6.3](#63-what-happens-to-the-product-after-listing)). Open Chrome on the device shown and stay signed in there; otherwise the product becomes free by itself after a while. How long is shown in the "In progress" column of the product database by the time after "until". Cash Lister requests about 30 minutes for the Browser Lister (extended continuously while it's working), and for the CSV Lister about 1 hour, or up to 7 days for products already in an uploaded file (`references/finding-products-and-database.md`, section 10.9). **Not confirmed:** whether the server always applies exactly these times – contact support if you have questions. How to delete a product that's "In progress" anyway is in `references/finding-products-and-database.md`.

**After an update the Browser Lister behaves strangely (old buttons, wrong language, sign-in doesn't work).**
After every update, close Chrome **completely** and restart it (all windows). If that doesn't help: open `chrome://extensions` and click "Reload" on Cash Lister – this also updates the extension's background service. Then check on the Dashboard whether you're signed in. More in `references/account-and-installation.md`.

**The purple magnifier doesn't appear on my eBay listing.**
It only appears on your own listings when eBay shows you the custom label on the page, and only if the custom label comes from the extension. eBay loads parts of the page later; the extension waits up to 10 seconds.

## 27. What changed in version 46.0

Only relevant if you know Cash Lister from version 45.5 or older (e.g. from older videos or screenshots):

1. **No small window when you click the icon any more.** The Dashboard opens instead. You sign in on the Dashboard. The former popup settings (prices, country, "Auto Submit Listing", ad rate, item specifics by AI) are now in Settings, tab "Prices & Listing".
2. **New name and new look:** Cash Lister has a new logo and a new design with a sidebar. The Bulk Lister is now called **"Browser Lister"**. Modules open in their own tab; if a module is already open, the click jumps there.
3. **Only "Start":** "Opti-List" is now "Start". "Standard-List (0.2)" (listing without an AI title) no longer exists.
4. **Renamed on the Browser Lister page:**

   | Up to 45.5 | Since 46.0 |
   |---|---|
   | "Bulk Poster" / "Bulk Lister" | "Browser Lister" |
   | "Products from:" with "manage" | "Products from" with "Manage" |
   | "Opti-List" | "Start" |
   | "Pause" / "Resume" | "Pause" / "Resume" |
   | "Reset & Terminate" | "Stop & reset" |
   | "Status Report" (page "Bulk List Status", button "Clear") | "Status report" (button "Clear") |
   | "Thread Count:" | "Parallel tabs" |
   | "Listing-Timer" | "Timer" |
   | "Close Errored Listings:" | "Close error tabs" |
   | "Successful Listings" / "Failed Listings" | "listed successfully" / "failed" |

5. **Removed:** "Optimize for slow computers", "Schedule Listing Time" (set time on eBay), the "allowed image distance" field for the image check (now fixed), the second price table for "New: Other" and the long explanation texts in Settings.
6. **Settings reorganized** into tabs, currently "Prices & Listing", "Product filters", "eBay & Business Policies", "Description template", "AI & Troubleshooting", "Backup" and "Appearance". Examples: "Allow automatic listing when eBay shows insertion fees above 0" → "Post even with an insertion fee"; "Only List One Picture on Ebay" → "Upload only one image to eBay"; "Max Extended Delivery Days" → "Max. extended delivery time"; "Minimum/Maximum Price (€)" → "Min price" / "Max price"; "End Price" → "Price ending"; "Promoted Listing Ad Rate" → "Ad rate (%)"; "Auto Submit Listing" → "Submit listing automatically". Everything about it in `references/settings.md`.
7. **Product database on the server:** It now belongs to your account. Several devices see the same list, products being listed are "In progress", the count shows "… available · … in progress". Without the server, the Browser Lister pauses and continues on its own. See [section 6](#6-the-product-database-while-listing-taking-products-in-progress-server-outages).
8. **New start check:** "Start" now also reports "Server unreachable - …", "Not signed in or session expired - …" and "All … products in the database are in progress right now - …".
9. **New messages:** e.g. "Listed successfully!" instead of "Item Listed Successfully!" and "Timed out: no feedback from the listing for 15 minutes" instead of "timeout: no response after 15 minutes". The full comparison is in [23.4](#234-old-messages-up-to-version-455-and-their-current-names).
10. **Dashboard:** shows the Browser Lister's status (e.g. "running · 12 of 100", "waiting for the server", "Tab closed") and "Listed today" (with devices in server mode, also across several devices).
11. **Subscription:** Cash Lister is a monthly subscription. If the subscription is suspended, "Start" doesn't start a run; what happens to a run that's already going is in [6.6](#66-signed-out-account-disabled-or-subscription-suspended-during-a-run). Subscription details: `references/account-and-installation.md`.
12. **CSV Lister for everyone:** All customers now see the CSV Lister (a second lister that uploads to eBay via a CSV file) in the sidebar. It takes its products from the same product database; what it's working on shows there as "In progress" too. It's described in `references/sales-overview-and-csv-lister.md`.

**Already removed in version 45.5:** the listing area at the top of the Amazon product page and "List ASIN" on Amazon search – listing is done only through the Browser Lister. Without your own description template you get a plain description. Automatic captcha solving was removed. On your own eBay listings there's a purple magnifier instead of "Look up this SKU".

Unchanged: the checks on the Amazon page, the steps in the eBay form, the price calculation, the timer and the product reservation.

## 28. What this section can't answer for sure

For these questions, say openly that it isn't confirmed and refer to support:

- Whether the server always applies exactly the "In progress" hold time Cash Lister requests (Browser Lister about 30 minutes). What counts is the time after "until" in the product database.
- Whether eBay treats several simultaneous runs on one eBay account differently.
- How often the "eBay link" column stays empty (that happens when eBay's success page reports success first – an empty field isn't an error).
- Whether some successful listings are missing from the own duplicate list ("Product is already listed (duplicate)"), and how to remove individual entries from it (not possible in the interface).
- What eBay pre-fills for quantity, shipping, payment and returns.
- How many images eBay accepts in each case; whether a collage is created for you (watermark stored?).
- Which category eBay suggests and whether eBay matches a catalog product.
- The exact text eBay uses to report a reached selling limit.
- Whether it always continues after solving a security check on Amazon or eBay.
- Which message eBay shows when a form is submitted without a price (Amazon showed no price).
- Whether the "free shipping" display on Amazon depends on your delivery address or Amazon sign-in in every case.
- Whether the delivery-time limit is intended to apply when listing even with the switch off.
- What effect a run that was paused and then ended only with "Stop & reset" has at the next start in each case.
- What happens if the computer goes to sleep during a run.
- A recommended number for "Parallel tabs" and how long a product takes on average.
- Whether the texts on amazon.com and ebay.com (availability texts, shipping texts, condition tiles) are recognized in every case.
- The listing format check (auction/Buy It Now): there's no description of this check – contact support if you have questions.
- US sales tax, eBay fees and legal obligations in the US: that's general eBay and Amazon knowledge, not part of Cash Lister.

## 29. US marketplace at a glance (amazon.com → ebay.com)

Applies when the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com". Operation, buttons and the flow of the Browser Lister are the same as for every account. Specific to the US:

**Before starting:** In the Chrome profile you list with, be signed in to amazon.com with a US delivery address (top left under "Deliver to", a US ZIP code) and prices in dollars, and signed in to ebay.com. The Browser Lister opens products from the product database on amazon.com; from the Competitor scanner it only gets finds for the US. Links from amazon.de aren't accepted into the product database on a US account.

**Delivery address and currency:** If amazon.com shows no US delivery address or no dollar prices, the run stops immediately with "Browser Lister halted: …". The product doesn't count as failed and goes back into the source. Details in [9.9](#99-delivery-address-and-currency-on-amazoncom).

**Free shipping (Prime):** The check "Product has no free shipping" assumes you shop with Prime ([9.7](#97-free-shipping-international-used-minimum-quantity)).

**Availability text:** An availability text the extension doesn't know counts as in stock in current versions, unless it clearly says the item is unavailable ([9.5](#95-stock-and-delivery-time-product-is-out-of-stock)).

**In the eBay form:**
- **Condition:** always "New". With condition tiles, "new with tags" or "new with box" ([section 16](#16-condition-always-new)).
- **Identifier:** UPC "Does not apply".
- **Brand:** "Unbranded" or the real brand, depending on "List as unbranded" ([section 12](#12-item-specifics)).
- **Title and AI item specifics:** in English.
- **Empty required item specifics** get "Details In Description". The search term on eBay's listing start page is the Amazon title.
- The California warning item specific ("Prop 65") is never filled in.
- **No toy warning** in the description ([11.3](#113-toy-warning-not-on-ebaycom)).
- **No GPSR details, no VAT, no condition description**, even if switches from earlier are still on ([9.3](#93-copy-gpsr-details-not-on-ebaycom), [15.3](#153-sales-tax-and-vat), [16.3](#163-condition-description)).
- **Prices:** all amounts in US dollars, nothing is converted ([section 15](#15-price-when-listing)).

**Language:** Cash Lister's own pages, messages and the status report are in English (Settings → "Appearance" → "Language"); the titles of the working tabs stay German ([section 24](#24-tab-titles-and-tab-icons-while-listing)).

**Not confirmed:** whether the texts on amazon.com and ebay.com (availability texts, shipping texts, condition tiles) are recognized in every case. If you notice many products with the same unusual message, send support a screenshot.
