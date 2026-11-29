# Messages and errors – the reference

Here you'll find the messages you can see in Cash Lister: windows with "OK", note lines, small pop-ups at the bottom right, entries in the status report, texts on the Dashboard and in the sidebar, tab titles and the messages of the update program. For each message you'll find the exact wording, when it appears, what it means and what you can do. This help is for US accounts (amazon.com → ebay.com) with the English interface.

> **Note for the assistant:** The meanings were checked at version 46.3; the English wording is the one US customers see in the current version with the English interface (it switches automatically for US accounts; Settings → "Appearance" tab → "Language"). Parts in angle brackets like `<number>` or `<reason>` are placeholders – the program shows changing text there. Parts in square brackets `[…]` only appear sometimes. **Some texts stay German even in the English interface:** the tab titles of the work tabs while listing (section 11), the tab titles of the eBay report and upload tabs (15.2, 15.6), and many lines of the update program (section 19). In those places this file quotes the German text as it appears and gives the meaning in English. A few code words in the Tracker are the same in both languages ("Success", "Skipped", "ERROR_503", "Tab failed to load", the leading "Error: " and "Unknown error"); technical texts from Chrome and the texts eBay or Amazon show themselves stay as they are. Pass messages on exactly as they appear. Points marked **Not confirmed:** are open: say honestly that you don't know for sure and refer the customer to support. If you can't find a message here, say so openly. Don't guess its meaning – ask for a screenshot and refer the customer to support.

## Contents

1. [How to find a message quickly](#1-how-to-find-a-message-quickly)
2. [Keyword list A–Z](#2-keyword-list-az)
3. [Check the most common causes first](#3-check-the-most-common-causes-first)
4. [Signing in and account (Dashboard)](#4-signing-in-and-account-dashboard)
5. [Sidebar: the connection box](#5-sidebar-the-connection-box)
6. [Dashboard: bell, key figures, activity, checklist](#6-dashboard-bell-key-figures-activity-checklist)
7. [Subscription: warning bar, "Your subscription" card, subscription suspension](#7-subscription-warning-bar-your-subscription-card-subscription-suspension)
8. [Settings](#8-settings)
9. [Browser Lister](#9-browser-lister)
10. [Status report – messages per product](#10-status-report--messages-per-product)
11. [Tab titles (while listing and on Amazon product pages)](#11-tab-titles-while-listing-and-on-amazon-product-pages)
12. [Amazon search pages: the "→ database" button (Grabber)](#12-amazon-search-pages-the--database-button-grabber)
13. [Product database](#13-product-database)
14. [Competitor scanner](#14-competitor-scanner)
15. [Tracker](#15-tracker)
16. [Sales overview](#16-sales-overview)
17. [CSV Lister](#17-csv-lister)
18. [OpenAI messages (all in one place)](#18-openai-messages-all-in-one-place)
19. [Update program](#19-update-program)
20. [Frequently asked questions](#20-frequently-asked-questions)
21. [Problems and solutions (across areas)](#21-problems-and-solutions-across-areas)
22. [What this file doesn't know for sure](#22-what-this-file-doesnt-know-for-sure)
23. [New in version 46.0](#23-new-in-version-460)
24. [Messages specific to US accounts (amazon.com → ebay.com)](#24-messages-specific-to-us-accounts-amazoncom--ebaycom)

---

## 1. How to find a message quickly

1. Ask for the **exact wording**, ideally as a screenshot (without passwords or keys in the picture).
2. Ask **where** the message appeared: on the Dashboard, in the sidebar on the left, in Settings, in the Browser Lister, in the status report, in the Tracker, as a tab title, on an Amazon page, in the `update.bat` window …
3. Search the keyword list (section 2) for a striking word from the message. Many messages start the same way (e.g. "Product reservation: …", "Sheet …", "OpenAI …", "WARNUNG! …" (German tab title), "Not listed: …", "Error: …").
4. If a message appears in several areas (e.g. "Server unreachable"), use the section of the area where the customer saw it.
5. If you can't find it: say so openly and refer the customer to support (see section 22).

**Important:** Some messages sound dramatic or point in the wrong direction but only mean: **not signed in**. Examples: the window in the Tracker saying you need a membership, "● Product reservation: OFF – no server address set.", "Product reservation: invalid API key.". Each of these is noted where it appears.

---

## 2. Keyword list A–Z

Sorted by the first word of the message (leading symbols like ✅, ⛔ or ⚠️ are ignored). Tab titles that stay German are listed by their German wording.

| Keyword / start of the message | Section |
|---|---|
| "Abgebrochen: Fehler beim Ausfuellen" (tab title, German) | 11.1 |
| "Aborted: …" (status report) | 10.1 |
| "Account disabled" / "Account disabled – please contact support. …" | 4.1, 5, 9.2 |
| "Account is disabled (403)." | 8.2 |
| "Account suspended." | 7.3 |
| "Active listings report: header row not found …" | 16 |
| "✅ … added …" / "⚠️ … added …, … links belong to …" (Add links) | 13.2; second form 24 |
| "AI interface …" | 17.5, 18 |
| "AI title is empty" | 10.3 |
| "All … products are unchecked …" | 12.2 |
| "All … products in the database are in progress right now …" | 9.1, 17.3 |
| "Amazon has temporarily blocked your IP …" | 15.4 |
| "Amazon price too high / too low …" | 10.2 |
| "Amazon script: …" | 17.5 |
| "⛔ Amazon shows a captcha …" (Grabber) | 12.2 |
| "Amazon shows a captcha or sign-in page …" (CSV Lister) | 17.5 |
| "Amazon: no offer/shipper …" | 17.4 |
| "amazon.com doesn’t deliver to a US address …" / "amazon.com shows prices in euros instead of dollars …" | 24 |
| "An import is still running …" | 16 |
| "Angebot eingestellt!" (tab title, German) | 11.1 |
| "Applied (… settings) …" | 8.4 |
| "Apply settings from the server?" | 8.4 |
| "Applying failed." | 8.4 |
| "ASIN and address (URL) don’t match" | 10.2 |
| "ASIN mismatch: expected …" | 15.3 |
| "Asking the server…" | 8.4 |
| "Attention: The server has a backup …" | 8.4 |
| "available" / "? available" (Browser Lister) | 9.2 |
| "Backed up on the server: …" / "There's no backup on the server …" | 8.4 |
| "Backup failed: …" | 8.4 |
| "Bericht wird erstellt…" / "Bericht fertig" (tab title, German) | 15.2 |
| "⚠️ BLACKLIST-WORT GEFUNDEN: …" (tab title, German) | 11.2 |
| "Browser Lister halted: amazon.com …" | 24 |
| "Browser Lister stopped: …" | 9.2, 10.1 |
| Captcha / security check | 12.2, 15.4, 17.5, 21 |
| "Cash Lister can’t read the traffic report for ebay.com yet …" | 24 |
| "Check canceled." | 12.2 |
| "Checking connection…" (sidebar) | 5 |
| "Claims server unreachable …" / "The claims server rejects the request …" | 13.1, 13.2, 12.2 |
| "Condition not selectable: no matching condition tile found …" | 10.4, 24 |
| "Continuous mode …" | 15.7 |
| "Country: USA" (Tracker, at "eBay site") / "Wrong country" (tab title) | 24 |
| "CSV download failed: …" | 15.2 |
| "Currently: FBA only …" | 9.2 |
| "Customer portal …" | 7.3 |
| "Daily quota …" / "… left today" | 17.2 |
| "Database cleared." | 13.3 |
| "Delete the entire stored history? …" | 16 |
| "Delivery time on Amazon extended" | 15.3 |
| "Description couldn’t be written into the eBay editor …" | 10.4 |
| "Discard all collected finds?" | 14.3 |
| "Done - the set number of listings has been reached." / "Done: … of … listed." | 9.1, 9.2 |
| "Done – … new matches from … products …" (Competitor scanner) | 14.1 |
| "Downloaded a file that ends … listing(s) …" / "End file with … listing(s) downloaded …" | 15.9, 16 |
| "eBay delivered an HTML page instead of the report …" | 15.2 |
| "eBay error page - listing not created" | 10.4 |
| "eBay redirected to another page …" | 15.2 |
| "eBay server error (upstream connect error) …" | 10.4 |
| "Einstellen fehlgeschlagen!" (tab title, German) | 11.1 |
| Emergency stop ("⛔ Emergency stop: …") | 15.5; for "⛔ Emergency stop: amazon.com …" 24 |
| "ERROR_503 …" | 15.3 |
| "Error: …" ("Status" column in the Tracker) | 15.3 |
| "ERROR: …" / "FEHLER: …" (update program) | 19 |
| "Fetch results from eBay" / "Fetching results files …" / "Not fetched: …" | 17.3 |
| "File is empty." | 14.3 |
| "Fix the open items above first." | 17.1 |
| "Follow-up error: …" | 10.1 |
| "format checked …" / "format check …" / "Nicht eingestellt: kein Sofort-Kaufen" | 10.5 |
| "Good morning / Hello / Good evening, <name>" | 4.1 |
| "History deleted." | 16 |
| "⏳ Hold on!" | 15.4 |
| "Image server: …" | 17.5 |
| "Import failed: …" | 4.3, 8.3 |
| "Importing … products …" | 12.2 |
| "In progress" (column, number) | 13 |
| "Invalid settings file." | 8.3 |
| "Item not available on Amazon" / "… not Prime-eligible …" / "… without free shipping …" | 15.3 |
| "Last report …" / "… hasn't reported for …" (server device) | 6.1, 6.2 |
| "Listed successfully!" | 10.1 |
| "Listing failed – no usable answer from the Amazon page" | 10.3 |
| "Listing failed, eBay gives no reason: …" | 10.4 |
| "Listings: … active" / "Orders: … read …" | 16 |
| "Manage subscription" (notes below it) | 7.3 |
| Membership message in the Tracker (window saying you need a membership) | 15.1 |
| "Name and password are required" | 4.2 |
| "Network error while fetching the Amazon data" | 15.3 |
| "✅ … new in the database …" | 12.2 |
| "No eBay domain set …" | 15.2, 17.3 |
| "No listing in the report belongs to USA …" (Tracker) | 24 |
| "No notifications – all good." | 6.1 |
| "No price/quantity changes – upload skipped." | 15.6 |
| "No product tiles found on this page." | 12.2 |
| "No products found. Does the pasted page …" | 14.1 |
| "No response from the background service …" | 4.2, 6.2, 21 |
| "No rows to process – load an active listings report first." | 15.1 |
| "No server address set …" | 4.2, 8.2 |
| "No sheets set." | 13.4 |
| "No subscription set up yet …" | 7 |
| "None of the … products is sold by Amazon …" | 12.2 |
| "Not a Chinese seller" | 10.2 |
| "Not listed: eBay charges insertion fees …" | 10.4 |
| "Not listed: error while filling in the eBay form …" | 10.4 |
| "Not possible: …" | 8.4 |
| "not reporting" (server device) | 6.1, 6.2 |
| "Not shipped by Amazon (shipping: …)" | 10.2 |
| "Not signed in - please sign in on the Dashboard." (window on Amazon) | 10.2 |
| "Not signed in – please sign in on the Dashboard." (Settings) | 8.2 |
| "Not signed in or account disabled - please sign in on the Dashboard." | 9.1 |
| "Not signed in or session expired …" | 9.1, 17.5 |
| "Not signed in" (sidebar, Dashboard) | 4.1, 5 |
| "Not started: …" (CSV Lister) | 17.3 |
| "Note on product reservation: …" | 15.9 |
| "Note" ("Status" column in the status report) | 10.1 |
| "Nothing added: … belong to amazon.de …" (Competitor scanner, import) | 24 |
| "Nothing found – all tiles excluded by the filters?" | 12.2 |
| "Nothing imported – …" | 13.2, 12.2 |
| "Nothing selected." | 16 |
| "OK – signed in as …" | 8.2 |
| "only eBay Motors categories suggested …" (CSV Lister) | 24 |
| "Only partly imported – …" / "Only partially imported – …" | 13.2, 12.2 |
| "OpenAI …" | 18 |
| "Payment due" / "Payment overdue" / "First payment failed" | 7.1 |
| "Please enter above how many listings should be created." | 9.1 |
| "Please import only one active listings report at a time …" | 16 |
| "Please paste the link to the seller’s product page." / "Please paste an eBay link …" | 14.1 |
| "Please paste the price rules as JSON." / "Price rules applied." | 15.10 |
| "Please sign in first – you can do that on the Dashboard." | 13.1 |
| "❌ Please sign in to Cash Lister first – nothing imported." | 12.2 |
| "Please wait <n> seconds." (below "Manage subscription") | 7.3 |
| "Product already reserved by another user" | 10.1 |
| "Product contains a blacklisted word: …" | 10.2 |
| "Product database not available: …" | 9.1 |
| "Product database on the server not ready yet …" / "(product database not ready yet)" | 13.2, 9.2, 10.1 |
| "Product database: …" (CSV Lister) | 17.3 |
| "Product has a minimum order quantity" | 10.2 |
| "Product has no free shipping" / "Product is used" | 10.2 |
| "Product is already listed (duplicate)" | 10.2 |
| "Product is out of stock (stock text not recognized: …)" | 24 |
| "Product is out of stock" / "Product ships internationally" | 10.2 |
| "Product page doesn’t exist" | 10.2 |
| "✅ Product reservation synced: …" | 15.9 |
| "Product reservation: …" (Tracker) | 15.9 |
| "● Product reservation: ON/OFF …" (Settings) | 8.2 |
| "⚠️ … products were added WITHOUT a reservation …" | 14.3 |
| "Reading report…" | 15.1 |
| "Server error: …" | 4.2 |
| "Server is throttling eBay requests …" (CSV Lister) | 17.5 |
| "Server reachable again – Lister continues …" | 10.1 |
| "⚠ Server unreachable – Lister paused …" | 9.2 |
| "Server unreachable …" (many places) | 4.2, 8.4, 9, 12.2, 13, 15.9, 19, 21 |
| "Server unreachable" (Dashboard, sidebar) | 5, 6.1 |
| "Session expired – please sign in again on the Dashboard." | 6.2, 9.2, 10.1 |
| "… settings applied – signing in…" | 4.3 |
| "Settings imported (…)" | 8.3 |
| "Settings saved" | 8.1 |
| "Several product pages couldn’t be loaded …" (⛔) | 12.2 |
| "Sheet …" / "Sheet sync …" / "Sheet update …" | 15.8 |
| "Shipper not recognizable on the product page" | 10.2 |
| "Sign in with your account …" | 4.1 |
| "Sign-in failed (HTTP …)" | 4.2, 19 |
| "Sign-in rejected (401) …" | 8.2 |
| "Sign-in rejected: subscription suspended." | 4.2, 7.4 |
| "Signed out (session expired or account disabled) …" | 17.5 |
| "Signing in…" | 4.2 |
| "Skipped: someone else already offers this Amazon product on eBay …" | 10.4 |
| "Skipped" | 15.3 |
| "😴 Sleeping – quota reached …" / "⏱ Timer: …" | 9.2 |
| "Sorting failed: …" | 13.3 |
| "Source used up - …" | 9.2 |
| "✅ Sperrbegriffe aus den Artikelmerkmalen entfernt" (tab title, German) | 11.1 |
| "Still missing: …" (CSV Lister) | 17.1 |
| "Stopped while paging: …" (Whole store) | 12.2 |
| "Stopped." (Competitor scanner) | 14.1 |
| "Subscription ended" / "Subscription suspended" | 7 |
| "Subscription suspended – please check the Dashboard." | 7.4, 9.2, 10.1 |
| "Success" | 15.3 |
| "Tab failed to load …" | 15.3 |
| "The background replied, but without a result …" | 15.2 |
| "The Competitor scanner hasn’t found anything yet." | 9.1 |
| "The country was changed, now: …" / "The loaded active listings report belongs to …" / "The started run belongs to …" (Tracker) | 24 |
| "The eBay reports page isn’t responding …" | 15.2 |
| "The file is built for ebay.de …" (CSV Lister) | 24 |
| "The file isn't valid JSON." | 4.3, 8.3 |
| "The link points to ebay.de, but this account is set to ebay.com …" (Competitor scanner) | 24 |
| "The product database is empty …" | 9.1, 17.3 |
| "The server has this account set up for … – run not started. …" (CSV Lister) | 24 |
| "The stored reports are from ebay.de …" (Sales overview) | 24 |
| "This account has been disabled." | 4.2, 17.5 |
| "This isn't a settings file." | 4.3 |
| "This module is still in testing" | 23 |
| "Timed out waiting for: …" | 15.2, 15.6 |
| "Timed out: no feedback from the listing for 15 minutes" | 10.4 |
| "Timeout: …" (Tracker) | 15.3 |
| "Title creation failed" | 10.3 |
| "Too many failed attempts …" | 4.2 |
| "Tracker run interrupted" | 6.1 |
| "⛔ Tracker stopped – … without a result" / "… items in a row not buyable" (tab title) | 15.5 |
| "⛔ Tracker stopped – Wrong country" (tab title) | 24 |
| "ÜBERSPRUNGEN! …" (tab title, German) | 11.1 |
| "Unknown error" (Tracker) | 15.3 |
| "Upload failed: …" / "Upload result unclear: …" (CSV Lister) | 17.3 |
| "Upload to eBay failed: …" | 15.6 |
| "Upload to eBay skipped: the country was changed during the run." | 24 |
| "Warning: no order from … belongs to …" (Sales overview) | 16 |
| "WARNUNG! …" (tab title, German) | 11.1, 11.2 |
| "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - …" / "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - …" (tab title, German) | 24 |
| "Welcome to Cash Lister" (Dashboard) | 4.1 |
| "Words: …" | 8.1 |
| "Wrong name or password." | 4.2 |
| "You already have the latest version." / "Du hast bereits die neueste Version." (update program) | 19 |
| "Your account is now set to ebay.com …" (Sales overview) | 24 |
| "⛔ Your account is set to amazon.com – this page is amazon.de." (Grabber) | 24 |
| "Your version of the extension is outdated …" | 4.2 |
| "Zu viele Versuche …" (update program, German) | 19 |

---

## 3. Check the most common causes first

Many different messages have the same few causes. Before you dig deeper, check these points with the customer:

1. **Signed in?** At the bottom left of the sidebar is the connection box. It must say "Server connected" and below it "signed in as <name>". If it says "Not signed in", first sign in on the Dashboard (clicking the Cash Lister icon at the top right in Chrome opens the Dashboard). Without signing in, Browser Lister, Tracker, CSV Lister, Product database, Sales overview and Competitor scanner are grayed out in the sidebar, and **product reservation** (the protection that keeps two customers from listing the same product) is off.
2. **Subscription suspended or account disabled?** If the sidebar says "Subscription suspended" or "Account disabled", the modules lock. What to do: section 7.4 or 4.1.
3. **Server reachable?** Since 46.0 the Product database is stored per account on the server. If the sidebar says "Server unreachable", the listers take no new products. The Browser Lister waits and continues on its own as soon as the server responds again (sections 9.2, 21).
4. **Background service reloaded after an update?** The **background service** is the invisible part of the extension that works in the background. After an update, the old version sometimes keeps running there. Typical signs: "No response from the background service", "no response from the background", "? available", buttons that do nothing, the message "outdated" even though the new version number is shown. Solution: close Chrome completely and restart it; if that doesn't help, click "Reload" on Cash Lister in `chrome://extensions` (steps in `account-and-installation.md`, section on the background service).
5. **Signed in to eBay and Amazon in the same Chrome profile?** Many errors while listing, while loading the eBay active listings report and while uploading happen because the eBay sign-in has expired.
6. **Country right, AI key with credit?** The bottom of the sidebar must show "Marketplace: amazon.com → ebay.com". Your account sets the country (Settings → "Prices & Listing" tab → "Listing" card → "Country", shown as "Set by your account"); only support can change it. Since 46.0 the AI always writes the title; for that you need your own OpenAI key with credit (Settings → "AI & Troubleshooting" tab). If you chose Claude as AI provider there, see `settings.md`, section 15.4.
7. **amazon.com set up for the US in the work profile?** In the Chrome profile you list or track with, amazon.com must show a **US delivery address** (a US ZIP code under "Deliver to") and **prices in dollars**, and you should be signed in with your Amazon account (Prime). Otherwise the listers and the Tracker stop (section 24.1).

---

## 4. Signing in and account (Dashboard)

Where: on the **Dashboard**. Clicking the Cash Lister icon at the top right in Chrome opens it (the small window is gone since 46.0). If nobody is signed in, the **sign-in card** is at the top of the page with the fields "Username" and "Password", the "Sign in" button and, to the right, the "Setup file" area. Sign-in messages appear in a line directly below the "Sign in" button (red for errors).

### 4.1 Where the sign-in status is shown

| Place | Text | Meaning | What to do |
|---|---|---|---|
| Heading at the top of the Dashboard | "Good morning, <name>" / "Hello, <name>" / "Good evening, <name>" | Signed in | nothing |
| Heading at the top of the Dashboard | "Welcome to Cash Lister" | Not signed in, suspended or disabled | Read the line below it and the sign-in card |
| Line below the heading | "<weekday, date> · Server connected" | All good | nothing |
| Line below the heading | "… · Server unreachable" | The server hasn't responded for a while, or the Product database reports an outage | Sections 6.1 and 21 |
| Line below the heading | "… · not signed in" / "… · Account disabled" / "… · Subscription suspended" | as it says | see below |
| Account button at the top right | Name and, in small print, "signed in" | Signed in | nothing |
| Account button at the top right | "Not signed in" | Not signed in. A click puts the cursor into the "Username" field | sign in |
| Account button at the top right | in small print "Account disabled" or "Subscription suspended" | as it says | see below |
| Sign-in card, title "Not signed in" | "Sign in with your account. This page then fills in on its own." | Signed out or session expired | Sign in with username and password |
| Sign-in card, title "Account disabled" | "Account disabled – please contact support. You can sign in here with a different account." | Support has disabled your account. The modules are locked | Contact support. This help can't unlock anything |
| Sign-in card, title "Subscription suspended" | Text from the server, see section 7.4 | Your subscription is suspended because of an outstanding payment | Section 7.4 |

**Good to know:**
- If the session has expired or the password was changed, at some point it says "Not signed in" again. There's no separate message for this. Just sign in again.
- The same happens if your version of the extension is too old: you're signed out without a separate message. Only the next time you sign in does the note "Your version of the extension is outdated …" appear (4.2).
- Without signing in, the module cards on the Dashboard and the modules in the sidebar are grayed out. Only "Dashboard" and "Settings" can still be clicked.

### 4.2 Messages when signing in

These texts appear below the "Sign in" button.

| Message | When / meaning | What to do |
|---|---|---|
| "Signing in…" (gray) | Signing in is in progress | wait a moment |
| "Wrong name or password." | Username or password is wrong. On purpose, it doesn't say which of the two is wrong | Check upper/lower case and spaces. The safest way is to sign in with the setup file (4.3). If that doesn't work: ask support |
| "Name and password are required" | One of the two fields was empty | Fill in both fields |
| "Too many failed attempts. Please wait <number> seconds." | Several wrong sign-ins in a row; signing in is blocked for a short time (protection against trying passwords) | Wait the time shown, then enter the details carefully again |
| "Too many failed attempts. Please wait a moment." | The same, when no number of seconds came with it | Wait a few minutes |
| "This account has been disabled." | Name and password are right, but the account is disabled | Contact support |
| "Sign-in rejected: subscription suspended." | Name and password are right, but your subscription is suspended. Above it, the card shows the title "Subscription suspended" and the text from the server | Section 7.4 |
| "Your version of the extension is outdated and no longer supported. Please contact support to get the new version." (an old version may show this in German: "Deine Version der Extension ist veraltet …") | The running extension is older than the minimum version and can no longer sign in | Update (`account-and-installation.md`, updates and minimum version), then restart Chrome completely. If the message appears even though the bottom of the sidebar already shows the new version number, the old version is still running in the background: reload the background service (section 3, point 4) |
| "Server unreachable (<address>). Check the address or try again later." | The server didn't respond within about 20 seconds, or the connection couldn't be made | Check the internet connection. **Don't** change the field "Server address (only change when told to)" in the sign-in card yourself unless support tells you to. Try again later. If it persists: ask support |
| "Server error: <text>" | An error occurred on the server | Try again later; if it persists: send support a screenshot |
| "Sign-in failed (HTTP <number>)." | Unexpected answer from the server | Try again later; if it persists: send support a screenshot |
| "No response from the background service – please try again." | After about 30 seconds the background service hadn't returned a result | Click "Sign in" again. If that doesn't help: reload the background service (section 3, point 4) |
| "No server address set. Please enter one (Settings → eBay → “Server & Product reservation”)." | No server address is known. Normally this doesn't happen because the extension has a default | Don't enter anything yourself. Send support a screenshot |

As of today, these are all the texts that can appear when signing in. **Not confirmed:** whether more will be added in the future. The extension shows texts from the server word for word. If a text isn't listed here: screenshot to support.

### 4.3 The "Load setup file" button

Where: in the sign-in card on the right, "Setup file" area (only visible while you're not signed in). The message appears directly below the button.

| Message | Meaning | What to do |
|---|---|---|
| "The file isn't valid JSON." | The chosen file isn't a settings file (wrong file, damaged, another file renamed) | Use the original file from support (`zugang.json` or `leck-atakan-einrichtung-<name>.json`); don't open and save it in Word or similar programs |
| "This isn't a settings file." | The file can be read but doesn't have the right structure | Choose the right file; otherwise ask support for a new file |
| "Import failed: <reason>" | Chrome couldn't save the settings | Restart Chrome and try again; if it persists: screenshot to support |
| "<number> settings applied – signing in…" (green) | File read; the extension is now signing you in with the sign-in details from the file | Wait a moment. Then the sign-in card disappears, or a message from 4.2 appears below the "Sign in" button |
| "<number> settings applied. The file had no sign-in details – please sign in manually." | The file only contained settings, no name and no password (e.g. a file you exported yourself) | Type username and password on the left |

The setup file from support belongs to you alone – don't pass it on.

### 4.4 Signing out

Where: Dashboard → click the account button at the top right → "Sign out" ("The modules lock until you sign in again.").

| Text | Meaning | What to do |
|---|---|---|
| In the opened account menu: "Signed in · Server connected" / "Signed in · Server unreachable" | Sign-in status | nothing |
| Window "Currently running on this PC: <modules>. After you sign out, the modules lock. Sign out anyway?" | Safety question when the Tracker, Browser Lister or CSV Lister is running | "OK" signs you out, "Cancel" keeps everything running |
| "signing out…" / "Signing out…" | Signing out is in progress (at most about 30 seconds) | wait |

---

## 5. Sidebar: the connection box

Where: at the bottom left of the sidebar, on every Cash Lister page. Below it are the line "Marketplace: amazon.com → ebay.com" and the version number ("Version <number>"). The box refreshes about every 15 seconds.

| First line (with dot) | Lines below | Meaning | What to do |
|---|---|---|---|
| "Checking connection…" | – | The page has only just loaded | wait a moment |
| "Server connected" (green dot) | "signed in as <name>", "Product reservation on" | All good | nothing |
| "Server unreachable" (orange dot) | "not responding since <time>" or "last reached <time>", plus "Listers on hold" | The server isn't responding, or the last successful check was more than about an hour ago. Without the server, the listers take no products from the Product database | Check the internet, wait a while. The Browser Lister continues on its own as soon as the server responds again. If it stays like this for a long time: tell support |
| "Not signed in" | "Product reservation off" | Not signed in | Sign in on the Dashboard |
| "Account disabled" (red dot) | "signed in as <name>", "Product reservation off" | Support has disabled the account | Contact support |
| "Subscription suspended" (red dot) | "Details on the Dashboard", "Product reservation off" | Your subscription is suspended | Open the Dashboard, section 7.4 |

**Good to know:** After a longer break (Chrome was closed, PC in sleep mode) the box may briefly show "Server unreachable" with "last reached <time>" until the extension has checked your sign-in with the server again. This check runs when Chrome starts, when you open the Dashboard and otherwise regularly in the background. If the server responds, it says "Server connected" again. So opening the Dashboard usually fixes it quickly. **Not confirmed:** how long it takes in each case until the sidebar switches back.

---

## 6. Dashboard: bell, key figures, activity, checklist

Full details on the Dashboard: `dashboard.md`. Here are only the texts that point to a problem.

### 6.1 The bell (notifications)

Where: bell at the top right of the Dashboard. A dot on the bell means there are notifications (red if one of them is serious). A click opens the list. Notifications that belong to a module open that module when clicked. Without signing in, the bell shows nothing.

| Title | Text | Meaning | What to do |
|---|---|---|---|
| – | "No notifications – all good." | nothing open | nothing |
| "Payment due" / "Payment overdue" / "First payment failed" / "Subscription suspended" / "Subscription ended" / "No subscription set up yet" | see section 7.1 | Subscription notice. A click opens your payment page, if it's known | Section 7 |
| "Server unreachable" | "Not responding since <time>." or "Last reached <time>.", plus "Without the server, the listers don't take products from the database – the Browser Lister waits and then resumes on its own." | The server isn't responding | Check the internet, wait; if it lasts long: support |
| "<device name> hasn't reported for <duration>" | "Last report <time>. Is Chrome with Cash Lister running there, with internet?" | Another device on your account with the switch "This device is a server" turned on (Settings → "eBay & Business Policies" tab → "Server mode" card) hasn't reported for more than 5 minutes | Check that device: is Chrome running, is Cash Lister signed in, is there internet? |
| "Tracker stopped" | "Too many items without a result – check the Tracker." | The Tracker's emergency stop was triggered | Section 15.5 |
| "Tracker run interrupted" | "At <number> of <number> – resume in the Tracker." | The Tracker tab was closed during a run | Open the Tracker and click "Start run" |
| "Tracker waiting" | "Amazon blocked briefly; the Tracker resumes on its own afterwards." | Automatic pause because of an Amazon block | wait (section 15.4) |
| "Browser Lister tab closed" | "The run ends after the current product." or "The run ends after the pause." | The tab the run was started from is closed | Open the Browser Lister again and restart if you want to keep listing |
| "CSV Lister run interrupted" | "The tab was closed. The CSV Lister cleans up the next time it opens." | CSV Lister tab closed during a run | Open the CSV Lister |
| "CSV Lister: upload failed" | Reason from the CSV Lister | Upload failed | Section 17.3 |
| "CSV Lister stopped" | Reason from the CSV Lister | Run stopped for a technical reason | Section 17.5 |
| "<number> products waiting for the eBay result" | "Fetch the results from eBay in the CSV Lister." | Uploaded products are waiting for eBay's results file | In the CSV Lister, click "Fetch results from eBay" |
| "Settings: two devices" | "Another device backed up different settings. Decide under Settings → Backup which version applies." | Conflict in the settings backup | Section 8.4 |
| "Settings too large for the backup" | "<number> KB – they won't be backed up on the server." | Settings too large | Shorten long description templates (8.4) |

### 6.2 Key figures and activity

| Where | Text | Meaning | What to do |
|---|---|---|---|
| Key figure "Products in the database" | "…" and "loading" | The number is being fetched from the server | wait |
| Key figure "Products in the database" | "–" and "Server unreachable" | The server isn't responding. The number is unknown; the database is **not** empty | Section 21 |
| Key figure "Products in the database" | "–" and "visible after sign-in" | Not signed in | sign in |
| Key figure "Products in the database" | "–" and e.g. "Session expired – please sign in again on the Dashboard." | The server rejects your session. The sign-in card appears shortly afterwards | sign in again |
| Key figure "Products in the database" | "<number> still being transferred to the server" / addition " · <number> still to transfer" | On the first start of 46.0, this PC's previous list is transferred to the server | wait, it runs on its own |
| Key figure "Products in the database" | "empty – collect products" | The database is empty | Collect products (`finding-products-and-database.md`) |
| Card "Collect products" | Marker "unreachable", "all in progress", "transferring", "empty" | as for the key figure; "all in progress" = all products have just been taken by a lister | with "all in progress": wait or collect more products |
| Card "Browser Lister" | "No response from the background service" | The background service didn't respond | Reload the page; if needed, reload the background service |
| Card "Browser Lister" | Marker "waiting for the server", text "Server unreachable since <time> – resumes on its own · <number> listed" | The run is paused because the server isn't responding | wait |
| Card "Browser Lister" | Marker "Tab closed", text "Tab closed – the run ends after the current product" | Lister tab closed | Open the Browser Lister again and restart |
| Card "Browser Lister" | Marker "Paused until <time> – tab closed", text "Tab closed – the run ends after the pause" | The timer is pausing, but the tab is closed | as above |
| Card "Browser Lister" / "Tracker" | Marker "not reporting" | The status comes from a server device that hasn't reported for more than 5 minutes | check that device |
| Card "Tracker" | Marker "waiting (Amazon block)" | automatic pause (15.4) | wait |
| Card "Tracker" | Marker "stopped" | emergency stop (15.5) | Section 15.5 |
| Card "Tracker" | Marker "interrupted", text "Interrupted at <number> of <number> – resume in the Tracker" | Tracker tab closed during the run | Open the Tracker, "Start run" |
| Card "CSV Lister" | Marker "interrupted", text "Run from <time> interrupted – the tab was closed" | CSV Lister tab closed | Open the CSV Lister |

### 6.3 The "Today" checklist

| Item | Text with warning sign | What to do |
|---|---|---|
| "Enough products in the database" | "Product database: server unreachable" | Section 21 |
| "Enough products in the database" | "All <number> products are in progress – collect products" / "The database is empty – collect products" | Collect products |
| "Prices & quantity synced" | "Stopped at …", "Interrupted at …", "Paused at …", "No report at …" | Open the Tracker (section 15) |
| "Settings backed up" | "Another device backed up different settings – decide under Settings → Backup" | Section 8.4 |
| "Settings backed up" | "Too large for the backup (<number> KB)" | Shorten templates |
| "Settings backed up" | "Server unreachable – retrying" | wait; the extension tries again on its own |
| "Settings backed up" | "Only after sign-in" / "Status unavailable" / "Not backed up yet" | sign in, or wait a moment |

---

## 7. Subscription: warning bar, "Your subscription" card, subscription suspension

Cash Lister is a monthly subscription. For US accounts it costs $170 per month for the first shop and $60 for each additional shop, billed in US dollars, without German VAT. Everything about prices, payment and canceling is in `account-and-installation.md` (section 7) and `dashboard.md` (section 14). Here you'll only find the messages. The warning bar and the card only appear when you're signed in and a subscription is billed for your account.

### 7.1 Warning bar at the top of the Dashboard (and in the bell)

The bar is at the top of the Dashboard, orange or red. On the right it has a button to the payment page: "Pay now" or "Set up subscription".

| Title | Text | Meaning | What to do |
|---|---|---|---|
| "Payment due" | "Without payment, your account will be suspended after <date>." or "Your account is about to be suspended – please pay now." | A payment hasn't arrived yet | Click "Pay now" and pay |
| "Payment overdue" | "The charge didn't go through. …" plus the sentence about the suspension as above | The charge failed | Check the payment method and pay ("Pay now" or "Manage subscription") |
| "First payment failed" | "The first charge didn't go through. …" plus the sentence about the suspension | The first charge failed | as above |
| "Subscription suspended" | "A shop on your subscription is suspended because of an outstanding payment." | Another shop on your subscription is suspended | Pay; if you have questions: support |
| "No subscription set up yet" | "Your account is active until <date>. Set up the subscription on the payment page to keep going." or "Your account has expired. Set up the subscription on the payment page to keep going." | Appears in the last 7 days before your access ends | Click "Set up subscription" |
| "Subscription ended" | as for "No subscription set up yet" | The subscription has ended | Set up the subscription again or contact support |

If the button to the payment page is missing, no payment link is known for your account. Then ask support for your personal payment link.

### 7.2 The "Your subscription" card

Where: at the bottom of the Dashboard. It shows a marker, a status text, "Shops", "Monthly" (the monthly amount in US dollars; below it, in small print, "plus …% tax" only if a tax applies to your account) and, depending on the status, "First charge", "Canceled as of" or "Account active until".

| Marker | Meaning |
|---|---|
| "active" | Subscription running, paid |
| "set up" | Subscription set up, the first charge is still to come |
| "payment pending" | A payment is on its way |
| "canceled" | Canceled; access runs until the date shown |
| "Payment due" / "overdue" / "payment failed" | Payment missing; see 7.1 |
| "no subscription" / "ended" | No running subscription |
| "suspended" | Suspended because of an outstanding payment |

The **status text** next to the marker comes from the server. Examples from the current version: "Active until <date> – next charge <date>", "Set up – first charge on <date>", "Canceled effective <date> – access until <date>", "Active, payment pending – suspension starts <date>", "Overdue since <date> – suspension starts <date>", "First payment failed – suspension starts <date>", "No subscription – access until <date>", "Subscription ended – access until <date>", "Suspended since <date>". If a suspension is already due, instead of "suspension starts …" it says "overdue – suspension due since <date>". **Not confirmed:** whether the server will word these texts differently in the future – pass on what the customer sees.

When exactly an account is suspended is shown on the card and in the warning bar. The binding rules are in the Terms of Service linked on your payment page (also at https://cash-lister.de).

### 7.3 The "Manage subscription" button

Where: "Your subscription" card. It opens the **customer portal** in a new tab (there: invoices, changing the payment method, canceling at the end of the billing period). Messages appear in the line below the button; after about 10 seconds the explanation "Cancel, change payment method, invoices: all in the customer portal under “Manage subscription”." comes back there.

| Message | Meaning | What to do |
|---|---|---|
| "Opening customer portal…" | in progress | wait |
| "Customer portal opened in a new tab." | worked | continue in the new tab |
| "No subscription set up yet – you can do that on the payment page." | There's no subscription yet; the link "Payment page" appears next to it | Set up the subscription via "Payment page" |
| "No subscription set up yet – please contact support." | No subscription and no payment link known | Ask support for the payment link |
| "Please wait <number> seconds." | Clicked too quickly in a row | wait a moment, then try again |
| "Server unreachable – please try again later." | No connection to the server | Check the internet, try again later |
| "Customer portal unavailable right now – please try again later." | The customer portal couldn't be opened just now | try again later; if it persists: support |
| "Not signed in." | Not signed in | sign in |
| "Account suspended." or a suspension text from the server | Account disabled or subscription suspended | Section 7.4, or support |

When you come back to the Dashboard from the customer portal or the payment page, it fetches the subscription status again.

### 7.4 Subscription suspended

**How you recognize it:** The sign-in card on the Dashboard shows the title "Subscription suspended" and a text from the server, e.g. "Your subscription has expired – please renew your payment or contact support." (if there's no text: "Please renew the payment or contact support."). The sidebar shows "Subscription suspended" with "Details on the Dashboard". The modules are locked. A running Browser Lister ends with "Browser Lister stopped: Subscription suspended – please check the Dashboard. Then start it again."

**What to do:**
1. In the sign-in card, click "Go to payment page" (the button appears if your payment link is known) and settle the open payment.
2. Then sign in again on the Dashboard ("Sign in here again after paying.").
3. If signing in still gives "Sign-in rejected: subscription suspended.", the payment hasn't been recorded yet. Wait a while and try again. If it stays that way, or the "Go to payment page" button is missing: contact support.

This help can't lift a suspension or check a payment status. **Not confirmed:** how long it takes in each case until the suspension is lifted after payment.

---

## 8. Settings

Where: sidebar → "Settings" (or right-click the Cash Lister icon → "Options"). The page is called "Settings" and has seven tabs: "Prices & Listing", "Product filters", "eBay & Business Policies", "Description template", "AI & Troubleshooting", "Backup", "Appearance". Full details: `settings.md`.

### 8.1 The "Save" button and the blacklist

| Message | Meaning |
|---|---|
| Window "Settings saved" | Just a confirmation. Every change is already saved when you leave the field or flip a switch |
| "Words: <number>" ("Product filters" tab, "Blacklist" card) | Number of entries in "My list". Duplicate and empty lines don't count |

### 8.2 "Server & Product reservation" card ("eBay & Business Policies" tab)

**Product reservation** makes sure that two customers don't list the same Amazon product on eBay. Whoever takes a product first gets it. For everyone else it counts as reserved.

Status line next to the "Check connection" button (set when the page opens; after signing in, reload the page):

| Text | Meaning | What to do |
|---|---|---|
| "● Product reservation: ON (via your sign-in)" (green) | You're signed in | nothing |
| "● Product reservation: OFF – no server address set." (red) | **Despite the wording, this almost always means: you're not signed in.** | Sign in on the Dashboard, then reload this page (F5). Don't enter an address yourself. If the text is still there after signing in: ask support |
| "● Product reservation: OFF – not signed in. NOTHING is being reserved!" (red) | Not signed in. Practically never appears on the Settings page: without sign-in, the text above appears there ("… no server address set.") | sign in on the Dashboard |

Plus the fixed note on the page: "Attention: without sign-in, product reservation is completely off. There's no error message – nothing gets reserved anymore."

**Good to know:** This status line only checks whether a sign-in is saved. If your account is disabled or your subscription suspended, it can still say "ON". What counts is the connection box in the sidebar (section 5).

**"Check connection" button** (result below it):

| Text | Meaning | What to do |
|---|---|---|
| "checking…" | in progress | wait |
| "OK – signed in as “<name>”, <number> products reserved." (green) | Connection and sign-in are fine; the number is how many products are currently reserved for you | nothing |
| "No server address set." | As with the status line: almost always means **not signed in** | Sign in on the Dashboard, reload the page, check again |
| "Not signed in – please sign in on the Dashboard." | Not signed in | sign in |
| "Sign-in rejected (401) – please sign in again on the Dashboard." | The session has expired | On the Dashboard, sign out (account button → "Sign out") and sign in again |
| "Account is disabled (403)." | Account disabled or subscription suspended | Look at the Dashboard; section 4.1 or 7.4 |
| Text starting with "Server reachable but doesn't know …" | The server responds but can't do this check | Pass it on to support; you can't fix it yourself |
| "Server responds with HTTP <number>." | Unexpected answer | try again later; if it persists: support |
| "No response: <technical reason> …" | No connection to the server | Check the internet, try again later; only change the "Server address" field when support tells you to |

After a check, a line "Server: <address>" appears below the result. It only shows which address was used. This help doesn't give out server addresses.

### 8.3 "Backup" tab, "As a file" card

| Message | Meaning | What to do |
|---|---|---|
| Window "Invalid settings file." | The file can be read but isn't a settings file | Choose the right file (e.g. `einstellungen-privat-<date>.json` from "Export settings") |
| Window "The file isn't valid JSON." | The file isn't a settings file or is damaged | Choose the right file |
| Window "Import failed: <reason>" | Chrome couldn't save | Restart Chrome, try again |
| Window "Settings imported (<number> entries). Please reload open Cash Lister pages (e.g. the Tracker)." | Import worked | Reload open Cash Lister tabs (F5) |

Exporting itself shows no message: the file lands in your Downloads folder. The card warns: "Contains API keys and license – don't share it."

### 8.4 "Backup" tab, "On the server" card

The status line is below the buttons. Without signing in it stays empty. Full details on the backup: `settings.md` and `account-and-installation.md`.

**Status display (without clicking):**

| Text | Meaning | What to do |
|---|---|---|
| "Backed up on the server: <date, time>" | Your settings are backed up | nothing |
| "Not backed up on the server yet." | There's no backup from this device yet | Normal shortly after the first sign-in. The extension backs up on its own, about 30 seconds after a change. If it stays like this: ask support |
| "… · Current settings too large for the backup (<number> KB, 512 KB allowed) – shorten templates or image templates." | Your settings are too large; the current state isn't backed up | Shorten long description templates (large embedded images are the most common cause) |
| "… · Applied from server: <date, time>" | The extension fetched your backed-up settings onto this device (e.g. after a reinstallation). Appears once | nothing |
| "Attention: The server has a backup from <date> with <number> settings[ from another device]. This device has <number> settings and hasn't been backed up yet. Please decide: "Fetch settings from server" or "Back up this device to the server"." | **Conflict:** there's already a backup on the server (often from another PC or Chrome profile), and this device has its own settings. Nothing is overwritten until you decide. The "Back up this device to the server" button appears as well | If the settings from there should apply: "Fetch settings from server". If this device's settings should apply: "Back up this device to the server" |

**After clicking "Fetch settings from server":**

| Text | Meaning | What to do |
|---|---|---|
| "Asking the server…" | in progress | wait a moment |
| "Not possible: not signed in" | Not signed in | sign in |
| "Not possible: Server unreachable" | No connection to the server | Check the internet, try again later |
| "Not possible: HTTP <number>" | Unexpected answer | try again later; if it persists: support |
| "Not possible: no response" (or a technical text from Chrome) | The background service didn't respond | Reload the background service (section 3) |
| "There's no backup on the server for this account yet." | Nothing is backed up for your account | nothing to fetch |
| Window "Apply settings from the server? Server: <date> (<number> settings) This device: <number> settings The settings on this device will be replaced. Keys (OpenAI etc.) and the product database stay." | Safety question | "OK" = apply, "Cancel" = change nothing |
| "Applied (<number> settings). Please reload open Cash Lister pages." | Done | Reload open Cash Lister tabs |
| "Applying failed." | Couldn't be applied | Try again; reload the background service; if it persists: support |

**After clicking "Back up this device to the server"** (only visible when there's a conflict):

| Text | Meaning | What to do |
|---|---|---|
| Window "The backup on the server (<number> settings from <date>) will be replaced by this device's <number> settings. Continue?" | Safety question | "OK" = replace |
| "Backing up…" | in progress | wait |
| "Backup failed: <reason>" | Reason e.g. "not signed in", "Server unreachable", "too large", "nothing to back up", "HTTP <number>" or "no response" | depending on the reason: sign in / try again later / shorten templates / reload the background service; if it persists: support |

---

## 9. Browser Lister

Where: sidebar → "Browser Lister" (formerly "Bulk Lister"). Full details: `listing-on-ebay.md`.

### 9.1 Windows when you click "Start"

| Message | When / meaning | What to do |
|---|---|---|
| "Not signed in or account disabled - please sign in on the Dashboard." | You're not signed in, your account is disabled or your subscription is suspended | Open the Dashboard, check the sign-in status (section 4.1 / 7.4) |
| "Please enter above how many listings should be created." | The "How many listings" field is 0 or empty | Enter a number greater than 0 |
| "Not signed in or session expired - please sign in on the Dashboard, then start." | With "Products from" = "Product database": the server rejects the session | Sign in again on the Dashboard |
| "Server unreachable - the product database is on the server. Please start again later." | The Product database can't be reached right now | Check the internet, try again later |
| "Product database not available: <reason>" | Another error while querying the database | Read the reason; if it persists: support |
| "The product database is empty - collect products first." | The database is empty | Collect products first (`finding-products-and-database.md`) |
| "All <number> products in the database are in progress right now - on another device or in the CSV Lister. Start again later." | There are products, but none is free right now. **"In progress"** means: a lister (on any device of your account) has just taken the product | Start again later or collect new products |
| "The Competitor scanner hasn’t found anything yet." | With "Products from" = "Competitor scanner", but the list of finds is empty | Search with the Competitor scanner first, or switch to "Product database" |

### 9.2 During and after the run

| Message | Where / meaning | What to do |
|---|---|---|
| "<number> available" or "<number> available · <number> in progress" | Next to "Products from": how many **free** products the source still has | nothing |
| "? available" | No response from the background service | Reload the page; if needed, reload the background service |
| "not signed in – please sign in on the Dashboard" | Next to "Products from" | sign in |
| "Server unreachable – count currently not available" | Next to "Products from" | Check the internet, wait |
| "⚠ Server unreachable – Lister paused, it continues on its own." (also with "(product database not ready yet)." or "(HTTP <number>)." at the end) | Next to "Products from": the running run is waiting for the server. No product is listed without the server. It tries again about every 30 seconds | Wait. You can end the run with "Stop & reset" |
| Window "Done - the set number of listings has been reached." | The number under "How many listings" has been reached (only without the timer) | nothing |
| "Done: <number> of <number> listed." | Final line below the progress bar | nothing |
| "Source used up - <number> of <number> listed. Collect new products first, then start again." (orange) | The source ran out before the target number was reached | Collect new products, then start again |
| "<number> of <number> listed. Browser Lister stopped: <reason> Then start it again." (orange) | The run ended early because the sign-in is gone or the server rejects the request in principle. Reason e.g. "Session expired – please sign in again on the Dashboard.", "Not signed in – please sign in on the Dashboard.", "Account disabled – please contact support.", "Subscription suspended – please check the Dashboard." or a text starting with "The claims server rejects the request (HTTP <number> …" and ending with "– please update the extension or contact support.". Whatever was already in progress is finished | Act as the reason says, then start again. With "… rejects the request …": check whether the newest version is running (version number at the bottom of the sidebar), otherwise send support a screenshot |
| "⏱ Timer: <number> of <number> listed this round. Then a <duration> pause." | Only with the "Timer" switched on: status of the current round | nothing |
| "😴 Sleeping – quota reached (<number> of <number>). Continuing in <time>." | Timer: the round is full, the run pauses and then continues on its own | Wait, or end it with "Stop & reset" |
| "Currently: FBA only on · Chinese sellers only off · GPSR off" (the values change) | "Tabs and filters" card: which product filters from Settings currently apply. The GPSR part doesn't matter for US accounts (GPSR details aren't used on ebay.com) | Change via "Change" next to it |
| "<number> listed successfully", "<number> failed" | Counters | Reasons for failures are in the status report (section 10) |

**FBA** means "Fulfillment by Amazon": Amazon stores and ships the goods itself.

---

## 10. Status report – messages per product

Where: Browser Lister → "Status report" button at the top right. Columns: "#", "Amazon link", "Status", "Message", "eBay link". "Status" shows "listed" (green), "failed" (red) or "Note" (a line about the run, not a product). The list doesn't refresh on its own: reload the page (F5) to see new entries. The "Clear" button empties it immediately, without asking. It also starts empty on every start and with "Stop & reset". Full details with tips: `listing-on-ebay.md` (section 23, "The status report and all messages").

Many messages start with a space. That has no meaning.

### 10.1 Success, product reservation and note lines

| Message | Meaning | What to do |
|---|---|---|
| "Listed successfully!" | The listing is live on eBay | nothing |
| "Product already reserved by another user" | Only for products from the Competitor scanner: another customer already has this product. It isn't listed | nothing; the product isn't for you |
| "Aborted: <reason>" | An unexpected error happened while opening the tabs or during the process. The product was released again | Try again; if it happens often: screenshot to support |
| "Follow-up error: <reason>" | The result was already decided and recorded; an error happened after that | Check in your eBay seller area whether the listing is there. If it happens often: support |
| Status "Note": "Server unreachable – Lister paused, it continues on its own." (also with "(product database not ready yet)." or "(HTTP <number>).") | The run is waiting for the server | wait |
| Status "Note": "Server reachable again – Lister continues (pause about <number> min)." | The pause is over | nothing |
| Status "Note": "Browser Lister stopped: <reason> Then start it again." | The run ended because the sign-in is gone or the server rejects the request (see 9.2) | as described there |

### 10.2 Checks on the Amazon page (before listing)

With these messages the product is **not** listed. The Amazon tab shows a warning title (section 11).

| Message | Meaning | What to do |
|---|---|---|
| "Product page doesn’t exist" | The page isn't a real product page (product deleted, error page, didn't load) | Open the link yourself and look |
| "Product is already listed (duplicate)" | You've already listed this product successfully from this Chrome profile | nothing; protection against duplicate listings |
| "Product contains a blacklisted word: <word>" | An entry from your blacklist (Settings → "Product filters" tab → "Blacklist" card, field "My list") appears as a whole word in the Amazon title, the description, the bullet points or the values of the product details. Parts of a longer word don't count | If the word wasn't meant: adjust the list |
| "ASIN and address (URL) don’t match" | Amazon redirected to a different product or variant. The **ASIN** is Amazon's 10-character product number | Check the link; if needed, import the right variant again |
| "Product has a minimum order quantity" | The product has a minimum order quantity above 1 | nothing |
| "Product is out of stock" | Out of stock according to Amazon, **or** the delivery time is longer than "Max. extended delivery time" (Settings → "Product filters" → "Amazon filters", default 20 days) | Try again later; check the value (note below). On amazon.com there's also a variant with "(stock text not recognized: …)" – see 24.2 |
| "Product ships internationally" | Amazon only ships the product internationally | nothing |
| "Not shipped by Amazon (shipping: <shipper>)" | The "FBA only" switch (Settings → "Product filters" → "When listing") is on, and in the **Buy Box** (the buy box on the right of the Amazon page) someone else ships | nothing, or turn the switch off |
| "Shipper not recognizable on the product page" | "FBA only" is on, but the Buy Box shows no shipping information (often: currently unavailable) | Look at the page yourself. If it happens with a lot of products: tell support (Amazon may have changed the page) |
| "Product has no free shipping" | No free shipping in the Buy Box | nothing |
| "Product is used" | The offer in the Buy Box is used | nothing |
| "Amazon price too high (filter “Max price”)" | The Amazon price is above "Max price" (Settings → "Product filters" → "Amazon filters") | Check the limit and the switch next to it |
| "Amazon price too low (filter “Min price”)" | The Amazon price is below "Min price" | Check the limit and the switch |
| "Not a Chinese seller" | "Chinese sellers only" is on, and the seller doesn't count as Chinese | nothing, or turn the switch off |
| "not signed in", plus the window "Not signed in - please sign in on the Dashboard." on the Amazon page | Your sign-in dropped during the run (also when your account is disabled or your subscription suspended) | Check the sign-in status on the Dashboard, then start again |

**Note on "Max. extended delivery time":** When listing (and in the Tracker) the entered value always counts, even when the switch next to it is off. If no value is entered, 20 days apply. If the Amazon page shows the note "Extended delivery time", the product also counts as not available. Only for the "→ database" button on Amazon search pages does the switch take effect. So if you want to allow longer delivery times, you have to raise the number; turning the switch off isn't enough for listing. **Not confirmed:** whether this behavior is meant to stay this way. For questions about it, refer the customer to support.

### 10.3 Title and AI

Since 46.0 the AI always writes the title. Exception: products from the Competitor scanner get the eBay seller's title.

| Message | Meaning | What to do |
|---|---|---|
| "AI title is empty" | Even after several attempts, the AI didn't deliver a title. Most common reasons: no OpenAI key, invalid key, no credit at OpenAI | Check key and credit (section 18) |
| "Title creation failed" | The title that was to be used contains the letter sequence "error" – also as part of a word (e.g. "Terror"). This applies to AI titles and to titles taken over from the Competitor scanner. The product is skipped | With AI titles a new attempt can help because the AI writes a different title. Products from the Competitor scanner always get the same title: skip the product |
| "Listing failed – no usable answer from the Amazon page" | After loading, the Amazon tab didn't deliver a result within about 4 minutes (page doesn't load, hangs, or the script crashed) | Open the link yourself; try again |
| An OpenAI message (e.g. "OpenAI credit used up: …") | Appears **instead of** "Listing failed – …" when an AI error occurred shortly before (within 90 seconds) | Section 18 |

### 10.4 On the eBay page

| Message | Meaning | What to do |
|---|---|---|
| "Skipped: someone else already offers this Amazon product on eBay (image match, distance <number>)" | The switch "Image check against other sellers' listings" (Settings → "Product filters" → "When listing") is on, and eBay shows another seller's listing with the same image | nothing; or turn the switch off |
| "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)" | eBay shows condition tiles (e.g. for clothing), but none of the ones searched for; the product isn't listed. On ebay.com Cash Lister always lists in the condition "New" | nothing; the product doesn't fit. If it happens a lot: ask support |
| "Not listed: error while filling in the eBay form (step “<step>"): <reason>" | Something went wrong while filling in the form; the step is named (the step name can appear in German) | Try again. If it often happens at the same step: screenshot to support |
| "Description couldn’t be written into the eBay editor: <reason> - listing aborted so it doesn’t go live empty." | The description didn't arrive in the eBay editor | Check the description template (`settings.md`, "Description template" tab), try again |
| "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)" | eBay would charge an insertion fee above 0, and posting automatically despite fees is off | Check the fees on eBay. If you want to post anyway: switch "Post even with an insertion fee" (Settings → "eBay & Business Policies" → "When posting") |
| "Listing failed, eBay gives no reason: <address>" | After submitting, no success page came, and no error text could be read | Check in your eBay seller area whether the listing is live after all or saved as a draft; try again |
| eBay's own error text | eBay refused the listing (e.g. a required detail is missing, selling limit reached) | Read the text. To see it in the eBay tab, turn off the "Close error tabs" switch in the Browser Lister. Selling limit: `listing-on-ebay.md` |
| "eBay error page - listing not created" | eBay showed an error page of the listing form | try again |
| "eBay server error (upstream connect error) - listing not created" | eBay page with a connection error (problem at eBay) | try again later |
| "Timed out: no feedback from the listing for 15 minutes" | The eBay part didn't report a result for 15 minutes. Common: eBay sign-in expired, a security check is open, "Submit listing automatically" (Settings → "Prices & Listing" → "Listing") is off – then the form waits for your click | Check the eBay sign-in and the switch; see `listing-on-ebay.md` |

### 10.5 Additions "format checked …" and messages about the listing format

Some messages have an addition like " · format checked: …" or " · format check: no feedback". There are also messages that start with "Not listed:" and mention the listing format, "auction" or "Buy It Now" (tab title for this, in German: "Nicht eingestellt: kein Sofort-Kaufen").

**There's no description for this check – please contact support with questions.**

---

## 11. Tab titles (while listing and on Amazon product pages)

**These tab titles are always in German**, even when Cash Lister's own pages are in English. Below you'll find the German wording as it appears and the meaning. When reporting a stuck run to support, copy the tab title exactly as it is.

### 11.1 Work tabs of the Browser Lister

While listing, the work tabs show in their title what's happening right now. The complete list is in `listing-on-ebay.md` (section 24, "Tab titles and tab icons while listing"). Important for troubleshooting:

**Amazon tab – warning titles (the product is skipped):**

| Tab title (German) | Meaning |
|---|---|
| "WARNUNG! SEITE EXISTIERT NICHT" | page doesn't exist |
| "WARNUNG! SCHON GELISTET (DUPLIKAT) - ZUM LISTEN BESTÄTIGEN - …" | already listed (duplicate) |
| "⚠️ WARNUNG! PRODUKT ENTHÄLT BLACKLIST-WÖRTER (<word>) - ZUM LISTEN BESTÄTIGEN - …" | product contains blacklist words |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN - …" | ASIN doesn't match the address |
| "ÜBERSPRUNGEN! Mindestbestellmenge" | skipped: minimum order quantity |
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN - …" | out of stock |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN - …" | international shipping |
| "WARNUNG! NICHT FBA - ZUM LISTEN BESTÄTIGEN - …" | not FBA |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN - …" | no free shipping |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN - …" | used |
| "WARNUNG! PREIS ZU HOCH - ZUM LISTEN BESTÄTIGEN - …" | price too high |
| "WARNUNG! PREIS ZU NIEDRIG - ZUM LISTEN BESTÄTIGEN - …" | price too low |
| "WARNUNG! KEIN CHINESISCHER VERKÄUFER - ZUM LISTEN BESTÄTIGEN - …" | not a Chinese seller |
| "Auto-Listing - <ASIN>  FEHLER! Nicht angemeldet!" | error: not signed in |
| "Auto-Listing - <ASIN>  FEHLER! Titel ist leer!" | error: title is empty |
| "Auto-Listing - <ASIN>  FEHLER! Titel-Erstellung fehlgeschlagen!" | error: title creation failed |

- The meaning matches the messages in 10.2 and 10.3.
- The addition "ZUM LISTEN BESTÄTIGEN" ("confirm to list") is just old wording. There's no button you could use to list the product anyway.
- With a blacklist hit, the end of the title shows the word found instead of the product name.
- The titles "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - …" and "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - …" are explained in section 24.1.

**Amazon tab – normal flow:** "Auto-Listing - <ASIN>", "Prüfe chinesischen Verkäufer..." (checking for a Chinese seller), "Auto-Listing - KI-Titel wird erstellt...- <ASIN>  KI-Titel wird erstellt..." (AI title is being created), "Auto-Listing - <ASIN>  Erstelle Bild..." (creating image), "Wird bei eBay gelistet: <title> - <ASIN>  ..." (being listed on eBay).

**eBay tab – end:**
- "Angebot eingestellt!" (green icon) = listing created.
- "Einstellen fehlgeschlagen!" (red icon) = not listed (also on eBay's error page).
- "Beschreibung fehlgeschlagen" (description failed), "Abgebrochen: Fehler beim Ausfuellen" (aborted: error while filling in) = aborted.
- "Nicht eingestellt: kein Sofort-Kaufen" (not listed: no Buy It Now) = see 10.5.
- "✅ Sperrbegriffe aus den Artikelmerkmalen entfernt" (restricted words removed from item specifics) = the extension checked the item specifics for restricted words and emptied the affected ones. The title appears after every check, even if nothing had to be emptied. Not an error.
- Titles starting with "eBay-Produktsuche" (eBay product search) belong to the beginning of the process (eBay is looking for the matching product page). Not an error.

### 11.2 Amazon product pages you open yourself

Even when you open an Amazon product page by hand, the extension checks the page when it loads and puts warnings in front of the tab title. This is **not an error message** and has no consequences: nothing is listed and nothing is saved. It's just a hint of how the Browser Lister would judge the product. Several warnings can appear in a row.

| Tab title starts with (German) | Meaning |
|---|---|
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" | Out of stock according to Amazon, or delivery time too long (like "Product is out of stock" in 10.2) |
| "WARNUNG! LIEFERZEIT VERLÄNGERT - ZUM LISTEN BESTÄTIGEN -" | Delivery time longer than "Max. extended delivery time" (note in 10.2) |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN -" | No free shipping in the Buy Box |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN -" | The offer in the Buy Box is used |
| "WARNUNG! MINDESTBESTELLMENGE <number> - ZUM LISTEN BESTÄTIGEN -" | Minimum order quantity above 1 |
| "WARNUNG! KEIN PRIME - ZUM LISTEN BESTÄTIGEN -" | The extension doesn't recognize the offer as Prime/shipped by Amazon |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN -" | International shipping only |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN -" | Amazon shows a different product or variant than the link |
| "⚠️ BLACKLIST-WORT GEFUNDEN: <WORD> -" | An entry from your blacklist appears on the page (same rules as in 10.2) |

With a blacklist hit, the extension replaces the actual page title with the word found. The tab is then called e.g. "⚠️ BLACKLIST-WORT GEFUNDEN: WORD - word". With most warnings the tab icon changes too.

**Good to know:** "KEIN PRIME" on a page you opened yourself is a different check from the shipping check when listing. When listing, the extension checks the shipper in the Buy Box (see "Not shipped by Amazon" in 10.2). The two results can therefore differ. What counts for listing is the check during listing.

---

## 12. Amazon search pages: the "→ database" button (Grabber)

Where: on amazon.com search pages and seller storefronts, at the bottom right. The round button shows e.g. "📦 <number> products → database". Messages appear in a white box above it. Final messages disappear on their own after about 8 seconds; progress messages ("Importing …", "Checking the seller …", the "⛔" messages, server errors) stay until the next message comes. Full details: `finding-products-and-database.md`.

Good to know:
- The "only sold by Amazon" switch on the search page is the same setting as "Sold by Amazon only" in Settings → "Product filters" → "Amazon filters".
- How many check tabs open at the same time depends on the "Parallel tabs" field in the Tracker.
- Since 46.0 the Product database is on the server. Without signing in or without the server **nothing** is imported, and the box says so.
- With a US account, the Grabber only takes products from amazon.com; amazon.de pages are refused (section 24.2).

### 12.1 Labels on the button and the checkmarks

| Text | Meaning |
|---|---|
| "📦 <number> products → database" / "📦 <number> of <number> products → database" | This many products would be imported ("of" when some are unchecked) |
| "… · <number> excluded by filters …" | This many tiles are filtered out by the filters from Settings. Hovering with the mouse shows which filter: e.g. "• <number> × delivery takes longer than <number> days (Settings → Product filters → “Max. extended delivery time”)", "• <number> × Amazon price outside … (Settings → Product filters → “Min price” / “Max price”)", "• <number> × fewer than <number> stars (Settings → Product filters → “Min. stars”)", "• <number> × fewer than <number> in stock (Settings → Product filters → “Min. stock quantity”)", "• <number> × fewer than <number> reviews (Settings → Product filters → “Min. reviews”)" |
| "… · only sold by Amazon (checking)" / "… · <number>× Amazon, <number>× others, <number> still open" | The "only sold by Amazon" switch is on; status of the seller check |
| "⏳ Sellers <number>/<number> · <number>× Amazon · <number> tabs – click = cancel" | The seller check is running. A click cancels it |
| Checkmark pill on the product image: "import", "skipped", "Amazon ✓", "not Amazon", "no offer" | Status per product. On hover: "Uncheck = don’t import", "Seller: <name> – won’t be imported" or "No offer in the Buy Box (not available) – won’t be imported" |
| "📚 Whole store → database" / "⏳ Page <number> … (<number> products)" / "⏳ Importing <number> …" | Second button in the seller storefront and its progress |

### 12.2 Messages in the box

| Message | Meaning | What to do |
|---|---|---|
| "Importing <number> products …[ With this many it takes a while.]" | In progress | wait |
| "✅ <number> new in the database · <number> already in the database · <number> already listed · <number> reserved by other customers · total: <number>" | Result. "already in the database" = was already in your Product database. "already listed" = is in your entered Google Sheets or is already confirmed as listed for you. "reserved by other customers" = another customer has it. "total" = products now in the database. At the end there may be "(<number> unchecked)" or details about sellers that were sorted out | nothing |
| "✅ Whole store: <number> page(s), <number>[ of <number>] tiles checked · <number> new in the database · <number> already in it · <number> already listed · <number> reserved by other customers." | Result of "📚 Whole store → database" | nothing |
| "❌ Nothing imported – server unreachable. Please try again later." | The server isn't responding; nothing was saved | Click again later |
| "❌ Please sign in to Cash Lister first – nothing imported." | Not signed in (also when your account is disabled or your subscription suspended) | Sign in on the Dashboard, then click again |
| "⚠️ Only partly imported – <message>" | With a lot of products, the server dropped out midway. The message says how many are already in | Just import again; duplicates are detected |
| "❌ Nothing imported: <reason>" | Another error; nothing saved | Read the reason; if it persists: support |
| "❌ Error: <reason> – update/reload the extension in this browser?" | The import didn't arrive. Common: "no response from the background service" | Reload the Amazon page; reload the background service (section 3); click again. No duplicate products are created by this |
| "❌ Error: <reason>" | The same for the "Whole store" import | as above |
| "… background service not responding, trying again (<number>/2) …" | The extension tries again on its own | wait |
| "All <number> products are unchecked – nothing to import." | All checkmarks are removed | Set the checkmarks again |
| "No product tiles found on this page." | There are no suitable products on the page, or all are excluded by filters | Check the filters; try another page |
| "Nothing found – all tiles excluded by the filters?" | "Whole store" found nothing suitable | Check the filters in Settings |
| "Page <number>: HTTP <number> – stopped, what was found so far is imported." | While paging, Amazon didn't deliver a page | What was found is imported anyway. Try again later for the rest |
| "Stopped while paging: <reason>" | Unexpected error while paging | Reload the page, try again |
| "Checking the seller of <number> products in <number> tabs (about <time>). Click again = cancel." | With "only sold by Amazon": the extension briefly opens each product page in its own tab | wait |
| "⛔ Amazon shows a captcha – check paused. The tab with the captcha is in front: solve it there, then click here again. <number> of <number> are checked and stay remembered; another click checks only the rest. Nothing has been imported yet." | Amazon shows a security check | Solve the check yourself in the front tab, then click again |
| "⛔ Amazon shows a captcha or a block page – check paused. Open an Amazon product page, solve the captcha and click again. …" | Amazon is throttling or showing a block page | Open an Amazon product page, solve the check, wait a while, click again |
| "⛔ Several product pages couldn’t be loaded (<reason>) – check paused. …" | Several product pages in a row couldn't be checked. Reasons e.g. "Price not available – Amazon is probably throttling", "no product page received", "Product page not loaded within 45 s", "Product page doesn’t load (Chrome error page)", "Tab couldn’t be opened (…)", "Check tab was closed", "no response within <number> s", "Background service not responding", "HTTP <number>" | Wait a while, check the internet, don't close check tabs by hand, click again. With "Background service not responding": reload the background service |
| "Extension was reloaded – reload the Amazon page" (as the reason) | The extension was reloaded while the page was open | Reload the Amazon page (F5) |
| "Check canceled. …" | You canceled | nothing; another click checks the rest |
| "All products were unchecked during the check – nothing imported." | All checkmarks removed during the check | nothing |
| "The product isn’t sold by Amazon …" / "None of the <number> products is sold by Amazon (…) – nothing imported." | With "only sold by Amazon": none of the products is sold by Amazon itself. In brackets, the most common sellers | nothing, or turn the switch off |
| "Amazon’s seller ID for <marketplace> isn’t on file – “only sold by Amazon” doesn’t work here. Turn the switch off." | On this Amazon marketplace the extension can't recognize Amazon as the seller | Turn off the "only sold by Amazon" switch |

---

## 13. Product database

Where: sidebar → "Product database". Since 46.0 the list is stored **per account on the server**: all devices of your account see the same list. Full details: `finding-products-and-database.md`.

### 13.1 Header line and red error box

| Text | Meaning | What to do |
|---|---|---|
| "<number> products · <number> free · <number> in progress" | Status. **"In progress"** = just taken by a lister (Browser Lister or CSV Lister, on any device of your account) | nothing |
| "Product list unavailable right now" | The list didn't come from the server; the red error box is above it | see below |
| Error box "Please sign in first – you can do that on the Dashboard." with the buttons "Try again" and "Go to Dashboard (sign in)" | Not signed in, session expired, account disabled or subscription suspended | Click "Go to Dashboard (sign in)" and check the sign-in status there |
| Error box "Server unreachable – the product database now lives on the server. Please try again later." | No connection to the server | Check the internet; later click "Try again" |
| Error box "Error: <message>" | Another error, e.g. a text that starts with "The claims server rejects the request …" and ends with "… please update the extension or contact support.", or "Error: no response" | Reload the page. With "… rejects the request …": check whether the newest version is running (version number at the bottom of the sidebar), otherwise support. With "no response": reload the background service (section 3) |
| "<number> products are still being transferred to the server…" | On the first start of 46.0, this PC's previous list is transferred to the server automatically | wait; the page refreshes on its own |
| "<number> products on this device are waiting to be transferred to the server after sign-in." or "… waiting to be transferred to the server once it's reachable." | This PC's old list hasn't been transferred yet | sign in, or wait. The transfer then runs on its own |

### 13.2 "Add links" card

| Message | When / meaning | What to do |
|---|---|---|
| "Adding <number> links…[ With many links this takes a moment.]" | After clicking "Add to database" | wait |
| "✅ <number> added[, <number> already in][, <number> already listed][, <number> taken (another customer already has it)][, <number> ignored without a recognizable ASIN]." | Result. "already in" = was already in the database. "already listed" = is in your Google Sheets or already confirmed as listed for you. "taken" = another customer has it; it doesn't go into your database. "without a recognizable ASIN" = the line was neither an Amazon link nor an ASIN | nothing; correct wrong lines if needed. With a US account, links from amazon.de are refused (24.2) |
| "Nothing imported – server unreachable. Please try again later." | Server gone; **nothing** saved. The links stay in the field | Later just click "Add to database" again |
| "Nothing imported – please sign in on the Dashboard first." | Not signed in (or account/subscription locked) | sign in, then try again |
| "Only partially imported – <message>" | With many links (more than 200) the server dropped out midway. The message starts with the reason, e.g. "Claims server unreachable … – please try again later." or "Product database on the server not ready yet (HTTP 503) – please try again later.", and ends with "Of <number> products, the first <number> were processed (<number> new), the rest weren’t – just import again, duplicates are detected." | Import again later |
| "Nothing imported – <message>" (e.g. starting with "Error:") | Another error | Read the message (see 13.1); if it persists: support |

### 13.3 "Product list" card: deleting, export, sorting

| Message | Meaning | What to do |
|---|---|---|
| Column "In progress": "<device name> until <time>" (possibly "(this device)") | A lister has taken the product until this time. Afterwards it's free again | nothing |
| Window "<ASIN> is currently in progress (…). Delete anyway? …" | After clicking "✕" on a product in progress. If you delete it while it's being listed, the reservation is gone | Only "OK" if the device is no longer working on it (e.g. it crashed) |
| "<ASIN> just went into progress and stays – after reloading you can delete it with confirmation." | A lister took the product between display and click | Reload the page, try again if needed |
| "<ASIN> was no longer in the database." | Another device has listed or deleted it in the meantime | nothing |
| Window "Really delete ALL products from the database? This applies to all devices on your account – the list will then be empty everywhere." | After clicking "Delete all" | "OK" deletes everything that isn't in progress right now |
| "Database cleared." | Everything deleted | nothing |
| "1 product is in progress and stays (can be deleted individually with ✕)." / "<number> products are in progress and stay (can be deleted individually with ✕)." | "Delete all" leaves products in progress | If needed, delete them one by one with "✕" (with confirmation) |
| "Exporting…" / "<number> links exported." / "The database is empty – nothing to export." | Around "Export as TXT" | nothing |
| Window "Sorting failed: <reason>" | The new sort order wasn't saved | Reload the page, try again |

### 13.4 The "Check sheet sync" button

| Message | When / meaning | What to do |
|---|---|---|
| "Checking sheets…" | in progress | wait |
| "No sheets set. Enter the main sheet and/or more shop sheets in the Tracker." | No Google Sheets are entered in the Tracker | Enter the links in the Tracker, card "Google Sheets" |
| "✅ <name>: <number> ASINs read" | Sheet read | nothing |
| "⚠️ <name>: 0 ASINs – sheet empty or format not recognized" | The sheet can be reached, but no ASINs were found. Recognized are Amazon links (e.g. with "/dp/") and ASINs starting with "B0" | Check the content of the sheet |
| "❌ <name>: not readable (sharing “Anyone with the link – Viewer”? Macro without doGet?)" | Sheet not readable. <name> is e.g. "Main sheet (read link)", "Main sheet (web app /exec)" or "Shop sheet 1" | The safest way is to enter the normal Google Sheets link (starts with "https://docs.google.com/spreadsheets/d/") and share the sheet in Google as "Anyone with the link – Viewer". If the name says "Main sheet (web app /exec)", the Tracker field "Main sheet – read link" is empty; enter the normal sheet link there. The part "Macro without doGet?" only concerns web app addresses you entered (ending in "/exec"). **Not confirmed:** what such a script has to look like exactly; refer to support for that |
| "<number> already-listed ASINs in total for the sync." | Total | nothing |
| "Error: <reason>" | The check failed | Reload the page, try again |

Important: a sheet that can't be read is simply skipped during import. It doesn't block any product then, but it doesn't protect against duplicate listings either.

---

## 14. Competitor scanner

Where: sidebar → "Competitor scanner". Full details: `finding-products-and-database.md`. Errors appear in red below the start area; above them are a log and a status line. With a US account the seller link must be on ebay.com (24.2).

### 14.1 Start and finish

| Message | Meaning | What to do |
|---|---|---|
| "Please paste the link to the seller’s product page." | The "Link to the seller’s product page" field is empty | Paste the link of the eBay page that shows the seller's items |
| "Please paste an eBay link – the page that shows the seller’s products." | The link isn't an eBay link | Paste the right eBay link |
| "Error: No products found. Does the pasted page really show the seller’s items?" | No items were recognized on the first page | Open the link in the browser and check |
| "Error: <reason>" (plus "ERROR: <reason>" in the log) | Another error | Try again; if it persists: screenshot to support |
| "Done – <number> new matches from <number> products[ (<number> listings pointed to a product already found)]." | Run finished | Finds are in the "Found products" table |
| "Stopped. …" | You clicked "Stop". The finds up to then stay | nothing |
| "stopping…" / "Stop requested – the current step will finish first." | After "Stop" | wait a moment |
| Header line "<number> new matches in this run · <number> already in the list · <number> without an identical image · <number> below minimum sales" | Interim status | nothing |

### 14.2 Log lines (a selection, the important ones)

| Line | Meaning |
|---|---|
| "No items visible yet – waiting and reading again…" | eBay hasn't finished displaying the page yet |
| "Seller tab had moved – back to page <number>." | The seller tab was on a different page; the extension corrects this. Don't touch the tab while scanning |
| "… → skipped (below <number>)." | Too few sales according to "Min. sales" |
| "eBay image couldn’t be loaded → skipped." | The image of the eBay listing couldn't be loaded |
| "Price unknown (eBay or Amazon) → skipped." | With the price filter: a price is missing |
| "No markup setting found – price filter skipped." | No markup is set up (Settings → "Prices & Listing" → "Prices"); the price filter doesn't apply |
| "Undercut too small: my price $<amount> vs. theirs $<amount> → skipped." | Your selling price wouldn't be far enough below their price (fields "at least … %" and "and at least … $") |
| "<ASIN> is already in your finds (different listing, same product)." | Duplicate, not counted again |
| "Product already reserved by another user → skipped." | Another customer has the product |
| "Product reservation isn’t responding – the match is added anyway." | No answer about the reservation within 25 seconds |
| "⚠ added without a reservation – product reservation didn’t confirm." | The find is in your list but not reserved for you (usually: not signed in or server unreachable) |
| "✓ Match: <ASIN> (<price>) – image distance <number>." | Found |
| "no identical image (best distance <number>, closest: <ASIN>)." | No Amazon product with the same image found |
| "NOT saved: <reason>" | The find couldn't be saved |
| "Page limit reached (<number>)." | "Max. pages" field reached |
| "No next page: no next button on the page." / "… next button grayed out (last page)." / "… page not readable." | End of the seller's pages, or page not readable |

### 14.3 "Found products" area

| Message | Meaning | What to do |
|---|---|---|
| Window "Discard all collected finds? Their product reservations will be released." | After "Discard all" | "OK" deletes the list and releases the reservations |
| "discarding…" / "discarded, reservations released." | Progress/result | nothing |
| "Nothing to export." | List of finds is empty | nothing |
| Window "Export <number> products? They’ll be removed from this list and their product reservations released – the CSV file will then be the only copy. Import it on the other computer so the products are reserved for you again there." | After "Export (CSV)" | Only "OK" if you really want to move the finds to another computer. Keep the file safe afterwards |
| "<number> products exported, removed from the list and reservations released." | Export done | Import the file on the other computer with "Import (CSV)" |
| "reading file…" / "checking reservations… <number> of <number>" | Import running | wait |
| "File is empty." | Empty file chosen | choose the right file |
| "No valid ASINs found in the file." | No line with a valid ASIN | Use the file from "Export (CSV)" |
| "<number> of <number> added[, <number> already reserved by others][, <number> were already in the list]." | Result of the import | nothing. With a US account, lines from amazon.de aren't imported (24.2) |
| "⚠️ <number> products were added WITHOUT a reservation – product reservation didn’t confirm. They’re still available to other users." (orange) | Not reserved | Check your sign-in; in Settings, "Check connection" (8.2) |
| "Can’t read your finds: <reason>" / "Error: <reason>" | Unexpected error | Reload the page; if it persists: support |

---

## 15. Tracker

Where: sidebar → "Tracker" (formerly "CSV Tracker"). The Tracker compares the prices and quantities of your eBay listings with Amazon and uploads the changes to eBay. Full details: `tracker.md`.

Many messages appear as small colored pop-ups at the bottom right, each with the time in front. Red pop-ups (problem) stay for about 30 seconds, blue ones (information) for about 12 seconds. At most 6 are visible at the same time; with more, the oldest disappear first. If you missed a message: it's also in the page's console (F12), but that's only needed for troubleshooting together with support.

### 15.1 On opening and at the start

| Message | Meaning | What to do |
|---|---|---|
| A window saying you need a membership for the Tracker, followed by a blank page | Despite the wording: **you're not signed in, your account is disabled or your subscription is suspended.** There are no plans to "upgrade" in the extension | Check and sign in on the Dashboard, then reload the Tracker tab |
| "Reading report… (<number>)" | The active listings report is being read; the number counts the rows read | wait |
| "Report: <number> rows loaded" / "Report: none loaded" | Status at the top of the run card | With "none loaded": first click "Load listings from eBay" |
| "No rows to process – load an active listings report first." | "Start run" was clicked, but no active listings report is loaded | First click "Load listings from eBay" or choose a CSV file |
| Tab title "⛔ Tracker stopped – <number>% without a result" or "⛔ Tracker stopped – 200 items in a row not buyable" | The emergency stop was triggered | see 15.5 |

### 15.2 "Load listings from eBay" (getting the active listings report)

The extension opens the eBay reports page in Seller Hub (on ebay.com: "www.ebay.com/sh/reports/downloads") in a background tab (it doesn't come to the front) and closes it again afterwards. Its tab title shows "Bericht wird erstellt…" (German for "report is being created") and at the end "Bericht fertig" ("report done"). That can take a few minutes; the extension waits up to about 10 minutes for the report. Which eBay site is used is set by your account's country – for US accounts ebay.com.

| Message (pop-up) | Meaning | What to do |
|---|---|---|
| "CSV download failed: No eBay domain set (Settings → Prices & Listing → “Domain”)." | The extension doesn't know which country to use. The field is called "Country" today and is set by your account | Check that you're signed in (the country then shows "Set by your account" in Settings → "Prices & Listing" → "Listing"), reload the Tracker. If it persists: support |
| "CSV download failed: eBay redirected to another page (<address>) - you are probably not signed in there." | eBay sign-in missing or expired | Sign in to eBay in the same Chrome profile, click again |
| "CSV download failed: eBay delivered an HTML page instead of the report (sign-in expired?)" | Same thing | sign in to eBay again |
| "CSV download failed: The report from eBay came back empty" / "… The report came back empty (no CSV in the eBay page’s answer)." | eBay delivered an empty report | Try again later; check whether you have active listings |
| "CSV download failed: Fetching the report failed, status <number>" | eBay didn't hand out the finished report | Try again later; check the eBay sign-in |
| "CSV download failed: The eBay reports page isn’t responding (<reason>)." | The reports page didn't respond | Check the eBay sign-in, try again later |
| "CSV download failed: Timed out waiting for: <step>" | On the eBay reports page the extension didn't find a button or field in time. <step> is e.g. "“Download” button in the banner", "“Source” selection", "“All listings” option", "“Create report” button" or "new report row" | Try again later. If it always happens: tell support (eBay may have changed the page) |
| "CSV download failed: No answer from the eBay page within <number> s" / "… The eBay page sent an empty answer" | The eBay page didn't answer, or answered wrongly | Try again later; check the eBay sign-in |
| "CSV download failed: <reason> (no response from the background)" / "… The background replied, but without a result: …" | The background service restarted in the meantime | Click again; if needed, reload the background service |

After loading successfully, the sheet sync (15.8) and the product reservation sync (15.9) follow automatically, so their pop-ups come right after. The same happens when you choose the listings file by hand (field next to "or").

### 15.3 "Status" column in "Processed items"

**Important for reading it:** Apart from "Success" and "Skipped", the status texts usually start with "Error: ", for example "Error: Item not available on Amazon" or "Error: ERROR_503: IP blocked by Amazon". The "Error: " alone doesn't say how serious it is. What matters is the text after it.

| Status (text after "Error: ") | Meaning | What happens when uploading |
|---|---|---|
| "Success" | Price and availability read from Amazon | Price/quantity are updated according to your settings |
| "Skipped" | The listing doesn't belong to the chosen supplier. Usually: the **SKU** (the "Custom label", your own item number on eBay) wasn't assigned by this extension, e.g. for listings created by hand. If "Supplier" is set to "None", **every** row becomes "Skipped" | Nothing, the listing stays unchanged |
| "ERROR_503: IP blocked by Amazon" | Amazon is throttling, showing a security check or an error page | **Temporary:** nothing is changed, the next run checks again. Counts toward the automatic pause (15.4) |
| "ERROR_503: Timed out fetching the product data (supplier amazon, ASIN <ASIN>)" | The product page didn't respond in time | Temporary, nothing is changed. Counts toward the automatic pause |
| "ERROR_503: Tab failed to load: <reason>" (e.g. "net::ERR_…") | Network error while loading the page | Temporary, nothing is changed. Counts toward the automatic pause |
| "Timeout: no response from the page in the tab." / "Timeout: page in the tab did not finish loading" / "Timeout: page did not settle" | The check tab didn't deliver data in time (page too slow or stuck) | Temporary, nothing is changed. Does **not** count toward the automatic pause |
| "Network error while fetching the Amazon data" | Network error | Temporary, nothing is changed |
| "Unknown error" or texts like "Could not establish connection …", "… message port closed …" | Connection to the background service broke off | Temporary, nothing is changed |
| "Item not available on Amazon" | Not available according to the Amazon page. A delivery time that's too long (over "Max. extended delivery time", see the note in 10.2) usually ends up here as well | **Final:** depending on the setting "Sold-out / failed items", the quantity is set to 0 ("Set quantity to 0") or the listing is ended ("End listing") |
| "Delivery time on Amazon extended" | Delivery time longer than "Max. extended delivery time". Rare, because the delivery time is usually already caught as "not available" | Final, as above |
| "Item not Prime-eligible on Amazon" | The extension doesn't recognize the offer as Prime-eligible | Final, as above |
| "Item without free shipping on Amazon" | No free shipping | Final, as above |
| "ASIN mismatch: expected <ASIN>, got <ASIN>" | Amazon redirected to a different product or variant | Final, as above. With many such rows, look at the product yourself |

**Good to know:**
- In the "Upload settings" window, "Failed / sold out in total: <number>" counts all rows with "Error" in the status (temporary and final) plus rows with quantity 0. So the number doesn't say how many listings will be ended.
- The Tracker checks on the Amazon site of your account's country – for US accounts amazon.com – and uploads to ebay.com. The "eBay site" field only shows "Country: USA". If the products of your listings come from a different Amazon site, you get lots of wrong results.
- If you resume a run (after "Pause" or after the block pause), or the report has already been fully checked, "Start run" first checks the rows with "ERROR_503" again. A completely new run checks all rows anyway.
- Which cases count as temporary is recognized by the program from words in the status text. **Not confirmed:** whether every possible error message is classified correctly. With unusual status texts, look at "Preview (first 3 items)" in the "Upload settings" window before the next upload, or ask support.

### 15.4 "⏳ Hold on!" – automatic pause when Amazon blocks

Window: "⏳ Hold on!" – "Amazon has temporarily blocked your IP because of too many requests." – "The Tracker waits a moment and then continues on its own." – "Continuing in <number> seconds…"

- **When:** More than 10 products **in a row** came back with an "ERROR_503 …" status.
- **Meaning:** Amazon is throttling. The Tracker pauses for 120 seconds (countdown in the window) and then continues on its own.
- **What to do:** Wait. The "×" at the top right closes the window. The run then stays paused and only continues with "Start run". If it happens often: lower the number in "Parallel tabs".

### 15.5 "⛔ Emergency stop"

Pop-up: "⛔ Emergency stop: <number> of <number> items without a usable result (<number>%). Run stopped, nothing uploaded." or "⛔ Emergency stop: 200 items in a row rated as not buyable. Run stopped, nothing uploaded." Plus the tab title "⛔ Tracker stopped – <number>% without a result" or "⛔ Tracker stopped – 200 items in a row not buyable".

- **When:** Either 200 items in a row counted as not buyable (a "Success" resets the count; "Skipped" and temporary errors like "ERROR_503" don't count), or, from 200 checked items on, more than 70% had no "Success" ("Skipped" doesn't count).
- **Meaning:** Protection for your shop. If Amazon stops delivering pages (silent block, changed pages, network problem), that would look like "not available", and the Tracker would set lots of listings to 0 or end them. That's why it stops and uploads **nothing**. "Repeat continuously" doesn't schedule a new run.
- **What to do:**
  1. Open a few Amazon product pages yourself: is there a security check or block page? Then solve it and wait a while.
  2. Check the internet connection.
  3. Look in the table for which status texts show up a lot.
  4. Only then click "Start run" again.
  5. If everything looks normal and the stop still triggers: tell support.
- If you have fewer than 200 checked listings ("Skipped" doesn't count), the emergency stop never triggers.
- The tab title "⛔ Tracker stopped …" stays until you reload the page.
- On amazon.com there's an additional emergency stop for a wrong delivery address or currency: section 24.1.

### 15.6 Uploading to eBay

Since 46.0 the Tracker uploads automatically after **every** finished run (there's no switch for this anymore). For that it opens the eBay upload page in Seller Hub itself (on ebay.com: "www.ebay.com/sh/reports/uploads") in its own tab, which comes to the front, and uploads the file there. Which eBay site is used is set by your account's country. If it worked, the tab closes again. With a real error it stays open so you can read eBay's message.

Tab titles of this upload tab (in German): first interim steps like "⏳ Hochladen startet" (upload starting), "🔍 Suche Knopf „Vorlage hochladen“" (looking for the upload button), "📂 Öffne Dialog…" (opening dialog), "📤 Lade Datei hoch…" (uploading file), "🔍 Warte auf neue Zeile" (waiting for a new row), "🔄 Warte auf Ergebnisse" (waiting for results), and at the end "✅ Hochladen fertig!" (upload done) or "❌ Hochladen fehlgeschlagen" (upload failed).

| Message (pop-up) | Meaning | What to do |
|---|---|---|
| "No price/quantity changes – upload skipped." | Nothing has changed since the last transfer (or since loading the active listings report) | nothing |
| "✅ Uploaded <number> changed rows to eBay." | Uploaded | If you like, check the result on eBay's upload page |
| "Upload to eBay failed: <reason>" | Uploading didn't work. Reasons e.g. eBay sign-in expired or a button on the upload page not found ("Timed out waiting for: …") | Look at the open eBay tab, sign in to eBay, try again |
| "Upload to eBay failed: unknown" | The extension got no confirmation. Usually the upload goes through anyway in this case | Check on eBay's upload page whether the file arrived before you upload again. **Not confirmed:** what the eBay menu items that lead to this page are called exactly; the address above takes you straight there |

### 15.7 Continuous mode ("Repeat continuously")

| Pop-up | Meaning |
|---|---|
| "Continuous mode on – next run at <time>." | After a run: when the next one starts (interval: field "Pause … minutes") |
| "Continuous mode: fetching the current active listings report…" | Before every run the Tracker gets the report again |
| "Continuous mode: new run starting (<number> rows)." | Run starts |
| "Continuous mode: report not available – running with the last data." (red) | The new report didn't arrive; the Tracker works with the last loaded data. Usually the eBay sign-in has expired. Check it, otherwise new sales are missing from the calculation |

### 15.8 Google Sheets

These pop-ups appear every time an active listings report has been loaded (via "Load listings from eBay", by hand or in continuous mode). They depend on what's entered in the "Google Sheets" card. For every listing with a readable SKU the extension sends the eBay item number and the Amazon link to the main sheet.

| Pop-up | Meaning | What to do |
|---|---|---|
| "Sheet sync skipped: no main sheet (web app URL) set." | The field "Main sheet of this shop – web app URL" is empty | If you don't use a sheet: ignore it. Otherwise fill it in |
| "Sheet sync: the main sheet URL looks invalid (it must start with http/https)." | The entry isn't an address | Enter the complete address |
| "Sheet sync: 0 valid rows out of <number> listings (<number> with an undecodable SKU). Nothing sent, so the sheet doesn’t get cleared." | None of your listings had an SKU assigned by the extension | Deliberate protection. If in doubt: support |
| "✅ Sheet updated: <number> rows sent. Script reports: <text>" | Success | nothing |
| "Sheet NOT updated: Google requires a sign-in or authorization. The web app isn’t shared with everyone – in Apps Script, under “Deploy → Manage deployments”, click the pencil icon and set BOTH: “Execute as: Me” and “Who has access: Anyone” (not “Anyone with Google account”). Then save; the /exec URL stays the same." | The Google web app isn't shared | Set it up in Google Apps Script exactly as the message describes |
| "Sheet NOT updated: Google returned a web page instead of a script response. …" | The deployment is outdated or not shared | As in the message: redeploy in Apps Script and enter the new address |
| "Sheet update sent: the script ran but replied with an HTML page …" / "Sheet update sent, but the script returned nothing …" | Whether the data arrived can't be said | Check the sheet |
| "Sheet NOT updated: HTTP <number>. Response: …" / "Sheet NOT updated – the script reports: …" / "… reports an error: …" / "Sheet update failed: …" | Error while sending or in the script | Read the text; check the script setup. **Not confirmed:** how the Google script has to be built; refer to support for that |

### 15.9 Product reservation sync (after loading the active listings report)

During this sync, the extension reports which products you have on eBay. That confirms your reservations and releases ended listings. It runs every time an active listings report has been loaded. If you're not signed in, it doesn't happen, without a message.

| Pop-up | Meaning | What to do |
|---|---|---|
| "✅ Product reservation synced: <number> items · <number> confirmed · <number> new · <number> released" | Success | nothing |
| Orange box "⚠️ Product reservation: the report contains far fewer listings than saved so far. So nothing was released; everything else keeps running normally. Are these listings really gone from eBay? Then click OK – they’ll be released." (or a variant with numbers: "… this sync would release <number> of <number> products saved as listed – more than half. …"), with the buttons "Not now" and "OK – release" | To be safe, nothing was released because far fewer listings were reported than were confirmed before. This protects you from an incomplete report releasing your products | Check whether the right and complete active listings report was loaded. Only click "OK – release" if those listings are really gone from eBay. "Not now" releases nothing ("Product reservation: nothing released. This message comes back at the next sync.") |
| "Note on product reservation: <number> of <number> listings have no readable ASIN in the SKU and were NOT part of the sync. Their reservations stay unconfirmed and expire." | Some listings have an SKU that doesn't come from this extension | Normal for listings created by hand. Otherwise: support |
| "Product reservation: NO sync – <number> listings loaded, 0 with a valid ASIN … Nothing was confirmed!" | Not a single listing had a readable SKU | Check whether the right shop/report is loaded; otherwise support |
| "⚠️ <number> product(s) already taken by another user. Downloaded a file that ends <number> listing(s) – upload it to eBay." | Only when "Create end-listing CSV for duplicates" (Settings → "eBay & Business Policies" → "Server & Product reservation") is on: another customer had these products first. The file for ending them is in your Downloads folder | Upload the file to eBay. Only then are the listings ended. The extension does **not** upload it itself |
| "⚠️ <number> duplicate product(s) found, but no ItemID for them." | Duplicate products, but the eBay item number couldn't be matched | Tell support |
| "Product reservation: invalid API key." | Despite the wording: your **sign-in** is invalid or has expired | Sign out on the Dashboard and sign in again |
| "Product reservation: sync failed (HTTP <number>)." | Unexpected answer. With "HTTP 403" the account is usually disabled or the subscription suspended | Look at the Dashboard; otherwise try again later; if it persists: support |
| "Product reservation: server unreachable." | No connection | Check the internet, try again later |

### 15.10 The "Upload settings" window

Where: "Upload settings" button at the top right of the Tracker. At the bottom: "Save settings".

| Message | Meaning | What to do |
|---|---|---|
| "No processed items yet." (in the preview) | The "Processed items" table is empty | Do a run first |
| "Please paste the price rules as JSON." / "Invalid JSON. A list of rules is expected." / "Price rules applied." | These belong to a price area in this window that is **hidden**. You shouldn't see these messages. The prices in the Tracker come from Settings ("Prices & Listing" tab) | Set prices in Settings. If one of these messages does appear: screenshot to support |

---

## 16. Sales overview

Where: sidebar → "Sales overview". Errors appear in red at the top, the import status below. Full details: `sales-overview-and-csv-lister.md`. For ebay.com the **active listings report** and the **orders report** work; the **traffic report** and the "End worst listings" tab aren't available for ebay.com yet (24.3).

| Message | Meaning | What to do |
|---|---|---|
| "Importing…" / "Loading saved data…" | In progress | wait |
| "Listings: <number> active[ · <number> orders for inactive listings discarded]" | Active listings report imported | nothing |
| "Orders: <number> read, <number> of them for active listings · newest from <date>" | Orders report imported | nothing |
| "Nothing imported." | Nothing was saved (error or canceled) | Read the message above it |
| "Error: <file>: not recognized as an active listings, orders or traffic report." | The file isn't one of the eBay reports | Download the right reports from ebay.com (active listings or orders). For a traffic report from ebay.com see 24.3 |
| "Error: <file>: Active listings report: header row not found (expected 'Item number', 'Custom label', 'Available quantity', 'Sold quantity', 'Start date')." | Expected columns are missing in the active listings report | Leave the report unchanged (don't save it in Excel); download it again if needed |
| "Error: <file>: Active listings report: no data rows found." | Report without listings | use a different report |
| "Error: <file>: Orders report: header row not found (expected 'Sale Date', 'Transaction ID', 'Order Number')." | Expected columns are missing in the orders report | Download the report again, unchanged |
| "Error: <file>: Orders report: no order rows found." | Report without orders | choose a different time period |
| "Error: Please import only one active listings report at a time – otherwise it’s unclear which one is current." | Two active listings reports chosen at once | Choose only the newest |
| Window "None of the <number> stored listings is in this active listings report – this is a different shop. The overview only ever stores one shop. Importing removes the stored sales history of the previous shop. Import anyway?" | The new report matches none of the stored listings | "Cancel" if it was a mistake. "OK" replaces the old shop |
| "Warning: no order from <file> belongs to the stored listings. Is the orders report from a different shop? If so, import the matching active listings report too." | Orders report doesn't match the listings | import the matching report |
| "An import is still running – please choose <file> again afterwards." | Another file was chosen during an import | Wait, then choose it again |
| "The sales data only goes up to <date>, but the active listings report is from <date>. Sales in between are missing – please import the current orders report. Until then, nothing will be suggested for ending." | The orders report is much older than the active listings report | Import the current orders report |
| "<number> of <number> listings with <number>+ days without a sale (counted up to <date>, the date of the sales data)" | Count line above the table | nothing |
| "No reliable time to first sale yet." | "First sold" tab: not enough reliable data yet | nothing |
| Window "Nothing selected." | "Create end CSV for selected" without selected listings | Check listings first |
| "End file with <number> listing(s) downloaded – upload it to eBay; only then will they be ended." | The file is in your Downloads folder | Upload it to eBay |
| "An import is running – please delete afterwards." | "Delete stored history" during an import | wait |
| Window "Delete the entire stored history? Listings, orders and the traffic report will be removed." | Safety question | "OK" deletes everything |
| "History deleted." | Done | nothing |
| "Database: <reason>" | The stored history in this browser couldn't be read | Reload the page; if it persists: support |

---

## 17. CSV Lister

Since 46.0 all customers see the CSV Lister (sidebar → "CSV Lister", title shows "new · in testing"). Full details: `sales-overview-and-csv-lister.md`.

**Not confirmed:** The CSV Lister has a great many messages. The most important ones are here. For anything missing: refer to support.

### 17.1 Status line and check items

At the top is a status line with a dot; "Details" opens the check items.

| Message | Meaning | What to do |
|---|---|---|
| "Ready to list" | All requirements met | start |
| "Still missing: …" (e.g. sign-in, business policies, item location – depending on the case) | Requirements are missing; the check items then open on their own | Take care of the missing items |
| "Fix the open items above first." / "Fix the red items above first." | Start not possible | Fix the red items |
| Check item "eBay requests (go through the server)": "not signed in – no eBay requests without signing in (Dashboard → Sign in)" | Not signed in | sign in |
| Check item "Sign-in (product reservation, server)": "not signed in – product reservation and lister log are off" | Not signed in | sign in |
| Check item "Business policies …": "missing: … – no run starts without these three names" (shipping, payment, returns) | In Settings ("eBay & Business Policies" tab, "Business policies" card) the names of your eBay business policies are missing | Enter them, letter for letter as in Seller Hub |
| Check item "Item location": "missing – city or ZIP code for the *Location column" | Item location is missing | enter it in the same card |
| Check item "Template CSV" red with "… not readable: <reason>" | The included template file can't be read | Reload the extension; if it persists: support |
| Check item "Product filters (Settings)": "… – products without a matching seller or without GPSR info are discarded and deleted (change: Settings)" | A product filter from Settings is on – for US accounts this is "Chinese sellers only" (GPSR details aren't used on ebay.com) | Decide deliberately; discarded products leave the database |
| Check item "Browser Lister (old)": "running – that’s fine, each lister gets different products" | The Browser Lister is running at the same time. Since 46.0 that works | nothing |

### 17.2 Daily quota

| Message | Meaning | What to do |
|---|---|---|
| "<number> of <number> left today" | This many products you may still list today via the CSV Lister | nothing |
| "Daily quota reached – available again after midnight" / "Not started: daily quota reached – available again after midnight." | Quota for today used up | Continue tomorrow |
| "0 of <number> left today – the rest is booked for the current run" | A running run has taken the rest | Wait for the run |
| "Return of <number> products pending – will be retried" / "Not started: Daily quota reached (<number> products today) – return of <number> products pending, will be retried. Please start again in a few minutes." | Unused slots are being booked back | Wait a few minutes |
| "Checking the daily quota…" | In progress | wait |
| "Not started: Not signed in – the daily quota comes from the server (Dashboard → Sign in)." | Not signed in | sign in |
| "Not started: Daily quota not available: <reason>" | The server didn't deliver the quota | try again later; if it persists: support |
| "This run’s daily quota is used up (<number> booked) – run stopped." / "This run’s daily quota was returned by another lister page – run stopped, please start again." | Run stopped | start again |

Support sets the size of the quota. This help doesn't know the number; it's shown in the message. **Not confirmed:** which time zone "midnight" refers to.

### 17.3 Start, run and result

| Message | Meaning | What to do |
|---|---|---|
| "Not started: <reason>" | Start refused; the reason follows | depending on the reason |
| "Not started: The product database is empty." | no products | Collect products |
| "Not started: All <number> products in the database are in progress right now – on this or another device, or they’re waiting for an eBay result." | No product is free | Try again later; if needed "Fetch results from eBay" |
| "Not started: Product database: not signed in or session expired – run not started (Dashboard → Sign in)." | Not signed in | sign in |
| "Not started: Server unreachable – run not started. The product database is on the server, please start again later.[ (HTTP <number>)]" | Server gone | try again later |
| "Upload failed: No eBay domain set (Settings → Prices & Listing → “Domain”). – …" or "Not fetched: No eBay domain set …" | The extension doesn't know the country (the field is called "Country" today and is set by your account); the file couldn't go to eBay | Check that you're signed in, reload the Dashboard, then start again or fetch again. If it persists: support |
| "Not started: Settings missing: <list> (Settings → eBay & business policies)" | Business policies or item location missing | enter them |
| "A run is in progress in another tab – please wait for it there." / "A run or a fetch is in progress." / "A run is already in progress." / "Results files are being fetched – please wait a moment." | Something is already running | wait; only use one CSV Lister tab |
| "Checking whether the last run is still going in another tab… (up to 25 s)" | When the page opens | wait |
| "Running in another tab" | The progress display shows a run from another tab | keep working there |
| "Cancel requested – the current product will still be finished." / "Canceling – the current product will still be finished" | after "Cancel" | wait |
| "Canceled – <number> finished row(s) discarded, the products go back to the database." | Canceled without upload | nothing |
| "No rows created – see the reasons in the table." | All products were skipped or put back | Read the reasons under "Products in this run" |
| "<file> uploaded: <number> listed · <number> rejected …" | Upload done and result read | nothing |
| "Upload failed: <reason> – the products go back to the database and will be processed in the next run." | Upload failed | Check the eBay sign-in, try again |
| "Upload result unclear: <reason>. The file was already handed to eBay … – the products are waiting for the results file: via “Fetch results from eBay” or automatically when the next run starts." (also: "The file may already have been handed to eBay …") | Whether eBay has the file is open | "Fetch results from eBay" |
| "Fetching results files from Seller Hub…" / "<number> results file(s) fetched: …" / "No new results file found on eBay …" / "No product is waiting for an eBay result." / "Not fetched: <reason>" | Around "Fetch results from eBay" | With "Not fetched": sign in to eBay (reason e.g. "Seller Hub unreachable … – are you signed in to eBay?"), try again |
| Window "<number> product(s) waiting for an eBay result. Only forget them if their CSV was NOT uploaded to eBay (check: Seller Hub → Reports → Uploads). …" | After "Forget waiting products" | Only "OK" if the file is definitely not on eBay, otherwise products get listed twice |
| "<number> waiting product(s) forgotten – they will be listed normally again." | Done | nothing |

### 17.4 Reasons per product ("Products in this run" table, a selection)

- "already reserved by another user": another customer has the product.
- "Amazon: no offer/shipper on the page (sold out?)": no offer, the product is discarded.
- "Amazon: <reason>" (e.g. "Amazon: Product is out of stock"): a check from section 10.2 was triggered; the product is discarded.
- "Amazon: no title", "Amazon: no images", "no sale price from the price tiers", "title empty after the word filter", "no category suggestion from eBay": the product is skipped.
- "required item specific without a column in the template CSV: …", "required item specific without a matching value (selection/number only): …": eBay requires a detail that can't be filled in.
- "image upload to the server fails: …": images couldn't be uploaded.
- "… – put back; if eBay rejects it again in a later run …, it will be discarded": eBay rejected the product once; it stays in the database.
- "only eBay Motors categories suggested (…) – put back; …": see 24.2.
- "no longer assigned – the page was paused and another device has the product now (or it was deleted)": the tab had gone to sleep; the product is no longer part of this run.

**Important:** In the CSV Lister a skipped (discarded) product leaves the Product database. Exception: if the reason says "put back", the product stays in the database.

### 17.5 Run stopped (technical reasons)

| Message | What to do |
|---|---|
| "Signed out (session expired or account disabled) – run stopped." | Also appears with a subscription suspension. Check the sign-in status on the Dashboard (section 4.1 or 7.4), sign in again |
| "Not signed in or session expired – please sign in again on the Dashboard." / "This account has been disabled." | In the CSV Lister, "This account has been disabled." also appears with a subscription suspension. Look at the Dashboard: if it says "Subscription suspended", section 7.4; otherwise sign in or contact support |
| "Amazon shows a captcha or sign-in page – run stopped. Please solve it in the browser and start again." | Solve the check on Amazon yourself, start again |
| "Amazon: no shipper found for <number> products in a row – page layout probably changed, run stopped. Please report this." | Tell support |
| "Amazon script: <reason> – run stopped (check sign-in/membership)." | Check the sign-in status on the Dashboard |
| "amazon.com doesn’t deliver to a US address …" / "amazon.com shows prices in euros instead of dollars …" | Section 24.1 |
| "AI interface: <reason>" (e.g. with "OpenAI credit used up …" or "OpenAI: API key invalid …") | Check the OpenAI key and credit (section 18), start again |
| "AI interface temporarily unavailable: <reason> – run stopped, start again later." / "AI interface not responding: <reason>" | start again later |
| "Image server: … – run stopped." | try again later; if it persists: support |
| "Chrome won’t open a tab right now: …" | Don't drag or move tabs while the run is going; start again |
| "Server is throttling eBay requests (too many per minute) – retrying in <number> s." | wait, the extension tries again on its own |
| "Server is still throttling eBay requests after <number> waits – run stopped, please start again later." | The waits weren't enough. Start again later; if it happens often: support |
| "eBay rejects the request: …" / "eBay rate limit reached – …" / "eBay rejected the requests for <number> products in a row …" | try again later; if it persists: support |
| Messages about the server's setup (e.g. starting with "Server has no eBay access", "The server’s eBay access is disrupted …", "No eBay keys are set up on the server …" or notes about image addresses without HTTPS) | Only support can fix this. Screenshot to support. Don't change anything yourself |

### 17.6 The "Technical" area

At the bottom of the page is the expandable "Technical" area ("for troubleshooting: eBay access, category lookup"). The buttons "Check server and eBay access" and "Look up" show technical results there. For customers this only means: if something red or a text with "WARNING" appears there, send support a screenshot. **Not confirmed:** an explanation of the individual technical outputs; that's support's job.

---

## 18. OpenAI messages (all in one place)

The AI features run on your **own OpenAI key** (Settings → "AI & Troubleshooting" tab → field "OpenAI API key (for title generation)"). These messages appear in the status report (instead of "Listing failed – …"), in the CSV Lister ("AI interface: …") or in other AI errors. In the Browser Lister an AI problem usually shows up as "AI title is empty" (10.3). If you chose Claude (Anthropic) as AI provider in the same tab, see `settings.md`, section 15.4.

| Message | Meaning | What to do |
|---|---|---|
| "No OpenAI API key set (Settings page)." | No key entered | Enter the key in Settings, "AI & Troubleshooting" tab |
| "OpenAI: API key invalid or expired – please check it (Settings → AI → “OpenAI API key”)." | Key wrong, deleted or expired | Create a valid key at OpenAI and enter it again |
| "OpenAI credit used up: there is no credit left on the OpenAI account. Please top up under Billing at platform.openai.com." | No credit at OpenAI | Top up credit at OpenAI. The credit belongs to your own OpenAI account, not to Cash Lister |
| "OpenAI: rate limit (too many requests) – wait a moment and try again." | Too many requests in a short time (e.g. many tabs at once, several PCs with the same key) | Fewer at the same time, try again later |
| "OpenAI did not answer within 90 seconds." | OpenAI was too slow | try again later |
| "OpenAI unreachable: <reason>" | No connection to OpenAI | Check the internet, try again later |
| "OpenAI <number>: <text>" | Another error from OpenAI | Read the text; try again later; if it persists: support |
| "OpenAI: no usable answer (no function call) – possibly a content filter on the product text." | The AI didn't deliver a usable answer, possibly because of the product text | Skip the product or try again later |

---

## 19. Update program

The messages of `update.bat` (Windows) and `update.command` (Mac) are described in detail in `account-and-installation.md` (sections on updates).

**Language:** The update window is mostly in German: everything before the sign-in, and on Windows also the frame lines of `update.bat` ("Fertig …", "Du hast bereits …", "Update fehlgeschlagen …"). In current versions of the update program, the lines after a successful sign-in appear in English for US accounts (e.g. "Updated to version …"; error lines then start with "ERROR:" instead of "FEHLER:"). Below, German lines are quoted as they appear, with the meaning in brackets.

The most common ones:

| Message | What to do |
|---|---|
| "FEHLER: Die Einrichtungsdatei fehlt. …" (`update.bat`; "the setup file is missing") or "FEHLER: Keine Zugangsdatei gefunden. Lege die Datei vom Betreiber (zugang.json oder leck-atakan-einrichtung-*.json) neben diese update.bat." ("no access file found – put the file from support next to update.bat") | Put the setup file next to `update.bat` |
| "FEHLER: Im Ordner "extension" liegt keine Extension." ("there's no extension in the "extension" folder") | `update.bat` is in the wrong place; it must be next to the `extension` folder |
| "Chrome laeuft noch. Bitte Chrome KOMPLETT schliessen (auch im Infobereich unten rechts)." ("Chrome is still running – close it completely, also in the notification area at the bottom right") | Close Chrome completely (also at the bottom right in the notification area), then press a key |
| "FEHLER: Name oder Passwort stimmen nicht. Bitte beim Betreiber melden." ("name or password is wrong – contact support") | Ask support for a new setup file |
| "FEHLER: Dein Zugang ist abgeschaltet. Bitte beim Betreiber melden." ("your account is disabled – contact support") | support |
| "FEHLER: Zu viele Versuche. Bitte ein paar Minuten warten." ("too many attempts – wait a few minutes") | wait |
| "FEHLER: Server nicht erreichbar (<address>). Internetverbindung pruefen." ("server unreachable – check the internet connection") | Check the internet, try again later. If the internet works and the Dashboard shows "Subscription suspended": settle the payment first (section 7.4) – on Windows this message appears in that case too |
| "FEHLER: Anmeldung fehlgeschlagen (HTTP <number>)." (Mac; "sign-in failed") | try again later; if it persists: support. With "HTTP 402": subscription suspended (section 7.4) |
| "ERROR: Could not rename the 'extension' folder. Is Chrome still running? (…)" (in German: "FEHLER: Der Ordner 'extension' laesst sich nicht umbenennen. Laeuft Chrome doch noch? (…)") | Close Chrome completely, run the update again |
| "Du hast bereits die neueste Version." (Windows; "you already have the latest version") or "You already have the latest version. Nothing to do." (Mac) | nothing to do |
| "Updated to version <number>." and "Fertig. Chrome jetzt wieder starten." (Windows; "done – start Chrome again") or "You can start Chrome again now." (Mac) | Start Chrome. The version number is at the bottom of the sidebar. Then, to be safe, refresh the background service (section 3, point 4) |
| "Update fehlgeschlagen - Meldungen oben." and "Deine alte Fassung ist unveraendert." (Windows; "update failed – see the messages above; your old version is unchanged") | Read the line starting with "ERROR:" or "FEHLER:" above it |

---

## 20. Frequently asked questions

**What does "Not signed in or account disabled - please sign in on the Dashboard." mean?**
You're not signed in, your account is disabled or your subscription is suspended. Click the Cash Lister icon at the top right in Chrome; the Dashboard then shows what's going on.

**The Tracker shows a window saying I need a membership, and then a blank page. Do I have to buy something?**
No. The message only means that you're not signed in (or your account is disabled or your subscription suspended). There are no plans to upgrade. Sign in on the Dashboard and reload the Tracker tab.

**"Product reservation: invalid API key." – which key should I enter?**
None. It refers to your sign-in. On the Dashboard, sign out (account button at the top right → "Sign out") and sign in again.

**Settings show "● Product reservation: OFF – no server address set." Do I have to enter an address?**
No. This text appears when you're not signed in. Sign in on the Dashboard and reload the Settings page (F5). Then it should say "● Product reservation: ON (via your sign-in)". If the text is still there after signing in: ask support.

**The sidebar says "Server unreachable". What happens to my run now?**
Without the server, the listers take no new products from the Product database. The Browser Lister waits and continues on its own as soon as the server responds again; the status report then shows a "Note" line. Nothing is listed without a reservation.

**Almost every row in the Tracker says "Error: …". Is everything broken?**
Not necessarily. Apart from "Success" and "Skipped", almost every status starts with "Error: ". What matters is the text after it: fetch problems (e.g. "ERROR_503 …", "Timeout: …") don't change your listings, whereas "Item not available on Amazon" and similar cases do (section 15.3).

**I see "Product already reserved by another user". Can I list the product anyway?**
The extension doesn't list it because another customer took it first. That way you don't compete with each other. Pick a different product. Only support can answer questions about exceptions.

**Why does the Amazon tab say "… - ZUM LISTEN BESTÄTIGEN" (German for "confirm to list") when there's no button to confirm?**
That's old wording. There's no confirm button. When listing, the product is skipped; you can see the reason in the status report. On Amazon pages you open yourself, it's just a hint without consequences (section 11.2). These tab titles are always German.

**The status report says "AI title is empty". What's wrong?**
The AI didn't deliver a title. Almost always the OpenAI key is missing or invalid, or the OpenAI credit is used up (section 18). Since 46.0 there's no start without AI anymore.

**I get "Upload to eBay failed: unknown". Was really nothing uploaded?**
Not necessarily. The extension simply didn't get a confirmation, and usually the upload goes through anyway. Check eBay's upload page in Seller Hub (address in section 15.6) before you upload again.

**What's the difference between "temporary" and "final" in the Tracker?**
Temporary (e.g. "ERROR_503 …", network error, timeout) means: the Tracker doesn't know the product's status and changes nothing. Final (e.g. "Item not available on Amazon") means: the product counts as not buyable, and when uploading, the quantity is set to 0 or the listing is ended, depending on your setting.

**The emergency stop was triggered. Is something broken?**
No, it's a protection. Either more than 70% of the items gave no usable result, or 200 items in a row counted as not buyable. That's why nothing was uploaded. Usually Amazon is throttling at the moment. Steps in section 15.5.

**The Dashboard says "Payment due". What do I have to do?**
Click "Pay now" in the warning bar and complete the payment. Everything keeps running until the date shown. Support answers questions about invoices and amounts (section 7).

**I see "format checked …" in my messages. What does that mean?**
There's no description for this check – please contact support with questions.

**Why are some texts in German?**
The tab titles of the work tabs while listing (e.g. "WARNUNG! …", "Angebot eingestellt!"), the tab titles of the eBay report and upload tabs (e.g. "Bericht wird erstellt…", "✅ Hochladen fertig!") and many lines of the update program stay German even in the English interface. This file gives their meaning (sections 11, 15.2, 15.6, 19). A few code words in the Tracker ("Success", "Skipped", "ERROR_503", "Tab failed to load", the leading "Error: " and "Unknown error") are the same in both languages, and technical texts from Chrome and texts that eBay or Amazon show themselves stay as they are.

**Everything in Cash Lister is in German. How do I get English?**
Settings → "Appearance" tab → "Language": "Automatic (by country)", "Deutsch" or "English". With "Automatic", US accounts get English; tabs that are already open switch after a reload. If there's no "Language" setting, an older version is running: update with `update.bat` and then restart Chrome completely (`account-and-installation.md`).

---

## 21. Problems and solutions (across areas)

### "No response from the background service" / "no response from the background" / "? available"
**Cause:** The background service is asleep, has restarted, or is still running the old version after an update.
**Solution:**
1. Reload the page (F5) and try again.
2. If that doesn't help: close Chrome completely (also at the bottom right in the notification area) and restart it.
3. If that doesn't help: open `chrome://extensions`, click "Reload" on Cash Lister, then reload open Amazon pages and Cash Lister tabs.

### "Not signed in" everywhere, although I had signed in
**Cause:** The session expired, the password was changed, or your version has fallen below the minimum version. There's no separate message for this.
**Solution:** Sign in again on the Dashboard. If you then get "Your version of the extension is outdated …": update. If you get "Wrong name or password.": use the setup file or ask support.

### Modules in the sidebar are grayed out
**Cause:** Not signed in, account disabled or subscription suspended.
**Solution:** Read the connection box at the bottom left (section 5) and act accordingly.

### Settings show "● Product reservation: OFF – no server address set."
**Cause:** You're not signed in (the text is misleading, see 8.2).
**Solution:** Sign in on the Dashboard, reload the Settings page (F5). Don't enter anything in the "Server address" field.

### "Server unreachable" in several places
**Cause:** Internet down, firewall/antivirus blocking, or the server can't be reached right now.
**Consequences since 46.0:** The Product database can't be reached, imports fail with a message (nothing is saved halfway), the Browser Lister pauses and continues on its own, the CSV Lister doesn't start.
**Solution:**
1. Check the internet connection (open any website).
2. Wait a while and try again.
3. Don't change the "Server address" field yourself.
4. If it lasts a long time: tell support.

### The Dashboard shows "Subscription suspended"
**Solution:** Section 7.4.

### Messages about eBay pages (report, upload, listing) all fail
**Cause:** The eBay sign-in in the Chrome profile has expired, or eBay is showing a security check.
**Solution:** Open eBay in the same Chrome profile, sign in, solve any security check yourself, then try again.

### Lots of Amazon errors (captcha, block page, "ERROR_503", emergency stop)
**Cause:** Amazon is throttling because of too many page views.
**Solution:**
1. Open an Amazon page yourself and solve a security check.
2. Wait a while (e.g. 15–30 minutes).
3. Fewer tabs at the same time: lower "Parallel tabs" in the Tracker and in the Browser Lister. "Parallel tabs" in the Tracker also sets how many check tabs the "→ database" button opens at once with "only sold by Amazon".

**Not confirmed:** How long Amazon blocks typically last. That depends on Amazon.

### (Almost) every row in the Tracker says "Skipped"
**Cause:** "Supplier" is set to "None", or the listings have no SKU assigned by this extension (e.g. listed by hand or with another program).
**Solution:** Set "Supplier" to "Amazon". The Tracker can't check listings with someone else's SKU; they stay unchanged.

### Lots of "Item not available on Amazon" in the Tracker, although the products are available
**Possible causes:**
1. The products of your listings come from a different Amazon site than your account's country (for US accounts the Tracker checks on amazon.com; "eBay site" shows "Country: USA").
2. The delivery time is longer than "Max. extended delivery time" in Settings (default 20 days). This also counts when the switch is off (note in 10.2).

(If amazon.com in the Tracker profile shows no US delivery address or no dollar prices, the Tracker triggers the emergency stop instead – section 24.1.)

**Solution:** Check both points, open a product from the table yourself and compare. Pause the Tracker first, because it uploads automatically after every finished run. If both are fine and the problem remains: screenshot to support. This help doesn't know other causes for sure.

### The Browser Lister doesn't start: "All … products in the database are in progress right now"
**Cause:** Another lister (another device of your account or the CSV Lister) has just taken all free products.
**Solution:** Look at the "In progress" column in the Product database. If something is really running there, start again later or collect new products. If a device crashed, the products become free again on their own after the time shown ("until <time>").

### A message isn't listed here
**Solution:** Say honestly that this help doesn't know the message. Ask the customer to send support a screenshot, the version (at the bottom of the sidebar), the area and the last steps (see SKILL.md, "Handing over to support").

---

## 22. What this file doesn't know for sure

- **Not confirmed:** Whether the server sends more messages beyond the texts listed here that the extension shows word for word (especially in brackets after "HTTP <number>" and with "eBay rejects the request: …" in the CSV Lister). For signing in on the Dashboard, the texts in section 4.2 are complete as of today.
- **Not confirmed:** How long it takes after a longer break until the sidebar and the Dashboard say "Server connected" again instead of "Server unreachable" (section 5).
- **Not confirmed:** The exact status texts of the "Your subscription" card and the suspension text for "Subscription suspended" come from the server and can change. The examples in section 7 reflect the current version.
- **Not confirmed:** Whether this behavior is meant to stay: when listing and in the Tracker, the "Max. extended delivery time" value also applies when the switch is off.
- **Not confirmed:** How a Google Apps Script for the sheet sync has to be built (writing to the main sheet and reading via a web app address).
- **Not confirmed:** What the eBay menu items are called exactly that lead to the upload or reports page in Seller Hub (the addresses are in 15.2 and 15.6).
- **Not confirmed:** The complete list of CSV Lister messages (section 17 is a selection) and an explanation of the outputs in the "Technical" area.
- **Not confirmed:** Which time zone "midnight" refers to for the CSV Lister's daily quota.
- **Not confirmed:** How long Amazon or eBay blocks last.
- **Not confirmed:** How long it takes in each case until a subscription suspension is lifted after payment.
- **Not confirmed:** When the traffic report and "End worst listings" will be available for ebay.com.
- The check of the listing format ("format checked …", "Not listed: … Buy It Now …"): there's no description for this check – please contact support with questions.

---

## 23. New in version 46.0

Here you'll only find what changed in the **messages**. Changes to buttons and pages are in the files for each area. The English interface itself came later (newer 46.x versions; it switches on automatically for US accounts). If you knew the old version (45.x), whose messages were mostly English, this is how they're worded today:

- **No more popup:** The small window that opened when clicking the icon is gone – the Dashboard opens instead. So all of the popup's messages are gone too (e.g. "Not logged in", the "End Price" status). Signing in and its messages are now in the Dashboard's sign-in card (section 4); export/import and the server backup are in Settings → "Backup" tab (sections 8.3/8.4). Notes that used to send you to the popup to sign in now say "… please sign in on the Dashboard".
- **New displays:** connection box in the sidebar (section 5), bell, key figures and checklist on the Dashboard (section 6).
- **Subscription:** the warning bar, the "Your subscription" card, "Manage subscription" and the subscription suspension are new (section 7).
- **Misleading texts replaced:** The Bulk Lister's start message without sign-in now reads "Not signed in or account disabled - please sign in on the Dashboard."; the Tracker's message about membership was reworded (meaning unchanged both times: not signed in).
- **Status report, old → new wording:** "Item Listed Successfully!" → "Listed successfully!", "Item is duplicate" → "Product is already listed (duplicate)", "Item is not in stock" → "Product is out of stock", "Price is too high" → "Amazon price too high (filter “Max price”)", "Title is undefined" → "AI title is empty", "Title generation error" → "Title creation failed", "Auto listing failed" → "Listing failed – no usable answer from the Amazon page", "insertion fees" → "Not listed: eBay charges insertion fees …", "Item Failed to List! …" → "Listing failed, eBay gives no reason: …", "Ebay Error Page" → "eBay error page - listing not created", "timeout: no response after 15 minutes" → "Timed out: no feedback from the listing for 15 minutes", "Condition Grading Error, not supported" → "Condition not selectable: no matching condition tile found (…)". New is the status type "Note" for server pauses.
- **Tab titles now German:** "WARNING! … - CONFIRM TO LIST" → "WARNUNG! … - ZUM LISTEN BESTÄTIGEN", "SKIPPED! …" → "ÜBERSPRUNGEN! …", "Submitted the Listing!" → "Angebot eingestellt!", "Failed to Submit the Listing!" → "Einstellen fehlgeschlagen!", "✅ Removed restricted words from item specifics" → "✅ Sperrbegriffe aus den Artikelmerkmalen entfernt". They stay German in the English interface too (section 11).
- **Titles always by AI:** The start without AI ("Standard-List (0.2)") is gone, and so are its messages.
- **Product database on the server:** New messages when you're not signed in or the server is missing (section 13), notes about the first transfer, the "In progress" column and "All … products in the database are in progress right now …". The warning that products were added to the Product database without a reservation no longer exists – without the server, nothing is imported. The Grabber now says "… reserved by other customers".
- **Tracker, old → new wording:** status texts (e.g. "Item is not available on Amazon" → "Item not available on Amazon", "ERROR_503: IP is blocked on Amazon" → "ERROR_503: IP blocked by Amazon", "SKU mismatch: …" → "ASIN mismatch: …", "Timeout occurred while waiting for the message." → "Timeout: no response from the page in the tab."), "⏳ Hold Tight!" → "⏳ Hold on!", "Continuous Tracking …" → "Continuous mode …". The upload tab's title is now German ("✅ Hochladen fertig!" instead of "✅ Upload complete!"). Unchanged are "Success", "Skipped", "ERROR_503", "Tab failed to load", the leading "Error: " and "Unknown error". After every finished run the Tracker always uploads.
- **Settings:** "Settings saved" and "Words:" are worded as before. The field for the allowed image distance in the image check is gone.
- **Competitor scanner:** the message after stopping is now "Stopped." ("Stop" button); the finds up to then stay.
- **CSV Lister for everyone:** It no longer needs an access code. The note "This module is still in testing" with a code field no longer appears. Running it at the same time as the Browser Lister is no longer a problem.
- **Minimum version:** Unchanged: versions below the minimum version can't sign in ("Your version of the extension is outdated …"). After every update, restart Chrome completely or refresh the background service.

---

## 24. Messages specific to US accounts (amazon.com → ebay.com)

These messages only exist in newer versions (the bottom of the sidebar shows "Marketplace: …"). Messages that name amazon.de or ebay.de appear when something from the German Amazon or eBay site gets mixed in, or when your account's country was changed. Overview of US accounts: `account-and-installation.md`, section 21.

### 24.1 amazon.com shows no US delivery address or no dollar prices

The cause is always the same: in this Chrome profile, amazon.com doesn't show a delivery address in the US, or it shows prices in euros or another foreign currency. That's down to the profile, not the product. No product is taken out of the Product database because of it, and no listing is set to 0.

**What to do:** On Amazon, set a US ZIP code at the top left under "Deliver to" and the currency USD under "Language & Currency", open a product page on amazon.com and check it, then start again.

| Message | Where | What happens |
|---|---|---|
| "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - …" ("no US delivery address on Amazon") / "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - …" ("Amazon shows euros instead of dollars") | Tab title of the Amazon page a lister is checking (stays German) | The product isn't listed, the run stops (see the next rows). |
| "Browser Lister halted: amazon.com doesn’t deliver to a US address (deliver to: “…”) – in the Lister profile, set a US ZIP code on Amazon at the top left under “Deliver to”. Then start it again." or "Browser Lister halted: amazon.com shows prices in euros instead of dollars – … Then start it again." | Browser Lister | Run stopped. The product doesn't count as failed, appears in the status report as "Note" and goes back to the Product database (a find from the Competitor scanner goes back to the finds). |
| "amazon.com doesn’t deliver to a US address …" / "amazon.com shows prices in euros instead of dollars …" (in the red box) | CSV Lister | Run stopped like with a technical error; the product stays in the Product database. |
| "⛔ Emergency stop: amazon.com doesn’t deliver to a US address (deliver to: “…”) – in the Tracker profile, set a US ZIP code on Amazon at the top left under “Deliver to”. Run stopped, nothing uploaded." or "⛔ Emergency stop: amazon.com shows prices in euros instead of dollars – in the Tracker profile, set the currency to USD on Amazon under “Language & Currency”. Run stopped, nothing uploaded." | Tracker (tab title "⛔ Tracker stopped – Wrong country") | Emergency stop already at the first affected item. Rows whose status starts with "ERROR_LAND" ("Error: " may come before it) count as temporary and are checked again at the next "Start run". |
| "amazon.com shows prices in euros instead of dollars (“…”) – scan stopped. On Amazon, set the currency to USD under “Language & Currency” and a US ZIP code under “Deliver to”, then start again." | Competitor scanner | Scan stopped, the finds up to then stay. |

Instead of "euros", it can also say "a foreign currency". If the message stays although the delivery address and dollar prices on Amazon are right: send support a screenshot of the Amazon page and of the message.

### 24.2 Listing, Grabber, Product database and Competitor scanner

| Message | Where | Meaning and what to do |
|---|---|---|
| "Product is out of stock (stock text not recognized: “…”)" | Browser Lister status report | The extension didn't know the availability text on amazon.com; the product was skipped like "out of stock". In current versions (from 46.11) an availability text the extension doesn't recognize counts as in stock on amazon.com, so this message no longer appears there. If you still see it with clearly available products: update, or send support the text in the quotation marks. |
| "Condition not selectable: no matching condition tile found (looked for: “new with tags”, “new with box”)" | Browser Lister status report | eBay shows condition tiles (e.g. for clothing), but none of the ones looked for; the product isn't listed. If it happens a lot: ask support. |
| "only eBay Motors categories suggested (…) – put back; if eBay suggests only eBay Motors again in the next run, it will be discarded" | CSV Lister, "Products in this run" table | eBay suggested only eBay Motors categories for the title; the CSV Lister avoids eBay Motors categories on ebay.com. The product stays in the Product database and comes up again in the next run. Nothing to do. |
| "only eBay Motors categories suggested (…) (also in an earlier run)" | CSV Lister | Only eBay Motors for the second time: the product is discarded and has left the Product database. |
| "⛔ Your account is set to amazon.com – this page is amazon.de." (on the button; with "Whole store" plus "Nothing is imported from this page.") | Grabber on Amazon search pages | The page belongs to the German Amazon site; nothing is taken from there. Search on amazon.com. |
| "⚠️ … added …, … links belong to amazon.de – not added (your account is set to amazon.com)." (with one link: "… link belongs to …") | Product database, "Add links" | These links belong to the German Amazon site and weren't added; the others were. Paste links from amazon.com. |
| "· … from amazon.de not imported (your account: amazon.com)" | Grabber, message after importing | as in the row above |
| "The link points to ebay.de, but this account is set to ebay.com (USA) – scan not started. Please paste the link to the seller page on ebay.com." | Competitor scanner | The pasted seller link doesn't belong to your country. Paste the link of the seller page on ebay.com. |
| "Nothing added: … belong to amazon.de, but this account is set to amazon.com." / "… of … added, … belong to amazon.de – not added" | Competitor scanner, "Import (CSV)" | Lines from another country aren't imported. Only import files for your country. |

### 24.3 Tracker, CSV Lister and Sales overview: different country

| Message | Where | Meaning and what to do |
|---|---|---|
| "Country: USA" | Tracker, "Filters" card, at "eBay site" | Display only: your account's country. Not a selection. |
| "No listing in the report belongs to USA – the “Listing site” column contains: … Nothing will be checked." | Tracker | The loaded report has no listings for your country. Get the report from ebay.com with "Load listings from eBay". |
| "The country was changed, now: USA. Run paused. Please reload the active listings report." (without "Run paused." if nothing was running) | Tracker | Your account's country has changed. "Load listings from eBay", then "Start run". |
| "The loaded active listings report belongs to …, but your country is … – please reload the report." / "The started run belongs to …, but your country is … – please reload the active listings report." | Tracker, when clicking "Start run" | The report or run comes from the previous country. Reload the report, then start. |
| "Upload to eBay skipped: the country was changed during the run." | Tracker | Nothing was uploaded because the check was done for the previous country. Reload the report, new run. |
| "The file is built for ebay.de, this account is now set to ebay.com – not uploaded." | CSV Lister | The finished file belongs to the previous country and wasn't uploaded. It continues like other failed uploads (`sales-overview-and-csv-lister.md`, B13). |
| "… waiting product(s) come from a run for ebay.de, this account is now set to ebay.com – not fetched. …" | CSV Lister, "Fetch results from eBay" | As the message says: check the result in the ebay.de Seller Hub; if the file was never uploaded, "Forget waiting products". |
| "The server has this account set up for ebay.com, but the extension is set to ebay.de – run not started. Please reload the Dashboard or sign in again so the extension picks up your account’s country." | CSV Lister, at the start | The extension doesn't know your account's new country yet. Reload the Dashboard, or sign out and back in. |
| Other start messages that end with "– run not started. Please report this." (e.g. "Category tree doesn’t match: …") | CSV Lister | Not your fault. Copy the text and send it to support. |
| "Cash Lister can’t read the traffic report for ebay.com yet – a real sample file is still missing. Please report this to support." (also "… traffic reports …") | Sales overview (traffic report, "End worst listings" tab, unrecognized file) | The traffic report and "End worst listings" don't work for ebay.com yet. The active listings report and the orders report work. For questions: support. |
| Window "The stored reports are from ebay.de, but your account is set to ebay.com – this is a different shop. … Import anyway?" | Sales overview | "OK" replaces the stored history from ebay.de (only one shop is ever stored), "Cancel" keeps it. |
| "Your account is now set to ebay.com, but this page is still on ebay.de – please reload the page." | Sales overview | The country was changed while the page was open. Reload the page. |
