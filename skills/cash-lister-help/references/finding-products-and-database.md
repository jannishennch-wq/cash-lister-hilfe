# Finding and managing products

This section explains how products from Amazon (or from an eBay competitor's listings) get into Cash Lister, where they wait until they're listed, and which helpers Cash Lister shows on Amazon and eBay pages for this. Since version 46.0 the **Product database lives on the server, per account**: all your devices see the same list. How the Browser Lister uses the products when listing is explained in detail in the Browser Lister section (`references/listing-on-ebay.md`, section 6).

> Note for the assistant: Everything here reflects the current version of the extension as US customers see it (English interface, account country USA: amazon.com → ebay.com). Labels are quoted exactly as they appear on screen. Tab titles that the extension writes into Amazon tabs stay German even in the English interface; they're quoted in German with their meaning. Passages marked **Not confirmed:** are open points. Tell the customer honestly that you don't know for sure and refer them to support. Don't make anything up. Numbers in examples are just examples.

## Contents

1. [Overview: how products get into Cash Lister](#1-overview-how-products-get-into-cash-lister)
2. [Key terms](#2-key-terms)
3. [Amazon search pages: the database button (Product Grabber)](#3-amazon-search-pages-the-database-button-product-grabber)
4. [The “only sold by Amazon” switch](#4-the-only-sold-by-amazon-switch)
5. [Seller storefront and Whole store](#5-seller-storefront-and-whole-store)
6. [The Amazon filters in Settings](#6-the-amazon-filters-in-settings)
7. [The Country setting and the Amazon site of your products](#7-the-country-setting-and-the-amazon-site-of-your-products)
8. [Amazon product pages (address with /dp/)](#8-amazon-product-pages-address-with-dp)
9. [Amazon seller pages (address with /sp)](#9-amazon-seller-pages-address-with-sp)
10. [The Product database](#10-the-product-database)
    - [10.1 One list for all devices on your account](#101-one-list-for-all-devices-on-your-account)
    - [10.2 How to open the Product database](#102-how-to-open-the-product-database)
    - [10.3 Page layout](#103-page-layout)
    - [10.4 The numbers at the top and the transfer note](#104-the-numbers-at-the-top-and-the-transfer-note)
    - [10.5 Red box: server unreachable or not signed in](#105-red-box-server-unreachable-or-not-signed-in)
    - [10.6 First start after the update: your old list moves to the server](#106-first-start-after-the-update-your-old-list-moves-to-the-server)
    - [10.7 Adding links by hand](#107-adding-links-by-hand)
    - [10.8 The Product list table](#108-the-product-list-table)
    - [10.9 The In progress column](#109-the-in-progress-column)
    - [10.10 Deleting single products](#1010-deleting-single-products)
    - [10.11 Delete all](#1011-delete-all)
    - [10.12 Sort order](#1012-sort-order)
    - [10.13 Export as TXT](#1013-export-as-txt)
    - [10.14 How it connects to the Browser Lister](#1014-how-it-connects-to-the-browser-lister)
    - [10.15 FAQ (Product database)](#1015-faq-product-database)
    - [10.16 Problems and solutions (Product database)](#1016-problems-and-solutions-product-database)
11. [Sheet sync: protection against duplicate listings of your own](#11-sheet-sync-protection-against-duplicate-listings-of-your-own)
12. [The Competitor scanner](#12-the-competitor-scanner)
13. [Product reservation: so two customers don't list the same product](#13-product-reservation-so-two-customers-dont-list-the-same-product)
14. [eBay item pages: the purple magnifier](#14-ebay-item-pages-the-purple-magnifier)
15. [What this area can't do](#15-what-this-area-cant-do)
16. [What changed in version 46.0](#16-what-changed-in-version-460)
17. [US marketplace at a glance (amazon.com → ebay.com)](#17-us-marketplace-at-a-glance-amazoncom--ebaycom)

---

## 1. Overview: how products get into Cash Lister

There are two "stocks" from which the Browser Lister later builds listings (the CSV Lister also uses the Product database, see `references/sales-overview-and-csv-lister.md`):

| Stock | How do products get in? | Where is it kept? | Where do you manage it? |
|---|---|---|---|
| **Product database** | (a) on amazon.com search pages with the blue button at the bottom right, (b) in a seller storefront on amazon.com (also all pages at once), (c) by hand: paste links or ASINs | **on the server, per account** – shared by all your devices | sidebar → "Product database" |
| **Finds of the Competitor scanner** | The scanner looks for the matching amazon.com source for the products of an ebay.com seller; you can also import a CSV file | **only in this Chrome profile** | sidebar → "Competitor scanner" |

Important to understand:

- **Without sign-in or without a reachable server, nothing gets into the Product database.** The button on Amazon and "Add to database" then report that nothing was imported (sections 3.5 and 10.7).
- In the Browser Lister you choose under "Products from" which stock a run takes its products from: "Product database" or "Competitor scanner". A run always takes from **one** stock only.
- Every product in your Product database is reserved for your account (product reservation, section 13). Products that another customer already has don't get in at all ("taken").
- Products that you've already listed according to your Google Sheets don't get into the Product database either (sheet sync, section 11). The same goes for products you've already listed successfully with your account (section 3.4, "already listed").
- You open both tools from the **sidebar** on the left of every Cash Lister page: "Product database" is in the "Work" group, "Competitor scanner" in the "Analyze" group (the group names are shown in capital letters). Without sign-in these entries are grayed out. You open the Dashboard by clicking the Cash Lister icon in the Chrome toolbar.
- Products are always opened and listed on **amazon.com** and listed on **ebay.com**, because your account is set to the USA (section 7).

---

## 2. Key terms

- **ASIN**: Amazon's item number, 10 characters long, e.g. `B0ABCDEFGH`. You find it in the address of an Amazon product page after `/dp/`. Cash Lister recognizes every product by its ASIN – duplicate ASINs are merged.
- **Tile**: a single product in the result list of an Amazon search (image, title, price, stars).
- **Buy Box**: the buying box on the right of an Amazon product page with "Add to Cart". The merchant whose offer is shown there is the "Buy Box seller".
- **FBA** ("Fulfillment by Amazon"): the goods are in an Amazon warehouse and Amazon ships them – even if another merchant sells them.
- **"Ships from and sold by Amazon"**: Amazon itself is the seller. That's stricter than FBA.
- **Seller storefront**: the Amazon search page with all products of one particular merchant (the address contains `me=`).
- **Product database (per account)**: your waiting list of Amazon products that are still to be listed. It's on the server and is the same on every device where you're signed in with the same account.
- **Device**: a Chrome profile with Cash Lister. Two Chrome profiles on the same computer count as two devices.
- **"In progress"**: a product in the Product database that a device (or the CSV Lister) has just taken for listing. Other devices don't get it during that time.
- **"free"**: a product in the Product database that nobody is working on right now. A run can only take free products.
- **"taken"**: another customer already has this product. It doesn't get into your Product database.
- **Custom label (SKU)**: your own item number on eBay. eBay calls the field "Custom label (SKU)". When listing, Cash Lister enters its own identifier there (it ends in "==").
- **Product reservation**: Cash Lister tells the server which products you're working on. That way two customers don't list the same Amazon product (section 13).
- **Sheet sync**: Cash Lister reads the Google Sheets you've set up and skips products that are listed there as already listed (section 11).

---

## 3. Amazon search pages: the database button (Product Grabber)

### 3.1 Where and when the button appears

The button appears **at the bottom right** of Amazon pages whose address starts with `www.amazon.com/s`, and only in two cases:

1. **Normal search** (you entered a search term at the top of Amazon; the address contains `k=`).
2. **Seller storefront** (all products of one merchant; the address contains `me=`).

On category pages without a search term, on brand stores and on other Amazon pages the button is hidden – there are no checkmarks on the tiles there either.

**Work on amazon.com.** The button also appears on the search pages of other Amazon country sites, but with your US account it's locked on amazon.de (section 17.2). Wherever you collect, only the ASIN is saved and the product is always opened on amazon.com (section 7).

**Sign in first:** Sign in on the Dashboard before collecting. Without sign-in the button still shows everything, but when you click you get "❌ Please sign in to Cash Lister first – nothing imported."

**Which Amazon site is saved:** Only the **ASIN** is saved. The Amazon site on which the product is later opened and listed comes from your account's country (USA → amazon.com) – not from the Amazon page you collected on (section 7).

### 3.2 What you see on the page

**a) The main button (dark blue, round, bottom right)**

It shows how many products it would import, for example:

- "📦 48 products → database" – all 48 importable tiles are checked.
- "📦 45 of 48 products → database" – you removed 3 checkmarks.
- "📦 40 products · 8 excluded by filters → database" – 8 tiles fail your Amazon filters (section 6).

When you hover over the button, a tooltip shows **which filter excluded how many products** (only if a filter excludes anything at all). The first line reads, for example, "8 product(s) excluded by filters:", followed by one line per filter:

- "• 5 × delivery takes longer than 20 days (Settings → Product filters → “Max. extended delivery time”)"
- "• 2 × Amazon price outside at most $100 (Settings → Product filters → “Min price” / “Max price”)" (depending on your settings also "at least $5" or "$5–$100")
- "• 1 × fewer than 4.5 stars (Settings → Product filters → “Min. stars”)" (a whole number is shown without decimals, e.g. "fewer than 4 stars")
- "• … × fewer than 6 in stock (Settings → Product filters → “Min. stock quantity”)"
- "• … × fewer than 20 reviews (Settings → Product filters → “Min. reviews”)"

A product can fail several filters; the total in the button still counts it only once.

**b) The checkmark pills on the product images**

Every importable tile gets a colored pill with a checkmark **at the top right of the product image**:

| Pill | Color | Meaning |
|---|---|---|
| "import" | blue | checked, will be imported |
| "skipped" | gray | you removed the checkmark, won't be imported |
| "Amazon ✓" | blue | only with "only sold by Amazon": Amazon sells it itself, will be imported |
| "not Amazon" | gray | only with "only sold by Amazon": another merchant sells it, won't be imported |
| "no offer" | gray | only with "only sold by Amazon": no offer in the Buy Box (not available), won't be imported |

- All checkmarks are **set from the start**. Remove the checkmark to leave a product out.
- Clicking the pill does **not** open the product – it only toggles the checkmark.
- Tooltip when hovering: "Uncheck = don’t import"; for checked products "Seller: <name> – won’t be imported" or "No offer in the Buy Box (not available) – won’t be imported".
- Tiles **without** a pill aren't imported: these are sponsored ads, products that fail a filter, and tiles outside the actual result list (e.g. carousels with "related products").
- What you've unchecked stays unchecked as long as the page is open, even when Amazon reloads parts of the page.

**c) The second button above it**

- On a **normal search**: the "only sold by Amazon" switch (section 4).
- In a **seller storefront**: the "📚 Whole store → database" button (section 5).

**d) The message box**

Above the buttons a white box with messages appears (e.g. the result of an import). Result and info messages disappear after about 8 seconds. These stay (until the next message): "Importing … products …", the messages of a running seller check, the messages you have to react to (e.g. a captcha or "Check canceled. …"), and the error messages "❌ Nothing imported …", "❌ Please sign in to Cash Lister first …" and "⚠️ Only partly imported …".

While an import is running, you can't click the blue button; it becomes clickable again as soon as the answer is there.

### 3.3 Which tiles are imported at all

**One ASIN per tile** is counted – color or size variants within a tile aren't imported separately. Left out are:

1. **Sponsored tiles** (ads).
2. Tiles from carousels outside the actual result list (e.g. "related products").
3. Tiles that fail one of your **Amazon filters** (delivery time, price, stars, stock, number of reviews – section 6).
4. Tiles whose checkmark you removed.

### 3.4 Step by step: getting search results into the database

1. Sign in on the Dashboard (if you haven't already).
2. Open amazon.com and search for a term or a brand at the top.
3. Wait until the result list has loaded. The blue button "📦 … → database" appears at the bottom right.
4. Look at the tiles and remove the checkmark in the pill for products that don't fit.
5. Optional: hover over the button to see what your filters exclude.
6. Click the blue button. "Importing … products …" appears (with more than 200 products also "With this many it takes a while.").
7. After the import the message box shows, for example:
   "✅ 40 new in the database · 3 already in the database · 2 already listed · 1 reserved by other customers · total: 312 (3 unchecked)"
8. Go to the next results page and repeat steps 4 to 7. Duplicate products are skipped automatically.

What the numbers in the success message mean:

| Part of the message | Meaning |
|---|---|
| "new in the database" | really newly added (and therefore reserved for you) |
| "already in the database" | this ASIN was already in your account's Product database (no matter which device it came from) |
| "already listed" | is in one of your Google Sheets as already listed (section 11) **or** was already listed successfully with your account (according to product reservation) |
| "reserved by other customers" | another customer already has the product; it doesn't get into your database (section 13) |
| "total: …" | that's how many products are now in your account's Product database in total (all devices, including those "In progress") |
| "(… unchecked)" | that's how many checkmarks you had removed |

**Not confirmed:** how long the server remembers that you've already listed a product (and therefore reports it as "already listed"). If that matters to you, ask support.

### 3.5 All messages of the button on search pages

| Message | Meaning / what to do |
|---|---|
| "Importing … products …" | The import is running. Wait. |
| "✅ … new in the database · …" | Done (see the table above). |
| "All … products are unchecked – nothing to import." | You removed all checkmarks. |
| "No product tiles found on this page." | There are no importable tiles. This **also** appears when your filters exclude all tiles – look at the button text ("… excluded by filters"). |
| "❌ Please sign in to Cash Lister first – nothing imported." | You're not signed in (anymore) – or your sign-in has expired. The same message also comes when your account is disabled or your subscription is suspended. Nothing was saved. Sign in on the Dashboard, then simply click again on the Amazon page (you don't need to reload – that way your checkmarks and a seller check that has already run are kept). If the bottom of the Cash Lister sidebar says "Subscription suspended" or "Account disabled", that's the reason – see `references/account-and-installation.md`. |
| "❌ Nothing imported – server unreachable. Please try again later." | The server didn't answer. **Nothing** was saved. Click again later. If it continues, contact support. |
| "⚠️ Only partly imported – … Of … products, the first … were processed (… new), the rest weren’t – just import again, duplicates are detected." | Only with large amounts (more than 200 products at once, usually with "Whole store"): the connection broke off in the middle of the import. The start of the message gives the reason, e.g. that the server was unreachable, "Session expired – please sign in again on the Dashboard.", "Subscription suspended – please check the Dashboard." or "Account disabled – please contact support.". Part of it is saved. Fix the reason (e.g. sign in again) and simply click again; what's already in is skipped as "already in the database". |
| "❌ Nothing imported: … rejects the request (HTTP …) – please update the extension or contact support. …" | The server doesn't accept the request. Update the extension (`update.bat`, on a Mac `update.command`, then restart Chrome completely). If that doesn't help, contact support. |
| "❌ Nothing imported: …" with another text | An unexpected error; nothing was saved. Reload the Amazon page and click again. If it stays, send the text to support. |
| "… background service not responding, trying again (1/2) …" | The extension had briefly "fallen asleep"; it automatically tries twice more. No duplicate products are created by this. |
| "❌ Error: no response from the background service … – update/reload the extension in this browser?" | The extension isn't answering. Reload the Amazon page (F5). If that doesn't help: on `chrome://extensions` click "Reload" on Cash Lister, or restart Chrome completely, and try again. |

### 3.6 FAQ (search pages)

**Why does the button count fewer products than I see on the page?**
Sponsored tiles and tiles that fail a filter aren't counted. Hover over the button – it says which filter excludes how many.

**Are all results pages imported at once?**
With a normal search, no – only the page you're looking at. Go to the next page and click again. Only in a seller storefront is there "📚 Whole store → database" (section 5).

**Are all variants (colors, sizes) imported?**
No. Exactly one ASIN per tile is imported – the one Amazon shows in the tile.

**Does the button check whether the product ships via FBA?**
No. Without the "only sold by Amazon" switch, nobody checks who sells or ships when collecting. Whether Amazon ships is checked by the Browser Lister when listing (Settings → "Product filters" tab → "When listing" card → "FBA only"). If you only want products that Amazon sells itself, use the switch from section 4.

**Do I need to have the Product database open?**
No. The button puts the products directly into the database. An open database page fetches the new state as soon as you switch back to its tab; otherwise reload it once (F5).

**I collected on another Amazon site (e.g. amazon.co.uk) – will those products be listed from there?**
No. Only the ASIN is saved; the product is always opened on amazon.com (section 7). If the ASIN doesn't exist on amazon.com, listing fails later with "Product page doesn’t exist". On amazon.de the button is locked anyway (section 17.2).

**Will products I've already listed be imported again?**
Not if they're in the Google Sheets you've set up (section 11) or have already been listed successfully with your account (then "already listed"). In addition, the Browser Lister checks when listing whether the ASIN has already been listed successfully with Cash Lister in **this Chrome profile** ("Product is already listed (duplicate)").

### 3.7 Problems and solutions (search pages)

| Problem | Solution |
|---|---|
| The blue button doesn't appear. | Check that you're really on a search results page (search term entered) or in a seller storefront. On category pages without a search term and in brand stores there's no button. Reload the page. On `chrome://extensions`, check that "Cash Lister" is turned on. |
| The button shows "0 products". | Usually your filters exclude everything (tooltip when hovering). In Settings ("Product filters" tab, "Amazon filters" card), check especially "Max price" and "Max. extended delivery time". |
| After the import it says "0 new in the database". | The message says why: already in the database, already listed, or reserved by other customers. |
| Many products "reserved by other customers". | Another customer is already working on these products. That's intended (section 13). Look for other products. |
| "❌ Please sign in to Cash Lister first – nothing imported." although I'm signed in. | Your sign-in may have expired. Open the Dashboard (click the Cash Lister icon) and check whether you're signed in there; sign in again if needed. The bottom of the sidebar shows whether the connection is up ("Server connected") or whether it says, for example, "Subscription suspended" or "Account disabled". |
| "❌ Nothing imported – server unreachable …" | Click again later. The bottom of the sidebar shows "Server unreachable" while the outage lasts. If it lasts long, contact support. |
| After an update of the extension the button reports "❌ Error: no response from the background service …" or no longer reacts properly. | Reload the Amazon page (F5). Pages opened before an update can no longer talk to the extension. After every update, restart Chrome completely or click "Reload" on Cash Lister on `chrome://extensions`. |
| The button shows "⛔ Your account is set to amazon.com – this page is amazon.de." | You're on amazon.de. With your US account nothing is imported from there. Switch to amazon.com (section 17.2). |

---

## 4. The “only sold by Amazon” switch

### 4.1 What the switch does

With the "only sold by Amazon" switch, the button on search pages imports **only products that Amazon sells itself** ("Ships from and sold by Amazon"). Who sells isn't shown on the search page, only in the Buy Box of the product page. That's why Cash Lister briefly opens every checked product page in its own tab, reads the Buy Box seller and closes the tab again.

- Products with **another merchant** in the Buy Box are sorted out – **even if Amazon ships for that merchant (FBA)**.
- Only Amazon itself counts as the seller – used goods from Amazon's own returns outlet **don't** count as Amazon.
- Products **without an offer in the Buy Box** (not available) are sorted out ("no offer"). The same applies when Amazon reports "page not found" for the product.

### 4.2 Where the switch is

It's in two places – both are **the same setting**:

1. On Amazon **search pages** directly above the blue button: the checkbox "only sold by Amazon".
2. In Settings, "Product filters" tab, "Amazon filters" card, at the very bottom: the switch "Sold by Amazon only" (small text below: "Product Grabber: only takes products sold and shipped by Amazon itself").

Default: **off**. The switch only applies on **normal search pages**, not in a seller storefront (there, the seller is the merchant anyway) and not for "📚 Whole store → database". While a check is running, the switch is locked.

### 4.3 How many tabs at once?

As many as the **Tracker's** "Parallel tabs" field says (1 to 10 allowed, default 5). You open the Tracker via the sidebar → "Tracker". More tabs = faster, but Amazon is then more likely to show a captcha.

The check tabs open **in the background right next to the search page** and close by themselves. They only load the text of the page without images (that's why they look empty or broken – that's normal).

### 4.4 Step by step

1. Be signed in on the Dashboard (otherwise nothing is imported after the check).
2. Open an Amazon search (e.g. for a brand).
3. Above the blue button, check the "only sold by Amazon" box.
4. The button now shows, for example, "📦 48 products · only sold by Amazon (checking) → database". If some products have already been checked (e.g. after canceling), it shows the interim state instead, e.g. "📦 48 products · 7× Amazon, 5× others, 36 still open → database".
5. Uncheck products that don't fit (unchecked ones aren't checked at all).
6. Click the button. You'll see, for example: "Checking the seller of 48 products in 5 tabs at once (about 35 s). Click again = cancel."
7. During the check the button shows the progress, e.g. "⏳ Sellers 12/48 · 7× Amazon · 5 tabs – click = cancel". The pills on the tiles change to "Amazon ✓", "not Amazon" or "no offer".
8. When everything is checked, **only the "Amazon ✓" products** are imported. The message also names the sellers that were sorted out, e.g. "… · 5 other sellers discarded (Philips Home Appliances ×3, no offer ×2)".

Good to know:

- **Cancel:** click the button again during the check. You'll see "Check canceled. … of … are checked and stay remembered; another click checks only the rest. Nothing has been imported yet."
- **Results are remembered** as long as the Amazon page is open – also when you go to the next page. A new click only checks what's still missing. If you reload the page, what was remembered is gone.
- What you uncheck **during** the check isn't imported, even if it got "Amazon ✓".
- A double click counts as one click (so you don't accidentally cancel right away).
- If you close the Amazon search page, its open check tabs are closed too.
- The check takes roughly a good 3 seconds per product and tab; Cash Lister estimates the duration beforehand and shows it.
- The import afterwards works exactly as without the switch – with the same messages (section 3.5), also when you're not signed in or the server is down.

### 4.5 Messages of the check

| Message | Meaning / what to do |
|---|---|
| "Amazon’s seller ID for amazon.xx isn’t on file – “only sold by Amazon” doesn’t work here. Turn the switch off." | The check only exists on certain Amazon sites; on amazon.com it works. If you see this message on another Amazon site, turn the switch off there. |
| "⛔ Amazon shows a captcha – check paused. The tab with the captcha is in front: solve it there, then click here again." | Amazon wants to check whether a human is browsing. Solve the captcha in the tab that was brought to the front, go back to the search page, click again. What's already checked stays remembered. |
| "⛔ Amazon shows a captcha or a block page – check paused. Open an Amazon product page, solve the captcha and click again." | Like above, but no captcha tab stayed open. Open any Amazon product page yourself, solve the captcha, then click again. You may want to set a lower number for "Parallel tabs" in the Tracker. |
| "⛔ Several product pages couldn’t be loaded (<reason>) – check paused." | A product page failed three times in a row. Possible reasons in parentheses: "Price not available – Amazon is probably throttling", "no product page received", "Product page not loaded within 45 s", "Product page doesn’t load (Chrome error page)", "Check tab was closed", "no response within 60 s", "Background service not responding", "Tab couldn’t be opened (…)", "Product page couldn’t be opened (…)", "HTTP …". Wait a moment, check your internet connection, set a lower number for "Parallel tabs" in the Tracker, don't close check tabs by hand, then click again. |
| "Extension was reloaded – reload the Amazon page" (as the reason) | The extension was updated or reloaded while the page was open. Reload the Amazon page (F5). |
| "All products were unchecked during the check – nothing imported." | You unchecked everything during the check. |
| "None of the … products is sold by Amazon (…) – nothing imported." / "The product isn’t sold by Amazon … – nothing imported." | Not a single hit. The parentheses list the most frequent other sellers. |
| Addition "· … not checkable" | That's how many products couldn't be checked; they aren't imported. |

### 4.6 FAQ (only sold by Amazon)

**What's the difference to "FBA only" in Settings?**
"only sold by Amazon" applies **when collecting** on search pages and requires **Amazon itself** to be the seller. "FBA only" ("Product filters" tab, "When listing" card, default on) applies **when listing** in the Browser Lister and only requires that **Amazon ships** – the seller may be another merchant.

**Why do lots of tabs suddenly open?**
That's the check. The tabs close by themselves. Please don't close them by hand.

**Why do the check tabs look empty or broken?**
On purpose, they only load the page text without images and styling. That's faster and enough for the check.

**Can I change the number of tabs?**
Yes, in the Tracker in the "Parallel tabs" field (1 to 10). The change applies immediately, also on Amazon pages that are already open.

### 4.7 Problems and solutions (only sold by Amazon)

| Problem | Solution |
|---|---|
| Constant captchas. | Set a lower number for "Parallel tabs" in the Tracker (e.g. 2 or 3), solve the captcha, click again. |
| I can't click the checkbox. | It's locked while a check is running. Wait for the check or cancel it by clicking the button. |
| The checkbox isn't there at all. | It only appears on normal search pages (with a search term), not in a seller storefront. |
| A product that Amazon shows as "Ships from Amazon" was sorted out as "not Amazon". | That's correct: the switch requires Amazon to **sell** it. FBA by another merchant isn't enough. If you also want FBA products of other merchants, turn the switch off and use "FBA only" when listing. |
| After a long check, "❌ Please sign in to Cash Lister first – nothing imported." appeared. | The check ran, but importing didn't work without sign-in. Sign in on the Dashboard and click again – the check results are remembered as long as the page is open, so not everything is checked again. |

---

## 5. Seller storefront and Whole store

### 5.1 What is the seller storefront?

It's the Amazon search page with **all products of one particular merchant**. You recognize it by `me=` in the address. On this page there's the white button "📚 Whole store → database" above the blue button.

**Not confirmed:** exactly how the link to this page is labeled on Amazon's seller profile (Amazon changes this now and then). Typically you get to a list of the seller's products via the seller profile (click on the seller name in the Buy Box).

### 5.2 Normal button vs. Whole store

- The **blue button** only imports the page you're currently looking at (as with the search, with checkmarks and filters).
- **"📚 Whole store → database"** additionally loads all further pages of the storefront in the background (without new tabs) and applies **the same filters**. Checkmarks you removed on the visible page are taken into account. On the pages loaded in the background you can't uncheck anything.
- At most **30 pages** per click; Cash Lister waits briefly between pages so as not to overload Amazon. It stops earlier when all of the store's results have been seen or there's no further page.
- **Important – start on page 1:** The button takes the page you're looking at and then loads pages 2 to 30. If you're on a later page (e.g. page 3), page 1 is missing from the result. If you're on the last page, only that one page is imported.
- The "only sold by Amazon" switch does **not** apply here.
- Here too: sign in on the Dashboard first, otherwise nothing is imported at the end.

### 5.3 Step by step: importing a whole Amazon store

1. Be signed in on the Dashboard.
2. Open the merchant's storefront (address contains `me=`) and stay on the **first** results page.
3. Check the first page and remove checkmarks if needed.
4. Click "📚 Whole store → database".
5. The button shows the progress, e.g. "⏳ Page 3 … (41 products)", then "⏳ Importing 95 …". With more than 200 products the message box also shows "Importing … products – with this many it takes a while …".
6. Result, e.g.: "✅ Whole store: 6 page(s), 96 of 96 tiles checked · 80 new in the database · 10 already in it · 3 already listed · 2 reserved by other customers."

The numbers mean the same as in section 3.4 ("already in it" = "already in the database").

### 5.4 Messages of Whole store

| Message | Meaning / what to do |
|---|---|
| "Page …: HTTP … – stopped, what was found so far is imported." | Amazon didn't deliver a page (often because of too many requests). Everything found up to then is imported anyway. Try again later – duplicate products are skipped. |
| "Stopped while paging: …" | Unexpected error while loading. Reload the page, try again. |
| "Nothing found – all tiles excluded by the filters?" | Not a single product passed the filters. Check the filters in Settings (section 6). |
| "❌ Please sign in to Cash Lister first – nothing imported." / "❌ Nothing imported – server unreachable …" / "⚠️ Only partly imported – …" / "❌ Nothing imported: …" | As in section 3.5. With "Only partly imported", simply click "📚 Whole store → database" again – what's already saved is skipped as "already in it". |
| "❌ Error: …" | The extension didn't answer properly. Reload the Amazon page and try again (see section 3.5). |

### 5.5 FAQ (storefront)

**Why is there no Whole store on a normal search?**
Only in the storefront is the total amount known and limited. On a normal search you page through yourself and click per page.

**The store has more than 30 pages – what then?**
After 30 pages the button stops. There's no way to continue from page 31 with "Whole store": even if you click on page 31, the button then loads pages 2 to 30 again. For pages 31 and up, page through on Amazon yourself and use the blue button on each page (it only takes the visible page). Products that are already in are skipped automatically.

**I wasn't on page 1 when I clicked – what now?**
Go to page 1 in the storefront and click the blue button there. Duplicate products are skipped, so nothing is added twice.

---

## 6. The Amazon filters in Settings

The filters are in **Settings** (sidebar → "Settings", or right-click the Cash Lister icon → "Options"), **"Product filters"** tab, **"Amazon filters"** card (note next to it: "each filter has its own switch"). Each filter has its **own switch** to the right of the number field: only when the switch is on does the number apply. When it's off, the number field is grayed out. A switch is saved when you click it, a number as soon as you leave the field. The "Save" button at the very bottom doesn't save anything extra; it only shows "Settings saved". Open Amazon search pages pick up changes immediately.

| Setting | What it does when collecting on search pages | Also applies … | Notes |
|---|---|---|---|
| "Max. extended delivery time" (in days) | Skips tiles whose **normal** (free) delivery takes longer than this many days. For a date range, the later date counts. The "fastest delivery" (usually for an extra charge) is ignored. | on product pages (warning in the tab title) and when listing | Default 20; the switch is then usually on. **Careful:** the switch only affects collecting on search pages. The warning on the product page and the check when listing always follow the number entered – even if the switch is off. |
| "Min. stars" (0 to 5) | Skips tiles with fewer stars. | only when collecting on search pages | Products **without** a rating aren't excluded. |
| "Min. reviews" | Skips tiles with fewer reviews (count). | only when collecting on search pages | Products with **no** reviews at all count as 0 and are therefore excluded. |
| "Min. stock quantity" (at most 20) | Skips tiles showing "Only N left in stock" when N is lower. | only when collecting on search pages | Amazon only shows the note when stock is low; without the note the product counts as sufficiently in stock. Higher than 20 isn't possible – a larger number is reset to 20. |
| "Min price" (in $) | Skips tiles with a lower Amazon price. | when listing ("Amazon price too low (filter “Min price”)") | Crossed-out prices are ignored. Without a readable price nothing is filtered. |
| "Max price" (in $) | Skips tiles with a higher Amazon price. | when listing ("Amazon price too high (filter “Max price”)") | See the note below. |
| "Sold by Amazon only" | See section 4. | – | Default off. |

Important connections:

- **Stars, reviews and stock are only checked on Amazon search pages.** Products you add to the Product database by hand and finds of the Competitor scanner are **not** filtered by them.
- **Delivery time and price are only checked when collecting if they're readable on the tile.** If there's no date or price on it, the product isn't excluded. They're checked again when listing anyway.
- **"Min price" and "Max price" only exist here.** On the "Prices & Listing" tab there's just the note "“Min price” and “Max price” are under Product filters → Amazon filters." Whether they apply is decided by the switch.
- **Switch never touched:** If there's a number greater than 0 in the field and the switch has **never** been set (e.g. because you haven't opened the Settings page since the update), Cash Lister treats the filter as **on**. The first time you open the Settings page, the switch is then set to match. Anyone who worked with an older version (the former small window at the Cash Lister icon entered 100 there the first time it was opened) therefore often still has an active upper limit "Max price" = 100. If expensive products are missing, that's usually the reason.
  **Not confirmed:** what exactly is set for you – that also depends on a settings file support may have sent you or a backup you restored. Look at "Max price" in Settings.
- The price limits are plain numbers compared with the Amazon price – on amazon.com that's dollars. Nothing is converted.
- **Backup and moving to another computer:** The filter switches and the values for "Min. stars", "Min. reviews" and "Min. stock quantity" are **not** included in "Export settings" or in the backup on the server. Included are the numbers for "Max. extended delivery time", "Min price" and "Max price" and the "Sold by Amazon only" switch. On a newly set-up computer the switches are therefore missing, and the rule above applies: if there's a number in the field, the filter is on – even if you had turned it off on the old computer. Stars, reviews and stock have to be entered again there. So after moving to another computer, check the "Amazon filters" card once and set the switches correctly.

---

## 7. The Country setting and the Amazon site of your products

The Amazon site of your products comes from your **account's country**. For your US account that's **amazon.com**, and the eBay site is **ebay.com**. At the bottom of the sidebar it says "Marketplace: amazon.com → ebay.com".

In Settings you see the country on the **"Prices & Listing"** tab, **"Listing"** card, field **"Country"** (small text below: "The Amazon and eBay sites you work on"). For you it shows "USA (amazon.com → ebay.com)". While you're signed in, the field is grayed out and says "Set by your account" – only support can change it. (Older versions had a field called "Domain" here instead; with a US account you don't need it.)

What the country decides in this area:

| Where | What the country decides |
|---|---|
| Product database (table, "Export as TXT") and listing from the Product database | Every product is shown, exported and opened by the Browser Lister and the CSV Lister as `https://www.amazon.com/dp/<ASIN>`. |
| eBay search button at the title of an Amazon product page (section 8.1) | The search runs on ebay.com. |
| Purple magnifier on eBay item pages (section 14) | amazon.com is opened. |
| "Chinese sellers only" check when listing (section 9) | The seller profile is opened on amazon.com. |
| Competitor scanner (section 12) | Only sellers on ebay.com are scanned, and the scanner searches on amazon.com. |

Important:

- **The Product database doesn't store an Amazon site per product.** Only the ASIN is saved. A link from amazon.co.uk that you paste is shown and listed as an amazon.com product. If the ASIN doesn't exist on amazon.com, listing fails later with "Product page doesn’t exist".
- **Links from amazon.de aren't accepted** at all with your US account (section 17.1).
- Because the country comes from your account, it's the same on all your devices – you don't have to set anything per device.
- In your Chrome work profile, be signed in to amazon.com with a US delivery address (ZIP code) and dollar prices; Cash Lister assumes you shop with Prime. Without a US delivery address or with another currency the listers stop (section 17.4).

---

## 8. Amazon product pages (address with /dp/)

On Amazon product pages, Cash Lister shows **no area of its own and no listing buttons**. You only see two things (sections 8.1 and 8.2).

In addition, Cash Lister removes part of the extended manufacturer description when a product page opens: of the illustrated blocks further down the page (Amazon's "A+ content", e.g. "From the manufacturer"), only the first one stays. If such blocks are missing on a product page, that's because of Cash Lister, not Amazon. **Not confirmed:** whether Amazon currently builds these blocks everywhere in a way that this applies to every product.

### 8.1 The eBay search button at the product title

Directly **after the product title** there's a small icon: a **light purple shopping bag with a magnifying glass**. When you hover over it, it says "Search this item on eBay".

A click opens, in a new tab (in the foreground), an **eBay search for the product title** (shortened to at most 80 characters, at a word boundary), filtered to new items with free shipping. That way you can quickly see whether and at what price the product is already offered on eBay.

The search runs on ebay.com, because your account is set to the USA (section 7).

### 8.2 Warnings in the tab title

When a product page opens, Cash Lister checks a few points and writes warnings **at the start of the browser tab's title**. For most of them the small tab icon also changes to a **yellow warning triangle with an exclamation mark**, for blacklist hits to a **skull**. Several warnings can appear one after another.

These tab titles are **always in German**, even with the English interface. The table gives the meaning.

These warnings are **only notes**. Just looking at the page doesn't do anything – there's no button on the product page you'd have to confirm. The addition "ZUM LISTEN BESTÄTIGEN" ("confirm to list") is just part of the text.

| Text in the tab title | Tab icon | Meaning |
|---|---|---|
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" | warning triangle | Out of stock: the availability text doesn't match the known "in stock" texts – or the delivery time is too long (for Cash Lister, too long a delivery time counts like "out of stock"). |
| "WARNUNG! LIEFERZEIT VERLÄNGERT - ZUM LISTEN BESTÄTIGEN -" | warning triangle | Extended delivery time: the page says "Extended delivery time", or the delivery date is further away than the number under "Max. extended delivery time" (default 20 days). |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN -" | warning triangle | No free shipping: no note about free delivery (e.g. "FREE delivery") was found in the buying box. |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN -" | warning triangle | Used: Amazon shows a used offer as the main offer. |
| "WARNUNG! MINDESTBESTELLMENGE <number> - ZUM LISTEN BESTÄTIGEN -" | warning triangle | Minimum order quantity: Amazon requires a minimum order quantity greater than 1 (recognized by the note "Minimum order quantity"). |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN -" | warning triangle | ASIN doesn't match the address: the ASIN of the page shown isn't in the address (e.g. because Amazon redirected to another variant). |
| "WARNUNG! KEIN PRIME - ZUM LISTEN BESTÄTIGEN -" | unchanged | No Prime: a rough note that no Amazon shipping was detected. Don't rely on it – what counts is the shipping check when listing ("FBA only"). |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN -" | unchanged | International shipping: Amazon shows "free international delivery" for the delivery. |
| "⚠️ BLACKLIST-WORT GEFUNDEN: <WORD> - <word>" | skull | Blacklist word found: an entry from your blacklist is in the title, the description, the bullet points or the values of the product details. The original page title is replaced by the word found; warnings that were in the tab title before can disappear. |

About the blacklist: you maintain it in Settings, "Product filters" tab, "Blacklist" card, field "My list" – one word or phrase per line (placeholder: "One word or term per line"); below it says "Words: <count>". The list saves itself as you type (duplicate entries are merged, everything is saved in lower case). Whole words are compared, upper/lower case doesn't matter. For product details only the values are checked, not the labels.

### 8.3 During a Browser Lister run

When the Browser Lister is running, it opens Amazon product pages itself. In these tabs you see progress texts in the tab title (in German), e.g. "Auto-Listing - <ASIN>", "Prüfe chinesischen Verkäufer..." (checking the Chinese seller), "Auto-Listing - KI-Titel wird erstellt...- <ASIN>  KI-Titel wird erstellt..." (AI title being created), "Auto-Listing - <ASIN>  Erstelle Bild..." (creating image) and at the end "Wird bei eBay gelistet: <title> - <ASIN>  ..." (being listed on eBay). The tab icon is animated meanwhile.

If a warning appears in such a tab, the product is **skipped** in this run and counted as failed. You find the reason in the Browser Lister's "Status report" (column "Message"):

| Tab title during the run | Message in the status report |
|---|---|
| "WARNUNG! SEITE EXISTIERT NICHT" | "Product page doesn’t exist" |
| "WARNUNG! SCHON GELISTET (DUPLIKAT) - ZUM LISTEN BESTÄTIGEN -" | "Product is already listed (duplicate)" (this ASIN has already been listed successfully with Cash Lister in this Chrome profile) |
| "⚠️ WARNUNG! PRODUKT ENTHÄLT BLACKLIST-WÖRTER (<word>) - ZUM LISTEN BESTÄTIGEN -" | "Product contains a blacklisted word: <word>" |
| "WARNUNG! ASIN PASST NICHT ZUR ADRESSE - ZUM LISTEN BESTÄTIGEN -" | "ASIN and address (URL) don’t match" |
| "ÜBERSPRUNGEN! Mindestbestellmenge" | "Product has a minimum order quantity" |
| "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" | "Product is out of stock" (also when the delivery time is too long) |
| "WARNUNG! INTERNATIONALER VERSAND - ZUM LISTEN BESTÄTIGEN -" | "Product ships internationally" |
| "WARNUNG! NICHT FBA - ZUM LISTEN BESTÄTIGEN -" | "Not shipped by Amazon (shipping: …)" or "Shipper not recognizable on the product page" (only with "FBA only", which is on by default) |
| "WARNUNG! KEIN KOSTENLOSER VERSAND - ZUM LISTEN BESTÄTIGEN -" | "Product has no free shipping" |
| "WARNUNG! GEBRAUCHT - ZUM LISTEN BESTÄTIGEN -" | "Product is used" |
| "WARNUNG! PREIS ZU HOCH - ZUM LISTEN BESTÄTIGEN -" / "WARNUNG! PREIS ZU NIEDRIG - ZUM LISTEN BESTÄTIGEN -" | "Amazon price too high (filter “Max price”)" / "Amazon price too low (filter “Min price”)" |
| "WARNUNG! KEIN CHINESISCHER VERKÄUFER - ZUM LISTEN BESTÄTIGEN -" | "Not a Chinese seller" (only with "Chinese sellers only") |
| "Auto-Listing - <ASIN>  FEHLER! Nicht angemeldet!" | "not signed in" – you're not signed in to Cash Lister (anymore). In addition the window "Not signed in - please sign in on the Dashboard." appears. |
| "Auto-Listing - <ASIN>  FEHLER! Titel ist leer!" / "Auto-Listing - <ASIN>  FEHLER! Titel-Erstellung fehlgeschlagen!" | "AI title is empty" / "Title creation failed" – the AI title couldn't be created. |

If the amazon.com page in such a tab has no US delivery address or shows euros instead of dollars, the run stops – see section 17.4.

What happens to the product in the Product database afterwards is in section 10.14. More about the run itself is in the Browser Lister section (`references/listing-on-ebay.md`), all messages also in `references/messages-and-errors.md`.

### 8.4 FAQ (product page)

**Can I list directly from the Amazon product page?**
No. Products get into the Browser Lister via the Product database (or the Competitor scanner). If you want to list a single product: copy the link, paste it in the Product database under "Add links", then list it in the Browser Lister.

**Is there an "add to database" button on the product page?**
No. Copy the address or the ASIN and paste it into the Product database (section 10.7).

**The tab title is full of "WARNUNG!" – do I have to do anything?**
No. While you're just looking, these are pure notes. They only matter when the Browser Lister is supposed to list the product – then it's skipped for these reasons.

**Why does it say "NICHT AUF LAGER" (out of stock) although Amazon shows "In Stock"?**
Possible reasons: the delivery time is longer than set under "Max. extended delivery time" (then usually "LIEFERZEIT VERLÄNGERT" appears as well), the page says "Extended delivery time", or Amazon uses an availability text Cash Lister doesn't know. Cash Lister knows "in stock" texts in English and several other languages. **Not confirmed:** which Amazon texts are missing in detail – report such cases to support with the link.

### 8.5 Problems and solutions (product page)

| Problem | Solution |
|---|---|
| The bag icon at the title is missing. | Reload the page. The icon only appears on pages whose address contains `/dp/`. Check that the extension is turned on. |
| Clicking the bag icon searches on the wrong eBay site. | Check at the bottom of the sidebar that it says "Marketplace: amazon.com → ebay.com". If not, sign out and in again on the Dashboard; if it stays wrong, contact support (section 7). |
| "LIEFERZEIT VERLÄNGERT" appears although I turned off the switch at "Max. extended delivery time". | On the product page and when listing the number entered always counts; the switch only affects collecting on search pages. Enter a larger number if longer delivery times are fine with you. |
| Skull in the tab, but I don't see the word. | The word can also be in the description, the bullet points or a product detail value. The tab title names the word found. If the hit doesn't fit, adjust the entry in the blacklist. |

---

## 9. Amazon seller pages (address with /sp)

On seller profiles on Amazon, Cash Lister shows **nothing**.

This page is only needed for the "Chinese sellers only" check (Settings, "Product filters" tab, "When listing" card; small text below: "discards all others"). When it's on, the Browser Lister briefly opens the seller profile in a background tab next to the Amazon tab while checking a product, reads the business address and closes the tab again. If you open a seller profile yourself, nothing visible happens for you. A merchant counts as a "Chinese seller" if in the business address on the profile one line consists only of the country code "CN" (China) or "HK" (Hong Kong). If Amazon sells itself, the product counts as "Not a Chinese seller". The seller page is opened on amazon.com (section 7).

---

## 10. The Product database

The Product database is the waiting list of your Amazon products that are still to be listed.

### 10.1 One list for all devices on your account

- Since version 46.0 the Product database lives **on the server, per account**. All devices on which you're signed in with the same account see and use **the same** list. At the top of the page it says: "The product database applies to all devices on your account. A run takes free products from the top."
- What you collect on one device you see on the other device as soon as you reload the page there or switch back to its tab.
- What you delete on one device is gone on all devices.
- A product that a device is listing right now is **"In progress"** and isn't taken by any other device (section 10.9).
- **Without the server there's no Product database:** without sign-in or during a server outage, the page shows no list but a red box (section 10.5). Importing doesn't work then, and the Browser Lister doesn't take any products from it (it pauses and continues by itself as soon as the server answers again – see `references/listing-on-ebay.md`, section 6.5).
- The list belongs to the **account**, not to an eBay shop. **Not confirmed:** whether you can get a separate account (and thus a separate list) for a second shop – support clarifies that.

### 10.2 How to open the Product database

- Sidebar (on the left of every Cash Lister page) → "Work" group → "Product database", or
- on the Dashboard under "Activity", click the "Collect products" card, or
- in the Browser Lister, choose "Product database" under "Products from" and click "Manage".

The page opens in its own tab (tab title "Cash Lister – Product database"). If it's already open, the click jumps to that tab instead of opening a second one. Without sign-in (and likewise with a disabled account or a suspended subscription), the sidebar entry and the card on the Dashboard are grayed out.

**Refreshing:** The page fetches the current state from the server when you open it, when you switch back to its tab and after every action on the page. If a lister is running at the same time or you're collecting on Amazon while the tab stays in the foreground, you only see changes after F5 or after switching tabs.

### 10.3 Page layout

**Header**

- Heading "Product database".
- Below it the numbers, e.g. "1,234 products · 1,220 free · 14 in progress" (section 10.4).
- Below that: "The product database applies to all devices on your account. A run takes free products from the top."
- Only during a transfer: an orange note like "120 products are still being transferred to the server…" (section 10.6).

**Red box** (only when there's a problem, section 10.5) with the buttons "Try again" and – if you're not signed in – "Go to Dashboard (sign in)".

**"Add links" card** (on the left; in a narrow window at the top)

- Field "Amazon links or ASINs, one per line" (example in the field: `https://www.amazon.com/dp/B0ABCDEFGH` and `B0XYZ12345`).
- Button "Add to database" and the result message below it.

**"Product list" card** (on the right; in a narrow window below)

- Next to the heading, with more than 200 products, the range shown, e.g. "(1–200 of 523)".
- At the top right the "Sort order" selection with "Oldest first" and "Newest first" (section 10.12).
- The table with the columns "ASIN", "Link", "Added", "Source", "In progress" and a red "✕" per row (the column headings are shown in capital letters).
- At the bottom the buttons "Check sheet sync", "Export as TXT", "Delete all" (red), next to them a short message line, on the far right "◂ Back" and "Next ▸".
- After "Check sheet sync" the result appears at the very bottom of the card, below the buttons (section 11.3).

### 10.4 The numbers at the top and the transfer note

| Display | Meaning |
|---|---|
| "…" | The page is still loading. |
| "1,234 products · 1,220 free · 14 in progress" | 1,234 products are in your account's Product database in total. 1,220 of them are free (a run can take them), 14 are currently in progress on a device or in the CSV Lister. |
| "1,234 products" (without "free"/"in progress") | The list arrived, the more detailed numbers didn't. Reload the page. |
| "Product list unavailable right now" | Server unreachable or you're not signed in – see the red box (section 10.5). |
| "1 product is still being transferred to the server…" / "… products are still being transferred to the server…" (orange) | Your old list from this Chrome profile is being uploaded right now (section 10.6). The page then fetches the new state by itself about every 10 seconds until everything is transferred. |
| "1 product on this device is waiting to be transferred to the server after sign-in." / "… products on this device are waiting to be transferred to the server after sign-in." | There's still an old list in this Chrome profile, but you're not signed in. It will be uploaded after you sign in. |
| "… products on this device are waiting to be transferred to the server once it's reachable." | As above, but the server is unreachable right now. It continues by itself. |

You see the same numbers on the Dashboard in the "Products in the database" card (see `references/dashboard.md`).

### 10.5 Red box: server unreachable or not signed in

If the page can't fetch the list from the server, a red box appears at the top. The table is then empty, "◂ Back" and "Next ▸" are locked, and the top says "Product list unavailable right now". **Your products aren't gone because of this** – they're on the server and reappear as soon as the connection is back.

| Text in the red box | Meaning / what to do |
|---|---|
| "Server unreachable – the product database now lives on the server. Please try again later." | The server didn't answer. Click "Try again" later. The bottom of the sidebar shows "Server unreachable". If it lasts long, contact support. |
| "Please sign in first – you can do that on the Dashboard." (with the button "Go to Dashboard (sign in)") | You're not signed in or your sign-in has expired. Click "Go to Dashboard (sign in)", sign in there, then click "Try again" here. This text also appears when your **account is disabled** or your **subscription is suspended** – look at the bottom of the sidebar then: if it says "Subscription suspended" or "Account disabled", that's the reason (see `references/account-and-installation.md`). |
| "Error: … rejects the request (HTTP …) – please update the extension or contact support." | The server doesn't accept the request. Update the extension (`update.bat`, on a Mac `update.command`, then restart Chrome completely). If that doesn't help, contact support. |
| "Error: …" with another text | An unexpected error. "Try again"; if that doesn't help, reload the page or restart Chrome. If it stays, send the text to support. |

The red box also appears when deleting, "Delete all" or "Export as TXT" fails on the server; the table then stays as it is.

### 10.6 First start after the update: your old list moves to the server

Up to version 45.x the Product database was only in your Chrome profile. After the update to 46.0, Cash Lister uploads this old list to the server **by itself**. You don't have to do anything. (If you started with a newer version, there's no old list and this section doesn't concern you.)

1. This happens as soon as you're signed in – when Chrome starts, after signing in or when you open a page that needs the Product database (e.g. the "Product database" page).
2. With a large list this takes a while. The top of the page then shows e.g. "350 products are still being transferred to the server…", the Dashboard "… still being transferred to the server" or "This PC's previous database is being transferred to the server".
3. **What's taken along:** ASIN, the date it was added (so the order is kept) and the source.
4. **What doesn't get into the new list:** products that are listed in your Google Sheets (section 11), products already listed with your account, products another customer already has ("taken"), and entries without a valid ASIN. They simply disappear from the old list.
5. If the server goes away during the transfer or you're signed out, the rest stays in this Chrome profile and is uploaded at the next opportunity.
6. If **several devices** have an old list, each one uploads its own. Duplicate ASINs end up only once in the shared list.

### 10.7 Adding links by hand

Step by step:

1. Be signed in on the Dashboard.
2. Collect Amazon links or ASINs (e.g. copy them from a spreadsheet).
3. Paste them into the field under "Add links" – **one product per line**.
4. Click "Add to database". You'll see "Adding … links…" (with more than 200 lines "Adding … links… With many links this takes a moment."). The button is locked until it's done.
5. Afterwards it says, for example: "✅ 25 added, 3 already in, 2 already listed, 1 taken (another customer already has it), 1 ignored without a recognizable ASIN." Parts that would be 0 are left out (in the simplest case it just says "✅ 25 added.").
6. On success the field is cleared and the table jumps to page 1. **If there's an error, your links stay in the field** so you can simply submit them again later.

What's recognized (per line):

- Amazon links in many forms: with `/dp/`, `/gp/product/`, `/gp/aw/d/` (mobile links), `/product/`, `/exec/obidos/asin/` or `asin=` in the address – also sponsored links, links with extra parts at the end and links from a copied spreadsheet row (e.g. "link" + tab + "price").
- A **plain ASIN at the start of the line** (in capital letters), optionally followed by a space, tab, comma or semicolon.
- As a fallback, anywhere in the line, an ASIN of the form `B0` + 8 characters.
- Empty lines are ignored.

What happens to recognized products:

- **Only the ASIN** is saved (with date and source "Links"). The Amazon site from your link is **not** saved – shown and listed is always amazon.com (section 7). Links from amazon.de aren't accepted at all (section 17.1).
- The same ASIN twice in your input counts once as "already in".
- ASINs that are already in your account's Product database count as "already in".
- Products that are already listed according to your Google Sheets (section 11) or have already been listed with your account count as "already listed" and don't get in.
- Products another customer already has count as "taken (another customer already has it)" and don't get in (section 13).
- Every newly added product is thereby reserved for your account.
- Where the new product appears in the list depends on the "Sort order" (section 10.12).

Messages when adding:

| Message | Meaning / what to do |
|---|---|
| "Adding … links…" | Running. With long lists this can take a while. |
| "✅ … added …" | Done, see the parts above. |
| "… already in" | already in your account's Product database (or twice in your input) |
| "… already listed" | is in your Google Sheets or has already been listed with your account |
| "… taken (another customer already has it)" | another customer has the product; not added |
| "… ignored without a recognizable ASIN" | no ASIN was found in the line; check the line |
| "Nothing imported – server unreachable. Please try again later." (red) | The server didn't answer. **Nothing** was saved; the links stay in the field. Click again later. |
| "Nothing imported – please sign in on the Dashboard first." (red) | You're not signed in (or the sign-in has expired, or the account/subscription is suspended – see the bottom of the sidebar). Sign in on the Dashboard, then click again. |
| "Only partially imported – … Of … products, the first … were processed (… new), the rest weren’t – just import again, duplicates are detected." (red) | Only with large amounts (more than 200 products left after sorting out duplicates and already listed ones): the connection broke off in the middle of the import. The start of the message gives the reason, e.g. server unreachable, "Session expired – please sign in again on the Dashboard.", "Subscription suspended – please check the Dashboard." or "Account disabled – please contact support.". Part of it is saved. The links are still in the field – simply click "Add to database" again; what's already in then counts as "already in". |
| "Nothing imported – Error: …" (red) | Another error, e.g. "… rejects the request (HTTP …) – please update the extension or contact support." or "no response" or an English text from Chrome like "The message port closed before a response was received." (the extension didn't answer). Reload the page and try again; with "rejects the request", update the extension or contact support. No duplicate products are created when you try again. |

If the field is empty, nothing happens when you click. There's no fixed upper limit on the number of lines in the extension; large amounts are sent to the server in parts. **Not confirmed:** whether the server itself has a maximum number of products per account – ask support if needed.

### 10.8 The Product list table

| Column | Content |
|---|---|
| "ASIN" | the Amazon item number |
| "Link" | the Amazon link in short form, e.g. "amazon.com/dp/B0ABCDEFGH" – built from the ASIN and your account's country; a click opens the product page in a new tab |
| "Added" | date and time it was added, e.g. "10/26/2026, 2:32 PM" |
| "Source" | where the product came from: "Links" (pasted by hand), "Amazon search" (button on an Amazon search page), "Storefront" (seller storefront, also "Whole store") |
| "In progress" | empty if the product is free; otherwise who is working on it right now and until when (section 10.9) |
| "✕" | deletes this one product (section 10.10) |

- A page shows **200 products**. "◂ Back" and "Next ▸" are always there, but only clickable when there's a previous or next page.
- With more than 200 products, the range shown appears next to the "Product list" heading, e.g. "(1–200 of 523)".
- If another device has meanwhile listed or deleted so much that your page no longer exists, the table jumps by itself to the last existing page.
- There's **no** search, **no** filter and **no** sorting by clicking the column headings. Everything in the table is still waiting to be listed – as soon as a product has been listed (or failed when listing), it's no longer in the database.

### 10.9 The In progress column

In the "In progress" column, a product that a lister has just taken shows a colored badge with **device and time**, e.g.:

- "Device a1b2c3 until 2:32 PM" – a device without a name entered (the characters are an identifier of the device).
- "Server-1 until Oct 26, 2:32 PM" – a device with its own name; for another day the date is included.
- "… (this device)" – the device you're sitting at.
- "CSV Lister" or "<name> · CSV Lister" – the CSV Lister has the product (since version 46.0 it's available to all customers, see `references/sales-overview-and-csv-lister.md`). If it's running on the device you're sitting at, "(this device)" is added here too.
- "other device" – rare: the server sent neither a name nor an identifier with the entry.

What you need to know:

- A product "In progress" isn't taken by **any other device**. That way two of your devices never list the same product at the same time.
- The time after "until" says how long the entry is currently valid. As long as the device is working on the product, it extends the entry by itself. When the time has run out, the product counts as free again and the cell stays empty (the page allows about a minute of leeway in case your computer's clock differs slightly from the server's).
- How far into the future the time after "until" reaches (values Cash Lister itself requests from the server):
  - **Browser Lister:** about 30 minutes; as long as it has the product, it extends about every 5 minutes.
  - **CSV Lister:** about 1 hour; as long as its page is running, it extends about every 10 minutes. If a product is already in a CSV file that's being uploaded to eBay or waiting for eBay's result, the CSV Lister extends to up to **7 days**. An "until" several days in the future is therefore normal for the CSV Lister.
- **Names for your devices:** If you enter a name under "Device name" in Settings ("eBay & Business Policies" tab, "Server mode" card), that name appears in the column instead of "Device …". If the "This device is a server" switch is on, it shows at least "Server". More about server mode in `references/settings.md`.
- When you hover over the badge, you see the device's full identifier.
- If a device crashes (or Chrome is closed in the middle of a run) while it has a product in progress, the entry stays until the time after "until" is reached, and the product then becomes free again by itself. For the Browser Lister that's after about half an hour at the latest, for the CSV Lister after about an hour – or, for products that were already in a CSV file, only after up to 7 days. If you don't want to wait, you can delete the product with "✕" (with confirmation, section 10.10).

### 10.10 Deleting single products

With the red "✕" at the end of the row you delete a single product. It disappears from the Product database of **all** your devices, and its reservation is released – other customers can then get it.

- **Product is free** ("In progress" column empty): it's deleted **immediately, without confirmation**. Tooltip: "Delete entry".
- **Product is "In progress"**: tooltip "In progress: <who> until <time> – delete only after confirmation". When you click, Cash Lister asks:
  "<ASIN> is currently in progress (<who> until <time>). Delete anyway? If it's being listed there right now, the reservation will be gone – another customer could list the same product. Only delete if the device is no longer working on it (e.g. it crashed)."
  - "Cancel": nothing happens.
  - "OK": the product is deleted anyway. What then happens with the device that had it:
    - If **this** device (Browser Lister) had only set it aside and hadn't started listing yet, it no longer lists the product.
    - If **another** device had only set it aside, it notices at its next extension at the latest (Browser Lister about every 5 minutes, CSV Lister about every 10 minutes) or – for the Browser Lister – when it asks shortly before listing, that the product is gone, and lets go of it. If a Browser Lister took the product only very recently (roughly within the last minute), it doesn't ask before listing and can still start listing.
    - If a device is **already in the middle of listing** (Amazon/eBay tab running), it still finishes listing the product.
    - If the product is still listed this way, the reservation is gone because of the deletion – another customer could list the same product. **Not confirmed:** whether the reservation applies to you again after such a finished listing – the server decides that; ask support if needed.
    - So only delete if the device really isn't working on it anymore (e.g. crashed).
- While deleting, the "✕" is grayed out.

Possible messages at the bottom of the card (next to "Delete all"):

| Message | Meaning |
|---|---|
| "<ASIN> just went into progress and stays – after reloading you can delete it with confirmation." | Between displaying and your click, a device took the product. It wasn't deleted. Reload the page, then the confirmation appears. |
| "<ASIN> was no longer in the database." | Another device has meanwhile listed or deleted it. Nothing to do. |

If deleting fails on the server, the red box appears (section 10.5) and the product stays.

### 10.11 Delete all

1. At the bottom of the "Product list" card, click "Delete all" (red).
2. Cash Lister asks: "Really delete ALL products from the database? This applies to all devices on your account – the list will then be empty everywhere."
3. With "OK" all **free** products are deleted and their reservations released – other customers can then grab these products.
4. **Products "In progress" stay** – no matter whether this or another device is working on them right now. The message then reads, e.g., "3 products are in progress and stay (can be deleted individually with ✕)." or "1 product is in progress and stays (can be deleted individually with ✕)." Without such products: "Database cleared."
5. If there's still an old, untransferred list in this Chrome profile (section 10.6), it's uploaded first and then deleted along with the rest. If uploading doesn't work (server gone, not signed in), **nothing** is deleted and the red box appears.

This can't be undone. If you want to keep the products, use "Export as TXT" first.

### 10.12 Sort order

A run always takes **the topmost free products** first. With "Sort order" (top right of the "Product list" card) you decide what gets listed next:

- "Oldest first" (default): new products go to the bottom, the oldest stock is worked off first.
- "Newest first": new products go to the top and are listed next.

Important:

- The sort order applies **to this device only** (tooltip: "Applies to this device only: the display and which free products it takes next"). It decides the display on this device and which products this device's Browser Lister takes next. Your other devices can be sorted differently; none of them can take a product twice, though, because each product is only ever "In progress" on one device.
- The list itself isn't changed, only displayed and worked off differently.
- When you switch, the table jumps to page 1. The setting is saved.
- If switching doesn't work, a window "Sorting failed: …" appears – reload the page and try again.
- **Not confirmed:** in which order products appear that were added with the same click (e.g. from one Amazon page).

### 10.13 Export as TXT

1. At the bottom of the "Product list" card, click "Export as TXT". "Exporting…" appears.
2. Cash Lister downloads a text file: `produkt-datenbank_<date>.txt` (the file name is German; date as year-month-day, e.g. `produkt-datenbank_2026-10-26.txt`; the date follows UTC – so in the evening, US time, the next day's date can already be in the name). It contains **all** products of your account's Product database (including those "In progress"), one amazon.com link per line.
3. Afterwards it says, e.g., "1,234 links exported." If the database is empty: "The database is empty – nothing to export."

The products **stay** in the database, and their reservation stays in place. (Different in the Competitor scanner: there the export removes the finds.)

You can keep the file as a backup, for example. Since the Product database is the same on all your devices anyway, you no longer need it to move to another computer.

### 10.14 How it connects to the Browser Lister

At the top of the Browser Lister you find:

- "Products from" – selection "Product database" or "Competitor scanner", next to it the stock (for the Product database e.g. "1,220 available · 14 in progress") and the "Manage" button (opens the selected page or jumps to its tab).
- "How many listings" – this many **successful** listings the run should create (default 100).

How the Product database and the run work together (in detail in `references/listing-on-ebay.md`, section 6):

1. The run takes **one free product after another from the top** (according to this device's sort order) – exactly as many as it needs for the target number.
2. A product it has taken stays in the list, but is **"In progress"** for this device.
3. **Listed successfully:** the product leaves the Product database, the reservation stays confirmed for you.
4. **Failed** (e.g. "Product is out of stock"): the product also leaves the Product database, the reservation is released, and it appears in the "Status report". It does **not** come back automatically. If you want to try it again later, add the link again.
5. **Taken but not yet processed** (e.g. with "Stop & reset" or when the target number is reached): the product goes back and is free again immediately.
6. If there are no free products left before the target number is reached, the Browser Lister reports "Source used up - … of … listed. Collect new products first, then start again."
7. If you start with an empty database: "The product database is empty - collect products first." If there are products, but all "In progress": "All … products in the database are in progress right now - on another device or in the CSV Lister. Start again later."
8. If the server is unreachable at the start: "Server unreachable - the product database is on the server. Please start again later." If you're not signed in: "Not signed in or session expired - please sign in on the Dashboard, then start."
9. If the server goes down during a run, the Browser Lister pauses and continues by itself.
10. During a run, the "Products from" selection and the "How many listings" field are locked.
11. If "Competitor scanner" is selected and the list of finds is empty, the start gives "The Competitor scanner hasn’t found anything yet."

### 10.15 FAQ (Product database)

**Is my Product database the same on all my computers?**
Yes – on all devices where you're signed in with the **same account**. You don't have to transfer anything. Per device only the "Sort order" and the Google Sheets entered in the Tracker apply (for the sheet sync when collecting, section 11).

**I see an empty list on my second computer.**
Check that you're signed in there with the same account (Dashboard, or "signed in as …" at the bottom of the sidebar). Reload the page. If the top says "… products on this device are waiting …", an old list of this device is still being uploaded.

**Is the Product database included in "Export settings"?**
No. It's on the server and no longer goes into that file – even if the info text on the "Backup" tab still says the export contains the Product database. If you need a copy, use "Export as TXT". "Fetch settings from server" doesn't change anything in the Product database (note at the button: "… keys and product database stay.").

**What happens if I import an old settings file that still contains a Product database?**
The products from the file are **added** to your Product database on the server (not replaced) – the same way as at the first start after the update (section 10.6). Duplicates, already listed products and products taken by others drop out.

**How many products fit into the database?**
There's no fixed upper limit in the extension; the table shows them in pages of 200. **Not confirmed:** whether the server has a limit – ask support.

**Why isn't a product I just imported in the list?**
Either it was already in ("already in"), it's in your sheets or was already listed ("already listed"), another customer has it ("taken"), or the page hasn't been reloaded yet. Read the message after the import.

**Why does the database get smaller although I'm not deleting anything?**
The Browser Lister (also on your other devices) takes products during a run – those that fail when listing leave the list afterwards too.

**Why does a product show "In progress" although no lister is running?**
Either something is running on another device (or in the CSV Lister), or a device was closed in the middle of a run or crashed. The entry then expires by itself (section 10.9). In a hurry? Delete it with "✕" and confirmation.

**Can I edit products in the database (e.g. set a title or price)?**
No. The database only stores ASIN, date and source. Title and price are created when listing. (Your own titles only work via the finds of the Competitor scanner, section 12.)

**Can I move single products to the top?**
No. There are only the two sort orders "Oldest first" / "Newest first".

**Can I use amazon.com on one device and amazon.de on another?**
No. The country comes from your account, so all your devices work with amazon.com and ebay.com (section 7).

### 10.16 Problems and solutions (Product database)

| Problem | Solution |
|---|---|
| Red box "Server unreachable …". | Click "Try again" later. Your products aren't gone. If it lasts long, contact support. |
| Red box "Please sign in first – you can do that on the Dashboard." | "Go to Dashboard (sign in)", sign in there, come back, "Try again". If the bottom of the sidebar says "Subscription suspended" or "Account disabled", that's the reason – see `references/account-and-installation.md`. |
| The page shows "Product list unavailable right now" and an empty table. | That's the error state – see the red box at the top of the page (section 10.5). |
| "Nothing imported – …" when adding. | The links are still in the field. Fix the reason given in the message (sign in or wait until the server is back), then click again. |
| "Only partially imported – …". | Simply click "Add to database" again – products already saved then count as "already in". |
| "Nothing imported – Error: no response" (or followed by an English text from Chrome, e.g. "The message port closed before a response was received."). | Reload the page and try again. If that doesn't help, restart Chrome completely (or click "Reload" on Cash Lister on `chrome://extensions`). With very long lists, paste them in smaller parts. |
| Many lines "ignored without a recognizable ASIN". | Check the lines: is it really an Amazon product link? Is there a plain ASIN in capital letters at the start of the line? Short links like "amzn.to/…" don't contain an ASIN – open them in the browser and copy the long address. |
| The message starts with "⚠️" and says "… links belong to amazon.de – not added (your account is set to amazon.com)". | These links are from amazon.de; your US account doesn't accept them. Use amazon.com links instead (section 17.1). The other links were added normally. |
| A product stays "In progress" forever. | Is there really no lister running (not on another device and not in the CSV Lister either)? Then wait until the entry expires, or delete it with "✕" and confirmation. |
| "Delete all" didn't delete everything. | That's correct: products "In progress" stay. Delete them one by one with "✕" (with confirmation) or wait until they've been listed or are free again. |
| The top has said "… products are still being transferred to the server…" for a long time. | The transfer runs in parts and waits when the server doesn't answer. Stay signed in and wait. If the number doesn't move at all, restart Chrome; if it stays, contact support. |
| A product should be listed again after it failed. | Copy the link from the "Status report" and paste it again under "Add links". |
| The "Product database" entry in the sidebar is grayed out. | You're not signed in (or your account/subscription is suspended). Sign in on the Dashboard. |

---

## 11. Sheet sync: protection against duplicate listings of your own

### 11.1 What does the sheet sync do?

When you bring products into the Product database (button on Amazon, "Whole store" or by hand) and when the old list is uploaded after the update, Cash Lister reads the **Google Sheets** you've set up and skips every ASIN that's already in them. That way products you (or another of your shops) have already listed don't get back into the database at all. In the messages they count as "already listed".

- Recognized are ASINs from Amazon links with `/dp/`, `/gp/product/` or `/product/` (or `asin=`) and plain ASINs of the form `B0…` anywhere in the sheet. ASINs that don't start with "B0" are only recognized in link form. Mobile links (`/gp/aw/d/`) are **not** recognized in the sheet (unlike when pasting into the Product database).
- Only **one tab** of a Google Sheet is read: the one whose ID is in the link (`gid=…`, that's the tab that was open when you copied the link). If the ID is missing, the tab with ID 0 is read – usually the first tab created. If your listed products are on another tab, copy the link while exactly that tab is open.
- If a sheet isn't readable or doesn't answer within about 12 seconds, it's **skipped** – the import still continues, but without the sync against that sheet.
- When collecting, the sheets are read again at most about once a minute.
- The sheet sync runs on the device where you collect – with the sheets entered **there**.
- There's no sheet sync for the finds of the **Competitor scanner**.

### 11.2 Where do you enter the sheets?

In the **Tracker** (sidebar → "Tracker"), card "Google Sheets" (below it: "Duplicate check against your shop sheets"):

- "Main sheet of this shop – web app URL"
- "Main sheet – read link" (preferred if present – then the web app URL isn't read at all for the sync)
- "More shop sheets (one per line)"

Sharing of the sheets: "Anyone with the link – Viewer" (also shown as a note below the fields).

### 11.3 The Check sheet sync button (in the Product database)

At the bottom of the "Product list" card. It checks every sheet you've set up (meanwhile it says "Checking sheets…") and shows one line per sheet at the very bottom of the card, below the buttons:

| Display | Meaning |
|---|---|
| "✅ <name>: <number> ASINs read" | Sheet readable, ASINs found. |
| "⚠️ <name>: 0 ASINs – sheet empty or format not recognized" | Sheet readable, but no ASIN found. Are there really Amazon links or B0 ASINs in it? |
| "❌ <name>: not readable (sharing “Anyone with the link – Viewer”? Macro without doGet?)" | The sheet couldn't be read. Check the sharing; for the web app address, better also enter the "read link". |
| "No sheets set. Enter the main sheet and/or more shop sheets in the Tracker." | No sheet is entered – then no sync takes place. |
| "<number> already-listed ASINs in total for the sync." | Total across all readable sheets. |
| "Error: …" (red) | The extension didn't answer. Reload the page and check again. |

The names shown are "Main sheet (read link)", "Main sheet (web app /exec)" or "Shop sheet 1", "Shop sheet 2" … Below each name is the address entered.

After this check, the next import is guaranteed to read the sheets fresh.

### 11.4 FAQ and problems (sheet sync)

**A product was imported although it's in my sheet.**
Use "Check sheet sync" to see whether the sheet is readable and finds ASINs. If it's "not readable", it's skipped during the import. If the ASIN is only in the sheet as a plain number that doesn't start with "B0", it isn't recognized – then enter it as an Amazon link. If it's on another tab than the one in the link, it isn't found either (see 11.1). If you just added to the sheet: Cash Lister reads the sheets again at most about once a minute – wait a moment or click "Check sheet sync" first. If you collected on another device: are the sheets entered in the Tracker there?

**I don't have a Google Sheet – does it still work?**
Yes. Then only this sync is missing. What you've listed via Cash Lister with your account is also recognized by the server as "already listed" (section 3.4). And the Browser Lister catches duplicate ASINs when listing ("Product is already listed (duplicate)") – but only if the product has already been listed successfully with Cash Lister in **this Chrome profile**. What you've listed by hand or with another program is only recognized by the sheet sync.

---

## 12. The Competitor scanner

### 12.1 What does it do?

The scanner takes the products of an **eBay seller** and looks for the **matching Amazon source** for each product:

1. It opens the seller page on ebay.com and reads the products (title, image, price, sales count if shown).
2. For each product it searches **amazon.com** for the eBay title.
3. It compares the eBay image with all images of the Amazon results. If an image is nearly identical, that Amazon product counts as the source.
4. If there are several nearly identical images (the same product from several sellers), it takes the **cheapest**.
5. Optionally it checks whether you can safely undercut the seller with your price settings.
6. Matches are **reserved for you immediately** and saved in the "Found products" list.

The Browser Lister can list these finds later (source "Competitor scanner"). The eBay title used is **the competitor's title** (at most 80 characters) instead of an AI title.

The scanner follows your account's country. With your US account it **only scans sellers on ebay.com**, opens item pages on ebay.com, searches on **amazon.com**, reads prices in dollars (e.g. "$24.99") and sales counts with the word "sold". The finds are saved and listed as amazon.com products. A link to another eBay site (e.g. ebay.de) doesn't start a scan (section 17.3). **Not confirmed:** whether the scanner reads prices and sales counts on ebay.com correctly in every case (e.g. details like "1K+ sold"). If the price or the sales count is missing for many products, ask support.

It only works with what you see in the browser too: it opens real tabs and reads the pages shown.

**Important:** Unlike the Product database, the scanner's finds are kept **only in this Chrome profile**, not on the server. Your other devices don't see them. For moving there's "Export (CSV)" and "Import (CSV)" (section 12.6).

### 12.2 How to open it

- Sidebar → "Analyze" group → "Competitor scanner", or
- in the Browser Lister, choose "Competitor scanner" under "Products from" and click "Manage".

The page is called "Competitor scanner" (below it: "Scan sellers and find Amazon sources by image"; tab title "Cash Lister – Competitor scanner") and has two cards: "Scan seller" and "Found products". Without sign-in the sidebar entry is grayed out.

### 12.3 The Scan seller card

| Field | Default | What it does | Tips |
|---|---|---|---|
| "Link to the seller’s product page" | empty (example: `https://www.ebay.com/str/sellername`) | The ebay.com page that shows the seller's products. If "https://" is missing, it's added. | Paste exactly the page that shows the items (e.g. the seller's eBay store or the seller's "all items" list). The scanner doesn't build an address from a name. It pages through with eBay's "next" button; the number of items per page you set on eBay is kept. |
| "Min. sales" | 0 | 0 = no filter. Otherwise products that sold fewer times are skipped. If the number isn't on the seller page, the scanner opens the item page and reads it there; if it finds no number there, the product is skipped. | A value above 0 makes the scan slower, because additional item pages are opened. |
| "Pause (sec.)" | 4 | Wait before each further product on a page (there's no wait before the first product of a page). Before each page change, it waits twice as long. 0 = no pause. The arrows on the field go in half seconds. | Pauses that are too short increase the risk that Amazon or eBay show captchas. |
| "Max. pages" | 3 | At most this many of the seller's pages are worked through (the field is meant for 1 to 50; empty or 0 works like 1). | Big sellers have thousands of items – start with few pages. |
| "Only show if I safely undercut the seller" | on | Only keeps matches where your later sale price is clearly below the competitor's price. | See the price check below. |
| "at least … %" | 10 | You have to be cheaper by this percentage … | |
| "and at least … $" | 2.00 | … **and** by this many dollars. Both conditions must be met. | Percent helps with expensive items, dollars with cheap ones. |

**The image distance is fixed.** You can no longer set how similar the eBay and Amazon images must be (the former field "Bildabstand max." / max. image distance no longer exists). An image distance of up to 15 counts as a match (0 = identical). In the "Found products" list you see the measured distance for each find.

**The price check:** Your price is calculated from the Amazon price with your price settings (Settings → "Prices & Listing" tab → "Prices" card: "% markup", "Fixed markup ($)" and – if on – "Variable prices (by price range)") – exactly as when listing, just **without** the "Price ending". The match only stays if your price is at most "competitor's price minus percent" **and** at most "competitor's price minus dollars". If the eBay or Amazon price is missing, the match is skipped. If there's no markup setting at all, the price check is skipped and the match is kept anyway (in practice that only happens when no price setting is saved at all). If the "Only show if I safely undercut the seller" checkbox is off, prices aren't checked at all.

All fields are **saved automatically**, filled in again the next time you open the page and backed up with your settings (export file and backup on the server).

**Buttons and displays:**

- "Start scan" starts the scan. During a scan it's grayed out.
- "Stop" (red, only clickable during a scan; tooltip: "Stop the scan – what it found so far stays in the list") stops the scan. The current step is still finished; next to it it says "stopping…", in the log "Stop requested – the current step will finish first." What was found up to then stays in the list.
- To the left a progress bar, below it "Product 5 of 60: <title>", and on the right a status line, e.g. "reading page 2…", "searching Amazon…", "reading sales count (item page)…", "turning to page 3…". At the end it says "Done." or "Stopped." and the result.
- Below it a **log** with times that shows step by step what the scanner is doing.
- Red error messages appear below the log.

### 12.4 Step by step: scanning a competitor

1. In Settings ("Prices & Listing" tab, "Prices" card), check your markups – otherwise the price check calculates wrongly.
2. Open the Competitor scanner.
3. On ebay.com, copy the address of the page that shows the seller's items and paste it under "Link to the seller’s product page".
4. Set "Min. sales", "Pause (sec.)", "Max. pages" and the price check.
5. Click "Start scan". **Two tabs open in the foreground**: immediately the seller page and, as soon as the first product is looked up, a second tab for item pages and Amazon searches. That way you can watch.
6. Leave the two tabs alone until the scan is finished. (If you navigate away in the seller tab, the scanner jumps back: "Seller tab had moved – back to page …".)
7. At the end both tabs close. The log says, e.g., "Done – 12 new matches from 180 products." If several listings pointed to a product already found, it adds e.g. "(4 listings pointed to a product already found)". If you stopped: "Stopped. 12 new matches from 180 products."
8. Check the matches in the "Found products" card and remove wrong ones with "Discard".
9. In the Browser Lister, set "Products from" to "Competitor scanner" and list.

The scanner starts **from the pasted page every time**; it doesn't remember a position (eBay shuffles the order, a remembered position would be unreliable). Products already found are recognized and not saved twice.

### 12.5 Important log lines

| Log line | Meaning |
|---|---|
| "Scan started." / "Opening seller page: …" | Start |
| "Page 1: 60 products found." | That's how many products are on the page. |
| "[5/60] <title>" | This product is being processed right now. |
| "── Page 2 ──" | The scanner turned to the seller's next page. |
| "Seller tab had moved – back to page …." | The seller tab was no longer on the right page (e.g. because you clicked in it); the scanner set it back. |
| "No items visible yet – waiting and reading again…" | eBay is loading slowly; the scanner tries again. |
| "Filter “≥ … sales”: … with a visibly lower number discarded, … remaining." | Effect of "Min. sales". |
| "Sales count not shown in the shop → opening item page…" / "… sold." / "no number found → skipped (below …)." | The sales count is read on the item page. |
| "… pause 4–6 s …" | the pause you set (slightly varied) |
| "Searching Amazon by title…" / "… Amazon result images – comparing…" | Search and image comparison |
| "… identical images – took the cheapest: … instead of …." | Several sellers, the cheapest was chosen. |
| "[Data] best=… second=…" | Best and second-best image distance (to judge how clear the match is). |
| "✓ Match: <ASIN> (<price>) – image distance …." (green) | Match saved. |
| "no identical image (best distance …, closest: <ASIN>)." + line "Diagnostics Distance … – eBay image vs. Amazon image (<ASIN>)" | No match. With the two links you can look at the compared images yourself. |
| "eBay image couldn’t be loaded → skipped." | Image not reachable. |
| "Price unknown (eBay or Amazon) → skipped." | A price is missing for the price check. |
| "No markup setting found – price filter skipped." | No price settings saved. |
| "Undercut too small: my price … vs. theirs … → skipped." | Price check not passed. |
| "<ASIN> is already in your finds (different listing, same product)." | Duplicate match. |
| "Already in your finds – not saved twice." | The product was already in the list; it wasn't saved a second time. |
| "Product already reserved by another user → skipped." | Another customer has the product (section 13). |
| "⚠ added without a reservation – product reservation didn’t confirm." (yellow) | Saved, but not reserved for you (section 13). |
| "Product reservation isn’t responding – the match is added anyway." | The server didn't answer in time; the match is saved, but not reserved for you (section 13). |
| "NOT saved: …" (red) | Saving failed. |
| "Page limit reached (…)." | "Max. pages" reached. |
| "No next page: next button grayed out (last page)." / "No next page: no next button on the page." | Last page reached or eBay's button not found. |
| "Stop requested – the current step will finish first." | You clicked "Stop". |
| "Done – … new matches from … products." / "Stopped. … new matches from … products." | End. |
| "ERROR: …" (red) | The scan was aborted; the reason follows. |
| "amazon.com shows prices in euros instead of dollars (“…”) – scan stopped. …" | See section 17.3. |

Error messages below the log:

| Message | What to do |
|---|---|
| "Please paste the link to the seller’s product page." | The field is empty. |
| "Please paste an eBay link – the page that shows the seller’s products." | The address isn't an eBay address. |
| "The link points to ebay.de, but this account is set to ebay.com (USA) – scan not started. Please paste the link to the seller page on ebay.com." | The link is from another eBay site. Paste the seller page on ebay.com. |
| "Error: No products found. Does the pasted page really show the seller’s items?" | No items were left on the first page. Usually no items were recognized: open the page in the browser and check; if needed, use another view (all of the seller's items). But the message **also** comes when "Min. sales" sorted out all items on page 1 (then the log shows before it "Filter “≥ … sales”: … discarded, 0 remaining.") – then lower "Min. sales". |
| "Error: …" with another text | Often a working tab was closed. Restart the scan and leave the tabs open. |

### 12.6 The Found products card

At the top of the card:

- "<number> products waiting to be listed"
- on the right the buttons "Export (CSV)", "Import (CSV)" and "Discard all" (red)
- at the bottom the note: "Export removes the products from the list and releases their reservations – it’s not a backup."

**Export (CSV)** – for passing on to another computer:

1. A click asks: "Export <number> products? They’ll be removed from this list and their product reservations released – the CSV file will then be the only copy. Import it on the other computer so the products are reserved for you again there."
2. With "OK", `konkurrenz-funde-<date>.csv` is downloaded (the file name and the column headings are German: "ASIN", "Titel" (title), "eBay-Preis" (eBay price), "Amazon-Preis" (Amazon price), "eBay-ID", "URL", separated by semicolons).
3. Afterwards the list is empty: "<number> products exported, removed from the list and reservations released."
4. Import it on the other computer right away so the products are reserved for you again – in the meantime another customer could grab them.

If the list is empty: "Nothing to export."

**Import (CSV):**

1. A click opens the file selection (.csv or .txt).
2. The file needs semicolons as separators. If it has a header row with "ASIN", the columns are found via the header row ("ASIN", "Titel", "eBay-Preis", "Amazon-Preis", "eBay-ID", "URL"). Without a header row, exactly this order applies.
3. First it briefly says "reading file…", then Cash Lister checks the reservations in blocks: "checking reservations… 20 of 85".
4. Result, e.g.: "80 of 85 added, 3 already reserved by others, 2 were already in the list." If products weren't confirmed as reserved, it says before that in orange: "⚠️ … products were added WITHOUT a reservation – product reservation didn’t confirm. They’re still available to other users."
5. Messages when there are problems: "File is empty.", "No valid ASINs found in the file.", "Error: …". Rows that belong to amazon.de aren't added (section 17.3).

Tip: The "Titel" column is used as the eBay title when listing (longer titles are shortened to 80 characters). If it's empty, the Browser Lister creates the title as usual. If the "URL" column is missing, the link `https://www.amazon.com/dp/<ASIN>` is created. Imported finds have no images and no image distance – in the table these fields stay empty or show "–".

**Discard all:** asks "Discard all collected finds? Their product reservations will be released." and then reports "discarded, reservations released." This can't be undone.

**The table** shows all saved finds, **newest at the top** – also after reloading the page and across several scans. It appears as soon as there are finds or a scan was started. During a scan, above it it says e.g. "12 new matches in this run · 3 already in the list · 40 without an identical image · 5 below minimum sales".

Columns (the headings are shown in capital letters):

| Column | Content |
|---|---|
| (image) | image of the eBay listing |
| "eBay product" | competitor's title (click opens the eBay listing), below it "<number> sold" if available |
| "Seller price" | competitor's price |
| (image) | image of the Amazon match |
| "Amazon source" | ASIN (click opens Amazon), below it the beginning of the Amazon title |
| "Amazon price" | Amazon price, followed by a green amount with "+" = seller price minus Amazon price. That's the **price gap at the competitor**, not your profit (fees, taxes and your markups aren't included). If Amazon is more expensive than the competitor (practically only without the price check), the amount after the "+" is negative. If one of the two prices is missing, there's no green amount. |
| "Image distance" | "identical" for 0, otherwise the number; "–" for finds from a CSV file |
| (button) "Discard" | removes this find immediately (without confirmation) and releases its reservation |

If the list of finds isn't readable, it says "Can’t read your finds: …" and the count shows "?" – reload the page.

### 12.7 FAQ (Competitor scanner)

**Does the scanner work with ebay.de or amazon.co.uk?**
No. With your US account it only scans sellers on ebay.com and searches on amazon.com (prices in dollars). Links to other eBay sites don't start a scan.

**Can I set how similar the images must be?**
No, not anymore. The image distance is fixed (matches up to 15). You remove wrong matches with "Discard".

**Are the finds filtered by my Amazon filters (stars, delivery time, stock …)?**
No, not while scanning. Price limits, delivery time, shipping etc. are only checked by the Browser Lister when listing.

**Is there a sheet sync for the scanner?**
No. But the Browser Lister recognizes when listing if you've already listed an ASIN in this Chrome profile ("Product is already listed (duplicate)").

**Is the competitor's title used when listing?**
Yes, if the run takes its products from "Competitor scanner". Make sure yourself that the title doesn't contain protected brand names or unsuitable information.

**Can I let the scanner run in the background?**
Yes, but the two working tabs open in the foreground and have to stay open. A scan over several pages can take a long time.

**Are the finds kept when I close the page?**
Yes. They're saved and appear again the next time you open it. But they're only saved in this Chrome profile – not on the server, not on your other devices and not in "Export settings". To move them, use "Export (CSV)".

**Do the finds end up in the Product database?**
No. Finds and Product database are two separate stocks. In the Browser Lister you choose which one a run takes from.

**What's the difference between "Discard" and listing?**
"Discard" removes the find and releases the reservation. When listing, the Browser Lister takes the find out of the list; if the listing works, the reservation stays and is confirmed. If it fails, the find is still gone from the list, and the reservation is released.

### 12.8 Problems and solutions (Competitor scanner)

| Problem | Solution |
|---|---|
| The scan stops after the first page. | Check "Max. pages". If the log says "No next page: …", eBay has no further page or the next button wasn't found. |
| Almost only "no identical image". | eBay sellers often use their own photos – then there's no matching Amazon image. The image distance is fixed; with the "Diagnostics" links in the log you can compare the images. Try another seller. |
| Wrong matches (another product). | Remove wrong finds with "Discard". A look at the "Image distance" column helps: the smaller the number, the surer the match. |
| Almost everything "Undercut too small". | Lower "at least … %" / "and at least … $", turn off the price check or check your markups in Settings ("Prices & Listing" tab). |
| "Min. sales" doesn't seem to work. | The value has to be greater than 0. Products without a visible number are read on the item page; without a number they're skipped. |
| The log keeps saying "0 Amazon result images – comparing…". | The scanner doesn't recognize captchas by itself: if Amazon shows a captcha in the second working tab, it simply finds no matches and continues. Look at the working tab and solve the captcha there; the following products then run normally again. The affected products count as "without an identical image" – start the scan again later, what's already found isn't saved twice. Increase "Pause (sec.)" so it happens less often. |
| Captcha on the eBay seller page. | Then the scanner finds no items on page 1 ("No products found …"). Open the page in the browser, solve the captcha, restart the scan. |
| "Stop" doesn't react immediately. | The current step is still finished; that can take a moment. |
| Many "added without a reservation". | See section 13 (check sign-in and connection). Then discard the affected finds and repeat the scan. |
| My finds aren't on the other computer. | That's correct – the finds are only kept in this Chrome profile. Move them with "Export (CSV)" and "Import (CSV)". |
| The scan stops with "amazon.com shows prices in euros instead of dollars …". | Set the currency and delivery address on amazon.com (section 17.3), then start again. |

---

## 13. Product reservation: so two customers don't list the same product

### 13.1 What is it?

All Cash Lister customers tell the server which Amazon products they're working on. Once a product is reserved, other customers no longer get it. That way there are no duplicate listings of the same product from several customers.

For your **own** account, a product you've already reserved is never "taken" – not even on another device with the same account.

Product reservation works **via your sign-in**.

- **Product database:** It's built directly on product reservation. Every product in your Product database is reserved for your account. Without sign-in or without the server, **nothing** gets in – so there are no products "without a reservation" there anymore.
- **Competitor scanner:** It reserves each find separately. If the server doesn't answer (or you're not signed in), it still keeps the find – but **without** a reservation, with a warning in the log or during the CSV import. Settings says about this: "Attention: without sign-in, product reservation is completely off." and "There's no error message – nothing gets reserved anymore."

### 13.2 When is something reserved, when released?

| Event | What happens to the reservation |
|---|---|
| Product gets into the Product database (Amazon button, "Whole store", by hand, transfer of the old list) | reserved for you (without the server: the product doesn't get in at all) |
| Competitor scanner finds a product / import of a scanner CSV | reserved for you (without the server: find without a reservation, with a warning) |
| Browser Lister lists the product successfully | reservation is confirmed (your listing is online) |
| Browser Lister fails when listing | released |
| "✕" in the Product database / "Delete all" (only free products) | released |
| "Discard" / "Discard all" / "Export (CSV)" in the scanner | released |
| "Export as TXT" in the Product database | stays in place |

When listing **scanner finds**, the Browser Lister checks the reservation again. If another customer has the product by now, it's skipped: "Product already reserved by another user" in the status report. If the find wasn't reserved for you yet and the product is still free, it's reserved for you during this check. Products from the **Product database** have been reserved since the import; this second check doesn't happen there.

**Not confirmed:** how long a reservation lasts if you leave a product lying around for a long time and never list it, and when the server releases reservations of accounts that are no longer working. Support decides that – ask if needed.

### 13.3 What you see of it

| Where | What you see when another customer has the product | When it couldn't be reserved |
|---|---|---|
| Amazon search page (blue button) | "… reserved by other customers" in the message | "❌ Please sign in to Cash Lister first – nothing imported." or "❌ Nothing imported – server unreachable …" – nothing is saved |
| "Whole store" | "… reserved by other customers." | as above |
| Product database, "Add links" | "…, … taken (another customer already has it)" | "Nothing imported – …" – nothing is saved |
| Competitor scanner (scan) | log: "Product already reserved by another user → skipped." | log: "⚠ added without a reservation …" or "Product reservation isn’t responding – the match is added anyway." |
| Competitor scanner (CSV import) | "…, … already reserved by others" | orange "⚠️ … added WITHOUT a reservation …" |
| Browser Lister (scanner finds only) | status report: "Product already reserved by another user" | – |

Products another customer has don't even get into your stocks. You also don't see **which** customer has them.

### 13.4 How to check whether product reservation is active for you

**Quick:** The bottom of the sidebar (on every Cash Lister page) shows the state:

| Display at the bottom of the sidebar | Meaning |
|---|---|
| "Server connected" / "signed in as …" / "Product reservation on" | all good |
| "Not signed in" / "Product reservation off" | sign in on the Dashboard |
| "Server unreachable" / "Listers on hold" | the server isn't answering right now; importing into the Product database doesn't work, the Browser Lister waits |
| "Account disabled" / "Product reservation off" | contact support |
| "Subscription suspended" / "Details on the Dashboard" / "Product reservation off" | see the "Your subscription" card on the Dashboard and `references/account-and-installation.md` |

**More detailed:**

1. Open Settings (sidebar → "Settings").
2. Choose the "eBay & Business Policies" tab, card "Server & Product reservation" (note next to it: "prevents duplicate listings").
3. Read the status line:
   - "● Product reservation: ON (via your sign-in)" – all good.
   - "● Product reservation: OFF – not signed in. NOTHING is being reserved!" – sign in on the Dashboard.
   - "● Product reservation: OFF – no server address set." – **despite the wording, in practice this usually means: you're not signed in.** Sign in on the Dashboard, then reload the Settings page (F5). If the text is still there despite sign-in, contact support. Don't enter an address yourself.
4. Click "Check connection". During the check it says "checking…", afterwards one of these:
   - "OK – signed in as “<name>”, <number> products reserved." – all good; the number shows how many products are reserved for you.
   - "Not signed in – please sign in on the Dashboard." – sign in on the Dashboard.
   - "No server address set." – in practice this also usually means: not signed in. Sign in on the Dashboard, reload the page, check again. If it stays despite sign-in, contact support.
   - "Sign-in rejected (401) – please sign in again on the Dashboard." – sign out on the Dashboard and sign in again.
   - "Account is disabled (403)." – contact support (with a suspended subscription see the Dashboard).
   - "No response: …" or "Server responds with HTTP …." – check your internet connection; if it stays that way, contact support.
   - another message not listed here – contact support.

   You don't need to pay attention to a second line with technical details; tell support about it if they ask.

Please **don't change** the "Server address" field (in this card and on the Dashboard under "Server address (only change when told to)") – only if support explicitly tells you to.

### 13.5 FAQ (product reservation)

**Why are so many products "taken"?**
Other customers collected them before you. That's the purpose of the reservation: there shouldn't be several customers with the same product.

**Can I still get a taken product?**
No, not via Cash Lister. Only when the other customer releases it (e.g. because they delete it or listing fails) is it free again.

**I delete products from the database – are they then free for others?**
Yes. Deleting ("✕", "Delete all") releases the reservation.

**Can I collect without sign-in and reserve later?**
No, not in the Product database: without sign-in nothing is saved there at all. Sign in first, then collect.

**Does my reservation also apply on my second computer?**
Yes. The reservation is tied to your account, not to the computer – and the Product database is the same on both computers.

### 13.6 Problems and solutions (product reservation)

| Problem | Solution |
|---|---|
| Suddenly **every** product is "taken". | That's unusual. Check the state in Settings and click "Check connection"; tell support the result. |
| Competitor scanner: many "added without a reservation". | Check your sign-in (13.4). If it says "OK – signed in …" and the warning still comes: contact support. Discard the affected finds and scan again. |
| Importing into the Product database doesn't work at all ("Nothing imported …"). | Check sign-in and connection (13.4). Once the server is running again, import again. |

---

## 14. eBay item pages: the purple magnifier

### 14.1 What is it?

On eBay listing pages (address with `/itm/`), a **small purple magnifier appears in front of the title** if the listing was **listed with Cash Lister**. When you hover over it, it says "Open Amazon product". A click opens the matching Amazon product in a new tab.

That way you quickly get from your eBay listing back to the Amazon source – e.g. to check price or availability.

### 14.2 When does the magnifier appear?

- Only for listings whose "Custom label (SKU)" contains the identifier entered by Cash Lister (it ends in "==").
- eBay normally shows this detail **only to you as the seller** when you're signed in to eBay – e.g. in the item specifics or in an info box for the seller. That's why no magnifier appears on other sellers' listings.
- The magnifier is inserted as soon as eBay has finished loading the page (Cash Lister waits up to 10 seconds).

The magnifier opens the product on amazon.com, because your account is set to the USA (section 7).

### 14.3 FAQ and problems (magnifier)

| Question / problem | Answer / solution |
|---|---|
| The magnifier is missing on my listing. | Are you signed in to eBay as the seller of this listing? Was the listing listed with Cash Lister (custom label ends in "==")? Reload the page. **Not confirmed:** whether eBay shows the custom label on every page variant – if it's missing on the page, Cash Lister can't show a magnifier. |
| The magnifier opens the wrong Amazon site. | Check at the bottom of the sidebar that it says "Marketplace: amazon.com → ebay.com" (section 7). If not, sign out and in again on the Dashboard; if it stays wrong, contact support. |
| There's no magnifier on other sellers' listings. | That's correct – the magnifier only exists for your own listings listed with Cash Lister. |

---

## 15. What this area can't do

So you don't have wrong expectations – the following things **don't** exist:

- No listing directly from the Amazon product page and no "add to database" button on the product page.
- No search, no filter and no sorting by column heading in the Product database; no way to set titles or prices there; no moving single products to the top.
- No Amazon site per product in the Product database – the site always comes from your account's country (amazon.com).
- No separate lists per device or per shop: one Product database per account.
- No import into the Product database without sign-in or without a reachable server.
- No automatic sync of the **scanner finds** between several computers (they're only kept in the Chrome profile).
- No display of which other customer has reserved a product.
- No "only sold by Amazon" in the seller storefront and none with "Whole store".
- Stars, reviews and stock filters only when collecting on Amazon search pages.
- Competitor scanner only for ebay.com/amazon.com with your US account; no adjustable image distance.
- No "Whole store" on a normal Amazon search, and at most 30 pages per click in the storefront.
- No helpers on other shop pages: Cash Lister only shows something on Amazon (search pages, product pages) and on eBay item pages.
- No VeRO check. If you want to avoid certain brands, add them to the blacklist (Settings → "Product filters" → "My list") – then the product page warns you and the Browser Lister skips such products.

If a customer asks about a function that isn't described here: say openly that it isn't documented in this area and refer them to support.

---

## 16. What changed in version 46.0

What a customer of the previous version finds different in this area now (most US customers started with a newer version – then this section is only background):

**Opening and using**

- The small window when clicking the Cash Lister icon is gone – the Dashboard opens. You open "Product database" and "Competitor scanner" via the **sidebar** (or on the Dashboard via "Collect products", or in the Browser Lister via "Manage"). Each page opens in its own tab; if it's already open, the click jumps there.
- The "Bulk Lister" is now called **Browser Lister**, the "CSV Tracker" is now called **Tracker**. The Tracker field for the number of tabs is now called "Parallel tabs" (it still decides the tabs for "only sold by Amazon").
- All customers now see the **CSV Lister** (sidebar → "Work"). It also takes its products from the Product database; the products it currently has show "CSV Lister" in the "In progress" column there.

**Product database**

- It now lives **on the server, per account** – all your devices see the same list. At the first start your old list is uploaded automatically.
- New column **"In progress"**, at the top the numbers "… products · … free · … in progress".
- Without sign-in or server: red box instead of the list; importing fails with a message (the links stay in the field). There's no longer an orange warning about products added without a reservation here.
- The result message when adding was reworded: "already in", "already listed", "taken (another customer already has it)". "Already listed" now also recognizes what you've listed with your account.
- "✕" asks for confirmation if the product is "In progress"; "Delete all" leaves products "In progress" in place and applies to all devices.
- The "Source" column now shows "Links", "Amazon search", "Storefront".
- The Amazon site comes from your account's country for **all** products (no longer from the pasted link).
- "Sort order" now only applies to the device in question.
- "Export settings" no longer includes the Product database; an old file with a Product database **adds** to the list on the server when imported instead of replacing it.

**Amazon pages**

- The button on search pages reports "… reserved by other customers" and "already listed", plus new error messages when you're not signed in or the server is missing. The tooltip refers to the new filter names.
- The Amazon filters are now in Settings on the **"Product filters"** tab, "Amazon filters" card ("Max. extended delivery time", "Min. stars", "Min. reviews", "Min. stock quantity", "Min price", "Max price", "Sold by Amazon only"). The fields "Min Price (AutoList):"/"Max Price (AutoList):" in the old window no longer exist.
- The tab-title warnings are now German (e.g. "WARNUNG! NICHT AUF LAGER - ZUM LISTEN BESTÄTIGEN -" instead of "WARNING! NOT IN STOCK - CONFIRM TO LIST-") – they stay German even with the English interface (section 8.2).
- The eBay search button at the product title shows "Search this item on eBay" when you hover over it.
- The blacklist is called "My list" in Settings ("Product filters" tab, "Blacklist" card).

**Competitor scanner**

- The "max. image distance" field is gone – the image distance is fixed.
- The buttons are called "Start scan" and "Stop"; the cards are called "Scan seller" and "Found products"; the price column is called "Seller price", the button per row "Discard". At the end of a stopped scan it says "Stopped.".

---

## 17. US marketplace at a glance (amazon.com → ebay.com)

Applies to your account: the bottom of the sidebar says "Marketplace: amazon.com → ebay.com" (overview in `references/account-and-installation.md`, section 21). The Amazon site is then always **amazon.com**, the eBay site **ebay.com**.

### 17.1 Product database

- Products are shown as amazon.com links, exported with "Export as TXT" and opened by the Browser Lister and the CSV Lister on amazon.com. The example in the paste field shows an amazon.com link.
- **Links from amazon.de aren't accepted.** If you paste some, the message starts with "⚠️" instead of "✅" and names them, e.g.: "…, 3 links belong to amazon.de – not added (your account is set to amazon.com)". The other links are added normally.
- Plain ASINs (without a link) are accepted and count as amazon.com products. If the ASIN doesn't exist on amazon.com, listing fails later with "Product page doesn’t exist".

### 17.2 The "→ database" button on Amazon search pages (Grabber)

- On **amazon.com** the button works as described in section 3. "Min price" and "Max price" are dollar amounts there.
- On **amazon.de** the button is locked. It shows "⛔ Your account is set to amazon.com – this page is amazon.de." (tooltip: "Nothing from this page is imported into the database."). "Whole store" doesn't import anything there either; the message then ends with "Nothing is imported from this page."
- If links of the other Amazon site are rejected during the import, the message also says "· … from amazon.de not imported (your account: amazon.com)".

### 17.3 Competitor scanner

- It only scans sellers on **ebay.com** (example in the field: `https://www.ebay.com/str/sellername`), opens item pages on ebay.com and searches on **amazon.com**. It reads prices in dollars (e.g. "$24.99"), sales counts with "sold". "and at least … $" is a dollar amount.
- **Link to another eBay site** (e.g. ebay.de): the scan doesn't start. Red message: "The link points to ebay.de, but this account is set to ebay.com (USA) – scan not started. Please paste the link to the seller page on ebay.com."
- **amazon.com shows euros or another foreign currency:** The scan stops with "amazon.com shows prices in euros instead of dollars (“…”) – scan stopped. On Amazon, set the currency to USD under “Language & Currency” and a US ZIP code under “Deliver to”, then start again." What was found up to then stays in the list.
- Finds are saved per country. With your US account, the Browser Lister only takes the finds for the USA.
- **"Import (CSV)"** doesn't add rows of another country. Then it says e.g. "Nothing added: 5 belong to amazon.de, but this account is set to amazon.com." or, if part of it fits, "… of … added, … belong to amazon.de – not added".
- **Not confirmed:** whether the scanner reads prices and sales counts on ebay.com correctly in every case (e.g. details like "1K+ sold"). If the price or the sales count is missing for many products, ask support.

### 17.4 Amazon product pages

- The eBay search button at the title of an amazon.com product page searches on ebay.com.
- If a lister checks an amazon.com page without a US delivery address or with euro prices, the tab title of that page starts with "WARNUNG! KEINE US-LIEFERADRESSE BEI AMAZON - " (no US delivery address on Amazon) or "WARNUNG! AMAZON ZEIGT EURO STATT DOLLAR - " (Amazon shows euros instead of dollars), and the run stops (see `references/listing-on-ebay.md`, section 29). Fix: in your Chrome work profile, set a US ZIP code on amazon.com at the top left under "Deliver to" and the currency USD under "Language & Currency".
