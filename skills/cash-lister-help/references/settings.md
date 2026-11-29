# Settings (the extension's Settings page)

This part explains the Cash Lister Settings page: every tab, every card, every switch and every field. It also covers how to back up your settings, take them to another computer and restore them.

> Note for the assistant: Everything here describes the Settings page as US customers see it (English interface, account country USA: amazon.com → ebay.com). Labels and messages are quoted exactly as they appear on screen. A few texts that Cash Lister writes into Amazon or eBay tab titles are still in German even in the English interface; they are quoted as they appear, with a translation. Passages marked **Not confirmed:** are open points. Tell the customer honestly ("I don't know that for sure") and refer them to support instead of guessing. Only describe what is written here.

## Contents

1. [Overview: what's where](#1-overview-whats-where)
2. [How to open the Settings page](#2-how-to-open-the-settings-page)
3. [Saving: how it really works](#3-saving-how-it-really-works)
4. [Page layout: the seven tabs](#4-page-layout-the-seven-tabs)
5. [Prices & Listing tab: Prices card and the price calculation](#5-prices--listing-tab-prices-card-and-the-price-calculation)
6. [Prices & Listing tab: Listing and Item specifics cards](#6-prices--listing-tab-listing-and-item-specifics-cards)
7. [Product filters tab: "When listing" card](#7-product-filters-tab-when-listing-card)
8. [Product filters tab: "Amazon filters" card](#8-product-filters-tab-amazon-filters-card)
9. [Product filters tab: Blacklist card and the built-in word filter](#9-product-filters-tab-blacklist-card-and-the-built-in-word-filter)
10. [eBay & Business Policies tab: Business policies card](#10-ebay--business-policies-tab-business-policies-card)
11. [eBay & Business Policies tab: When posting card (and New: Other)](#11-ebay--business-policies-tab-when-posting-card-and-new-other)
12. [eBay & Business Policies tab: Server & Product reservation card](#12-ebay--business-policies-tab-server--product-reservation-card)
13. [eBay & Business Policies tab: Server mode card](#13-ebay--business-policies-tab-server-mode-card)
14. [Description template tab](#14-description-template-tab)
15. [AI & Troubleshooting tab: AI provider, keys and model](#15-ai--troubleshooting-tab-ai-provider-keys-and-model)
16. [Backup tab: file and server](#16-backup-tab-file-and-server)
17. [Shipping, payment, returns, item location](#17-shipping-payment-returns-item-location)
18. [Built-in AI instructions and word lists](#18-built-in-ai-instructions-and-word-lists)
19. [Interactions at a glance](#19-interactions-at-a-glance)
20. [Defaults at a glance](#20-defaults-at-a-glance)
21. [Messages and what they mean](#21-messages-and-what-they-mean)
22. [Frequently asked questions (general)](#22-frequently-asked-questions-general)
23. [Problems and solutions (general)](#23-problems-and-solutions-general)
24. [Small glossary](#24-small-glossary)
25. [What isn't confirmed here](#25-what-isnt-confirmed-here)
26. [New in version 46.0](#26-new-in-version-460)

---

## 1. Overview: what's where

There is **no small pop-up window**. Clicking the Cash Lister icon at the top right of Chrome opens the **Dashboard**. All settings are on the **Settings page**.

| Where | What you set there |
|---|---|
| **Settings page** (tab title "Cash Lister – Settings", heading "Settings") | Prices and markups, price ending, country ("Country", set by your account), automatic submit, ad rate, item specifics by AI, product filters (FBA, Chinese sellers, unbranded, image check), Amazon filters (delivery time, stars, reviews, stock, price limits), blacklist, business policies for the CSV Lister, insertion fees, images, product reservation, server mode, description template, AI provider, AI keys and model, export/import and server backup, dark mode and language |
| **Dashboard** (click on the Cash Lister icon) | Sign-in ("Username", "Password", "Sign in"), "Load setup file", the expandable field "Server address (only change when told to)", the subscription card "Your subscription". These are not part of the Settings page; see `references/dashboard.md` and `references/account-and-installation.md`. |
| **Browser Lister** | "Products from", "How many listings", "Parallel tabs", "Close error tabs", "Timer on" with its hours field. See `references/listing-on-ebay.md`. |
| **Tracker**, **Sales overview**, **Competitor scanner**, **CSV Lister** | each has its own settings on its own page |
| **Amazon search page** | the switch "only sold by Amazon" above the Product Grabber button. It is the **same** value as "Sold by Amazon only" on the Settings page (section 8.7). |

Good to know:

- All settings apply **per Chrome profile**. If you have two Chrome profiles, each one has its own settings.
- Your settings are stored **in Chrome on your computer**. If you remove the extension from Chrome, Chrome deletes them too. That's why there is the export file and – when you're signed in – the automatic backup on the server (section 16).
- A normal update of the extension keeps your settings.
- The **Product database** is not part of the settings: it is stored on the server for your account. Several devices with the same account see the same list. Details are in `references/finding-products-and-database.md`.
- You can open and change the Settings page **without signing in**. Product reservation and the server backup only work when you're signed in (sign in on the Dashboard).
- Some settings exist only for German accounts (amazon.de → ebay.de): VAT, GPSR and "New: Other". On a US account they are hidden (section 6.1).

---

## 2. How to open the Settings page

**Way 1 – via the Dashboard (the normal way)**
1. Click the Cash Lister icon at the top right of Chrome (if you don't see it, pin it first via the puzzle icon). The Dashboard opens. If it's already open, Chrome jumps to that tab.
2. In the sidebar on the left, under the heading "System", click "Settings".

If the Settings page is already open, the click jumps to that tab instead of opening a second one.

**Way 2 – from any other page of the extension**
Browser Lister, Tracker, Product database, Sales overview, Competitor scanner and CSV Lister have the same sidebar on the left. Click "Settings" under "System".

**Way 3 – right-click on the icon**
1. **Right-click** the Cash Lister icon.
2. Choose "Options".

**Way 4 – via Chrome's extension manager**
1. Type `chrome://extensions` into the address bar and press Enter.
2. At "Cash Lister", click "Details".
3. Scroll down and click "Extension options".

**Way 5 – from the Browser Lister**
In the card "Tabs and filters", next to "Product filters", there is the button "Change". It opens the Settings page.

**Way 6 – from the CSV Lister**
Click "Settings" in the status line at the top.

**Way 7 – from a Dashboard notification**
If the Dashboard's notifications (bell icon, "Notifications") show the entry "Settings: two devices", clicking it opens the Settings page. If the "Backup" tab isn't shown right away, click it yourself (section 16.5).

Normally the page opens with the first tab, "Prices & Listing". It doesn't remember which tab you had open last.

---

## 3. Saving: how it really works

Below the heading it says: "Prices, listing, filters, eBay details, description template, server, backup and appearance · every change is saved as soon as you leave the field". In more detail:

- **Switches** are saved **immediately** when you flip them.
- **Drop-down lists** ("Country", "AI provider", "OpenAI model (for item specifics)", "Claude model (for titles and item specifics)", "Language") are saved immediately when you pick an entry.
- **Text and number fields** are saved **as soon as you leave the field** – that is, when you click somewhere else or press the Tab key.
- **Exception prices:** "% markup", "Fixed markup ($)" and all fields of the price rules are saved **while you type**.
- **The blacklist** is saved about half a second after your last keystroke.
- **The "Save" button** (bottom right, always floating over the page) only opens a small browser window saying "Settings saved", which you close with "OK". It doesn't save anything extra itself. But because clicking it makes you leave the field you were just typing in, that field gets saved. So pressing "Save" never hurts. The button isn't shown on the "Backup" tab.

**Typical mistake:** You type something into a text field and close the tab right away without clicking anywhere else first. Then your last entry can be lost.
**How to avoid it:** After typing, click once next to the field or press "Save", then close the tab.

**Resetting:** There is **no** "Reset" or "Restore defaults" button. If you want the default values back, enter them by hand. All defaults are listed in section 20.

**When do changes take effect?**
- The Product Grabber on Amazon pages picks up changed Amazon filters immediately, even if the Amazon page is already open.
- When listing, the settings are read again for every product.
- Prices and price ending take effect immediately, even in a **running Tracker**.
- The Settings page itself only reads the values when it opens. If you changed something elsewhere (for example imported a file or fetched the server backup), reload the Settings page (F5, or Cmd+R on a Mac).

---

## 4. Page layout: the seven tabs

On the left is the sidebar (Cash Lister logo, the modules, and at the bottom the connection status, the line "Marketplace: amazon.com → ebay.com" and the version number). On the right is the heading "Settings" with seven tabs below it. Clicking a tab shows its content.

| Tab | Cards in it (top left to bottom right) | Section |
|---|---|---|
| "Prices & Listing" | "Prices"; next to it "Listing" and "Item specifics (AI)" | 5, 6 |
| "Product filters" | "When listing", "Amazon filters", below them "Blacklist" | 7, 8, 9 |
| "eBay & Business Policies" | at the top "Business policies"; on the left "When posting"; on the right "Server & Product reservation" and "Server mode" | 10–13 |
| "Description template" | "Description template (HTML)" | 14 |
| "AI & Troubleshooting" | "AI", "Access for Claude (API keys)", "Troubleshooting" | 15 |
| "Backup" | "As a file", "On the server" | 16 |
| "Appearance" | "Appearance" (dark mode and language) | 4.1 |

Plus the "Save" button at the bottom right (section 3).

Many rows have a small gray explanation under the name (for example "Amazon must be the shipper"). The switches are always on the right of the row.

### 4.1 Tab "Appearance": dark mode and language

The card "Appearance" carries the note "applies to all Cash Lister pages".

**"Dark mode"** – small text: "dark surfaces instead of light · takes effect immediately, even in tabs already open". Default: off (light).

**"Language"** – small text: "Automatic = based on your account’s country · tabs already open switch after a reload". Choices:
- "Automatic (by country)" (**default**) – with a US account the interface is in English.
- "Deutsch" – German interface.
- "English" – English interface.

When you pick a language that changes the display, the Settings page reloads itself. Other Cash Lister tabs that are already open switch only after you reload them. A running Tracker or CSV Lister run isn't interrupted by this.

---

## 5. Prices & Listing tab: Prices card and the price calculation

The "Prices" card carries the note "applies when listing and in the Tracker". This is where you decide at what price your listings appear on eBay. The calculation always starts from the **Amazon price** (your purchase price). On a US account, all amounts are US dollars; nothing is converted.

### 5.1 "% markup"

**What it does:** Percentage markup on the Amazon price.
**Default on a new installation:** 120 (entered at installation). A setup file from support or the server backup can bring other values.
**Allowed:** 0 and up, in cent steps (for example 35 or 27.5). An empty field counts as 0, so no markup.
**Example:** Amazon price $20, markup 30 → 20 + 6 = $26 (before the fixed markup and the price ending).

**Important after a new installation – otherwise the Tracker reprices too cheaply:** The "Prices" card only saves your price setting completely once you type something into "% markup" or "Fixed markup ($)", or flip the switch "Variable prices (by price range)" (the price-ending switch doesn't count here). Until then, only **listing** uses the 120 % (without a fixed markup). The **Tracker** doesn't know any markup yet and reprices to the **Amazon price without markup** (only with the price ending). How to avoid it:
1. Open the Settings page, tab "Prices & Listing".
2. Type your markup into "% markup" – even if the right value is already there (for example delete the last digit and type it again).
3. Done: from now on, listing and the Tracker use the same values.

### 5.2 "Fixed markup ($)"

**What it does:** A fixed amount that is added **after** the percentage markup (for example for shipping or fees).
**Default:** 0.
**Example:** $20 Amazon price, 30 % and fixed markup 2 → 20 + 6 + 2 = $28.

### 5.3 "Price ending" with switch

To the right of the number field there is a switch ("Price ending on or off").

- **Switch on (default):** The price is rounded **up** to the next whole dollar, then reduced just enough to get the ending you want.
- **Switch off:** The price from markup and fixed amount stays as it is, to the cent. The number field is then grayed out.

**Field:** values from 0 to 0.99. **Default:** 0.99. If the field is empty, the page enters 0.99 again the next time it opens.

**Typical mistakes:**
- *Field cleared to turn off the ending.* That's what the switch is for. As long as the field is empty (and the switch is on), the extension can't calculate a sale price: the CSV Lister skips the products with "no sale price from the price tiers", the Browser Lister has no price to enter, and the Tracker doesn't calculate a valid price either. Fix: enter an ending again (for example 0.99) or turn the switch off. **Not confirmed:** which message the Browser Lister shows in this case.
- *Number above 0.99 entered* (for example 5). This isn't caught and pushes the price up: with 5, a price of $26.00 becomes $30.00. Only enter values from 0 to 0.99.

### 5.4 How the extension calculates your eBay price

1. Sale price = Amazon price + (Amazon price × "% markup" ÷ 100) + "Fixed markup ($)"
2. If the price ending is **on**: round up to the next whole dollar, then apply the ending. With ending 0, it only rounds up.
3. If the price ending is **off**: the price from step 1, rounded to the cent.

If "Variable prices" is on and a rule matches, step 1 uses that rule's values instead of the two fields above (section 5.5).

**Worked example:** Amazon price $18.40, "% markup" 30, "Fixed markup ($)" 2, price ending 0.99 (on):
- 18.40 + 5.52 + 2.00 = 25.92
- round up → 26.00 → ending 0.99 → **$25.99**

More examples with the same starting price:
- Price ending 0.49 → 26.00 → **$25.49** (so slightly *below* the calculated $25.92!)
- Price ending 0 → only round up → **$26.00**
- Price ending off → **$25.92**

Careful: If step 1 gives exactly a whole amount (for example 28.00), ending 0.99 turns it into $27.99.

**How far the final price can be off:** With ending 0.99 it is at most 1 cent below the calculated price and up to almost $1 above. The smaller the ending, the further below it can be: with 0.49 up to $0.51 below, with very small endings like 0.01 almost $1 below. With ending 0 it only rounds up, so the price is never below. Keep this in mind if your markup is tight.

**Where the calculation applies:** when listing with the Browser Lister and the CSV Lister, and when the Tracker reprices. On ebay.com everything is listed as "New", so there is **one** price table for everything.

### 5.5 "Variable prices (by price range)"

**What it does:** Different markups depending on the Amazon price.
**Default:** off.

When you turn the switch on, a list of rules and the button "Rule" (with a plus sign) appear below it. Every click on "Rule" adds an empty rule row. A rule row looks like this:

"from $" [field] "to $" [field] "→" [field] "% + $" [field] [× button, "Remove rule"]

- **"from $" / "to $":** price range of the **Amazon price**. Both limits are included ("from 10 to 20" applies to $10.00 and to $20.00).
- **The field after "→":** percentage markup for this range.
- **The field after "% + $":** fixed markup for this range.
- **×:** removes the rule immediately.

(German accounts also see a "New: Other" checkbox in each rule. It is hidden on US accounts.)

**Rules you need to know:**
- The **first** matching rule in the list (from the top) wins.
- If **no** rule matches, "% markup" and "Fixed markup ($)" at the top of the card apply.
- **Empty fields count as 0.** A freshly added, empty rule therefore only matches an Amazon price of $0 – practically never. Always fill in "from" **and** "to".
- If the "Variable prices" switch is off, the rules aren't used but stay saved.

**Example:**

| from $ | to $ | % | + $ |
|---|---|---|---|
| 0 | 19.99 | 50 | 1 |
| 20 | 99.99 | 30 | 0 |

- Amazon price $12 → first rule: 12 + 6 + 1 = 19 → with ending 0.99 → **$18.99**.
- Amazon price $25 → second rule: 25 + 7.50 = 32.50 → **$32.99**.
- Amazon price $150 → no rule matches → the values at the top of the card.

**Typical mistake – gaps:** "to 19.99" and "from 20" leaves a gap for prices like $19.995. Amazon prices only have two decimals, so that's harmless. A gap like "to 19" and "from 20", on the other hand, hits real prices (for example $19.50) – those fall back to the values at the top.

### 5.6 "New: Other" switches (German accounts only)

"New: Other" is an eBay condition for new items whose packaging has, for example, been opened.

**On US accounts (amazon.com → ebay.com)** the switches "List as “New: Other” (default)" and "List ONLY as “New: Other”" and the checkbox in the price rules are hidden. On ebay.com, Cash Lister always lists in the condition "New" (section 6.1). Anything set there earlier stays saved but has no effect on ebay.com.

#### Frequently asked questions
- **"Why is my price below the calculated one?"** – Because of the price ending (section 5.4). With ending 0.99 it's at most 1 cent.
- **"Does the markup also apply to listings that are already online?"** – The Tracker reprices with the same values. What happens right away is explained in `references/tracker.md`.
- **"Can I set different prices for a different condition?"** – Not on ebay.com: everything is listed as "New" with one price table. Use "Variable prices (by price range)" if you want different markups for cheap and expensive products.

#### Problems and solutions
- *A rule doesn't apply* → Are "from" and "to" filled in? Is the Amazon price really inside the range? Is there another rule higher up that already matches?

---

## 6. Prices & Listing tab: Listing and Item specifics cards

### 6.1 "Listing" card: "Country"

The field is called "Country" (small text: "The Amazon and eBay sites you work on"). The choices are "Germany (amazon.de → ebay.de)" and "USA (amazon.com → ebay.com)".
- **Signed in:** Your account sets the country. The selection is grayed out, and below it says "Set by your account". Only support can change it.
- **Not signed in:** You can pick the country yourself. After you sign in, your account's country applies again.
- You can also see your country at the bottom of the sidebar: "Marketplace: amazon.com → ebay.com".

**What depends on it (USA):**
- the eBay site you list on: **ebay.com**,
- the Amazon site on which the products from your Product database are opened: **amazon.com**. The database only stores the ASIN; the link is built from the country. This applies to the Browser Lister, the CSV Lister and the links in the Product database,
- the Amazon site on which the "Chinese sellers only" check opens the seller page: amazon.com,
- the **language of the AI title and AI item specifics**: English,
- the **product identifier**: UPC, filled with "Does not apply" (section 18),
- the **currency** on the Settings page: dollars.

**For US accounts the Settings page shows less and works in dollars:**
- **Hidden** are: "Show VAT in the listing" and "VAT rate" (tab "eBay & Business Policies", card "When posting"), "Copy GPSR details" (tab "Product filters", card "When listing"), "List as “New: Other” (default)" and "List ONLY as “New: Other”" (card "Prices"), the "New: Other" checkbox in every price rule, and the whole card "New: Other" with the "Condition description". On ebay.com, Cash Lister always lists in the condition "New", without VAT information and without GPSR details.
- Anything set there earlier stays saved and applies again only if your account is set to Germany.
- **"$" instead of "€":** "Fixed markup ($)", in the price rules "from $ … to $ … → … % + $ …", and "in $" under "Min price" and "Max price". All amounts are dollars; nothing is converted.
- Your work profile in Chrome also needs a US delivery address (ZIP code) and dollar prices on amazon.com. What else is different for US accounts is in `references/account-and-installation.md`, section 21.

**Good to know:** "Min price"/"Max price" only compare the number with the Amazon price – on amazon.com, that's dollars.

### 6.2 "Listing" card: "Submit listing automatically"

**What it does:** When the eBay form is completely filled in, the extension clicks eBay's button to list the item itself.
- **On (default):** The listing goes online automatically.
- **Off:** The filled-in form stays open; you check it and click yourself.

Applies to the Browser Lister. The CSV Lister doesn't read this switch (it lists via a file upload to eBay).

**Interaction:** If eBay shows an insertion fee above 0, it is only submitted if "Post even with an insertion fee" is on (section 11.1). Otherwise the product isn't listed.

**Tip:** To test a new description template or new prices, turn it off briefly, list one product and check the form.

### 6.3 "Listing" card: "Ad rate (%)"

**What it does:** If the eBay form offers the option for ads (promoted listings, "Promoted Listings"), the extension turns it on and enters this percentage.
**Default:** 2.3. **Allowed by the field:** 2 to 99, in steps of 0.1.

**Important:** There is no off switch for the ads here. What eBay charges for them is set by eBay – check your eBay account. **Not confirmed:** what happens if you leave the field empty or enter a value below 2 (the page doesn't stop you).

Applies to the Browser Lister. The CSV Lister doesn't read this value.

### 6.4 Note in the "Listing" card

At the bottom it says: "“Min price” and “Max price” are under **Product filters → Amazon filters**." So the price limits exist only once, on the "Product filters" tab (section 8.6).

### 6.5 Card "Item specifics (AI)"

Item specifics are the details in the eBay form such as Brand, Color, Material.

**"Fill in required item specifics with AI"** – default: on.
- **On:** The AI fills in the item specifics in the eBay form from details in the Amazon product text (section 18). Required item specifics that are still empty afterwards get "Details In Description". Optional item specifics without a value stay empty.
- **Off:** No AI for the item specifics. Empty required item specifics get "Details In Description".
- Needs your AI key and uses the selected model (section 15).

Applies to the Browser Lister. The CSV Lister doesn't read this switch.

**Exception competitor title:** If a product has a saved title from the Competitor scanner, that title is used. Then there is no AI title and no AI item specifics for this product.

**Never filled in** are item specifics with "Personalization" (in any form) or "customer rating" in their name, and the "California Prop 65 Warning".

#### Frequently asked questions
- **"Can I list without AI?"** – Only partly. With "Amazon title instead of AI title" (section 15.5) the title comes from Amazon. The AI still fills in the item specifics as long as "Fill in required item specifics with AI" is on, so keep a working AI key entered. **Not confirmed:** whether listing works with no AI key at all.
- **"Does turning off the item specifics save money?"** – Then the item-specifics request to the AI is dropped. **Not confirmed:** how big the difference in your costs is.

#### Problems and solutions
- *Products fail at the step "⏰ KI erstellt die Artikelmerkmale … bitte warten …"* (this step name is shown in German; it means "AI is creating the item specifics … please wait …") → Check credit, key and the selected model (section 15). If it's the model, first switch back to "gpt-4o-mini — default, low cost". As a last resort, turn off "Fill in required item specifics with AI".
- *Many item specifics say "Details In Description"* → That happens when the AI couldn't fill a required field or the switch is off.

---

## 7. Product filters tab: "When listing" card

Note on the card: "applies in the Browser Lister and the CSV Lister". These filters are checked **when the product is listed** (on the Amazon product page). If a product fails, it isn't listed. They don't apply to the Product Grabber.

In the Browser Lister you see the current state as a line, for example "Currently: FBA only on · Chinese sellers only off · …".

### 7.1 "FBA only"

Small text: "Amazon must be the shipper".

**What it does:** Checks in the **Buy Box** (the buying box on the Amazon product page) who ships the product. Only if **Amazon** ships it (FBA) is it listed.
- **On (default):** If another merchant ships it, it isn't listed. Message: "Not shipped by Amazon (shipping: …)" with the shipper's name. If the extension can't recognize the shipper: "Shipper not recognizable on the product page".
- **Off:** no shipping check.

**Important:** This switch only applies when **listing**. The Tracker has its own check and isn't affected by it.

### 7.2 "Chinese sellers only"

Small text: "discards all others".

**What it does:** For each product, opens the seller page of the Buy Box seller on Amazon in the background and checks whether the country shown there is "CN" (China) or "HK" (Hong Kong). Only then is it listed.
- The seller page is opened on the Amazon site of your country (amazon.com).
- If **Amazon itself** is the seller, the product counts as **not** Chinese.
- If no seller can be recognized or the seller page doesn't load in time, the product also counts as **not** Chinese.
- **On:** Other products are rejected with "Not a Chinese seller".
- **Off (default):** no check.

**Interactions:**
- **Doesn't go together with "Sold by Amazon only"** (section 8.7): the Grabber then only takes products that Amazon itself sells – and exactly those all fail at listing with "Not a Chinese seller". Never turn both on at the same time.
- With "FBA only": both on = products from sellers in China/Hong Kong that Amazon ships.
- Listing takes longer, because an extra page is opened per product.
- The CSV Lister **deletes** products sorted out this way from the Product database.

**Not confirmed:** whether this check works as reliably on amazon.com as on amazon.de.

### 7.3 "Copy GPSR details" (German accounts only)

GPSR is an EU product-safety requirement (manufacturer details). It doesn't exist on ebay.com. On US accounts the switch is hidden and has no effect – even if it was on from before (section 6.1).

### 7.4 "List as unbranded"

Small text: "off = real brand from Amazon as item specific · Browser and CSV Lister".

**What it does:**
- **On (default):** The brand is entered as "Unbranded".
  - CSV Lister: If eBay only allows values from a list for the brand in a category, it takes a neutral value from that list. If there is no neutral value in the list, the real brand stays so that eBay doesn't reject the row.
- **Off:** The real brand.
  - CSV Lister: the brand from the AI item specifics, otherwise from Amazon, otherwise "Unbranded".
  - Browser Lister: the brand from Amazon; if no brand can be recognized, "Unbranded".

**Together with "Amazon title instead of AI title"** (section 15.5): the title then contains the brand. The hint on that switch tells you to turn off "List as unbranded" as well, because eBay doesn't allow "Unbranded" for branded goods.

More on the CSV Lister for US accounts: `references/sales-overview-and-csv-lister.md`, B21.

**Product identifier:** This switch has nothing to do with the identifier. Regardless of the switch, the CSV Lister enters a valid number from the Amazon details if it finds one (a UPC as UPC, otherwise as EAN); without a number, the UPC column gets "Does not apply". **Not confirmed:** in which categories eBay requires a real identifier – if in doubt, check with a test product.

### 7.5 "Image check against other sellers' listings"

Small text: "skips products someone else already offers on eBay".

**What it does (Browser Lister):** When listing, the Browser Lister passes through an eBay intermediate page before the actual listing form, where eBay shows matching products and often similar listings from other sellers. If the switch is on, the extension compares the **Amazon image** of your product with the images of these listings (up to 8). If one is **image-identical**, someone else already offers the product – then it's skipped. Message in the status report:
"Skipped: someone else already offers this Amazon product on eBay (image match, distance N)"

- The "distance" says how different two images are: 0 = practically identical. The threshold is **fixed** and can't be changed.
- If eBay shows no similar listings, the product is listed normally.
- If an image can't be loaded or the comparison fails, the product is listed (when in doubt, list).

**Default:** off. Applies to the Browser Lister only.

#### Frequently asked questions
- **"Why are so many products rejected with 'Not shipped by Amazon'?"** – "FBA only" is on (default), and the Buy Box currently belongs to a merchant who ships it themselves. That changes often on Amazon.
- **"Do these filters also apply to the Grabber?"** – No. They only check at listing time. The Grabber filters are in the "Amazon filters" card.
- **"Is the image check the same as product reservation?"** – No. Product reservation prevents duplicate listings **among Cash Lister customers**. The image check looks at **all** eBay sellers that eBay shows on that page.

#### Problems and solutions
- *Almost all products "Not a Chinese seller"* → Check whether "Sold by Amazon only" is on (see 7.2).
- *Often "Shipper not recognizable on the product page"* → Usually the product is currently unavailable (no Buy Box). If it happens for very many products in a row, Amazon may have changed its page – then let support know.

---

## 8. Product filters tab: "Amazon filters" card

Note on the card: "each filter has its own switch".

### 8.1 How the switches work

Each filter has **a number field** and **a switch** to the right of it:
- Switch **on** → the filter applies with the number in the field.
- Switch **off** → the filter doesn't apply; the number field is grayed out and can't be changed. To change the number, turn the switch on briefly.

These filters mainly work in the **Product Grabber** (the "📦 … → database" button on Amazon search pages and in seller storefronts): products that fail don't get into the Product database at all. The button then shows, for example, "📦 40 products · 12 excluded by filters → database". If you hover over it, the tooltip says which filter excluded how many, for example "• 5 × Amazon price outside … (Settings → Product filters → “Min price” / “Max price”)".

**Basic rule of the Grabber:** If a detail on the product tile can't be read (no price, no stars, no stock note), the product is **not** excluded. It's checked again at listing time anyway.

Some values **also apply when listing** and even **in the Tracker** – this is noted for each filter.

### 8.2 "Max. extended delivery time"

Small text: "in days". Placeholder "e.g. 20".

**What it does:** Maximum number of days until delivery by Amazon.
- **In the Grabber:** Tiles whose normal delivery takes longer are skipped. Tooltip on the button: "× delivery takes longer than N days (Settings → Product filters → “Max. extended delivery time”)".
- **When listing:** If delivery takes longer according to the Amazon product page, the product counts as unavailable: "Product is out of stock". If the product page shows the note "Extended delivery time", delivery also counts as too long – no matter which number is set.
- **In the Tracker:** The same – the product counts as unavailable and is treated like a sold-out one. The table then practically always shows "Error: Item not available on Amazon" (the message "Error: Delivery time on Amazon extended" practically never appears; see `references/tracker.md`).
- **If you open an Amazon product page yourself** and delivery is too long, the extension puts "WARNUNG! LIEFERZEIT VERLÄNGERT - ZUM LISTEN BESTÄTIGEN -" at the start of the tab title. This text is German; it means "Warning! Extended delivery time – confirm to list".

**Default:** 20 days, switch on – as soon as the Settings page has been opened once or an Amazon product page has been visited. Before that, the Grabber doesn't filter by delivery time yet; when listing, 20 days apply from the start.

**Limit in the Grabber:** The Grabber reads the delivery date from the tile text and only knows **German and English** month names and words like "today" and "tomorrow". On amazon.com in English that works. If you switch amazon.com to another language (for example Spanish), it usually can't read the date – then it doesn't filter.

**Very important – the switch only works in the Grabber:** When **listing** and in the **Tracker**, the number in the field is **always** used, even if the switch is off. If the field is empty or 0, listing uses 20 days and writes 20 into the field.
- If you set the number very low (for example 3), the Tracker can treat many of your running listings as "unavailable".
- So don't set the number to 0 or very low to "turn it off".

### 8.3 "Min. stars"

Small text: "0 to 5". Placeholder "e.g. 4.0".

**What it does (Grabber only):** Products with a worse star rating aren't taken. Tooltip on the button: "× fewer than … stars (Settings → Product filters → “Min. stars”)".
- Products **without** a rating are **not** excluded.
- Allowed: 0 to 5, in steps of 0.1. Higher entries are set to 5.
- Only German or English ratings are recognized ("… von 5" or "… out of 5"). On amazon.com in another language, the Grabber usually doesn't filter.

**Default:** 0, switch off.
**Example:** 4.0 → 3.8 stars is out, 4.2 stays, no rating stays.

### 8.4 "Min. reviews"

Placeholder "e.g. 20".

**What it does (Grabber only):** Minimum number of ratings (how many people rated – not how good). Tooltip: "× fewer than N reviews (Settings → Product filters → “Min. reviews”)".
- If a tile has no rating area at all, that counts as 0 reviews.

**Default:** 0, switch off.
**Example:** 20 → a product with 12 reviews is out.
**Tip:** Use "Min. stars" and "Min. reviews" together – 4.5 stars from only 2 reviews doesn't say much.

### 8.5 "Min. stock quantity"

Small text: "at most 20". Placeholder "e.g. 6".

**What it does (Grabber only):** When stock is low, Amazon shows "Only 5 left in stock". If the number there is lower than yours, the product is skipped. Tooltip: "× fewer than N in stock (Settings → Product filters → “Min. stock quantity”)".
- **No** stock note on the tile = enough stock → not excluded.
- At most 20: Amazon only shows the note when stock is low. Higher entries are set to 20.
- Only "Only N left in stock" (and the German equivalent on amazon.de) is recognized. On amazon.com in another language the filter practically doesn't work.

**Default:** 0, switch off.
**Example:** 6 → "Only 5 left in stock" is out, "Only 8 left in stock" stays.

### 8.6 "Min price" and "Max price"

Small text for each: "in $" (on US accounts the limits are dollar amounts). Placeholder "e.g. 5" or "e.g. 100".

**What it does:** Limits for the **Amazon price** (your purchase price) – not for your eBay price.
- **In the Grabber:** Tiles outside the limits aren't taken (the crossed-out list price doesn't count). Tooltip: "× Amazon price outside … (Settings → Product filters → “Min price” / “Max price”)".
- **When listing:** If the Amazon price is outside the limits, the product isn't listed: "Amazon price too high (filter “Max price”)" or "Amazon price too low (filter “Min price”)". In the CSV Lister the message starts with "Amazon: ", and the product is deleted from the Product database.

**Allowed:** 0 and up, in cent steps. An empty field or 0 means: no limit.

**Default on a new installation:** both 0, switch off – so no price limit. If you want to exclude expensive products, enter a value and turn the switch on.

**Example:** "Min price" 5, "Max price" 60 → $4.50 is out ("too low"), $59.99 stays, $79 is out ("too high").

### 8.7 "Sold by Amazon only"

Small text: "Product Grabber: only takes products sold and shipped by Amazon itself".

**What it does:** Only applies on **normal Amazon search pages**, not in a seller storefront. If the switch is on, the Grabber checks for each product, in briefly opened background tabs, who sells it in the Buy Box. Only products that Amazon itself sells and ships are taken.
- The pills on the product images then show, for example, "Amazon ✓", "not Amazon" or "no offer".
- How many tabs check at the same time follows the "Parallel tabs" field in the Tracker (at most 10; if nothing was ever set there, 5).

**Same switch as on Amazon:** On the search page, above the Grabber button, there is the switch "only sold by Amazon". It is the **same** value.

**Default:** off.
**Interaction:** **Doesn't** go together with "Chinese sellers only" (section 7.2).

#### Frequently asked questions
- **"I see 48 products on the Amazon page, but the button only counts 30."** – A filter excluded the others. Hover over the button: the tooltip says which one.
- **"Why aren't expensive products taken?"** – Probably "Max price" is active. See 8.6.
- **"Are products I already imported filtered afterwards when I change a filter?"** – No. The Grabber filters work when products are taken. After that, only the price limits, the delivery time and the filters from section 7 apply when listing.
- **"Why is a filter on again after moving to a new computer?"** – The switches aren't backed up (section 16.6).

#### Problems and solutions
- *The Tracker suddenly treats many listings as "unavailable"* → Check "Max. extended delivery time". A value that's too low works in the Tracker – even with the switch off.
- *Everything is rejected with "Amazon price too high (filter “Max price”)"* → "Max price" is too low. Raise the value or turn the switch off.
- *Filters don't seem to work* → Check the switch to the right of the number field. The filter only works with the switch on.
- *I can't change the number* → The field is grayed out because the switch is off. Turn the switch on briefly.

---

## 9. Product filters tab: Blacklist card and the built-in word filter

### 9.1 "My list" – your own blacklist

The "Blacklist" card has the note "your own list, one word or term per line". It contains the field "My list" (placeholder "One word or term per line") and, below it, the count, for example "Words: 42".

**What it does:** If an Amazon product contains one of your blocked words, it is **not listed**.
- Message in the status report: "Product contains a blacklisted word: <your entry>".
- If you open an Amazon product page yourself and it contains a hit, the tab title starts with "⚠️ BLACKLIST-WORT GEFUNDEN: <WORD>" (German for "blacklist word found").

**Where it searches:** in the product title, the description text, the bullet points and the **values** of the product details (for "Brand: Lego" only "Lego", not the label "Brand").

**How it compares:**
- One entry per line. Phrases are allowed too.
- Upper/lower case doesn't matter. Entries are saved in lower case; duplicate and empty lines are removed. You only see this in the field after reloading the page.
- Only **whole words** count: "pen" matches "Pen", but not "pencil".
- Punctuation doesn't count: "e-bike" matches "E-Bike" and "e bike"; "kids toy" also matches "Kids-Toy".

**Saving:** automatic, shortly after your last keystroke.

**When it checks:** when **listing** (Browser Lister and CSV Lister; the CSV Lister deletes products sorted out this way from the Product database). **Not** at import via the Grabber and **not** in the Tracker – listings that are already online aren't checked afterwards.

**Default:** empty.

**Step by step: block a brand**
1. Open the Settings page, tab "Product filters".
2. Scroll down to the "Blacklist" card.
3. In "My list", write the brand name on a new line, for example `nike`.
4. Wait a moment – "Words:" counts up. Done.

### 9.2 VeRO

VeRO is eBay's program for rights owners: brand companies can have listings with their brands removed. **There is no automatic VeRO check.** If you want to avoid VeRO brands, add those brands to your blacklist yourself.

### 9.3 Built-in word filter (not adjustable)

Independently of your blacklist, the extension **automatically** removes certain terms from the **title, description and item specifics** when listing – the product is still listed, just without these words. The list is built in and mainly covers marketing claims, certification marks, warranty and origin claims (for example "Original", "Premium", "CE").

**How it compares:**
- Upper/lower case doesn't matter.
- Only whole words or phrases count: "Original" is removed from "Original Charger", but "Originally" stays.
- Extra rule for **"CE", "IP" and "cert"**: any word that is exactly this or starts with it and is directly followed by a symbol (such as "-", "_" or ".") or a digit is removed – for example "IP67", "IP-Camera", "CE-marked", "cert.". This rule works on the whole text, including the HTML code of your description template (section 14.5).

**Item specific fields:** If a term from the list appears in the **name** of an item specific, the whole item specific is left out. In the **values** of item specifics, the terms are removed.

The CSV Lister uses the same list and the same rules.

- You can't view, change or turn off this list.
- A product with such words is **not** rejected – only the words are missing afterwards. Only your own blacklist rejects products.

#### Frequently asked questions
- **"A word is missing from my title, but I didn't block it."** – Most likely the built-in word filter (9.3).
- **"Are products with a blacklisted word deleted from the database?"** – Yes. If a product fails in the Browser Lister (for example because of a blacklisted word), it leaves the Product database and afterwards only appears with its message in the status report. The CSV Lister also sorts such products out and deletes them.
- **"Does the built-in word filter also remove products?"** – No, only words.
- **"Can I block parts of words, e.g. everything with 'lego'?"** – No, only whole words. "lego" doesn't match "legos". Add the variants one by one.

#### Problems and solutions
- *A blocked word doesn't work* → Is it only part of a longer word in the text? Then it doesn't match. Or it only appears in the label of a product detail (that isn't searched).
- *Too many products blocked* → General words (for example "set") match very often. Clean up the list.

---

## 10. eBay & Business Policies tab: Business policies card

This card is at the top of the "eBay & Business Policies" tab and carries the note "CSV Lister (new lister, in testing)". All customers see the CSV Lister and therefore this card.

The CSV Lister needs the **names** of your eBay business policies (templates saved at eBay for shipping, payment and returns) and an item location:

| Field | What goes in | Placeholder |
|---|---|---|
| "Shipping" | name of your shipping policy | "exactly as in the business policies" |
| "Payment" | name of your payment policy | "exactly as in the business policies" |
| "Returns" | name of your return policy | "exactly as in the business policies" |
| "Item location (city or ZIP code)" | city or ZIP code you ship from | "e.g. 78315" (only an example – enter your own) |

Above the fields it says: "The names must match Seller Hub **letter for letter**. As long as one is missing, the CSV Lister won't start a run."

**Step by step:**
1. In Seller Hub on ebay.com, open your business policies and look at the exact names.
2. Copy each name **exactly** (copy and paste is safest) – upper/lower case, spaces and special characters exactly the same.
3. Enter your city or ZIP code.
4. Click next to the field or press "Save".
5. In the CSV Lister, open "Details": "Business policies (shipping, payment, returns)" now shows your three names (separated by " · "), and the item location shows your city or ZIP code.

**If something is missing**, the CSV Lister shows "Still missing: Business policies" or "Still missing: Item location" at the top, and when you start: "Settings missing: Shipping policy, … (Settings → eBay & business policies)".

**Defaults:** all four fields empty. These fields don't matter for the Browser Lister (section 17).

**If a name isn't exactly right:** The CSV Lister only checks whether something is entered. Only eBay rejects the rows (according to support), and rejected products are then no longer in the Product database. So do your first run with only 1 product (`references/sales-overview-and-csv-lister.md`, B18). **Not confirmed:** which message eBay shows for this exactly.

---

## 11. eBay & Business Policies tab: When posting card (and New: Other)

### 11.1 "Post even with an insertion fee"

Small text: "submit automatically even if eBay shows insertion fees above 0".

**What it does:** Before a listing is submitted, the Browser Lister looks at the summary at the bottom of the eBay form to see whether eBay shows an **insertion fee** above 0 there – an amount greater than $0.
- **Off (default):** If eBay shows a fee above 0, the listing is **not** submitted. Message in the status report: "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)". (The message names the switch slightly differently; it means "Post even with an insertion fee".) This protects you from unwanted fees.
- **On:** The extension continues despite the fee.

**Interactions:**
- It only submits by itself if the fee check passed (no fee **or** this switch on) **and** "Submit listing automatically" is on (section 6.2).
- Whether the eBay tab of a product stopped this way stays open is decided by "Close error tabs" in the Browser Lister.

**When should you turn it on?** Only if you're consciously willing to pay insertion fees (for example because your free listings at eBay are used up).

**Not confirmed:** whether the check recognizes every form of eBay's fee display (it only reads the fee area of the summary), and how the CSV Lister handles insertion fees (this switch applies to the Browser Lister).

### 11.2 "Upload only one image to eBay"

**What it does (Browser Lister):** Normally the main image **and** the other Amazon images are uploaded to eBay; for products with at least four images, a collage image is added.
- **On:** Only **one** image is uploaded – the main image. No collage, no further images.
- **Off (default):** Main image plus further images (and the collage, if applicable).

**Interaction:** The image list in your description template shows the images uploaded to eBay – with this switch, only that one (section 14.4).

Applies to the Browser Lister only, not to the CSV Lister.

### 11.3 "Show VAT in the listing" (German accounts only)

On US accounts this switch is hidden and has no effect. Cash Lister doesn't enter any VAT on ebay.com (section 6.1).

### 11.4 "VAT rate" (German accounts only)

Also hidden on US accounts; it only worked together with "Show VAT in the listing".

### 11.5 Card "New: Other": field "Condition description" (German accounts only)

On US accounts the whole card "New: Other" is hidden. Because everything is listed as "New" on ebay.com, Cash Lister doesn't enter a condition description (section 6.1).

#### Frequently asked questions
- **"Why are suddenly all products not listed because of insertion fees?"** – eBay shows a fee for your listings, usually because your monthly free listings are used up. Either wait, check your allowance at eBay, or turn on "Post even with an insertion fee" if you want to pay the fees.

---

## 12. eBay & Business Policies tab: Server & Product reservation card

The card is called "Server & Product reservation" and carries the note "prevents duplicate listings".

### 12.1 What product reservation does

Several Cash Lister customers shouldn't offer the same Amazon product on eBay. So the extension reserves a product for you – already at **import into the Product database** and again right **before listing**.

What you see of it:
- A product that another customer already has **doesn't get into** your Product database at all.
- If it's still detected at listing time, the status report says: "Product already reserved by another user".
- If your listing fails, the reservation is released again. If it succeeds, the reservation is confirmed.

Product reservation **only works when you're signed in** (sign in on the Dashboard). The card says: "Attention: without sign-in, product reservation is completely off." and "There's no error message – nothing gets reserved anymore."

### 12.2 "Server address"

**Normally the field is empty** (the empty field only shows gray sample text). Empty means: the extension automatically uses the correct, built-in address. If you loaded a setup file from support, an address may already be there – leave it as it is.

**Only enter something here if support explicitly asks you to.** With a wrong address, sign-in, Product database, product reservation and server backup stop working. If you entered something by mistake: clear the field completely and click next to it.

The same field exists on the Dashboard in the sign-in card under "Server address (only change when told to)" (gray text "set automatically"). The same rule applies there: only change it when support tells you to.

### 12.3 The status line

Next to the "Check connection" button, a colored line shows the current state:
- green: "● Product reservation: ON (via your sign-in)" – all good.
- red: "● Product reservation: OFF – no server address set." – **Careful, this text is misleading:** this line appears when you're **not signed in**. So it's not the address that's missing, but the sign-in. Fix: sign in on the Dashboard, then reload the Settings page (F5).
- red: "● Product reservation: OFF – not signed in. NOTHING is being reserved!" – this line exists too, but practically doesn't appear at the moment (the line above appears instead).

### 12.4 "Check connection" button

Clicking it tests whether product reservation really works. First it shows "checking…", then one of these answers:

| Answer | Meaning | What to do |
|---|---|---|
| "OK – signed in as “Name”, N products reserved." | All fine; N is the number of your reserved products | nothing |
| "No server address set." | Almost always means: **you're not signed in** (the text is misleading, see 12.3) | Sign in on the Dashboard, reload the page, check again. If it stays like this although you're signed in, contact support |
| "Not signed in – please sign in on the Dashboard." | Not signed in (practically doesn't occur) | Sign in on the Dashboard |
| "Sign-in rejected (401) – please sign in again on the Dashboard." | Your sign-in is no longer valid | Sign out on the Dashboard and sign in again. If the sign-in then shows a note about the subscription, it's the subscription (see `references/account-and-installation.md`) |
| "Account is disabled (403)." | Your account is blocked | Check the Dashboard for a note about the subscription; otherwise contact support |
| starts with "Server reachable but doesn't know" | A problem on the server side – nothing you can do about it | Contact support |
| "Server responds with HTTP …" (with a number) | Unexpected server error | Try again later, otherwise support |
| starts with "No response:" | Server unreachable or internet down (it gives up after 15 seconds without an answer) | Check your internet; **don't** change the address yourself, even if the message suggests it; ask support |

If you're signed in, a second line starting with "Server:" appears after each check. You don't need to understand it; it helps support when you send them the message.

### 12.5 "Create end-listing CSV for duplicates"

Small text: "if another user had the product first".

**What it does:** Applies in the **Tracker**. As soon as your listings are loaded there (via "Load listings from eBay" or an uploaded file), the Tracker compares your listings with product reservation. If the server reports that you're offering a product that another customer reserved **before you** (so you were "the later one"):
- **On:** The extension downloads a ready-made **end-listing file** (CSV) that you can use to end these listings on eBay. With it comes the message "⚠️ N product(s) already taken by another user. Downloaded a file that ends M listing(s) – upload it to eBay." If it can't find an eBay item number for them: "⚠️ N duplicate product(s) found, but no ItemID for them."
- **Off (default):** no file and **no message either**.

**Why off by default:** The server reports the duplicates again at **every** sync – with the switch on, the same file lands in your Downloads folder at every sync until you've ended the listings.

**Step by step (ending duplicates):**
1. Turn on "Create end-listing CSV for duplicates".
2. Open the Tracker and click "Load listings from eBay" (or choose your listings file).
3. When the message with the end-listing file appears: upload the file in Seller Hub on ebay.com (Reports → Uploads).
4. Then turn the switch off again.

#### Frequently asked questions
- **"Can I see which products other customers have?"** – No. You only notice that a product doesn't get into your database or is rejected at listing as "reserved".
- **"How long does a product stay reserved for me?"** – I don't know that for sure; ask support if you need to. Listed products are confirmed at listing, and the sync in the Tracker keeps your reservations up to date.
- **"Do I have to leave the SKU of my listings as it is?"** – Yes. The extension recognizes your listings by the SKU (Custom label). Listings without a readable ASIN in the SKU aren't part of the sync; the Tracker then reports: "Note on product reservation: … listings have no readable ASIN in the SKU and were NOT part of the sync. Their reservations stay unconfirmed and expire."

#### Problems and solutions
- *Status red "OFF – no server address set."* → You're most likely not signed in. Sign in on the Dashboard, then reload the Settings page (F5).
- *Status stays red although I'm signed in* → Reload the Settings page. If it stays red: sign out on the Dashboard and sign in again. If the "Server address" field contains something support didn't give you: clear the field, click next to it, reload the page.
- *Many products don't get into the database* → They're probably already reserved by other customers. That's intended.

---

## 13. eBay & Business Policies tab: Server mode card

The card is called "Server mode" with the note "e.g. a rented server". It was added in 46.0.

**What it's for:** Some customers run the Tracker and Browser Lister on a separate device, for example a rented Windows server with Chrome. With server mode, the Dashboard on your **other** devices (same account) shows what's running on this device.

### 13.1 "This device is a server"

Small text: "reports its status about every minute · only when signed in".
- **On:** This device reports its status regularly. The Dashboard on your other devices then shows what's running here (Tracker, Browser Lister, listed today).
- **Off (default):** no reporting.
- Only works if you're signed in on this device.

### 13.2 "Device name"

Placeholder "e.g. Server-1". The device appears under this name on the Dashboard of your other devices.
- **Default:** "Server". If you leave the field empty, "Server" is saved and shown.
- At most 40 characters; multiple spaces become one.
- Turning server mode off keeps the name.

Below the fields it says: "The Dashboard on your other devices then shows what's running here (Tracker, Browser Lister, listed today). Applies to this device only."

**Important:** The switch and the device name apply **only to this device**. They're neither in the export file nor in the server backup. That way a second device doesn't accidentally become a "server" itself when you load your settings there.

**Step by step:**
1. On the server device: open Chrome, sign in on the Dashboard.
2. Settings → tab "eBay & Business Policies" → card "Server mode".
3. Turn on "This device is a server".
4. Enter a recognizable name in "Device name" (for example "Server-1") and click next to the field.
5. On your normal computer, open the Dashboard: after a short while, the status of the server device appears there.

**Not confirmed:** how long the Dashboard keeps showing a device that has stopped reporting – ask support if you need to know.

---

## 14. Description template tab

The card is called "Description template (HTML)" with the note "leave empty = plain description from the product text". This is where you decide what the **item description** of your eBay listings looks like. The description is created **without AI**: from your template and the data on the Amazon product page.

### 14.1 Leave empty or use your own template?

- **Field empty (default on a new installation):** The extension builds a **plain description**: the title in bold, the bullet points below it as a list, and below that the description text from Amazon. No colors, no boxes, no images, no headings.
- **Your own template entered:** The extension takes your template and replaces the placeholders with the product data.

A field that only contains spaces counts as empty.

### 14.2 The placeholders

The explanation line above the field lists them: "Placeholders: _TITLE_, _ORIGINAL_TITLE_, _MAIN_IMAGE_, _FEATURES_CONTENT_, _DESCRIPTION_CONTENT_, _SECTIONS_CONTENT_ / Image list: _BEGIN_IMAGE_LIST_ / _BEGIN_IMAGE_ITEM_ / _IMAGE_URL_ / _END_IMAGE_ITEM_ / _END_IMAGE_LIST_ / Sections: _BEGIN_x_SECTION_ … _END_x_SECTION_"

| Placeholder | Where it works |
|---|---|
| `_TITLE_`, `_ORIGINAL_TITLE_`, `_MAIN_IMAGE_` | anywhere in the template |
| `_FEATURES_CONTENT_` | **only** inside `_BEGIN_FEATURES_SECTION_ … _END_FEATURES_SECTION_` |
| `_DESCRIPTION_CONTENT_` | **only** inside `_BEGIN_DESCRIPTION_SECTION_ … _END_DESCRIPTION_SECTION_` |
| `_IMAGE_URL_` | **only** inside `_BEGIN_IMAGE_LIST_ … _END_IMAGE_LIST_` (see 14.4) |
| `_SPIELZEUG_WARNUNG_` | anywhere in the template (on ebay.com it is simply removed, see 14.5) |

**Important:** If you write `_FEATURES_CONTENT_` or `_DESCRIPTION_CONTENT_` **without** the matching section around it, the placeholder is **not** replaced and appears word for word in the listing.

| Placeholder | Replaced with |
|---|---|
| `_TITLE_` | the title of your eBay listing (AI title, Amazon title or competitor title) |
| `_ORIGINAL_TITLE_` | the original title from the Amazon page |
| `_MAIN_IMAGE_` | the address of the first image uploaded to eBay for the listing |
| `_FEATURES_CONTENT_` | the bullet points ("About this item") from Amazon as a bulleted list |
| `_DESCRIPTION_CONTENT_` | the description text from the Amazon page |
| `_SECTIONS_CONTENT_` | nothing – see the note below |
| `_SPIELZEUG_WARNUNG_` | (not in the explanation line, but it works) the spot for the toy warning, which German accounts get; on ebay.com there is no toy warning, so the placeholder just disappears |

**Note on _SECTIONS_CONTENT_:** This placeholder is in the explanation line but **never** gets any content. A section `_BEGIN_SECTIONS_SECTION_ … _END_SECTIONS_SECTION_` therefore always disappears completely. The same goes for `_TABLE_CONTENT_` (section `_BEGIN_TABLE_SECTION_ … _END_TABLE_SECTION_`). If you'd like Amazon's product details table in the description, that's a feature request for support.

### 14.3 Sections that disappear when there's nothing in them

A "section" is a piece of the template between `_BEGIN_x_SECTION_` and `_END_x_SECTION_`. For `x` there are: `FEATURES`, `DESCRIPTION`, `SECTIONS`, `TABLE`.
- If the product has content for this part, the section stays and the placeholder is replaced.
- If it has no content, **the whole section disappears** – including your heading inside it.

**Example:**
```html
<h2>_TITLE_</h2>
_BEGIN_FEATURES_SECTION_
<h3>Highlights</h3>
_FEATURES_CONTENT_
_END_FEATURES_SECTION_
_BEGIN_DESCRIPTION_SECTION_
<h3>Description</h3>
<div>_DESCRIPTION_CONTENT_</div>
_END_DESCRIPTION_SECTION_
```
If a product has no bullet points, the whole "Highlights" block is missing from the finished listing.

### 14.4 The image list

With this structure you repeat a piece of HTML for **each** image that was uploaded to eBay:
```html
_BEGIN_IMAGE_LIST_
<div class="gallery">
  _BEGIN_IMAGE_ITEM_<img src="_IMAGE_URL_" style="max-width:100%">_END_IMAGE_ITEM_
</div>
_END_IMAGE_LIST_
```
- Everything between `_BEGIN_IMAGE_ITEM_` and `_END_IMAGE_ITEM_` is inserted once per image, with `_IMAGE_URL_` replaced by that image's address.
- If there are no images, the whole list disappears.
- In the Browser Lister, the image addresses are the images on eBay (not the Amazon images).
- `_IMAGE_URL_` outside this list isn't replaced.
- With "Upload only one image to eBay" it's just one image (section 11.2).

### 14.5 What happens automatically

1. **No toy warning on ebay.com.** German accounts get a mandatory toy warning in the description; on ebay.com Cash Lister doesn't add one. If `_SPIELZEUG_WARNUNG_` is in your template (for example in a template taken from a German account), it is simply removed.
2. **No GPSR details on ebay.com.** The "EU Compliance Information" box that German accounts can get isn't added.
3. **Built-in word filter:** Certain marketing and certification terms are removed from the text (section 9.3). **Careful:** The rule for words starting with "CE", "IP" or "cert" works on the **whole** text including the HTML code. So don't use class names, image addresses or other code parts in your template that start with "ce", "ip" or "cert" and are directly followed by a character like "-", "_" or a digit (for example `class="ce-box"`) – such parts can be cut out.

### 14.6 When nothing is left in the end

If the finished description is empty (for example because the template only consists of sections that were all empty), the Browser Lister stops this product so that no listing without a description goes online. The status report then says:
"Description couldn’t be written into the eBay editor: Description template is empty (nothing left after the word filter). - listing aborted so it doesn’t go live empty."

### 14.7 Step by step: setting up your own template

1. Open the Settings page, tab "Description template".
2. Paste your HTML code into the large field (placeholder text: "Paste the HTML code of the description template here").
3. Put the placeholders where you want them (table in 14.2).
4. Click next to the field or press "Save".
5. On the "Prices & Listing" tab, briefly turn off "Submit listing automatically", list a test product and check the description in the eBay form. Then turn it back on.

**Back to the plain description:** Clear the field completely and click next to it. Done.

### 14.8 Size of the template

Your settings are backed up on the server (section 16). If everything together gets too large, the "Backup" tab shows: "Current settings too large for the backup (… KB, 512 KB allowed) – shorten templates or image templates." The Dashboard then reports "Settings too large for the backup". Very long templates (for example with images embedded as text) are the most common reason. Better link to images instead of embedding them.

#### Frequently asked questions
- **"Is the description written by the AI?"** – No. It's built from your template (or the plain description) and the Amazon data.
- **"Does the template also apply to the CSV Lister?"** – Yes, with the same rules.
- **"Can I get a ready-made template from support?"** – There is no built-in default template. Ask support whether they offer one.
- **"Why are words like 'Original' or 'Premium' missing from my description?"** – The built-in word filter removes them (section 9.3).

#### Problems and solutions
- *A placeholder appears word for word in the listing (e.g. "_Title_")* → Typo. The placeholders must be written exactly as in the table, with underscores and capital letters (`_TITLE_`, not `_Title_`).
- *"_FEATURES_CONTENT_" or "_DESCRIPTION_CONTENT_" appears word for word in the listing* → The placeholder isn't inside its section (see 14.2 and 14.3).
- *Part of your HTML code is missing or the layout is broken* → Check whether something in the template starts with "ce", "ip" or "cert" and is directly followed by a symbol or digit (14.5, point 3). Rename it.
- *A heading is missing for some products* → It's inside a section, and the product had no content for it. That's intended.
- *Images are missing from the description* → Only images uploaded to eBay appear. Check "Upload only one image to eBay".

---

## 15. AI & Troubleshooting tab: AI provider, keys and model

The "AI & Troubleshooting" tab contains the card "AI" and two more cards (15.7, 15.8). Cash Lister uses AI from OpenAI or Claude (Anthropic) – always with **your own** key. The AI provider bills you directly.

At the top of the "AI" card is the field **"AI provider"** with the choices "OpenAI (ChatGPT)" (**default**) and "Claude (Anthropic)". The card only shows the fields of the selected provider. Sections 15.1 to 15.3 describe OpenAI; Claude is in 15.4.

### 15.1 "OpenAI API key (for title generation)"

**What it is:** Your personal access key to OpenAI. It usually starts with `sk-` (that's also the placeholder in the field). The field only shows dots so nobody can read along.

**You need an AI key for listing:** the title comes from the AI (unless you use "Amazon title instead of AI title", section 15.5), and the AI fills in the item specifics.

| Function | Needs the key? | What happens without a valid key? |
|---|---|---|
| AI title (Browser Lister and CSV Lister, for every product) | yes | After several attempts (about a minute per product) the product fails with "AI title is empty". In the Browser Lister a failed product leaves the Product database; the CSV Lister puts it back. |
| Item specifics by AI ("Fill in required item specifics with AI") | yes | Without a key, listing usually doesn't get this far (it fails at the title). If the AI fails exactly at this step (for example credit just used up, too many requests, or OpenAI rejects the selected model), the product is **not** listed. The message starts with "Not listed: error while filling in the eBay form" and names the step "⏰ KI erstellt die Artikelmerkmale … bitte warten …" (German for "AI is creating the item specifics … please wait …"). |
| CSV Lister: its AI steps (such as item specifics) | yes | Messages starting with "AI interface"; depending on the error, the product is put back or the run is stopped. |

On ebay.com there is no toy warning and no separate AI search term for the category search, so those AI steps don't concern you.

**Exception competitor title:** If the eBay seller's title is saved for a product from the Competitor scanner, the Browser Lister uses that title. Then there is no AI title and no AI item specifics for this product.

**Where do I get a key?** From OpenAI at platform.openai.com (that's also where you add credit, under "Billing"). You need your own OpenAI account.

**Step by step:**
1. Open the Settings page, tab "AI & Troubleshooting".
2. Set "AI provider" to "OpenAI (ChatGPT)".
3. Paste the key into "OpenAI API key (for title generation)" (Ctrl+V, or Cmd+V on a Mac).
4. Click next to the field or press "Save".
5. List a test product (ideally with "Submit listing automatically" off) and check whether an AI title is created.

**Security:**
- The key stays in Chrome on your computer, is only used for the requests to OpenAI and is **never** backed up to the Cash Lister server.
- But it is in the **export file** (section 16.1). So don't share that file with anyone.
- After a reinstall or on a new computer you have to enter the key again – unless you load your own export file.

### 15.2 "OpenAI model (for item specifics)"

Drop-down list:
- "gpt-4o-mini — default, low cost" (**default**)
- "gpt-4.1-mini"
- "gpt-4o — stronger"
- "gpt-4.1 — stronger"

**What the choice applies to:** the item specifics by AI and the AI steps of the CSV Lister.
**What it doesn't apply to:** The **AI title** is always created with gpt-4o-mini, no matter what is selected here. And the **description** isn't created by AI at all (section 14).

**Important interaction:** Because the AI title always uses gpt-4o-mini, but the item specifics use the model selected here, the following can happen: you pick a model that OpenAI rejects for your account. Then the AI title still works, but with "Fill in required item specifics with AI" every product fails at the step "⏰ KI erstellt die Artikelmerkmale … bitte warten …" and isn't listed. Fix: back to "gpt-4o-mini — default, low cost".

**Recommendation:** Stay with the default. According to the labels, the "stronger" models cost more. **Not confirmed:** how big the difference in quality and cost is for you – that depends on OpenAI's current prices.

### 15.3 AI error messages

These messages can appear in the Browser Lister's status report (column "Message") or in the CSV Lister:

| Message | Meaning | What to do |
|---|---|---|
| "OpenAI: API key invalid or expired – please check it (Settings → AI → “OpenAI API key”)." | Key wrong, deleted or expired | Check the key at OpenAI and paste it again (tab "AI & Troubleshooting", field "OpenAI API key (for title generation)") |
| "OpenAI credit used up: there is no credit left on the OpenAI account. Please top up under Billing at platform.openai.com." | No credit | Add credit at OpenAI |
| "OpenAI: rate limit (too many requests) – wait a moment and try again." | Too many requests at once | Wait a moment; list fewer at the same time |
| "OpenAI did not answer within 90 seconds." | OpenAI overloaded | Try again later |
| "OpenAI unreachable: …" | Internet or OpenAI problem | Check your internet, try again later |
| "No OpenAI API key set (Settings page)." | Field is empty | Enter the key on the "AI & Troubleshooting" tab |
| starts with "OpenAI" and a three-digit number, followed by English text from OpenAI | Other error from OpenAI (for example a model your account isn't allowed to use) | Set the model to "gpt-4o-mini — default, low cost"; if it stays, send the text to support |
| "OpenAI: no usable answer (no function call) – possibly a content filter on the product text." | OpenAI gave no usable answer for this product, often because of the product text | usually only affects single products |
| "AI title is empty" | No AI title came about – very often a missing/invalid key or no credit | Check key and credit |
| "Title creation failed" | The letters "error" appeared in the title (upper/lower case doesn't matter) – for example because an error message came back instead of a title. A title that really contains "Error" also triggers it | Check key and credit, try again later |
| starts with "Not listed: error while filling in the eBay form (step “⏰ KI erstellt die Artikelmerkmale … bitte warten …”)" | The item specifics by AI failed | Check credit, key and model choice; as a last resort turn off "Fill in required item specifics with AI" |
| "Listing failed – no usable answer from the Amazon page" | General failure; if an AI error was detected shortly before, that one is shown instead | See the rows above |

The path in some messages ("Settings → AI → …") means the tab "AI & Troubleshooting", card "AI".

### 15.4 Claude as AI provider

If "AI provider" is set to "Claude (Anthropic)", the card shows these fields instead of the OpenAI fields:

- **"Claude API key (from platform.claude.com)"** – your key from Anthropic (the placeholder starts with `sk-ant-`). Below it: "Create the key at platform.claude.com for a specific workspace. Prices per 1M tokens (input / output) according to Anthropic, as of November 2026. Billing goes through your own Anthropic account."
- **"Claude model (for titles and item specifics)"** – the list of Claude models with their prices per 1M tokens (input / output). **Default:** "Claude Sonnet 5.5 — default · $2 / $10". Further entries include "Claude Haiku 5.5 — low cost · $0.10 / $0.50", "Claude Opus 5.5 — stronger · $4 / $20" and "Claude Fable 5.2 — strongest · $8 / $40". As the label says, the selected model is used for the titles and the item specifics.

The same safety rules apply as for the OpenAI key: the Claude key stays in Chrome on your computer, isn't backed up on the server, but is in the export file.

Messages you may see with Claude:

| Message | Meaning | What to do |
|---|---|---|
| "No Claude API key set (Settings → AI → “Claude API key”)." | Field is empty | Enter the key |
| "Claude: API key invalid or expired – please check it (Settings → AI → “Claude API key”)." | Key wrong, deleted or expired | Check the key at platform.claude.com and paste it again |
| "Claude: this API key isn’t scoped to a workspace – please create a key at platform.claude.com that is limited to one workspace." | Key isn't tied to one workspace | Create a new key for one workspace |
| "Claude credit used up or payment problem: please check Billing at platform.claude.com." | No credit or payment problem | Check Billing at Anthropic |
| "Claude credit or spend limit reached: raise the limit at platform.claude.com or wait until it resets." | Spend limit reached | Raise the limit or wait |
| "Claude: rate limit (too many requests) – wait a moment and try again." / "Claude is overloaded right now – wait a moment and try again." | Too many requests / Claude overloaded | Wait a moment; list fewer at the same time |
| "Claude did not answer within … seconds." / "Claude unreachable: …" | No answer / not reachable | Check your internet, try again later |
| "Claude refused the request (safety filter) – consider using OpenAI for this product." | Claude refused this product | Usually only single products |
| "Claude: no usable answer (no tool call)." | No usable answer for this product | Usually only single products |
| "Claude account: your Anthropic account doesn’t allow calls directly from the browser (an organization setting, e.g. data retention) – please use OpenAI or sort out the setting with Anthropic." | A setting of your Anthropic organization blocks the requests | As the message says |
| starts with "Claude account:" and ends with "– choose another Claude model or sort it out with Anthropic." | Another account problem, for example a model your account can't use | Choose another Claude model; otherwise contact Anthropic |

**Not confirmed:** how Claude and OpenAI compare in quality and cost for your products.

### 15.5 "Amazon title instead of AI title"

Small text: "uses Amazon's title as is (with brand), shortened to at most 80 characters · Browser and CSV Lister · also turn off “List as unbranded” (Product filters tab): eBay doesn't allow “Unbranded” for branded goods".

- **Off (default):** The AI writes the title.
- **On:** The title is Amazon's title as it is, including the brand, shortened to at most 80 characters. Applies to the Browser Lister and the CSV Lister.
- The built-in word filter (section 9.3) still works on this title.
- A saved competitor title still takes priority.
- The item specifics are still filled in by the AI (section 6.5), so keep your AI key.
- Turn off "List as unbranded" (section 7.4) as well, so the brand item specific matches the brand in the title.

### 15.6 "Custom prompt for the AI title"

A text field for your own instruction to the AI for the title. Placeholder: "Empty = default. Example: You are an eBay SEO expert. Write high-converting titles with the most important search terms first, without brand or company names, without quotation marks."

Below it: "The AI also gets the title and description from Amazon. The program handles the length (at most 80 characters) and the language of the eBay site itself. The default leaves out brand and company names – write that into your prompt if it should still apply."

- **Empty (default):** the standard instruction is used.
- It only affects the **AI title** – not an Amazon title (15.5) and not a competitor title.
- Tip: After changing it, list a test product with "Submit listing automatically" off and check the title.

### 15.7 Card "Access for Claude (API keys)"

Note on the card: "not the OpenAI or Claude key above". Text: "With a key, an AI like Claude can add products to your product database. Every added product is reserved for your account. Changes here apply immediately – no “Save” needed."

- Only works when you're signed in; otherwise the card shows a notice with the button "Open Dashboard".
- Enter a "Key name" (placeholder "e.g. Claude on the laptop") and click "Create key". The box "Your new key" appears with "Copy", "Copy instructions for Claude" and "Hide". "The key is only shown now." – so copy it right away.
- Your keys are listed in a table with "Name", "Ends in", "Created", "Last used" and "Added (total)". If there are none: "No key created yet."
- Don't share such a key with anyone.

**Not confirmed:** further details of this feature – ask support.

### 15.8 Card "Troubleshooting"

"Fully load work tabs" – small text: "with images, scripts and stylesheets". Below it the warning: "For troubleshooting only – turn it off again afterwards." and "Each work tab then needs many times the memory and time."

**Default:** off. Only turn it on if support asks you to.

#### Frequently asked questions
- **"Do I really need an AI key?"** – Yes, from OpenAI or Claude. The AI writes the title (unless you use the Amazon title) and fills in the item specifics.
- **"Does support pay for the AI?"** – No, the requests run on your own key.
- **"Can I decide the title instruction (prompt) myself?"** – Yes, with "Custom prompt for the AI title" (15.6). Length and language are always handled by the program.

#### Problems and solutions
- *All products fail with "AI title is empty"* → Key missing, invalid, or no credit. Check this before the next start – otherwise more products leave the Product database.
- *Two computers, one key, many "rate limit" messages* → Both share the limit at OpenAI (or Anthropic). List fewer at the same time or work one after the other.

---

## 16. Backup tab: file and server

There are two kinds of backup: the **export file** (you make it yourself, card "As a file") and the **server backup** (runs automatically when you're signed in, card "On the server").

### 16.1 Card "As a file": "Export settings"

Note on the card: "e.g. when switching computers". Below it a warning: "Contains API keys and license – don't share it." The same warning appears when you hover over the button.

**What happens:** Chrome downloads a file named "einstellungen-privat-<date>.json" (for example einstellungen-privat-2026-11-29.json). The file name is German ("private settings").

**What's in it:**
- the settings from this page and from the Browser Lister, Tracker (including the addresses of your Google Sheets, if set up), Sales overview, Competitor scanner and CSV Lister, the blacklist, the description template,
- your **sign-in name** (not the password),
- your **keys** (the OpenAI or Claude key),
- the saved competitors.

**What's not in it:**
- your password and the sign-in itself (after loading the file you have to sign in again),
- the **Product database** – it's stored on the server for your account. (The text on the card, "The export contains all settings, the keys and the product database.", is outdated on this point.)
- "Min. stars", "Min. reviews", "Min. stock quantity" and all switches of the Amazon filters (see 16.6),
- server mode (section 13),
- status report, counters, running processes.

**Don't share the file with anyone** – it contains your AI key and, if set up, the addresses of your Google Sheets.

### 16.2 Card "As a file": "Import settings"

1. Click "Import settings".
2. Choose the .json file.
3. Message: "Settings imported (N entries). Please reload open Cash Lister pages (e.g. the Tracker)."
4. Reload open Cash Lister pages, including the Settings page itself (F5).

Error messages: "Invalid settings file." and "The file isn't valid JSON." (wrong file chosen), "Import failed: …".

**The import applies all values from the file; settings that aren't in the file stay as they are.** Your country isn't changed by an import – your account's country always applies.

### 16.3 Loading a file before signing in (on the Dashboard)

If you're not signed in yet (for example on a new computer), the sign-in card on the Dashboard has the area "Setup file" on the right with the button "Load setup file".
- If it's a **setup file from support**, the extension signs you in with it right away: "N settings applied – signing in…". Treat such a file like your password and don't share it.
- If it's your **own export file**, it says: "N settings applied. The file had no sign-in details – please sign in manually." Then sign in normally with "Username" and "Password".

Error messages there: "The file isn't valid JSON.", "This isn't a settings file.", "Import failed: …".

### 16.4 Card "On the server": automatic backup

Note on the card: "for your account · only when signed in". Below it: "When you're signed in, your settings are backed up on the server automatically – without keys and product database."

**How it works:** When you're signed in, the extension backs up your settings about half a minute after your last change. If the server isn't reachable at that moment, it tries again later and at every Chrome start.

**NOT on the server:** your keys (OpenAI, Claude), the values from 16.6, server mode and the saved competitors (those are only in the export file). The Product database is also on the server, but it isn't part of the settings backup.

**No continuous sync between devices:** The backup is a copy for emergencies, not a sync. If something changes on device A, it goes into the backup – but it does **not** arrive on device B by itself. The backup is only fetched automatically after a new installation (or if almost nothing is set up on the device yet), at sign-in. Otherwise you fetch it with "Fetch settings from server" (16.5).

**Status line at the bottom of the card:**
- "Backed up on the server: <date time>"
- "Not backed up on the server yet."
- "… · Applied from server: <date time>" (once after a restore)
- "… · Current settings too large for the backup (… KB, 512 KB allowed) – shorten templates or image templates." → Your settings (usually the description template) are too large; shorten them (section 14.8).
- empty → you're not signed in.

The **Dashboard** also shows the status: today's list has the item "Settings backed up" (for example "Last … on the server", "Not backed up yet", "Server unreachable – retrying" or "Only after sign-in").

**After a new installation** (extension removed and added again, new computer, new Chrome profile), the extension fetches the backup **automatically** after you sign in.

### 16.5 "Fetch settings from server" and "Back up this device to the server"

Below the buttons it says: "“Fetch settings from server” replaces the settings on this device; keys and product database stay."

**"Fetch settings from server":**
1. Click it. "Asking the server…" appears.
2. A confirmation shows the state on the server and on this device: "Apply settings from the server? … The settings on this device will be replaced. Keys (OpenAI etc.) and the product database stay."
3. "OK" → "Applied (N settings). Please reload open Cash Lister pages."
4. Reload open Cash Lister pages, including the Settings page (F5).

**Good to know:** "Replaced" is meant literally. Settings that can be backed up but are missing from the server backup are deleted on this device and are back at their defaults afterwards. Anything that isn't backed up at all (keys, the values from 16.6, server mode) stays unchanged.

Possible answers: "There's no backup on the server for this account yet.", "Not possible: …", "Applying failed."

**Conflict with two devices:** Typical case: you sign in on a second computer that already has its own settings, and the server already holds the backup of another device. Then the extension doesn't back anything up, but shows in the status line:
"Attention: The server has a backup from <date> with N settings from another device. This device has M settings and hasn't been backed up yet. Please decide: "Fetch settings from server" or "Back up this device to the server"."
The Dashboard then reports "Settings: two devices". In addition, the button **"Back up this device to the server"** appears.
- If you want the settings from the other device here → "Fetch settings from server".
- If the settings of **this** device should apply → "Back up this device to the server" → confirm the question ("The backup on the server (… settings from …) will be replaced by this device's … settings. Continue?"). "Backing up…" appears, then the new status. If it says "Backup failed: …", try again later.

Outside such a conflict: whatever was backed up last applies.

### 16.6 What's missing after moving or restoring

After loading the export file or fetching the backup from the server on a **new computer or after a new installation**, check:
1. **AI key** (OpenAI or Claude) – only comes along via the export file, not via the server.
2. **"Min. stars", "Min. reviews", "Min. stock quantity"** – neither exported nor backed up. Enter them again.
3. **The switches of the Amazon filters** – aren't backed up. When you first open the Settings page, the extension derives them from the numbers: if a number above 0 is in the field, the filter counts as **on**. Example: if you had "Max price" 100 with the switch **off**, the filter is **on** afterwards. The same goes for "Max. extended delivery time" with 20.
4. **Server mode** – only applies to the device it was set on; turn it on again on the new computer if needed.
5. **Product database** – nothing to do: after signing in you see the same list as before, because it's stored on the server.
6. **Saved competitors** (Competitor scanner) – only come along via the export file, not via the server.

If you fetch the backup on the **same** computer instead (without a new installation), points 1 to 4 and 6 stay as they were set on this computer.

### 16.7 Step by step: moving to a new computer

1. Old computer: Settings → tab "Backup" → "Export settings". Keep the file safe (don't share it via a public link).
2. New computer: install the extension (as described by support), click the Cash Lister icon – the Dashboard opens.
3. On the Dashboard, in the sign-in card, click "Load setup file" → choose your file.
4. Sign in with "Username" and "Password".
5. Open the Settings page and check the points from 16.6 (Amazon filters, switches, key).
6. On the "eBay & Business Policies" tab, in "Server & Product reservation", click "Check connection" – it should say "OK – signed in as …".
7. In the Chrome profile you work in, sign in at amazon.com (US ZIP code under "Deliver to", currency USD) and at ebay.com (`references/account-and-installation.md`, section 21).

**Without an export file:** Just sign in – the server backup is fetched automatically. Then enter your AI key again and check the points from 16.6. Your Product database is there anyway (it's on the server).

#### Frequently asked questions
- **"The extension suddenly disappeared, and all my settings too – what now?"** – Install the extension again and sign in on the Dashboard. The server backup comes back automatically, and the Product database is on the server. Enter your AI key again (or load your export file).
- **"How often should I export?"** – After bigger changes. The file matters mainly for your AI key and the values from 16.6, which the server doesn't back up.
- **"Can I give my settings to a friend?"** – Not the export file: it contains your key and your sign-in name.

---

## 17. Shipping, payment, returns, item location

- **Browser Lister:** The Settings page has **no** fields for shipping, payment or return policies and no item location for the Browser Lister. The Browser Lister doesn't pick any of these policies itself; whatever eBay prefills in the listing form applies. The only exception in the shipping area: if eBay (on English-language eBay sites such as ebay.com) offers the button "Switch to advanced options", the Browser Lister clicks it. **Not confirmed:** by which rule eBay chooses the prefilled values – check your business policies in your eBay account and test with a listing while "Submit listing automatically" is off.
- **CSV Lister:** has its own fields for the names of the business policies and the location (section 10).

---

## 18. Built-in AI instructions and word lists

The instructions to the AI and the word lists come built into the extension. You can't change them (they're replaced with updates). The one exception is your own title instruction ("Custom prompt for the AI title", section 15.6); the program still adds length and language itself. Good to know:

- **Item specifics by AI** (with "Fill in required item specifics with AI"): The AI should fill in item specifics **only** from details that are in the Amazon product text – no guessing, nothing derived. If there is a list of allowed values, it should only choose from it; if none fits, it should leave the field empty (empty required item specifics are filled in afterwards, see below). Some item specific fields aren't given to the AI at all (on English-language eBay sites such as ebay.com, for example "Brand" and "MPN").
- **Product identifiers:** At the end, the Browser Lister sets the product identifier to "Does not apply" (on ebay.com the UPC). **Not confirmed:** whether this reliably overwrites an identifier value entered by the AI in every category.
- **Category search:** On ebay.com there is no separate AI search term; Cash Lister enters the Amazon title in eBay's product search. Required item specifics that are still empty get "Details In Description".
- **Word list for the built-in word filter:** see section 9.3.

---

## 19. Interactions at a glance

| Setting A | Setting B | What happens |
|---|---|---|
| "% markup" / "Fixed markup ($)" | "Variable prices (by price range)" | If a rule matches, its values apply instead of the two fields. |
| "Prices" card never edited (new installation) | Tracker | Listing uses 120 %, the Tracker reprices without markup. Type the markup in once (section 5.1). |
| "Price ending" (field empty, switch on) | Listing and Tracker | No valid sale price (section 5.3). |
| "Price ending" | calculated price | Rounding up and the ending can push the price slightly below the calculated one (section 5.4). |
| Switch of "Max. extended delivery time" | Listing and Tracker | The switch only works in the Grabber. Listing and Tracker always use the number. |
| "Sold by Amazon only" | "Chinese sellers only" | Exclude each other: at listing, everything fails with "Not a Chinese seller". |
| "Sold by Amazon only" (Settings) | switch "only sold by Amazon" (Amazon search page) | The same value. |
| "Post even with an insertion fee" | "Submit listing automatically" | It only submits by itself if the fee check passed **and** automatic submit is on. |
| "Upload only one image to eBay" | image list in the description template | Only the uploaded images appear. |
| No/invalid AI key | Listing | Products fail, usually with "AI title is empty" (except products with a competitor title). |
| "AI provider" | key and model fields | Only the fields of the selected provider are shown and used. |
| "OpenAI model (for item specifics)" | AI title | With OpenAI, the AI title always uses gpt-4o-mini, whatever is selected. |
| "OpenAI model (for item specifics)" | Item specifics by AI | If OpenAI rejects the selected model, products fail at the item-specifics step although the title works. |
| "Amazon title instead of AI title" | "List as unbranded" | The Amazon title contains the brand – turn off "List as unbranded" (eBay doesn't allow "Unbranded" for branded goods). |
| "Amazon title instead of AI title" | "Custom prompt for the AI title" | With the Amazon title there is no AI title, so the prompt isn't used. |
| Built-in word filter ("CE", "IP", "cert") | HTML code of the description template | Code parts that start like this and are directly followed by a symbol or digit can be cut out. |
| Sign-in (Dashboard) | product reservation, server backup, server mode | All three only work when signed in. Without sign-in, the status line shows (misleadingly) "OFF – no server address set." |
| Export/server backup | Amazon filters | Stars, reviews, stock and the switches are missing from the backup. |
| "Country" (set by your account) | eBay site, Amazon site, title language, identifier, currency, German-only settings | USA → amazon.com and ebay.com, English titles and item specifics, UPC, dollars; VAT, GPSR and "New: Other" hidden. |

---

## 20. Defaults at a glance

| Setting (tab → card) | Default |
|---|---|
| "% markup" (Prices & Listing → Prices) | 120 (entered at installation; type it in once so the Tracker knows it too – section 5.1) |
| "Fixed markup ($)" | 0 |
| "Variable prices (by price range)" | off, no rules |
| "Price ending" | 0.99, switch on |
| "Country" (Prices & Listing → Listing) | set by your account ("USA (amazon.com → ebay.com)") |
| "Submit listing automatically" | on |
| "Ad rate (%)" | 2.3 |
| "Fill in required item specifics with AI" (→ Item specifics (AI)) | on |
| "FBA only" (Product filters → When listing) | on |
| "Chinese sellers only" | off |
| "List as unbranded" | on |
| "Image check against other sellers' listings" | off (fixed threshold) |
| "Max. extended delivery time" (Product filters → Amazon filters) | 20, switch on (once the Settings page has been opened) |
| "Min. stars" | 0, off |
| "Min. reviews" | 0, off |
| "Min. stock quantity" | 0, off |
| "Min price" | 0, off |
| "Max price" | 0, off (no limit) on a new installation |
| "Sold by Amazon only" | off |
| "My list" (Blacklist) | empty |
| "Shipping", "Payment", "Returns", "Item location (city or ZIP code)" (eBay & Business Policies → Business policies) | empty |
| "Post even with an insertion fee" (→ When posting) | off |
| "Upload only one image to eBay" | off |
| "Server address" (→ Server & Product reservation) | empty (empty = built-in address, that's correct) |
| "Create end-listing CSV for duplicates" | off |
| "This device is a server" (→ Server mode) | off |
| "Device name" | "Server" |
| "Description template (HTML)" | empty (= plain description) |
| "AI provider" (AI & Troubleshooting → AI) | "OpenAI (ChatGPT)" |
| "OpenAI API key (for title generation)" | empty |
| "OpenAI model (for item specifics)" | gpt-4o-mini |
| "Claude API key (from platform.claude.com)" | empty |
| "Claude model (for titles and item specifics)" | "Claude Sonnet 5.5 — default · $2 / $10" |
| "Amazon title instead of AI title" | off |
| "Custom prompt for the AI title" | empty (= standard instruction) |
| "Fully load work tabs" (→ Troubleshooting) | off |
| "Dark mode" (Appearance) | off |
| "Language" (Appearance) | "Automatic (by country)" |

---

## 21. Messages and what they mean

Messages related to settings on this page. Most of them appear in the Browser Lister's status report (Browser Lister → "Status report", column "Message").

| Message | Cause (setting) | Section |
|---|---|---|
| "Not listed: eBay charges insertion fees (setting “List even with insertion fee” is off)" | eBay shows an insertion fee, "Post even with an insertion fee" is off | 11.1 |
| "Product contains a blacklisted word: …" | Hit in your blacklist | 9.1 |
| "Not shipped by Amazon (shipping: …)" | "FBA only" on, another shipper | 7.1 |
| "Shipper not recognizable on the product page" | "FBA only" on, shipper not readable (often unavailable) | 7.1 |
| "Not a Chinese seller" | "Chinese sellers only" on | 7.2 |
| "Amazon price too high (filter “Max price”)" / "Amazon price too low (filter “Min price”)" | Amazon price outside the price limits | 8.6 |
| "Product is out of stock" | among other things: delivery longer than "Max. extended delivery time" | 8.2 |
| "Error: Item not available on Amazon" (Tracker; the separate message "Error: Delivery time on Amazon extended" practically never appears) | among other things: delivery longer than "Max. extended delivery time" | 8.2 |
| "Skipped: someone else already offers this Amazon product on eBay (image match, distance N)" | Image check on, image-identical listing from someone else | 7.5 |
| "Product already reserved by another user" | Product reservation: another customer has it | 12 |
| "AI title is empty" | No working AI access | 15 |
| starts with "Not listed: error while filling in the eBay form (step “⏰ KI erstellt die Artikelmerkmale … bitte warten …”)" | Item specifics by AI failed (credit, rate limit, model choice) | 15.1, 15.2 |
| "OpenAI: API key invalid or expired – …" | Key wrong | 15.3 |
| "OpenAI credit used up: …" | No credit at OpenAI | 15.3 |
| starts with "Claude" (for example "Claude: API key invalid or expired – …") | Problem with the Claude key, credit or account | 15.4 |
| "Description couldn’t be written into the eBay editor: Description template is empty (nothing left after the word filter). - listing aborted so it doesn’t go live empty." | Template results in an empty description | 14.6 |
| "Settings missing: … (Settings → eBay & business policies)" | CSV Lister fields empty | 10 |
| "Settings saved" | Click on "Save" | 3 |
| Status line "● Product reservation: OFF – no server address set." | almost always: not signed in | 12.3 |
| "Current settings too large for the backup (… KB, 512 KB allowed) – …" | Settings too large, usually the description template | 14.8, 16.4 |
| "Attention: The server has a backup from … from another device …" | Two devices with different settings | 16.5 |
| Tab title starts with "WARNUNG! LIEFERZEIT VERLÄNGERT - ZUM LISTEN BESTÄTIGEN -" (German: "Warning! Extended delivery time – confirm to list") | Delivery on the Amazon page longer than allowed | 8.2 |
| Tab title starts with "⚠️ BLACKLIST-WORT GEFUNDEN:" (German: "blacklist word found") | Blacklist hit on an Amazon page you opened yourself | 9.1 |

---

## 22. Frequently asked questions (general)

**Where is the small window that opened when I clicked the icon?**
There is none. Clicking the icon opens the Dashboard. All settings are on the Settings page.

**Do I have to press "Save" after every change?**
No, saving is automatic (switches immediately, fields when you leave them, prices while you type). "Save" is a safe way to finish.

**Is there "Reset to defaults"?**
No. The defaults are in section 20; enter them by hand if needed.

**Do the settings apply to all my Chrome profiles?**
No, each Chrome profile has its own settings.

**Are my settings kept if Chrome crashes?**
Yes, they're stored in Chrome and survive a crash. They're only gone if the extension is removed – then the server backup and the export file help.

**I have two computers. Do I have to set everything up twice?**
Not when setting up: if Cash Lister is freshly installed on the second computer, it fetches the server backup the first time you sign in with the same account (without the AI key and without the values from 16.6). After that, though, the computers do **not** sync by themselves: if you later change something on computer A, you fetch it on computer B with "Fetch settings from server" on the "Backup" tab (16.5) – or set it there by hand. The Product database, on the other hand, is always the same for both. In case of a conflict, you decide on the "Backup" tab (16.5).

**Where do I change the country?**
While you're signed in, you can't: your account sets the country ("Set by your account", section 6.1). For another country you need a separate account – ask support.

**Where do I set the prices?**
Tab "Prices & Listing", card "Prices" (section 5).

**Where do I set that only products under $50 are listed?**
Tab "Product filters", card "Amazon filters", "Max price" 50 with the switch on (section 8.6).

**Can I list without AI?**
Only partly: the title can come from Amazon (section 15.5), but the AI still fills in the item specifics (section 6.5).

**How do I switch the interface to English or German?**
Tab "Appearance", "Language" (section 4.1). "Automatic (by country)" shows English for a US account.

**Why don't I see VAT, GPSR or "New: Other" settings?**
Those exist only for German accounts. On ebay.com Cash Lister always lists as "New", without VAT and GPSR details (section 6.1).

**Where do I see my subscription?**
Not on the Settings page, but on the Dashboard in the card "Your subscription". Details are in `references/dashboard.md`, section 14, and in `references/account-and-installation.md`, section 7.

**Can I open the Settings page when I'm not signed in?**
Yes. Changing settings works too. Product reservation, server backup and server mode need the sign-in, though.

---

## 23. Problems and solutions (general)

**A setting "jumps back"**
- Did you leave the field before closing the tab? If not, the entry wasn't saved (section 3).
- Was "Fetch settings from server" clicked on this device? Then the state from the server applies – possibly that of another device with the same account (16.5).
- "Max. extended delivery time" is back at 20? When listing, the extension replaces an empty field or 0 with 20 (8.2).

**The Settings page shows old values**
- Reload the page (F5). The page only reads the values when it opens.

**I can't find an area**
- Click through all seven tabs first (section 4). VAT, GPSR and "New: Other" don't exist on US accounts (section 6.1).

**The interface is in German**
- Tab "Appearance" (German: "Darstellung") → "Language" (German: "Sprache") → "English" or "Automatic (by country)". Reload other open Cash Lister tabs afterwards (section 4.1).

**After an update everything looks different**
- An update keeps your settings. After an update, close Chrome completely once and start it again (or click reload for Cash Lister at `chrome://extensions`), so the new version runs everywhere.
- If really everything is gone, the extension was removed and installed again → sign in on the Dashboard, the server backup comes back; load your export file if needed.

**Many products fail when listing**
- Look at the "Message" column in the status report and find the message in section 21.

**I don't know whether product reservation is working**
- Tab "eBay & Business Policies" → card "Server & Product reservation" → "Check connection" (section 12.4).

**Product reservation shows "OFF – no server address set."**
- Almost always this means: not signed in. Sign in on the Dashboard, reload the Settings page (12.3).

**The title works, but every product fails at the item specifics**
- Check the model choice (15.2) and your credit with the AI provider. As a last resort, turn off "Fill in required item specifics with AI".

**Words are missing from the title or description**
- Built-in word filter (9.3). It can't be turned off.

**Prices are wrong**
- Recalculate with section 5.4. Is "Variable prices" on, and does a rule match? Is the price ending on?
- Does the "Price ending" field contain a number above 0.99, or nothing at all? See 5.3.

**The Tracker reprices my listings to the Amazon price (without markup)**
- The "Prices" card was never edited after installation. Type your markup into "% markup" once (section 5.1); then the Tracker uses your values too.

---

## 24. Small glossary

- **Dashboard** – the start page of Cash Lister. Opens when you click the Cash Lister icon. This is where you sign in.
- **Sidebar** – the bar on the left of the Dashboard and all module pages with the modules; "Settings" is under "System".
- **Tab** – the buttons at the top of the Settings page ("Prices & Listing", "Product filters", …).
- **ASIN** – Amazon's own item number, 10 characters (for example B0ABC12345).
- **Buy Box** – the buying box on the right of the Amazon product page with the price and "Add to Cart". It also shows who sells and who ships.
- **FBA** – "Fulfillment by Amazon": Amazon stores and ships the item, even if another merchant sells it.
- **VeRO** – eBay's program for rights owners; brand companies can have listings with their brands removed. No automatic check in the extension – use the blacklist.
- **SKU / Custom label** – your own item number in your eBay listing. When listing, the extension enters its own identifier there (it ends in "=="). The Tracker and product reservation recognize your listings by it – don't change it.
- **UPC** – barcode number for products in North America (in Europe: EAN). "Does not apply" means: no number given.
- **Insertion fee** – a fee eBay can charge for putting a listing online.
- **Ad rate** – percentage for promoted listings ("Promoted Listings") on eBay.
- **Price ending** – the cents ending of your eBay price, for example .99.
- **Business policies** – templates for shipping, payment and returns saved at eBay.
- **Item specifics** – the details in the eBay form such as Brand, Color, Material.
- **AI provider** – OpenAI or Claude (Anthropic); you use your own key with either.
- **Product Grabber** – the button on Amazon search pages that takes products into your Product database.
- **Product database** – your list of products to be listed; stored on the server for your account.
- **Product reservation** – makes sure two Cash Lister customers don't list the same Amazon product.
- **Status report** – the list in the Browser Lister with the result and message for each product.

---

## 25. What isn't confirmed here

These points couldn't be clarified for sure. Tell the customer honestly that you don't know, and refer them to support:

- **Not confirmed:** which shipping/payment policies eBay prefills for the Browser Lister (section 17).
- **Not confirmed:** how reliably "Chinese sellers only" works on amazon.com (7.2).
- **Not confirmed:** what happens with an empty "Ad rate (%)" or a value below 2 (6.3).
- **Not confirmed:** which message the Browser Lister shows when the "Price ending" field is empty (5.3).
- **Not confirmed:** whether the fee check recognizes every form of eBay's fee display, and how the CSV Lister handles insertion fees (11.1).
- **Not confirmed:** how the model choice affects quality and cost (15.2, 15.4), and how much turning off the AI item specifics saves (6.5).
- **Not confirmed:** whether listing works with no AI key at all (6.5).
- **Not confirmed:** whether an identifier value entered by the AI is reliably replaced by "Does not apply" in every category (18).
- **Not confirmed:** which message eBay shows when a business policy name in the CSV Lister isn't exactly right (10).
- **Not confirmed:** in which categories eBay requires a real identifier (7.4).
- **Not confirmed:** how long the Dashboard keeps showing a server device that has stopped reporting (13).
- **Not confirmed:** further details of the card "Access for Claude (API keys)" (15.7).
- How long a product reservation lasts is deliberately not answered here – refer the customer to support if needed.

---

## 26. New in version 46.0

US accounts only exist in newer versions, so this mainly matters if you used Cash Lister before. What changed with 46.0 compared with older versions:

1. **No small window anymore when you click the icon.** The Dashboard opens instead. You sign in on the Dashboard. You reach the settings via the sidebar on the left ("System" → "Settings").
2. **New design with tabs.** The settings from the old small window are on the "Prices & Listing" tab; export, import and server backup are on the "Backup" tab. "Min price"/"Max price" only exist on the "Product filters" tab.
3. **Dropped:**
   - the button "Standard-List (0.2)" in the Browser Lister (listing without an AI title). There is only "Start".
   - the second price table for "New: Other". One table applies to everything.
   - the field for the allowed image distance. The image check works with a fixed threshold.
   - choosing a scheduled start time at eBay.
   - the long explanation texts on the Settings page (now there are only short gray notes).
   - the automatic solving of security checks; you solve security checks yourself.
   - the old VeRO check – use the blacklist (9.2).
4. **New:** the "Server mode" card (section 13).
5. **CSV Lister for everyone:** All customers see the "Business policies" card and "List as unbranded".
6. **Product database on the server:** It's no longer part of the settings and no longer in the export file. Several devices with the same account see the same list.
7. **Setup file:** loaded on the Dashboard with "Load setup file".
8. **After an update:** restart Chrome completely once (or click reload for Cash Lister at `chrome://extensions`). Your settings are kept.

Added after 46.0: the "Country" field with US accounts, the "AI & Troubleshooting" tab with "AI provider" (OpenAI or Claude), "Amazon title instead of AI title", "Custom prompt for the AI title", the cards "Access for Claude (API keys)" and "Troubleshooting", and the "Appearance" tab with "Dark mode" and "Language".
