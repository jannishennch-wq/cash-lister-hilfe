# Glossary – terms from A to Z

Here you'll find words customers might use – including colloquial, abbreviated or **old names from version 45.x** – with a short explanation and a pointer to the file where it's described in detail. This help is for US accounts (amazon.com → ebay.com) with the English interface.

**How to use the glossary:** First look up here what the customer means, then read the section named and answer from there. The glossary doesn't replace the detailed section. Some words have several meanings (for example "limit", "lister", "duplicate", "product overview", "settings") – then name all meanings or ask the customer which one they mean.

**Old names:** Terms that only existed up to version 45.x are marked **formerly** and give today's name. Answer with today's name and mention the old one once so the customer can find their way (e.g. "The former Bulk Lister is now called "Browser Lister""). The small window that opened when clicking the icon (popup) has been gone since version 46.0; what used to be there is listed under **Popup**.

Abbreviations for the files:

| Abbr. | File |
|---|---|
| **Dash** | `references/dashboard.md` |
| **Acct** | `references/account-and-installation.md` |
| **Set** | `references/settings.md` |
| **List** | `references/listing-on-ebay.md` |
| **Prod** | `references/finding-products-and-database.md` |
| **Track** | `references/tracker.md` |
| **Sales/CSV** | `references/sales-overview-and-csv-lister.md` |
| **Msg** | `references/messages-and-errors.md` |
| **FAQ** | `references/faq.md` |

The numbers after the abbreviation are section numbers of the file (e.g. "Acct 5.8" = `account-and-installation.md`, section 5.8; "Sales/CSV B8" = section B8).

## Contents

- [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Y](#y) · [0–9](#09)

---

## A

**Access code** – **formerly** a code testers needed to see the CSV Lister. Not needed since version 46.0. → Sales/CSV B2

**Account button** – the elongated button at the top right of the Dashboard with your initials and your name; that's where you sign out. → Dash 8

**Account disabled** – Support has disabled your account ("This account has been disabled." / "Account disabled – please contact support."). Only support can change this. Not the same as **Subscription suspended**. → Acct 5.5, 6; Dash 9.6

**Active listings** – first key figure on the Dashboard: how many active listings your shop has according to the latest active listings report on **this PC** (from the Tracker or the Sales overview). "–" means: no report has been imported on this PC yet. → Dash 10.1

**Activity** – area on the Dashboard with the cards "Collect products", "CSV Lister", "Browser Lister", "Tracker"; a click opens the module. → Dash 11

**Ad rate (%) / Promoted Listings / ads** – Settings → "Prices & Listing" tab → "Listing" card, default 2.3 (formerly "Promoted Listing Ad Rate" in the popup). If eBay offers promoted listing, the Browser Lister switches it on and sets this rate; you can't turn it off through the extension. The CSV Lister doesn't use this setting. → Set 6.3, List 15.5

**AI / OpenAI / ChatGPT / GPT** – Cash Lister uses OpenAI's AI with **your own** key: Settings → "AI & Troubleshooting" tab → "OpenAI API key (for title generation)", plus "OpenAI model (for item specifics)" (default gpt-4o-mini). Used for AI titles and AI item specifics. Since 46.0 the AI title is mandatory – without a valid key, nothing from the Product database gets listed. Costs and credit run through your OpenAI account, not through the subscription. The key is never backed up to the server. → Set 15, Msg 18

**AI title** – see **Title**.

**Amazon filters / Amazon Item Settings** – Settings → "Product filters" tab → "Amazon filters" card: "Max. extended delivery time", "Min. stars", "Min. reviews", "Min. stock quantity", "Min price", "Max price", "Sold by Amazon only". Formerly called "Amazon Item Settings". Stars, reviews and stock quantity only apply when collecting on Amazon search pages; when listing, the price limits and the delivery time apply. → Set 8, Prod 6, List 9.6

**ASIN** – Amazon's ten-character product number (e.g. B0ABCDEFGH), in the Amazon address after `/dp/`. The extension recognizes every product by its ASIN. → List 1, Prod 2

**Auto Submit Listing** – **formerly** a switch in the popup. Today "Submit listing automatically", see there.

**Availability display** – in the Browser Lister next to "Products from", e.g. "1,204 available · 3 in progress". → List 5.2

---

## B

**Background service** – the invisible part of the extension that handles sign-in, subscription status, listing, the Tracker, backup and the server connection. After every update it has to be reloaded (restart Chrome completely, or click the round arrow "Reload" in `chrome://extensions`). Typical signs that this is missing: the old small window opens when clicking the icon, "No response from the background service – please try again.", "? available", buttons do nothing. → Acct 17, Msg 21

**Backup** – Settings tab with the cards "As a file" (export/import) and "On the server" (settings backup). See **Export / import** and **Settings backup**. → Set 16, Acct 9, 10

**Bell / notifications** – round button at the top right of the Dashboard. Collects notices (e.g. "Payment due", "Tracker stopped", "Settings: two devices"). When you're not signed in, your account is disabled or your subscription is suspended, it's empty – that doesn't mean everything is fine. → Dash 7

**Beta / testers / testing** – earlier only unlocked testers saw the CSV Lister. Since version 46.0 it's available to all customers; no code is needed. Its page still says "new · in testing" at the top. → Sales/CSV B2

**Blacklist / "My list" / your own blocked words** – your own word list: Settings → "Product filters" tab → "Blacklist" card → "My list" (formerly "My list (one per line)"). One entry per line. A hit when listing: "Product contains a blacklisted word: …" (formerly "Item contains blacklisted word"). Don't confuse it with the built-in **word filter**. → Set 9.1, List 9.8

**Block / block page / "IP blocked by Amazon"** – Amazon throttles or shows a block or error page instead of the product page. In the Tracker this is a temporary status ("ERROR_503 …"): nothing is changed. Not to be confused with a **subscription suspension**. → Track 9.2, 16; Msg 15.3

**Blocked words** – see **Blacklist** (your own list) and **Word filter** (built in).

**Brand / Unbranded** – The Browser Lister always enters "Unbranded" as the brand. For the CSV Lister there's "List as unbranded" (Settings → "Product filters" tab → "When listing" card, default on); for US accounts it then writes "Unbranded" as the brand. → List 25, Set 7.4, Sales/CSV B10, B21

**Browser Lister** (formerly **Bulk Lister**, "Bulk Poster" tab) – the module that lists products from the Product database or from the Competitor scanner's finds on eBay one after another via Amazon and eBay tabs. Open it: sidebar → "Work" group → "Browser Lister", or Dashboard → "Browser Lister" card. Start with "Start". → List

**Bulk Lister / Bulk Poster / Bulk** – **formerly**, today **Browser Lister**. → List

**Bulk List Status / Status Report** – **formerly**, today **Status report**. → List 23

**Business policies / policies** – rules for shipping, payment and returns saved at eBay. The Browser Lister doesn't choose them itself; whatever eBay pre-fills in the form applies. The CSV Lister needs their names in Settings → "eBay & Business Policies" tab → "Business policies" card ("Shipping", "Payment", "Returns", "Item location (city or ZIP code)"). → Set 10, 17; List 3; Sales/CSV B5

**Buy Box** – the box on the right of the Amazon product page with "Add to Cart"; it shows who sells and who ships. "FBA only" (when listing) and "Sold by Amazon only" (when collecting) look at it. → List 1, 9.1; Prod 2, 4

---

## C

**Cancel / canceling** – any time, effective at the end of the current billing period; easiest via "Manage subscription" (customer portal) or by email to the address in the legal notice (according to the Terms of Service). → Acct 7.7

**Captcha / security check / robot check** – Amazon or eBay wants to check that a human is at the computer. The extension doesn't solve it; you can solve it yourself in the tab. In the Tracker, a pile-up of block pages counts toward the pause "⏳ Hold on!". → List 22, Track 16, Sales/CSV B20

**ChatGPT / GPT / OpenAI** – see **AI**.

**Check connection** – button in Settings → "eBay & Business Policies" tab → "Server & Product reservation" card: tests sign-in and product reservation. → Set 12.4, Acct 6

**Claims / claim / claims server** – customers usually mean **product reservation**. The word "claims server" appears in the text of some messages (e.g. "Claims server unreachable. …") and there simply means support's server. This help gives no information about how the server is built. → Prod 13, Msg 13, 17

**Close error tabs** – switch in the Browser Lister, "Tabs and filters" card (default on; formerly "Close Errored Listings"): closes the tabs of failed products. Turn it off for a test run. → List 5.11

**Close Errored Listings** – **formerly**, today "Close error tabs". → List 5.11

**Collect products** – card on the Dashboard under "Activity"; opens the Product database. → Dash 11.2

**Competitor scanner / scanner / Competitor Scan** – module (sidebar → "Analyze") that looks for the Amazon source of an eBay seller's listings by comparing images. Cards "Scan seller" (buttons "Start scan", "Stop") and "Found products". For US accounts it only takes seller pages on ebay.com and searches on amazon.com. Finds are stored only in this Chrome profile. → Prod 12, 17

**Condition** – for US accounts always "New" when listing; "New: Other" doesn't exist for US accounts. → List 16, 29

**Continuous Tracking / 24/7 / continuous mode** – **formerly** "Enable continuous tracking (24/7)" with "Timeout (min):". Today in the Tracker the checkbox "Repeat continuously" with "Pause … minutes" (default 60): after each finished run the Tracker waits for the pause, gets a fresh report and checks again. You start the first run yourself; the tab and Chrome must stay open. → Track 15

**Country / marketplace / USA / US account** – Every account has a country: Germany (amazon.de → ebay.de) or USA (amazon.com → ebay.com). Support sets the country. You see it at the bottom of the sidebar ("Marketplace: amazon.com → ebay.com"), in Settings in the "Country" field (formerly "Domain"; when you're signed in it's only a display: "Set by your account") and in the Tracker at "eBay site" ("Country: USA"). Everything that's different for US accounts is collected in Acct 21. → Acct 21, Set 6.1, Dash 4.3

**Credits / balance / points** – There are **no** credits or balance in the extension; nothing is ever deducted per listing. You pay the monthly **subscription**. The AI costs money through your own OpenAI key. The CSV Lister has a **daily quota** – that's a daily limit, not a balance. → Acct 6, Sales/CSV B8

**CSV / CSV file** – a simple table file (opens in Excel or Google Sheets). Don't save eBay reports in Excel first. → Track 2, Sales/CSV A2

**CSV Lister** (formerly "CSV-Lister (neu)", only for testers) – lister that uploads products from your Product database as **one file** in eBay Seller Hub and then fetches eBay's result. For US accounts it uses the ebay.com upload template, enters "Unbranded" as the brand and a UPC, and avoids eBay Motors categories. Since version 46.0 for all customers: sidebar → "Work" → "CSV Lister" or Dashboard → "CSV Lister" card. Needs the "Business policies" card in the Settings and has a daily quota. → Sales/CSV part B, B21

**CSV Tracker** – **formerly**, today **Tracker**. → Track

**Custom Description Template / template / HTML template** – see **Description template**.

**Custom label** – see **SKU**.

**Customer portal** – the customer portal of the payment provider Stripe, reached via Dashboard → "Your subscription" card → "Manage subscription". There you get your invoices (as PDF according to the Terms of Service), change the payment method and cancel (effective at the end of the current billing period). You can't add or remove shops there; do that by email to support. → Acct 7.4, 7.7; Dash 14.4

---

## D

**Daily quota** – how many products you may process per day with the CSV Lister; it applies to your account, is shown next to "Products" ("… of … left today") and is free again after midnight. Support sets the amount. → Sales/CSV B8

**Dashboard** – the start page of Cash Lister (tab "Cash Lister – Dashboard"). Opens when you **click the Cash Lister icon** at the top right in Chrome, in its own tab; if it's already open, the click jumps there. Has replaced the former popup since version 46.0. Shows sign-in, greeting and server status, bell, account button, four key figures, "Activity", the "Today" checklist and the "Your subscription" card. It doesn't start or stop any runs. → Dash

**Database / DB** – usually the **Product database** (see there).

**Delivery address / "Deliver to" / US ZIP code** – For US accounts, amazon.com in the working profile must deliver to a US address (on Amazon at the top left under "Deliver to", a US ZIP code) and show prices in dollars ("Language & Currency" → USD). Otherwise the Listers and the Tracker stop. → Acct 21.3, Msg 24.1

**Delivery time / "Max. extended delivery time"** – Settings → "Product filters" tab → "Amazon filters" card (default 20 days; formerly "Max Extended Delivery Days"). A delivery time that's too long leads to "Product is out of stock" when listing and to "not available" in the Tracker. The switch in front of it only applies when collecting; listing and the Tracker always use the number. → Set 8.2, List 9.5, Track 9.2

**Description template / template / HTML template** – Settings → "Description template" tab → "Description template (HTML)": your own design of the eBay description with placeholders. Empty = a simple description from the product text. → Set 14, List 11

**Developer mode** – switch at the top right of `chrome://extensions`. Must be on so Chrome can load the unpacked extension; leave it on. → Acct 2

**Device / device name** – In Cash Lister, a "device" is a Chrome profile with the extension (two profiles on one computer are two devices). You enter the "Device name" in the "Server mode" card; it appears e.g. in the "In progress" column. → Prod 2, 10.9; Set 13.2

**Domain** – **formerly** the field in Settings → "Prices & Listing" tab → "Listing" card (before that "Domain:" in the popup). It determined the eBay site, the language of the AI title and on which Amazon site products from the Product database open. "None" was almost always wrong. In newer versions the field is called **"Country"** and comes from your account (see **Country**). → Set 6.1, Prod 7

**Duplicate / double** – several protections with similar names:
- Your own duplicate list when listing ("Product is already listed (duplicate)", formerly "Item is duplicate"): applies per Chrome profile. → List 20
- "already listed" when adding to the Product database: what you've already listed with your account doesn't go back in. → Prod 1, 10.7
- Sheet sync with your Google Sheets. → Prod 11, Track 17
- Product reservation: prevents two customers from listing the same product. → Prod 13, List 19
- "In progress": prevents two of your devices from listing the same product at the same time. → List 6
- Image check: skips products that someone else offers on eBay. → Set 7.5
- "Create end-listing CSV for duplicates": file for ending your own duplicate listings. → Set 12.5, Track 13.3

---

## E

**EAN** – see **UPC**.

**eBay & Business Policies** – Settings tab (in older versions just "eBay") with the cards "Business policies", "When posting", "Server & Product reservation" and "Server mode". → Set 10–13

**eBay link** – column in the status report with the link to the new listing. Can stay empty even though the listing is online. → List 18.3, 23.2

**eBay Motors** – eBay's area for vehicles, parts and accessories. For US accounts the CSV Lister avoids these categories; if eBay suggests only those, the product is put back, and if it happens a second time it's sorted out in a later run. → Sales/CSV B21, Msg 24

**eBay site** – in the Tracker, "Filters" card (formerly "Listing Site:"). In newer versions it's not a selection but only the display "Country: …" (the country comes from your account). In older versions it had to match the "Domain" and must not be "None". → Track 6.2, 28

**Emergency stop / "⛔ Emergency stop"** – protection in the Tracker: if 200 items in a row count as not buyable, or of at least 200 rated items more than 70% have no "Success", the run stops and uploads nothing. For US accounts also immediately if amazon.com shows no US delivery address or no dollar prices. → Track 16.2, 28

**End / End item / end listing** – several places:
- Tracker, "Upload settings" window, "Sold-out / failed items": "Set quantity to 0" or "End listing" (formerly "Set Quantity to 0" / "End Item"). → Track 11.3
- Sales overview: "Create end CSV for selected" for slow sellers. → Sales/CSV A7
- Settings → "eBay & Business Policies" tab → "Server & Product reservation" card: "Create end-listing CSV for duplicates". → Set 12.5, Track 13.3

**End Price** – **formerly** a field in the popup ("End Price:" with an "On/Off" button). Today "Price ending", see there.

**End worst listings / traffic report** – tab and report in newer versions of the Sales overview. This help doesn't describe them in detail; all that's confirmed is that both don't work yet for US accounts (ebay.com). Otherwise refer to support. → Sales/CSV A13

**ERROR_503** – keyword in the Tracker status for fetch problems (block page, timeout, tab load error). Doesn't change anything on your listings; counts toward the pause "⏳ Hold on!". → Track 9.2, 16.1

**ERROR_LAND** – keyword in the Tracker status for US accounts: amazon.com shows no US delivery address or no dollar prices in the Tracker profile. Doesn't change anything on your listings but triggers the emergency stop immediately. → Track 28, Msg 24

**Export / import (settings)** – Settings → "Backup" tab → "As a file" card: "Export settings" saves `einstellungen-privat-<date>.json` with settings and keys, **without** the Product database (it's on the server since 46.0); "Import settings" loads it back and replaces values in the process. Don't share the file. Formerly in the popup. → Acct 10, Set 16.1, 16.2

**Export Settings / Settings (Tracker)** – **formerly** a window or button in the Tracker. Today "Upload settings". → Track 11

**extension_alt_…** – the folder with the previous version that the update program leaves next to `extension`. → Acct 12, 16

---

## F

**FBA / "FBA only" / Fulfilled by Amazon** – Amazon stores and ships the goods. Settings → "Product filters" tab → "When listing" card → "FBA only" (default on): checks the Buy Box when listing. → Set 7.1, List 9.1

**Fixed quantity / quantity** – Tracker, "Upload settings" window: fixed quantity for available listings (default 1); the Tracker doesn't read a quantity from Amazon. With the Browser Lister, eBay's pre-filled value applies. → Track 11.4, List 25

**Format checked / format check** – addition to some messages ("· format checked: …"). There's no description for this check – please contact support with questions. → Msg 10.5

**Found products / finds** – the list of the Competitor scanner; one of the two sources of the Browser Lister ("Products from" → "Competitor scanner"). Stored only in this Chrome profile. → Prod 12.6, List 6.9

---

## G

**Get Listings / Get Listings From Ebay** – **formerly**, today "Load listings from eBay". → Track 5.1

**Google Sheets / sheet / sheet sync / web app URL** – Tracker, "Google Sheets" card (three fields). The extension reads your sheets and doesn't add products that are listed there as already listed to the Product database. In the Product database there's "Check sheet sync" for this. → Prod 11, Track 17

**GPSR** – EU product safety regulation. The setting "Copy GPSR details" is only for German accounts; for US accounts it's hidden and has no effect. → Set 7.3, List 9.3

**Grabber / "→ database" button / blue button** – the dark blue button at the bottom right on Amazon search pages and in the seller storefront (e.g. "📦 48 products → database") that adds products to the Product database. Only when signed in and the server is reachable. For US accounts it works on amazon.com; on amazon.de it's blocked. → Prod 3, 4, 5, 17

---

## H

**Hold on! / "⏳ Hold on!"** – automatic pause of the Tracker (formerly "⏳ Hold Tight!") when more than 10 items in a row get "ERROR_503"; after 120 seconds it continues on its own. → Track 16.1

**Hold Tight! / "⏳ Hold Tight!"** – **formerly**, today "⏳ Hold on!". → Track 16.1

**How many listings** – target number in the Browser Lister (default 100): this many **successful** listings, then the run ends; with the timer, the amount per round. → List 5.4

---

## I

**Image check against other sellers' listings / skipping duplicates** – Settings → "Product filters" tab → "When listing" card → "Image check against other sellers' listings": skips products that someone else already offers on eBay (image comparison). Default off. → Set 7.5, List 20

**Images / collage** – which images are uploaded, "Upload only one image to eBay", and the collage image (needs a watermark, for which there's no field in the interface). → List 14, Set 11.2

**Import (products)** – getting products into the Product database: the button on Amazon search pages, "📚 Whole store → database", or in the Product database "Add links" → "Add to database". Only works when signed in and the server is reachable. For settings see **Export / import**. → Prod 1, 3, 5, 10.7

**In progress** – a Product database product that a lister (on any of your devices, including the CSV Lister) has just taken for listing. Other devices don't get it during that time. In the Product database it's shown in the "In progress" column with the device and a time ("… until …"); the time shows how long the note currently applies. "Delete all" leaves such products in place; "✕" asks first. Not to be confused with the **reservation** of product reservation toward other customers: "In progress" only concerns your own devices; how long a reservation lasts is set by support. → Prod 10.9–10.11, List 6, Sales/CSV B3

**Insertion fee** – a fee eBay may charge for listing. If eBay shows a fee above 0, the Browser Lister only lists if "Post even with an insertion fee" is on (Settings → "eBay & Business Policies" tab → "When posting" card, default off; formerly "Allow automatic listing when eBay shows insertion fees above 0"). Otherwise the message "Not listed: eBay charges insertion fees (…)" (formerly "insertion fees"). → Set 11.1, List 18.1

**Invoice** – as PDF by email or in the customer portal ("Manage subscription"). → Acct 7.4

**Item specifics** – the fields in the eBay form such as brand, color, material. Settings → "Prices & Listing" tab → "Item specifics (AI)" card: "Fill in required item specifics with AI" (default on; formerly "Fill Required Item Specifics with AI" in the popup). For US accounts the AI writes them in English. → Set 6.5, List 12

**itemListed / itemFailed** – **formerly** statuses in the Status Report. Today "listed" or "failed" in the status report. → List 23.2

---

## K

**Key figures** – the four tiles at the top of the Dashboard: "Active listings", "Products in the database", "Listed today", "Tracker, last run". → Dash 10

---

## L

**Language** – Settings → "Appearance" tab → "Language": "Automatic (by country)", "Deutsch" or "English". "Automatic" follows your account's country, so US accounts get English. Tabs that are already open switch after a reload. Only newer versions have this; older versions show the interface in German only. Separately from that, the AI always writes titles and item specifics in English for US accounts. → Set (tab "Appearance"), Acct 21.4

**Limit** – can mean many things, ask:
- eBay selling limit (how much eBay allows you): not shown in the extension. → List 21, Track 12.5
- The price limit "Max price" in the Amazon filters; from older versions often unnoticed at 100. → Set 8.6, List 9.4
- "How many listings" in the Browser Lister (target number, default 100). → List 5.4
- Timer (this many listings per round, then a pause). → List 5.13
- Daily quota of the CSV Lister. → Sales/CSV B8
- "Rate limit" at OpenAI (too many requests). → Set 15.3, Msg 18

**List as unbranded** – see **Brand**.

**Listed today** – key figure on the Dashboard: listings successfully listed today on this PC and your server devices together. → Dash 10.3

**Listing / item** – an eBay listing. "Listing" means: putting an offer on eBay. → List

**Listing Site** – **formerly**, today "eBay site" in the Tracker. → Track 6.2

**Listing timer** – **formerly**, today "Timer". → List 5.13

**Lister** – usually the **Browser Lister**. There's also the **CSV Lister**. Ask if it's unclear.

**Load listings from eBay** – button in the Tracker that gets your active listings report from eBay (formerly "Get Listings From Ebay"). → Track 5.1

---

## M

**Magnifying glass (purple)** – icon in front of the title of your own listings made with Cash Lister on eBay item pages; opens the Amazon product. → Prod 14

**Manage subscription** – button in the "Your subscription" card on the Dashboard. Opens the **customer portal** in a new tab. → Acct 7.4, Dash 14.4

**Manual / info page** – right-click the Cash Lister icon → "Cash Lister" opens an info page on the internet. **Not confirmed:** what's currently on it and whether it matches the current version. What you see in the extension applies. → Acct 4

**Markup / margin / % markup** – Settings → "Prices & Listing" tab → "Prices" card: "% markup" and "Fixed markup ($)" (formerly in the popup's prices card). Based on the Amazon price; for US accounts all amounts are dollars. After a new installation "% markup" shows 120. Type a value in once, otherwise the Tracker reprices without a markup. → Set 5, Acct 11

**Max Price / Min Price (AutoList)** – **formerly** "Min Price (AutoList):" / "Max Price (AutoList):" in the popup, later "Minimum Price" / "Maximum Price". Today "Min price" / "Max price", see there.

**Membership / membership message** – a message saying that you need a membership for the Tracker just means: you're not signed in, your account is disabled or your subscription is suspended. There are no subscription tiers. → Acct 5.9, 6; Msg 20

**Min price / Max price** – Settings → "Product filters" tab → "Amazon filters" card, each with a switch (formerly "Min/Max Price (AutoList)"). Limits for the Amazon price, for US accounts in dollars. Off in new installations; from older versions "Max price" often still says 100. A hit when listing: "Amazon price too high (filter “Max price”)" (formerly "Price is too high") or "Amazon price too low (filter “Min price”)". → Set 8.6, List 9.4

**Minimum version** – Support can set a minimum version; older versions can no longer sign in ("Your version of the extension is outdated …"). This help doesn't know for sure which version that currently is. The update program still works. → Acct 15, Dash 9.8

**Module** – the pages you open via the sidebar: "Product database", "CSV Lister", "Browser Lister", "Tracker", "Sales overview", "Competitor scanner". Each opens in its own tab; if it's already open, the click jumps there. Formerly via the tools card in the popup. → Dash 4, 5; Acct 4

**MPN** – manufacturer part number; a field in the eBay form. → List 12

---

## N

**New in version 46.0** – section at the end of each reference file with what customers of the old version now find differently. → FAQ 1

**New: Other** – eBay condition "New: Other (see details)". Not available for US accounts: the related switches, the checkbox in the price rules and the card are hidden, and items are always listed as "New". → Set 5.6, 11.5; List 16, 29

**None** – selection value in older versions for "Domain", "eBay site" and "Supplier". Almost always wrong; choose your country or "Amazon". → Set 6.1, Track 6.1, 6.2

**Note (status report)** – status of a row in the status report that doesn't concern a product but the run (e.g. server pause, or amazon.com not showing a US delivery address). → List 23.2, 6.5

---

## O

**Opti-List** – **formerly** the start button in the Bulk Lister. Today "Start" in the Browser Lister (title always from the AI). → List 5.6

**Optimize for slow computers** – **formerly** a checkbox in the Bulk Lister. Gone since 46.0; on a slow computer use a smaller number at "Parallel tabs". → List 25, 27

**Options** – see **Settings**.

---

## P

**Parallel tabs / threads / Thread Count** – how many products are processed at the same time (formerly "Thread Count:" in the Bulk Lister or "Threads:" in the Tracker). Browser Lister: 1–10, default 1. Tracker: 1–10, default 5; also applies to the "Sold by Amazon only" check on Amazon search pages. → List 5.5, Track 8, Prod 4.3

**Pause / Resume** – Browser Lister: "Pause" and "Resume". → List 5.7. Tracker: "Pause", continue with "Start run". → Track 7.5. Tracker continuous mode: "Pause … minutes" between two runs. → Track 15. In addition, in the Tracker each Amazon tab stays open briefly after reading (fixed, under a second, not adjustable); the field "Pause (s)" for this only existed in version 46.1. → Track 7.2, 27

**Payment link / payment page** – your personal page for setting up and paying the subscription; the link comes from support. On the Dashboard also via "Payment page" ("Your subscription" card), "Pay now" / "Set up subscription" (warning bar) or "Go to payment page" (when suspended), if the link is known. Don't share it. → Acct 7.2, Dash 14.5

**Payment pending** – marker in the "Your subscription" card: a direct debit payment is still being processed; with direct debit it's only certain a few business days after collection whether it went through. → Acct 7.2, 7.3; Dash 18

**Popup / small window / extension window** – **formerly** the small window that opened when clicking the Cash Lister icon. Gone since version 46.0; the click opens the **Dashboard**. What used to be there is now here:
- Sign-in, sign-out, importing settings in the popup's sign-in window → Dashboard (sign-in card, "Load setup file", account button → "Sign out")
- Prices card, "End Price", "Domain:", "Auto Submit Listing", "Promoted Listing Ad Rate:", item specifics by AI → Settings → "Prices & Listing" tab
- "Min Price (AutoList):" / "Max Price (AutoList):" → "Product filters" tab, "Min price" / "Max price"
- "Schedule Listing Time:" → removed
- Tools card with the module buttons → sidebar or cards on the Dashboard
- Exporting/importing settings, server backup → Settings → "Backup" tab
- Version number at the top of the window → bottom of the sidebar

If the small window still opens after an update, the old version is still running: restart Chrome completely or click "Reload" in `chrome://extensions`. → Acct 1, 17, 18, 20; Dash 1, 21

**Price ending / .99** – Settings → "Prices & Listing" tab → "Prices" card → "Price ending" with a switch (formerly "End Price" in the popup). Default 0.99, switch on. Only enter values from 0 to 0.99; to turn it off, use the switch – don't empty the field. → Set 5.3, 5.4

**Price ends in** – filter in the Tracker ("Filters" card, "Price ends in (cents, comma-separated)"): only checks listings with these cent endings. Don't confuse it with **Price ending**. → Track 6.3

**Prime** – The Tracker checks whether Amazon ships or Prime is detected. With the Browser Lister it's about shipping by Amazon ("FBA only"). For US accounts Cash Lister assumes you shop on amazon.com with Prime; the free-shipping check there is based on that. → Track 9.2, List 9.1, 29; Acct 21.3

**Processed items** – the Tracker's result table (formerly "Processed Items"), with columns including "Status". → Track 9

**Product database / DB / waiting list** – the list of your Amazon products that are still to be listed. Since version 46.0 it's stored **per account on the server**: all devices signed in with the same account see the same list. "In progress" column, figures "… products · … free · … in progress". On the first start after the update, the old list of the Chrome profile was uploaded automatically. Without sign-in or server there's no list and no import. The "Sort order" applies per device. No longer part of the export file. For US accounts it only accepts products from amazon.com. → Prod 10, 17; Acct 8

**Product overview** – can mean two things: the **Sales overview** or the **Product database**. Ask. → Sales/CSV A1, Prod 10

**Product reservation / reserved / taken** – makes sure two Cash Lister customers don't list the same product: products are reserved for you when you add them; if another customer already has a product, you don't get it ("reserved by other customers" or "Product already reserved by another user"). Only runs while you're signed in. Status at the bottom of the sidebar ("Product reservation on" / "Product reservation off") and in Settings → "eBay & Business Policies" tab → "Server & Product reservation" card. How long a reservation lasts is set by support. → Prod 13, List 19, Track 18, Set 12, Acct 6

**Products from** – selection in the Browser Lister: "Product database" (default) or "Competitor scanner". → List 5.1

**Products in the database** – key figure on the Dashboard, e.g. "250 ready · 30 in progress". → Dash 10.2

**Promoted Listings** – see **Ad rate**.

---

## Q

**Quota** – (1) CSV Lister: **daily quota**, how many products you may process per day with the CSV Lister ("… of … left today"). → Sales/CSV B8. (2) Browser Lister: status line of the timer "😴 Sleeping – quota reached …" = the amount for this round is reached. → List 5.13

---

## R

**Raw Items / Processed Items** – **formerly** in the Tracker. Today "Report:" and the "Processed items" table. → Track 5.4, 9

**Relay** – a folder in the customer package that's no longer needed. Leave it where it is. → Acct 2

**Repeat continuously** – checkbox in the Tracker for continuous mode, see **Continuous Tracking**. → Track 15

**Report / active listings report** – a CSV file that eBay creates in Seller Hub. The Tracker gets the report of all active listings ("Load listings from eBay"; display "Report:", formerly "📄 Raw Items:"). The Sales overview needs the active listings report and the orders report. → Track 5, 13.1; Sales/CSV A2

**Reset & Terminate** – **formerly**, today "Stop & reset". → List 5.8

**Resume** – button in the Browser Lister, continues a paused run. After "Pause" and reloading the page, still use "Resume", not "Start". → List 5.7, 5.14

**Retry Failed Listings** – **formerly** a button in the Tracker, removed back in 45.5. The Tracker rechecks "ERROR_503" rows on its own when continuing. → Track 26

**Revise / EndItem** – eBay commands "revise listing" and "end listing" in the Tracker's upload file. → Track 2

---

## S

**Sales overview** – module (sidebar → "Analyze") that imports eBay reports ("Reports" tab with "Get" and "Choose file") and shows when your listings last sold or first sold; creates an end CSV for slow sellers. Always stores only one shop. For US accounts the active listings report and the orders report from ebay.com work; the traffic report and "End worst listings" don't yet. → Sales/CSV part A, A13

**Schedule Listing Time / scheduled listing** – **formerly** in the popup (time at which eBay starts the listing). Gone since 46.0; listings go online immediately. To spread listing over the day there's the **Timer**. → List 5.13, 25

**Seller Hub** – eBay's seller area. That's where the reports (downloads) and upload results are. → Track 14, Sales/CSV A2, B13

**Selling limit / eBay limit** – see **Limit**. → List 21

**Server address** – field in the sign-in card ("Server address (only change when told to)") and in Settings → "eBay & Business Policies" tab → "Server & Product reservation" card. Normally leave it empty; only change it if support tells you to. → Acct 5.4, Set 12.2, Dash 9.4

**Server device / server mode** – Settings → "eBay & Business Policies" tab → "Server mode" card → "This device is a server" and "Device name". If you switch it on on another computer (e.g. a rented server), your other Dashboards show what's running there. Applies only to this device. → Set 13, Dash 13

**Server unreachable** – support's server isn't responding right now. Without the server, the Listers don't take any products from the Product database; the Browser Lister pauses and continues on its own, the CSV Lister doesn't start. → Dash 15, List 6.5, Msg 5, 21

**Settings / settings page / Options** – the page "Cash Lister – Settings". Open it: sidebar → "System" group → "Settings" (also works without signing in) or right-click the icon → "Options". Tabs: "Prices & Listing", "Product filters", "eBay & Business Policies", "Description template", "AI & Troubleshooting", "Backup", "Appearance". Changes are saved automatically as soon as you leave the field; "Save" only confirms. What used to be in the popup is here now. Don't confuse it with the "Upload settings" in the Tracker. → Set 1–4, Acct 4

**Settings backup / server backup / cloud backup** – When you're signed in, the extension automatically stores a copy of your settings per account on the server (without the OpenAI key, without the Product database) and fetches it back after a new installation. Operation: Settings → "Backup" tab → "On the server" card (formerly buttons in the popup). The devices do **not** sync continuously. → Acct 9, Set 16.4, 16.5

**Setup file / zugang.json / access file** – the file from support with your username and password (`zugang.json` or `leck-atakan-einrichtung-<username>.json`; both names work). With it you sign in on the Dashboard via "Load setup file" (formerly via importing settings in the popup's sign-in window), and the update program uses it to get new versions. Keep it next to `update.bat`, don't share it. → Acct 2, 5.3; Dash 9.3

**Sidebar** – the bar on the left of every Cash Lister page: at the top "Cash Lister", the "Work" group ("Dashboard", "Product database", "CSV Lister", "Browser Lister", "Tracker"), "Analyze" ("Sales overview", "Competitor scanner"), "System" ("Settings"), at the bottom the server status, "Marketplace: …" and the version number. Without sign-in the modules are grey. In a narrow window it's at the top, and server status and version are hidden. → Dash 4, Acct 4

**Sign in / log in** – on the **Dashboard**: sign-in card with "Username", "Password" and "Sign in", or on the right "Load setup file". Without signing in, all modules except Dashboard and Settings are grey. Formerly in the popup. Separately from that, for the Browser Lister, Tracker and CSV Lister you must be signed in **to eBay** (ebay.com) in the same Chrome profile. → Acct 5, Dash 9, List 3

**Sign-in card** – the card at the top of the Dashboard while you're not signed in, your account is disabled or your subscription is suspended. → Dash 9

**Sign out / log out** – On the Dashboard, click the **account button** (initials and name) at the top right → "Sign out". If the Tracker, Browser Lister or CSV Lister is running on this PC, Cash Lister asks first. Settings and the OpenAI key stay on the device, the Product database stays on the server. Until the next sign-in the modules are locked and product reservation is off. Formerly: sign-out icon in the popup. → Acct 5.8, Dash 8

**Skipped / Success** – keywords in the Tracker's "Status" column: "Success" = checked and OK, "Skipped" = skipped (practically only with "Supplier" = "None"). → Track 9.2

**SKU / Custom label** – your own item number in the eBay listing. When listing, the extension enters its own identifier there (it ends in "=="). Tracker, magnifying glass and product reservation recognize your listings by it – **don't change it**. → List 13, Track 2

**Slow sellers** – listings that haven't sold anything for a long time; you find them in the Sales overview in the "Last sold" tab. → Sales/CSV A6, A7

**Standard-List (0.2) / Basic-List** – **formerly** a start without an AI title. Gone since 46.0; the title of products from the Product database always comes from the AI. → List 5.6, 27

**Start** – the Browser Lister's start button (formerly "Opti-List"). Checks sign-in, target number and whether the source has free products first. → List 5.6

**Start at item** – field in the Tracker (run card): from which row the next run checks. After a run it stays at the number reached; enter "0" before every complete run. → Track 7.4

**Status report** (formerly "Status Report", page "Bulk List Status") – page with the result of each product of the current or last run: columns "#", "Amazon link", "Status" ("listed", "failed", "Note"), "Message", "eBay link"; "Clear" button. Doesn't refresh on its own (F5). → List 23

**Stop & reset** – button in the Browser Lister (formerly "Reset & Terminate"): ends the run, resets counters, status report and the timer round; also the fix when "Start" is grey although no run is going. → List 5.8, 7.4

**Storefront (Amazon) / seller shop** – Amazon search page with all products of one seller (the address contains `me=`). → Prod 5

**Submit listing automatically** – Settings → "Prices & Listing" tab → "Listing" card (default on; formerly "Auto Submit Listing" in the popup): the extension clicks eBay's button to list by itself. Off = you click yourself, otherwise after 15 minutes "Timed out: no feedback from the listing for 15 minutes". → Set 6.2, List 18.2

**Subscription / monthly plan** – Cash Lister is billed as a monthly subscription: $170 per month for the first shop and $60 for each additional shop; no German VAT is added. You sign up via a personal payment link from support; the status is on the Dashboard in the "Your subscription" card. OpenAI costs and eBay fees aren't included. When the subscription starts for you is shown on your payment page. → Acct 7, Dash 14

**Subscription ended** – marker in the "Your subscription" card or heading of the warning bar: your subscription has ended (e.g. after canceling). Continue via the payment page or support. → Acct 7.3, 7.5

**Subscription suspended** – your access is suspended because of a due payment. Shown at the bottom of the sidebar ("Subscription suspended", "Details on the Dashboard"), on the Dashboard in the sign-in card (heading "Subscription suspended", possibly a "Go to payment page" button) and when signing in ("Sign-in rejected: subscription suspended."). All modules except Dashboard and Settings are grey. After paying, sign in again on the Dashboard. Not the same as **Account disabled**. → Acct 7.6, Dash 9.7, 14.6; Msg 7.4

**Supplier** – "Supplier" selection in the Tracker (formerly "Supplier:"); always choose "Amazon" ("None" leads to "Skipped"). → Track 6.1

---

## T

**Tab** – (1) a Chrome tab; (2) the tab buttons at the top of the Settings page. → Set 4

**Tab title** – the label at the top of the Chrome tab. The work tabs show the current step or a warning there. These tab-title warnings are in German, e.g. "WARNUNG! … - ZUM LISTEN BESTÄTIGEN" ("warning … – confirm to list"); there's no confirm button for it. → List 24, Msg 11

**Terms of Service / privacy policy / legal notice** – on the website https://cash-lister.de (links at the bottom of the page). The Terms of Service are legally binding for the subscription. The legal notice contains support's contact details. → Acct 7.8

**Threads / Thread Count** – **formerly**, today "Parallel tabs", see there.

**Tile** – a single product in the result list of an Amazon search. → Prod 2

**Timer** – card in the Browser Lister (formerly "Listing Timer"): "Timer on" and "then pause … hours, then continue" (default 24). The number at "How many listings" becomes the amount per round. → List 5.13, 7.2

**Title / AI title** – For products from the Product database the AI always writes the title (for US accounts in English, at most 80 characters); finds from the Competitor scanner take the competitor's title. "AI title is empty" (formerly "Title is undefined") means: no working OpenAI access. → List 10, Set 15

**Today checklist** – card on the Dashboard ("Today") with four items that show the day's status (e.g. "Enough products in the database"). → Dash 12

**Tools** – **formerly** the popup card with the buttons for the modules, export/import and server backup. Today: modules via the sidebar or the Dashboard, export/import and backup in the "Backup" tab of the Settings. → Acct 20

**Toy warning** – a notice in the description that only German accounts get. US accounts don't get a toy warning. → List 11.3, 29

**Tracker** (formerly **CSV Tracker**, heading formerly "eBay CSV Processor") – module that compares your active eBay listings with Amazon (available, price) and at the end of every complete run automatically uploads price and quantity changes to eBay. For US accounts it checks on amazon.com and uploads to ebay.com. Open it: sidebar → "Tracker" or Dashboard → "Tracker" card. Tab "Cash Lister – Tracker". → Track

---

## U

**Unbranded** – see **Brand**.

**UPC / EAN / GTIN** – barcode numbers for products. For US accounts the UPC applies: the Browser Lister enters UPC "Does not apply"; the CSV Lister takes a real number from Amazon, otherwise UPC "Does not apply". → Set 6.1, 7.4; List 12, 29; Sales/CSV B10, B21

**Update / update.bat / update.command / updater** – the update program in the program folder next to `extension` (Windows `update.bat`, Mac `update.command`). The extension doesn't update itself. Close Chrome completely before the update; afterwards start Chrome and check the version at the bottom of the sidebar. The Windows update window shows its messages in German. → Acct 12, 13, 17

**Updater renewal** – one-time renewal of an old version of the update program with `Updater-erneuern.bat` or `Updater-erneuern.command` in the folder `extension\kunden-updater`. → Acct 14

**Upload (to eBay)** – Tracker: uploads price and quantity changes as a file to eBay, automatically after every complete run. → Track 12. CSV Lister: uploads listings as a file. → Sales/CSV B13

**Upload settings** – button and window in the Tracker (formerly "Settings" / "Export Settings"): "Update quantity", "Update price", "Sold-out / failed items", "Fixed quantity", "Preview (first 3 items)", "Save settings". → Track 11

**US account / USA / amazon.com / ebay.com** – an account with the country USA: products from amazon.com are listed and synced on ebay.com. See **Country**. Everything that's different is collected in Acct 21; the related messages in Msg 24. → Acct 21

---

## V

**Variable prices (by price range) / price tiers** – "Variable prices (by price range)" in the "Prices" card, with the "Rule" button: different markups depending on the Amazon price. → Set 5.5, List 15.1

**VAT (in the listing)** – "Show VAT in the listing" and "VAT rate" are settings for German accounts; for US accounts they're hidden and have no effect. → Set 11.3, 11.4

**VeRO** – eBay's program through which rights owners have listings with their brands removed. The extension has no automatic VeRO check (anymore); add brands you want to avoid to the blacklist. → Set 9.2, List 1

**Version / version number** – at the very bottom of the sidebar, e.g. "Version 46.11" (formerly at the top of the popup, e.g. "v45.4"). Hidden in a narrow window – make the window wider. → Acct 4, Dash 4.4

---

## W

**Warning bar** – orange or red bar at the top of the Dashboard when a payment is due or a suspension is coming ("Payment due", "Payment overdue", "First payment failed", "Subscription suspended", "No subscription set up yet", "Subscription ended"), with a "Pay now" or "Set up subscription" button. → Acct 7.5, Dash 14.2

**Whole store** – button "📚 Whole store → database" in the Amazon seller storefront: adds up to 30 pages at once. Start on page 1. → Prod 5

**Word filter (built-in) / restricted words** – a fixed, non-adjustable list of advertising, certification and warranty terms that are removed from title, description and item specifics when listing (e.g. "Original", "Premium", "CE"). The product is still listed. → Set 9.3; List 10.4

**Work tabs** – tabs the extension opens itself to work on Amazon or eBay pages (Browser Lister, Tracker). Don't close them while they're working. → List 8.3, Track 7.2

---

## Y

**Your subscription** – card at the very bottom of the Dashboard (only when you're signed in and a subscription is billed for you): marker, status line, "Shops", "Monthly", depending on the status "First charge", "Canceled as of" or "Account active until", buttons "Manage subscription" and "Payment page". → Acct 7.3, Dash 14.3

---

## 0–9

**24/7** – see **Continuous Tracking** or "Repeat continuously".
