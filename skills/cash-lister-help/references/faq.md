# Frequently asked questions – quick answers

The most likely customer questions with a short answer and a pointer to the place where everything is described in detail. Current version: 46.x, US accounts (amazon.com → ebay.com) with the English interface.

**How to use this file:** The answers here are deliberately brief. If the customer's question doesn't fit exactly, or they want to know more, read the section named and answer from there. If an answer says **Not confirmed**, don't pass that point on as fact; say openly that it isn't known for sure and refer the customer to support. If the customer uses old names from version 45.x (popup, Bulk Lister, CSV Tracker, Opti-List, End Price …), section 1 and the glossary help.

File abbreviations (all in the `references/` folder):

| Abbr. | File |
|---|---|
| **Dash** | `dashboard.md` |
| **Acct** | `account-and-installation.md` |
| **Set** | `settings.md` |
| **List** | `listing-on-ebay.md` |
| **Prod** | `finding-products-and-database.md` |
| **Track** | `tracker.md` |
| **Sales/CSV** | `sales-overview-and-csv-lister.md` |
| **Msg** | `messages-and-errors.md` |
| **Glossary** | `glossary.md` |

Numbers after the abbreviation are section numbers (e.g. "Acct 5.8").

## Contents

1. [Switching to version 46.0](#1-switching-to-version-460) (questions 1–14)
2. [Setup and sign-in](#2-setup-and-sign-in) (questions 15–25)
3. [Subscription and payment](#3-subscription-and-payment) (questions 26–40)
4. [Account, costs, access](#4-account-costs-access) (questions 41–46)
5. [Updates, versions, Chrome](#5-updates-versions-chrome) (questions 47–54)
6. [Backing up and moving settings](#6-backing-up-and-moving-settings) (questions 55–59)
7. [Finding products and the Product database](#7-finding-products-and-the-product-database) (questions 60–69)
8. [Listing with the Browser Lister](#8-listing-with-the-browser-lister) (questions 70–87)
9. [Prices](#9-prices) (questions 88–92)
10. [Tracker](#10-tracker) (questions 93–102)
11. [Other modules](#11-other-modules) (questions 103–107)
12. [When nothing else helps](#12-when-nothing-else-helps) (question 108)
13. [US specifics (amazon.com → ebay.com)](#13-us-specifics-amazoncom--ebaycom) (questions 109–118)

---

## 1. Switching to version 46.0

**1. When I click the icon, a whole page opens instead of the small window. Is that right?**
Yes. Since version 46.0 the small window (popup) is gone. Clicking the Cash Lister icon opens the **Dashboard** in its own tab; if it's already open (even in another Chrome window), the click jumps there. The Dashboard stays open like a normal web page.
→ Dash 1, 2; Acct 4

**2. After the update the small window still opens.**
Then Chrome still has the old version loaded, usually because Chrome wasn't closed completely during the update. Close Chrome completely (also at the bottom right in the notification area) and start it again; otherwise click the round arrow ("Reload") on Cash Lister in `chrome://extensions` – in every Chrome profile. Afterwards the Dashboard must open and the bottom of the sidebar must show "Version 46.0" or a higher number (e.g. "Version 46.11"). If it still shows an old number, the update didn't succeed: run `update.bat` again and read its messages.
→ Acct 17, 18 ("The small window opens instead of the Dashboard"); Dash 19

**3. Where do I sign in and out now?**
On the Dashboard. As long as you're not signed in, the sign-in card is at the top with "Username", "Password" and "Sign in", and on the right "Load setup file" (formerly importing settings in the popup's sign-in window). Sign out: click the account button (your name) at the top right → "Sign out".
→ Acct 5, Dash 8, 9

**4. Where do I now set the prices, "End Price", "Domain" and the other fields from the small window?**
In the Settings: sidebar → "Settings" → "Prices & Listing" tab. There they're called "% markup", "Fixed markup ($)", "Price ending" (formerly "End Price"), "Country" (formerly "Domain"; for US accounts it shows "USA (amazon.com → ebay.com)" and is set by your account), "Submit listing automatically" (formerly "Auto Submit Listing"), "Ad rate (%)" (formerly "Promoted Listing Ad Rate") and the switch in the "Item specifics (AI)" card. "Min Price (AutoList)" / "Max Price (AutoList)" are now "Min price" / "Max price" in the "Product filters" tab. "Schedule Listing Time" no longer exists.
→ Acct 20, Set 26

**5. Where did "export settings", "import settings" and the server backup go?**
Settings → "Backup" tab: the "As a file" card ("Export settings" and "Import settings") and the "On the server" card ("Fetch settings from server", and in case of a conflict "Back up this device to the server").
→ Acct 9, 10; Set 16

**6. Where do I find the version number?**
At the very bottom of the sidebar, e.g. "Version 46.11" (formerly at the top of the small window). If the Chrome window is narrow, the sidebar is at the top and the number is hidden – make the window wider or maximize it.
→ Acct 4, Dash 4.4

**7. Where is the Bulk Lister, where is the CSV Tracker?**
Renamed: the Bulk Lister is now called "Browser Lister", the CSV Tracker is called "Tracker". You find both in the sidebar in the "Work" group or as cards on the Dashboard under "Activity". Each module opens in its own tab; if it's already open, the click jumps there.
→ List 4, Track 3, Dash 5

**8. Where are "Opti-List" and "Standard-List (0.2)"? Can I list without AI?**
There's only "Start" now (formerly "Opti-List"). For products from the Product database the AI always writes the title; starting without an AI title ("Standard-List (0.2)") no longer exists. Without a valid OpenAI key such products fail with "AI title is empty". Only finds from the Competitor scanner take the competitor's title.
→ List 5.6, 27

**9. Where are "Schedule Listing Time", "Optimize for slow computers" and the allowed image distance?**
All three have been gone since version 46.0. Listings go online immediately; to spread listing over the day there's the "Timer" in the Browser Lister. On a slow computer, use a smaller number at "Parallel tabs". The image distance for the image check is fixed.
→ List 25, 27; Set 26

**10. My Product database is empty after the update, or it shows "… products are still being transferred to the server".**
Since version 46.0 the Product database is stored per account on the server. On the first start the extension uploads your old list by itself as soon as you're signed in; with a large list that takes a while. Stay signed in and wait. Without signing in, no list is shown ("visible after sign-in"). Products that are already listed according to your Google Sheets or belong to another customer are sorted out in the process.
→ Acct 8, Prod 10.6, Dash 10.2

**11. I suddenly see the CSV Lister. Do I need to be unlocked for it?**
No. Since version 46.0 the CSV Lister is available to all customers (sidebar → "Work" → "CSV Lister" or the "CSV Lister" card on the Dashboard). You can keep using the Browser Lister, even both at the same time.
Before the first run: in the Settings, "eBay & Business Policies" tab, enter the names of your three business policies ("Shipping", "Payment", "Returns") exactly as they appear in Seller Hub, plus the "Item location (city or ZIP code)". Be signed in to ebay.com in the same Chrome profile. Do the first run with just 1 product: if a name doesn't match, eBay rejects it, and rejected products are then gone from the Product database.
→ Sales/CSV B2, B3, B5, B18

**12. Why are the settings now split into tabs?**
New design in version 46.0. The tabs are "Prices & Listing", "Product filters", "eBay & Business Policies", "Description template", "AI & Troubleshooting", "Backup" and "Appearance". The old names and their new counterparts are in Set 26. Your settings are kept during the update. The long explanations are gone; there are only short grey hints. The interface language follows your account's country – English for US accounts; you can change it under "Appearance" → "Language".
→ Set 4, 26

**13. Where is the second price table for "New: Other"?**
It doesn't exist anymore – there's one price table for all conditions. For US accounts "New: Other" doesn't exist at all: items on ebay.com are always listed as "New", and the related switches and the checkbox in the price rules are hidden (see question 113).
→ Set 5.5, 5.6

**14. What do I definitely have to do after the update to 46.0?**
1. Restart Chrome completely – mandatory when coming from 45.x.
2. Click the icon: the Dashboard must open, and the bottom of the sidebar must show "Version 46.0" or higher.
3. Signed in? Otherwise sign in on the Dashboard.
4. Check that the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com". Settings → "Prices & Listing" tab: check the prices. "Product filters" tab: check "Max price" (from older versions it often still says 100).
5. Wait until your old Product database has been transferred.
6. Look at the "Your subscription" card on the Dashboard.
→ Acct 11, 20

---

## 2. Setup and sign-in

**15. How do I install Cash Lister?**
Unzip the package (ideally to `C:\LeckAtakan`), put the setup file next to `update.bat`, open `chrome://extensions` in Chrome, turn on "Developer mode", click "Load unpacked" and choose the `extension` folder. Then click the Cash Lister icon – the Dashboard opens – and sign in with "Load setup file". Don't move the folder afterwards, and leave Developer mode on.
→ Acct 2 (Mac: Acct 3)

**16. How do I sign in?**
Click the Cash Lister icon at the top right in Chrome; the Dashboard opens. The easiest way is "Load setup file" on the right of the sign-in card, then choose your setup file – the extension signs you in right away. Or type "Username" and "Password" and click "Sign in". If it works, the sign-in card disappears, the top shows "Good morning", "Hello" or "Good evening" with your name, and the modules in the sidebar become clickable.
→ Acct 5.2, 5.3; Dash 9.2, 9.3

**17. I click "Sign in", but nothing happens.**
Wait up to 30 seconds. If you get "No response from the background service – please try again.", the background service isn't responding – typical after an update. Close Chrome completely (also at the bottom right in the notification area) and start it again, or click the round arrow on Cash Lister in `chrome://extensions`, then sign in again. If after about 20 seconds you get "Server unreachable (…). Check the address or try again later.": check your internet connection and look in the Settings ("eBay & Business Policies" tab, "Server & Product reservation" card) whether something is entered at "Server address" – unless support told you otherwise, empty the field.
→ Acct 18 ("Signing in does nothing"), Acct 5.4

**18. I get "Wrong name or password."**
Check upper and lower case, and make sure there are no spaces before or after. The safest way is to sign in with "Load setup file". If that doesn't work either, ask support (maybe the password was changed).
→ Acct 5.5

**19. I get "Your version of the extension is outdated …".**
The version that's currently running in the background of Chrome is older than the minimum version. Check the number at the bottom of the sidebar. If it's old: update with `update.bat`, restart Chrome, sign in again – the update program also works with an outdated version. If it's already new: the old background service is still running – restart Chrome completely or click "Reload", in every Chrome profile. **Not confirmed:** which version is currently the minimum version – ask support.
→ Acct 15, Dash 9.8

**20. I forgot my password or want to change it.**
There's no function for that in the extension. The password is in your setup file; only support can change it. After a change you need a new setup file, otherwise the update won't work anymore.
→ Acct 5 (FAQ)

**21. Where do I find the Settings?**
Sidebar on the left → "System" group → "Settings" (also works without signing in). Or right-click the Cash Lister icon → "Options". The page is called "Cash Lister – Settings" and always opens on the "Prices & Listing" tab. Changes are saved automatically as soon as you leave a field; "Save" only confirms.
→ Acct 4, Set 2, 3

**22. What do I need to set up after signing in for the first time?**
In short: check that the bottom of the sidebar shows "Marketplace: amazon.com → ebay.com". Open the Settings. "Prices & Listing" tab: check "% markup" (default after a new installation is 120!) and type a value in once. "Product filters" tab: check the filters, especially "Max price". "AI & Troubleshooting" tab: enter your OpenAI key. For the CSV Lister, fill in the "Business policies" card in the "eBay & Business Policies" tab. "Backup" tab: click "Export settings" once. In your working Chrome profile, set a US ZIP code under "Deliver to" on amazon.com and the currency USD (question 111). On the Dashboard, look at the "Your subscription" card.
→ Acct 11 (full checklist), Acct 21.3

**23. What should be in the "Server address" field?**
Normally nothing. The extension uses the right address automatically. Only change it if support explicitly tells you to.
→ Acct 5.4, Set 12.2, Dash 9.4

**24. Do I also have to be signed in to eBay or Amazon?**
To eBay, yes: the Browser Lister, Tracker and CSV Lister work through your ebay.com sign-in in the **same Chrome profile**. The extension doesn't sign in to eBay by itself. If the eBay sign-in has expired, products usually only time out after 15 minutes with "Timed out: no feedback from the listing for 15 minutes". For US accounts, the same Chrome profile should also be signed in to amazon.com with a US delivery address and dollar prices (question 111).
→ List 3, Track 3, Sales/CSV B4, Acct 21.3

**25. Why are the modules in the sidebar grey?**
You're not signed in, your account is disabled or your subscription is suspended. Which one applies is shown in the box at the bottom of the sidebar ("Not signed in", "Account disabled", "Subscription suspended") and on the Dashboard. Dashboard and Settings always stay clickable.
→ Acct 5.6, 18; Dash 4.2

---

## 3. Subscription and payment

**26. How much does Cash Lister cost?**
$170 per month for your first shop and $60 for each additional shop (e.g. $230 per month for two shops); no German VAT is added. Not included are the OpenAI costs through your own key and fees from eBay, Amazon and other providers. The "Your subscription" card shows your amount under "Monthly". This help doesn't know about individual arrangements – ask support about those.
→ Acct 7.1, Dash 14.3

**27. How do I subscribe?**
1. Support sends you your personal payment link.
2. Open the link and on the "Set up payment" page check the shops, the amount and the day of the first charge, then click "Continue to payment".
3. Add your payment method with the payment provider Stripe.
4. Tick the required checkbox ("I confirm that I am purchasing as a business (not as a consumer) and agree to the Terms of Service of Cash Lister (…).") and complete it.
5. On the Dashboard the "Your subscription" card then shows "set up" or "active".

Only businesses can subscribe. Don't share the payment link.
→ Acct 7.2

**28. From when do I have to pay?**
Your personal payment page shows the day of your first charge (afterwards also the "Your subscription" card at "First charge"). According to the Terms of Service, periods you've already paid under an earlier arrangement aren't charged again.
→ Acct 7.1

**29. Where do I see my subscription?**
At the very bottom of the Dashboard in the "Your subscription" card (only when you're signed in and a subscription is billed for you): marker (e.g. "active", "set up", "Payment due"), status line, "Shops", "Monthly" and, depending on the status, "First charge", "Canceled as of" or "Account active until". If the card is permanently missing although you're paying: restart Chrome completely, otherwise ask support.
→ Acct 7.3, Dash 14.1, 14.3

**30. Where do I get my invoices? How do I change my card or payment method?**
Dashboard → "Your subscription" card → "Manage subscription". The customer portal opens in a new tab; there you get your invoices (as PDF according to the Terms of Service) and change the payment method. According to the Terms of Service, invoices also come by email.
→ Acct 7.4, Dash 14.4

**31. How do I cancel?**
Dashboard → "Your subscription" card → "Manage subscription" → cancel in the customer portal, or by email to the address in the legal notice on https://cash-lister.de. According to the Terms of Service you can do this at any time, effective at the end of the current billing period; until then you keep working normally. The card then shows "canceled" and "Canceled as of" with the date. Amounts paid for the current period aren't refunded pro rata when you cancel normally.
→ Acct 7.7

**32. How do I add a shop or cancel one?**
Not in the customer portal, but by email to support (according to the Terms of Service). Each shop has its own account with its own username; you get the credentials for a new shop from support. The rest of the current period is charged pro rata.
→ Acct 7.7, Acct 5 (FAQ)

**33. The Dashboard says "Payment due" or "Payment overdue". What do I have to do?**
Click "Pay now" in the warning bar at the top and complete the payment on the payment page (e.g. "Pay open invoice", if shown). If a charge didn't go through (card expired, insufficient funds), check or change the payment method in the customer portal ("Manage subscription"). The bar shows until which day your account keeps running without payment ("Without payment, your account will be suspended after …"). If the button is missing, the Dashboard doesn't know your link – ask support.
→ Acct 7.5, Dash 14.2

**34. What does "payment pending" mean?**
A direct debit payment is still being processed; with direct debit it's only certain a few business days after collection whether it went through. You don't have to do anything, just make sure the account has enough funds.
→ Acct 7.3, Dash 18

**35. My subscription is suspended. What does that mean, and how do I get unlocked?**
When suspended, all modules except Dashboard and Settings are grey, sign-in is rejected ("Sign-in rejected: subscription suspended."), "Start" in the Browser Lister doesn't start a run, and `update.bat` can't sign in either. According to the Terms of Service, your account, your backed-up settings and the reservations of the products you already offer on eBay are kept. Here's how to get unlocked:
1. Click "Go to payment page" on the Dashboard (or open your payment link).
2. Complete the due payment.
3. Then sign in again on the Dashboard.
4. If you still get "Sign-in rejected: subscription suspended.", the payment hasn't arrived yet – try again a bit later, otherwise ask support.

**Not confirmed:** how quickly the suspension is lifted after payment (according to the Terms of Service "usually automatically").
→ Acct 7.6, Dash 9.7, 14.6

**36. Can the help lift my suspension, extend a deadline or promise a different price?**
No. Only support decides that. Only the Terms of Service on https://cash-lister.de are legally binding.
→ Acct 7

**37. Can I pause the subscription?**
**Not confirmed:** a pause is described neither in the extension nor in the Terms of Service. Ask support.
→ Acct 7 (FAQ about the subscription)

**38. I lost my payment link.**
If the Dashboard knows it, you'll find it in the "Your subscription" card ("Payment page"), in the warning bar ("Pay now" or "Set up subscription") or when suspended ("Go to payment page"). Otherwise ask support.
→ Acct 7 (FAQ about the subscription)

**39. "Manage subscription" doesn't open anything.**
Read the message next to the button: with "Customer portal opened in a new tab." look for the new tab in the tab bar. With "No subscription set up yet – you can do that on the payment page." set up the subscription first. If "Customer portal unavailable right now – please try again later." keeps coming: restart Chrome completely, otherwise ask support.
→ Acct 7.4, Dash 14.4, 19

**40. Where are the Terms of Service, the privacy policy and the legal notice?**
On the website https://cash-lister.de, linked at the bottom of the page. The version of the Terms of Service that applied when you subscribed is linked in the checkout.
→ Acct 7.8

---

## 4. Account, costs, access

**41. Do I have a balance or credits? Does a listing cost anything?**
No. There's no balance and no credits in the extension; nothing is deducted when listing. You pay the monthly subscription. The AI costs money through your own OpenAI key (OpenAI bills you directly), eBay fees go to eBay. The CSV Lister's daily quota is a daily limit, not a balance.
→ Acct 6

**42. A message says I need a membership for the Tracker. Are there subscription tiers?**
Despite the wording: you're not signed in, your account is disabled or your subscription is suspended. There are no tiers; with an active account and a valid subscription, all modules are available. Check the Dashboard and sign in, then reopen the Tracker via the sidebar.
→ Acct 5.9, 6; Msg 20

**43. Do I need an OpenAI key, and where do I enter it?**
Yes, for all products from the Product database – the title always comes from the AI. Enter it here: Settings → "AI & Troubleshooting" tab → "OpenAI API key (for title generation)". You get a key from OpenAI at platform.openai.com (you need your own account there). It's never backed up to the server – after a new installation enter it again or get it from your export file.
→ Set 15.1, Acct 6

**44. May I sign in with the same account on several computers or Chrome profiles?**
Technically that's intended: the Product database is shared by all devices of an account, and each device gets different products when listing ("In progress"). The extension doesn't show a limit on the number of devices. **Not confirmed:** whether support limits it anyway – ask if in doubt. According to the Terms of Service you may not pass your credentials on to third parties (employees who work for your shops don't count as third parties). The devices' settings don't sync by themselves (section 6).
→ Acct 5 (FAQ), Acct 9

**45. Do I need a separate account for each shop?**
Yes. In the subscription, every shop counts as its own account with its own username; Product database and settings backup apply per account.
→ Acct 5 (FAQ)

**46. What does "Account disabled" mean?**
Support has disabled your account ("This account has been disabled." or "Account disabled – please contact support."). Only support can resolve this. It's something different from a subscription suspension.
→ Acct 6, Dash 9.6

---

## 5. Updates, versions, Chrome

**47. How do I do an update?**
Close Chrome **completely** (also in the notification area at the bottom right), double-click `update.bat` in the program folder (Mac: `update.command`), wait until "Fertig. Chrome jetzt wieder starten." ("Done. Start Chrome again now.") or "Du hast bereits die neueste Version." ("You already have the latest version.") appears – the Windows update window shows these lines in German – then start Chrome, click the icon and check the version number at the bottom of the sidebar. Your settings are kept, the Product database is on the server.
→ Acct 12 (Mac: Acct 13)

**48. How do I know there's an update?**
The extension doesn't show a notice and doesn't update itself. Run `update.bat`; if there's nothing new, the program tells you. **Not confirmed:** how support announces new versions – ask support.
→ Acct 12

**49. After the update nothing works: signing in does nothing, buttons don't react, "outdated" although the new number is shown, or the small window appears.**
The old version is still running in the background. Close Chrome completely and start it again, or click the round arrow in `chrome://extensions` – in **every** Chrome profile that uses Cash Lister. Rule of thumb: after every update, restart Chrome completely.
→ Acct 17, 18

**50. The update window says "Chrome laeuft noch." (Chrome is still running).**
Close Chrome completely (also in the notification area at the bottom right → right-click → "Exit"), then press a key in the window. If that doesn't help: Task Manager (Ctrl+Shift+Esc) → "Details" tab → end all `chrome.exe`. On a Mac, quit Chrome with Cmd+Q and start `update.command` again.
→ Acct 12 ("If Chrome is still running"), Acct 13

**51. The update says "Server nicht erreichbar" (server unreachable), although my internet works.**
Possible causes: VPN, firewall or antivirus software; an old updater (if the top says "Melde an bei …" instead of a line "Server: …", renew the updater once); or your subscription is suspended – on Windows the update program also shows a subscription suspension as "Server nicht erreichbar (…)". Check the Dashboard for "Subscription suspended"; if so, pay first.
→ Acct 12 (messages), 14, 7.6

**52. The update reported a different error.**
With errors before the swap, your folder stays unchanged – just try again. Common causes: Chrome was still running, the setup file is missing or outdated, the folder isn't on drive C:, no internet, an old updater, subscription suspended. The exact message is in the table.
→ Acct 12 ("All messages of the Windows update"), Acct 13, 18

**53. Can I go back to the previous version?**
Yes, as long as the `extension_alt_…` folder is next to `extension`. Careful when going back to 45.x: there the Product database is empty (the products are on the server and are back with 46.0), and the small window appears again. If the old version is too old, the server may reject it. Only go back after checking with support.
→ Acct 16

**54. The extension has suddenly disappeared or is grey.**
Don't click "Remove" too quickly. In `chrome://extensions`, check whether "Developer mode" is on. If the card is grey: turn it on and check whether the `extension` folder is still in its old place. If the card is gone completely: load the extension again and sign in on the Dashboard – the server backup brings your settings back, and the Product database is on the server anyway; enter the OpenAI key again or get it from your export file. **Not confirmed:** why this happens for some customers.
→ Acct 18 ("Extension disappeared")

---

## 6. Backing up and moving settings

**55. Are my settings backed up?**
Yes, automatically per account on the server when you're signed in – but **without** the OpenAI key, without the filters "Min. stars", "Min. reviews", "Min. stock quantity", without the on/off switches of the Amazon filters and without server mode. The Product database is on the server anyway. For a copy including the key, also regularly click "Export settings" (Settings → "Backup" tab). The export file contains your key – don't share it.
→ Acct 9, 10; Set 16

**56. I have two computers. Do the settings sync automatically?**
No. A freshly installed computer gets the server backup on the first sign-in. After that, whatever was backed up last is on the server. If you later change something on computer A, get it on computer B with "Fetch settings from server" ("Backup" tab) or set it there by hand. The Product database, on the other hand, is always the same for both.
→ Acct 9 ("Important with two devices"), Set 22

**57. My settings are gone.**
Check: signed in? Right Chrome profile? Then Settings → "Backup" tab → read the status line; if there's a conflict, decide, otherwise "Fetch settings from server". For the OpenAI key, import your export file. Afterwards reload any open Cash Lister tabs.
→ Acct 18 ("Settings gone"), Acct 9

**58. The "Backup" tab says "Attention: The server has a backup from … Please decide …", or the bell reports "Settings: two devices".**
That's a conflict between two devices. If the server settings are right: "Fetch settings from server". If this device's settings are right: "Back up this device to the server". Until you decide, nothing is overwritten.
→ Acct 9 ("Resolving a conflict"), Set 16.5

**59. How do I move to a new computer?**
On the old computer, click "Export settings". On the new one, install and sign in on the Dashboard with the setup file (the server backup usually brings the settings automatically, the Product database is on the server). Then import the export file in the "Backup" tab so the OpenAI key comes along. Afterwards check "Marketplace: amazon.com → ebay.com" at the bottom of the sidebar, the prices and the Amazon filters, and set the US delivery address and USD on amazon.com in the new Chrome profile.
→ Acct 10 ("Changing computers"), Set 16.7, Acct 21.3

---

## 7. Finding products and the Product database

**60. How do I get products into the Product database?**
Three ways, all only when signed in and with the server reachable: on an Amazon search page, the blue button at the bottom right ("📦 … products → database"); in the seller storefront "📚 Whole store → database"; or in the Product database, paste links or ASINs into the "Add links" card and click "Add to database". For US accounts only amazon.com works.
→ Prod 1, 3, 5, 10.7, 17

**61. The blue button doesn't appear on Amazon.**
It only appears on Amazon search pages with a search term (the address contains `k=`) and in the seller storefront (`me=`) – not on category pages without a search term, brand stores or product pages. On amazon.de pages it's blocked for US accounts.
→ Prod 3.1, 3.7, 17

**62. When importing I get "❌ Please sign in to Cash Lister first – nothing imported." or a "server unreachable" message.**
Since version 46.0 the Product database is on the server; without sign-in or server nothing gets imported. Sign in on the Dashboard or try again later. The sign-in message can also appear when your account is disabled or your subscription is suspended – then check the Dashboard.
→ Prod 3.5, 10.7

**63. Why are many products "reserved by other customers"?**
That's product reservation: another customer added the product first, so the two of you don't list the same product. You can't see which customer it is.
→ Prod 13

**64. Do I see the same products on my two PCs?**
Yes, if both are signed in with the same account. When listing, each device gets different products. The "Sort order" of the Product database applies per device, though. The country comes from your account, so it's the same on all devices.
→ Prod 10.1, 10.15

**65. What does "In progress" mean?**
A lister (on any of your devices, including the CSV Lister) has just taken the product for listing; other devices don't get it during that time. The "In progress" column shows who has it and until when (e.g. "Server-1 until 2:32 PM"). If a device crashes, the product becomes free by itself after that time – with the Browser Lister after about half an hour. If you don't want to wait, you can delete it with "✕" (with a confirmation; only if the device really isn't working on it anymore). **Not confirmed:** whether the server always applies the times exactly like that.
→ Prod 10.9, 10.10

**66. "Delete all" didn't delete everything.**
That's correct: products "In progress" stay ("… products are in progress and stay (can be deleted individually with ✕)."). "Delete all" applies to all devices of your account and can't be undone – if needed, click "Export as TXT" first.
→ Prod 10.11

**67. Why is my Product database getting smaller although I'm not deleting anything?**
Every product a run processes leaves the database – even if listing fails. Failed products are in the "Status report"; if you want to try them again, add the link again. If a run is going on another of your devices or in the CSV Lister, it takes products too.
→ List 6.3, 7.5, 25

**68. How do I add a whole Amazon store?**
Open the seller's storefront (address with `me=`), stay on the **first** results page, check the checkmarks, click "📚 Whole store → database" and wait (at most 30 pages per click). If you don't start on page 1, you lose page 1.
→ Prod 5.2, 5.3

**69. What does the Competitor scanner do?**
It takes the products of an eBay seller and looks for the matching Amazon source by comparing images. For US accounts it takes seller pages on ebay.com and searches on amazon.com. Finds are reserved for you and saved under "Found products" (only in this Chrome profile). The Browser Lister can list them with the competitor's title ("Products from" → "Competitor scanner").
→ Prod 12, 17; List 6.9

---

## 8. Listing with the Browser Lister

**70. How do I list my first products?**
1. Go through the checklist: signed in on the Dashboard, subscription OK, signed in to ebay.com in the same Chrome profile, amazon.com with a US ZIP code and USD, prices set, OpenAI key entered, "Submit listing automatically" on, filters checked.
2. Get products into the Product database (section 7).
3. Open the Browser Lister (sidebar or the "Browser Lister" card on the Dashboard).
4. "Products from" = "Product database"; next to it there must be more than 0 "available".
5. Start small at "How many listings", e.g. 3; "Parallel tabs" at 1; turn "Close error tabs" off for the test.
6. Click "Start".
7. Afterwards open the "Status report" and check a finished listing (title, price, images, description, condition, shipping).
→ List 3, 7.1

**71. "Start" is grey.**
If a run has just ended: reload the page (F5). If the page thinks a run is still going (e.g. after a crash): click "Stop & reset". If the run was paused: use "Resume" to continue.
→ List 5.14, 26

**72. "Start" says "The product database is empty …" or "All … products in the database are in progress right now …".**
Empty: collect products first. All in progress: another device or the CSV Lister currently has all remaining products – wait, check your other devices or collect new products.
→ List 5.6, 6.4; Msg 21

**73. The server is gone – what happens to my run?**
The Browser Lister pauses ("⚠ Server unreachable – Lister paused, it continues on its own") and continues by itself as soon as the server responds again; you don't have to do anything. Without the server it doesn't list anything from the Product database. You can't start a new run from the Product database without the server ("Server unreachable - the product database is on the server. Please start again later.").
→ List 6.5, 5.6

**74. Many products fail with "Amazon price too high (filter “Max price”)", although I didn't set a limit.**
If your settings come from an older version, "Max price" often still says 100 (the small window used to enter this value). Settings → "Product filters" tab → "Amazon filters" card → "Max price": raise the value or turn the switch off.
→ List 9.4, Set 8.6

**75. "Product is out of stock", although the product is available on Amazon.**
Often the delivery time is too long: if it's above "Max. extended delivery time" ("Product filters" tab, default 20 days), the product counts as not in stock. Raise the number – turning off the switch in front of it isn't enough for listing. If the message says "(stock text not recognized: “…”)", the extension doesn't know the availability text on amazon.com; if this happens often with clearly available products, send the quoted text to support.
→ List 9.5, Set 8.2, Msg 24.2

**76. Every product fails with "Timed out: no feedback from the listing for 15 minutes".**
Most common causes: not signed in to ebay.com, "Submit listing automatically" off, eBay shows a security check, or eBay shows an error page. To narrow it down, turn "Close error tabs" off, list one product with "Parallel tabs" at 1 and watch the title of the eBay tab.
→ List 26

**77. Every product fails with "AI title is empty".**
The AI didn't deliver a title: check your OpenAI key, credit and account at OpenAI (Settings → "AI & Troubleshooting" tab). Typical after changing computers, because the key isn't backed up to the server. Without a working AI nothing from the Product database gets listed.
→ List 26, Set 15, Msg 18

**78. What does "Not listed: eBay charges insertion fees (…)" mean?**
eBay showed a fee above 0 in the form, so the product wasn't listed. If you want to list automatically anyway: Settings → "eBay & Business Policies" tab → "When posting" card → turn on "Post even with an insertion fee" (you pay the fees to eBay).
→ List 18.1, Set 11.1

**79. I see "Product already reserved by another user".**
Another customer added the product first; the extension doesn't list it. Pick a different product.
→ List 19, Prod 13

**80. Can I turn off Promoted Listings (ads)?**
Not through the extension. If eBay offers the option, the extension switches it on and sets the rate from "Ad rate (%)" ("Prices & Listing" tab, default 2.3).
→ List 15.5, Set 6.3

**81. Why is the brand always "Unbranded", and what's the strange string in the Custom label?**
The Browser Lister always enters "Unbranded" as the brand. The Custom label (SKU) contains a Cash Lister identifier (it ends in "=="). The Tracker and product reservation recognize your listing by it – **don't change it**.
→ List 13, 25

**82. Will a toy warning appear in my descriptions?**
Not for US accounts – Cash Lister doesn't add a toy warning on ebay.com.
→ List 11.3, 29

**83. Why are words like "Original", "Premium" or "CE" missing from the title or description?**
A built-in word filter removes certain advertising, certification and warranty terms when listing – the product is still listed. The list is fixed and can't be changed.
→ Set 9.3; List 10.4

**84. How do I prevent certain brands from being listed (e.g. because of VeRO)?**
There's no automatic VeRO check. Add the brands to your blacklist: Settings → "Product filters" tab → "Blacklist" card → "My list", one entry per line. Hits are skipped when listing ("Product contains a blacklisted word: …"). Listings that are already online aren't checked afterwards.
→ Set 9.1, 9.2

**85. How do I list failed products again?**
There's no "retry" button. Open the "Status report", fix the cause shown in the "Message" column, copy the link from the "Amazon link" column, paste it in the Product database at "Add links", click "Add to database" and start a new run.
→ List 7.5

**86. How many "Parallel tabs" should I use, and may I close Chrome during a run?**
**Not confirmed:** there's no recommended number. More at the same time is faster but puts more load on your computer, Amazon, eBay and your OpenAI account. Keep Chrome and the Browser Lister tab open during the run – if they're closed, nothing continues, not even with the timer.
→ List 5.5, 5.13, 25

**87. How do I spread listing over several days?**
With the "Timer" card in the Browser Lister: turn on "Timer on" and at "then pause … hours, then continue" enter e.g. 24. The number at "How many listings" is then the amount per round. Chrome and the tab must stay open.
→ List 5.13, 7.2

---

## 9. Prices

**88. Where do I set the markup, and how does the extension calculate?**
Settings → "Prices & Listing" tab → "Prices" card. Selling price = Amazon price + Amazon price × "% markup" ÷ 100 + "Fixed markup ($)". If "Price ending" is on (default 0.99), the price is rounded up to the next whole dollar and set to the ending. Example: $18.40 + 30% + $2 = $25.92 → $25.99. The extension doesn't factor in eBay fees. The same calculation applies when listing and in the Tracker. For US accounts all amounts are dollars; nothing is converted.
→ Set 5.4, List 15

**89. Does a price change affect my listings that are already online?**
Not by itself. Existing listings only get new prices when the Tracker reprices them and uploads the changes.
→ Track 10, Set 5.6 (FAQ)

**90. The Tracker reprices to the Amazon price without a markup.**
After a new installation, the price setting is only fully saved once you type something in the "Prices" card. Until then only listing uses the 120%, the Tracker uses no markup. Type your value into "% markup" again (even if it's already there), then reload the Tracker tab.
→ Set 5.1, Track 10

**91. How do I set different markups depending on the price?**
Turn on "Variable prices (by price range)", add rows with "Rule" and always fill in both the "from" **and** the "to" amount. The first matching rule counts; if none matches, the values at the top of the card apply.
→ Set 5.5

**92. I don't want the .99 ending.**
Turn off the switch next to "Price ending" – don't empty the field (an empty field doesn't produce a valid price). Only enter values from 0 to 0.99 in the field.
→ Set 5.3

---

## 10. Tracker

**93. What does the Tracker do?**
It gets the list of your active eBay listings, checks the Amazon page for each one (available? shipped by Amazon? price?), calculates your eBay price with the markups from the Settings, and at the end of every complete run automatically uploads price and quantity changes to eBay. For US accounts it checks on amazon.com and uploads to ebay.com. Products that can no longer be bought are set to quantity 0 or ended. It doesn't touch titles, images or descriptions; it only works on listings that Cash Lister created.
→ Track 1

**94. How do I do a Tracker run?**
1. Sidebar → "Tracker".
2. "Filters" card: "Supplier" = "Amazon"; at "eBay site" it shows "Country: USA".
3. Check the "Upload settings" (e.g. "Set quantity to 0" or "End listing", "Fixed quantity").
4. Click "Load listings from eBay" and wait until a number shows at "Report:".
5. Enter "0" at "Start at item".
6. "Start run". At the end the changes are uploaded automatically.

For the very first run, click "Pause" after a few dozen items and check the preview in the "Upload settings" window.
→ Track 21.1, 21.2, 28

**95. Where are "Get Listings From Ebay", "Update Listings", "Export CSV" and "Retry Failed Listings"?**
"Get Listings From Ebay" is now called "Load listings from eBay". The other buttons have been gone since version 45.5: uploading happens automatically at the end of every complete run (the checkbox to turn it off is gone since 46.0), and the Tracker rechecks "ERROR_503" rows by itself when continuing.
→ Track 26

**96. "Start run" is grey.**
Either no listings have been loaded yet, or a run has just finished. Click "Load listings from eBay" – afterwards "Start run" is clickable again.
→ Track 7.7

**97. The Tracker only checks the last few listings.**
"Start at item" was still at the number from the last run. Enter "0" by hand before every complete run.
→ Track 7.4

**98. "Upload to eBay failed: unknown" – was really nothing uploaded?**
Often it was. The Tracker only waits 90 seconds for the confirmation; the upload usually goes through anyway. Check the upload page in eBay Seller Hub (`/sh/reports/uploads` on ebay.com) before you repeat anything.
→ Track 12.4

**99. What do "⏳ Hold on!" and "⛔ Emergency stop" mean?**
"Hold on!" (formerly "Hold Tight!"): Amazon is blocking briefly or pages don't load – the Tracker waits 120 seconds and then continues by itself. "Emergency stop": 200 items in a row counted as not buyable, or of at least 200 rated items more than 70% had no "Success"; the run stops and uploads nothing, so healthy listings aren't set to 0 en masse. For US accounts the emergency stop also comes right away if amazon.com shows no US delivery address or no dollar prices (question 112). Both are protections, not defects.
→ Track 16, 28

**100. Many rows say "Error: Item not available on Amazon", although the products are available.**
Check "Max. extended delivery time" in the Settings (a delivery time that's too long counts as not available), check that amazon.com in the Tracker profile shows a US delivery address and dollar prices, and open a few links yourself. For the first run, pause before the end and check the preview.
→ Track 9.2, 23, 28; Msg 21

**101. Is a listing ended if Amazon isn't reachable right now?**
No. Fetch problems (block, timeout, internet down) don't change anything. Only if the Tracker has read the page and found "not buyable" is the listing set to 0 or ended, depending on the setting. That almost every status starts with "Error: " doesn't mean something is broken.
→ Track 9.2, 22; Msg 15.3

**102. Does the Tracker tab have to stay open? Does it keep running if the server is gone?**
The Tracker tab and Chrome must stay open, the Dashboard doesn't have to. If the sidebar shows "Server unreachable", the Tracker still checks and uploads; only the product reservation sync then reports an error.
→ Track 3, 22

---

## 11. Other modules

**103. What is the CSV Lister, and how is it different from the Browser Lister?**
The CSV Lister takes products from the same Product database, builds **one file** from them and uploads it itself in eBay Seller Hub; afterwards it fetches eBay's result. The Browser Lister, on the other hand, fills in the eBay form in the browser for each product. For US accounts the CSV Lister uses the ebay.com upload template, enters "Unbranded" as the brand and a UPC (without a number: "Does not apply"), and avoids eBay Motors categories. It needs the "Business policies" card (Settings → "eBay & Business Policies" tab) and has a daily quota. Both can run at the same time.
→ Sales/CSV B1–B5, B21

**104. What's the daily quota, and can it be raised?**
That's how many products you may process per day with the CSV Lister (shown next to "Products": "… of … left today"), for all your devices together; it's free again after midnight. Every product that's started counts. Support sets the amount and decides whether it can be raised.
→ Sales/CSV B8

**105. What is the Sales overview (product overview)?**
It imports your eBay active listings report and orders reports and shows which listings haven't sold anything for a long time (slow sellers, with "Create end CSV for selected") and how long it takes until the first sale. You get the reports in the "Reports" tab with "Get" or "Choose file". Open it: sidebar → "Analyze" → "Sales overview". For US accounts the active listings report and orders report from ebay.com work; the traffic report and "End worst listings" don't yet (question 117). Careful: "product overview" can also mean the Product database – ask if in doubt.
→ Sales/CSV A1, A6, A7, A13

**106. I see "format checked …" in my messages. What does that mean?**
There's no description for this check – please contact support with questions.
→ Msg 10.5

**107. What is a server device ("Server mode")?**
Another computer with Cash Lister (e.g. a rented server) on which the Tracker or Browser Lister runs. If you turn on "This device is a server" there in Settings → "eBay & Business Policies" tab → "Server mode" card, the Dashboard of your other devices shows what's running there and counts it in "Listed today". The device must be signed in with the same account.
→ Dash 13, Set 13

---

## 12. When nothing else helps

**108. What should I send to support?**
1. Version (at the very bottom of the sidebar, e.g. "Version 46.11")
2. Which page or area (for the Settings, also the tab)
3. What you did, step by step
4. The exact wording of the message or a screenshot – without passwords, keys or payment details in the picture
5. Roughly when it happened
6. Whether you've already restarted Chrome completely or reloaded the extension in `chrome://extensions`

Support's contact details are also in the legal notice on https://cash-lister.de.
→ Msg 21 ("A message isn't listed here"), Acct 18

---

## 13. US specifics (amazon.com → ebay.com)

Only applies to newer versions: the bottom of the sidebar then shows a line "Marketplace: …".

**109. Can I buy on amazon.com and sell on ebay.com with Cash Lister?**
Yes, with a **US account**. The country belongs to your account and is set by support. The bottom of the sidebar then shows "Marketplace: amazon.com → ebay.com". Whether and how you get a US account is up to support.
→ Acct 21

**110. How do I switch to USA in the Settings?**
You can't do it yourself: when you're signed in, the "Country" field (formerly "Domain") is only a display with the hint "Set by your account". Only support can change it. After that the extension picks up the country by itself. If the sidebar still shows the old country, reload the Dashboard or sign out and in again.
→ Acct 21.2, Set 6.1

**111. What do I have to set up on Amazon and eBay?**
In the Chrome profile where the Listers and the Tracker run: signed in to amazon.com, a US ZIP code at the top left under "Deliver to", and the currency USD under "Language & Currency". Cash Lister assumes you shop with Prime. Also be signed in to ebay.com in the same profile.
→ Acct 21.3

**112. The Lister or Tracker stops right away: "amazon.com doesn’t deliver to a US address …" or "amazon.com shows prices in euros instead of dollars …" (in the Tracker as an emergency stop).**
amazon.com in this Chrome profile doesn't show a US delivery address or doesn't show dollar prices. Set the delivery address or the currency on Amazon, open a product page on amazon.com to check, then start again. Because of this, no product is taken from the Product database and no listing is set to 0.
→ Msg 24.1, Track 28, List 29

**113. Where did VAT, GPSR and "New: Other" go in the Settings?**
For US accounts these settings are hidden. On ebay.com Cash Lister always lists in the condition "New", without VAT information and without GPSR details. Anything set there earlier stays saved but has no effect on ebay.com.
→ Set 6.1

**114. The Settings show "$". Does Cash Lister convert euros to dollars?**
No. For US accounts all amounts are dollars: markups, price rules and the price limits "Min price" / "Max price". Nothing is converted.
→ Acct 21.4

**115. My amazon.de links don't end up in the Product database.**
For a US account the Product database only accepts products from amazon.com. Links from amazon.de are rejected with "… belong to amazon.de – not added …", and on amazon.de search pages the "→ database" button is blocked. Search for the products on amazon.com.
→ Prod 17

**116. Can I sell in Germany and the USA with one account?**
No, each account has exactly one country. For both countries you need one account each, ideally with a separate Chrome profile per country. Whether you get a second account is up to support.
→ Acct 21.2

**117. Does the Sales overview work with ebay.com?**
Partly: the active listings report and the orders report from ebay.com work. The traffic report and "End worst listings" don't work for ebay.com yet. This help doesn't know for sure when they'll come – ask support.
→ Sales/CSV A13

**118. Is Cash Lister available in English? And what does the subscription cost for a US account?**
Yes. In newer versions the interface switches to English automatically for US accounts. You can change it under Settings → "Appearance" tab → "Language" ("Automatic (by country)", "Deutsch", "English"); tabs that are already open switch after a reload. Older versions only have a German interface – then update. Titles and item specifics are always written in English by the AI for US accounts. The update window of `update.bat` shows its lines in German. The subscription costs $170 per month for the first shop and $60 for each additional shop, with no German VAT added (question 26).
→ Acct 21.4, Acct 7
