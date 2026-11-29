# Getting started, account, subscription, installation and updates

This section explains how to install Cash Lister, how to sign in and out on the Dashboard, what your account and your subscription are about, how to back up and restore your settings and how to update the extension. The Dashboard itself (key figures, Activity, “Today” checklist, bell) is described in the Dashboard section (`references/dashboard.md`), each individual setting in the Settings section (`references/settings.md`).

> Note for the assistant: Everything here reflects the current version of the extension as US customers see it (English interface, account country USA). Passages marked **Not confirmed:** are open points. Tell the customer honestly that you don't know for sure and refer them to support. Don't make anything up. Answer questions about prices, subscription and contract only with what's in section 7; only the Terms of Service linked on the customer's payment page are legally binding.

## Contents

1. [Overview: what Cash Lister consists of](#1-overview-what-cash-lister-consists-of)
2. [Installing on Windows (first setup)](#2-installing-on-windows-first-setup)
3. [Installing on a Mac](#3-installing-on-a-mac)
4. [Finding the Dashboard, the settings and the version number](#4-finding-the-dashboard-the-settings-and-the-version-number)
5. [Signing in, staying signed in, signing out](#5-signing-in-staying-signed-in-signing-out)
   - [5.1 What you see when you're not signed in](#51-what-you-see-when-youre-not-signed-in)
   - [5.2 Signing in with name and password](#52-signing-in-with-name-and-password)
   - [5.3 Signing in with the setup file](#53-signing-in-with-the-setup-file)
   - [5.4 The Server address field](#54-the-server-address-field)
   - [5.5 All sign-in messages](#55-all-sign-in-messages)
   - [5.6 Where you see whether you're signed in](#56-where-you-see-whether-youre-signed-in)
   - [5.7 Staying signed in](#57-staying-signed-in)
   - [5.8 Signing out](#58-signing-out)
   - [5.9 Messages elsewhere that mean “not signed in”](#59-messages-elsewhere-that-mean-not-signed-in)
6. [Account, activation, costs, product reservation](#6-account-activation-costs-product-reservation)
7. [Subscription and payment](#7-subscription-and-payment)
   - [7.1 Prices and process at a glance](#71-prices-and-process-at-a-glance)
   - [7.2 Payment link and starting the subscription](#72-payment-link-and-starting-the-subscription)
   - [7.3 The “Your subscription” card on the Dashboard](#73-the-your-subscription-card-on-the-dashboard)
   - [7.4 “Manage subscription”: the customer portal](#74-manage-subscription-the-customer-portal)
   - [7.5 Warnings when a payment is due](#75-warnings-when-a-payment-is-due)
   - [7.6 Subscription suspension: what happens and how it ends](#76-subscription-suspension-what-happens-and-how-it-ends)
   - [7.7 Canceling, changing shops, end of contract](#77-canceling-changing-shops-end-of-contract)
   - [7.8 Website with terms, privacy policy and legal notice](#78-website-with-terms-privacy-policy-and-legal-notice)
8. [Product database: now per account on the server](#8-product-database-now-per-account-on-the-server)
9. [Settings backup on the server](#9-settings-backup-on-the-server)
10. [Exporting and importing settings as a file](#10-exporting-and-importing-settings-as-a-file)
11. [First steps after signing in (checklist)](#11-first-steps-after-signing-in-checklist)
12. [Updates on Windows](#12-updates-on-windows)
13. [Updates on a Mac](#13-updates-on-a-mac)
14. [Renewing the updater once](#14-renewing-the-updater-once)
15. [Minimum version: when your version is too old](#15-minimum-version-when-your-version-is-too-old)
16. [Going back to the previous version](#16-going-back-to-the-previous-version)
17. [Closing Chrome properly and refreshing the background service](#17-closing-chrome-properly-and-refreshing-the-background-service)
18. [Problems and solutions (collection)](#18-problems-and-solutions-collection)
19. [What this help doesn't know for sure](#19-what-this-help-doesnt-know-for-sure)
20. [New in version 46.0](#20-new-in-version-460)
21. [Your US account (amazon.com → ebay.com)](#21-your-us-account-amazoncom--ebaycom)

---

## 1. Overview: what Cash Lister consists of

Cash Lister is a Chrome extension for listing Amazon products on eBay and keeping price and quantity in sync. It consists of several parts:

| Part | Where you find it | What it's for |
|---|---|---|
| **Dashboard** (“Cash Lister – Dashboard”) | Click the Cash Lister icon at the top right in Chrome | Start page: signing in and out, overview of the day, “Your subscription” card, notifications. Described in the Dashboard section (`references/dashboard.md`). |
| **Sidebar** | On the left of the Dashboard, the settings and the module pages | Opens all modules; at the bottom it shows connection, sign-in and the version number |
| **Settings** (“Cash Lister – Settings”) | Sidebar → “Settings” (group “System”) | All settings in seven tabs, including “Prices & Listing”, “Backup” and “Appearance” |
| **Modules** (each in its own tab) | Sidebar or cards on the Dashboard | Product database, CSV Lister, Browser Lister, Tracker, Sales overview, Competitor scanner |
| **Helpers on Amazon and eBay pages** | Appear on the pages by themselves | Work in the background while listing and while collecting products |
| **Background service** | Invisible | Handles sign-in, listing, the Tracker, the backup and the connection to the server |
| **Update program** | In the program folder next to the `extension` folder (`update.bat`, on a Mac `update.command`) | Gets new versions |

The former small window (popup) that opened when you clicked the icon no longer exists since version 46.0. Its settings are now in the settings on the “Prices & Listing” tab, its backup buttons on the “Backup” tab, and signing in is done on the Dashboard (see [section 20](#20-new-in-version-460)).

Good to understand:

- **Your settings are stored in Chrome, not in the folder.** The `extension` folder only contains the program. Chrome stores settings, keys (e.g. your OpenAI key) and your sign-in in the respective Chrome profile. That's why they survive an update.
- **Since 46.0 the product database is stored on the server, per account.** All devices and Chrome profiles signed in with the same account see the same list (see [section 8](#8-product-database-now-per-account-on-the-server)).
- **Each Chrome profile is separate.** If you have several Chrome profiles, each has its own settings and its own sign-in. For the settings backup, each profile counts as a separate “device”.
- **The extension doesn't remove itself.** It can't delete itself from Chrome.

---

## 2. Installing on Windows (first setup)

You get two things from support:

1. the **package** (a ZIP file) with the program folder. In the package this folder is called `CashLister` (older packages: `LeckAtakan`; you don't need to rename it),
2. your **setup file**. It's called `zugang.json` or `cash-lister-einrichtung-<your username>.json` (older files: `leck-atakan-einrichtung-<your username>.json`). All of these names work; you don't need to rename anything. The file contains your username and your password, **don't share it**.

### What it must look like in the end

```
CashLister\
   update.bat        <- use this to update
   update.ps1        <- belongs to it, don't delete
   LIESMICH.txt      <- readme (in German)
   zugang.json       <- your setup file (or cash-lister-einrichtung-<name>.json)
   extension\        <- THIS folder is loaded in Chrome
```

`update.bat` sits **next to** the `extension` folder, not inside it.

### Step by step

1. Create a folder, preferably directly on drive C:, for example `C:\CashLister`.
2. Extract the package there so the structure looks like above. Important: really extract it (right-click the ZIP → “Extract All…”), don't just look inside the ZIP.
3. Put your setup file in the program folder, i.e. next to `update.bat`.
4. In Chrome, open the address `chrome://extensions`.
5. Turn on **“Developer mode”** at the top right.
6. Click **“Load unpacked”** and select the **`extension`** folder (the folder that contains the file `manifest.json`, not the program folder above it).
7. The “Cash Lister” card appears. Click the puzzle icon at the top of Chrome and pin Cash Lister so the icon is always visible.
8. Click the Cash Lister icon. The **Dashboard** opens in a new tab and shows the sign-in area. On a brand-new installation it's still in German until your first sign-in (see [section 5.1](#51-what-you-see-when-youre-not-signed-in)). The easiest way to sign in is **“Load setup file”** – in German “Einrichtungsdatei einlesen” (see [section 5.3](#53-signing-in-with-the-setup-file)).
9. Then go through the checklist in [section 11](#11-first-steps-after-signing-in-checklist).

### Important rules after installing

- **Don't move or rename the `extension` folder** (and not the program folder above it either). Chrome remembers where it is. If Chrome can't find it anymore, the extension can't start.
- **Leave Developer mode turned on.** Extensions loaded unpacked need it.
  **Not confirmed:** whether, and from which Chrome version on, Chrome turns off such extensions by itself when Developer mode is off. Leaving it on is the right thing to do in any case.
- **Never click “Remove” in `chrome://extensions`** if you want to keep your settings. “Remove” deletes all settings, keys and the sign-in of this extension in Chrome. (The product database has been on the server since 46.0 and isn't affected.) The circular arrow (reload) and the on/off switch, on the other hand, don't delete anything.

### Installation FAQ

**Do I have to rename the setup file?**
No. `zugang.json` and `cash-lister-einrichtung-<name>.json` (as well as the older `leck-atakan-einrichtung-<name>.json`) are all recognized, both by the update program and by “Load setup file” on the Dashboard.

**What do I still need the setup file for after signing in?**
The update program uses it to sign in to the server and get new versions. That's why it has to stay next to `update.bat`.

**Can I put the folder somewhere else, e.g. on drive D: or a USB stick?**
Better not. A folder on C: is recommended, e.g. `C:\CashLister`. The update program first extracts new versions into Windows' temporary folder (normally on C:) and then moves them into your folder. If your folder is on a different drive, this last step can fail (message “ERROR: Could not put the new version in place. The old version has been restored.”).

**My package contains a “Relay” folder. Do I need it?**
No. The current extension doesn't use it; the Tracker works in the browser only. Just leave it; it doesn't get in the way. On a Mac, the program in it can't be started anyway.

**Is it a problem if my folder is on the Desktop or in “Documents”?**
**Not confirmed:** Some customers had the problem that the extension disappeared. A possible, but unproven, cause is programs that move or sync the Desktop or “Documents” (e.g. OneDrive), or antivirus programs. A separate folder directly on C: such as `C:\CashLister` is the safe choice.

**Does anything open by itself after installing?**
No. You open the Dashboard by clicking the Cash Lister icon.

### Installation problems and solutions

| Problem | Solution |
|---|---|
| Chrome reports when loading that the manifest file is missing | You chose the wrong folder. Choose the `extension` folder that directly contains `manifest.json`. If the `extension` folder contains another `extension` folder, the package was extracted twice: use the inner one or clean up the structure before loading. |
| The “Load unpacked” button is missing | “Developer mode” at the top right of `chrome://extensions` is off. Turn it on. |
| The icon isn't visible | Puzzle icon at the top right in Chrome → click the pin next to “Cash Lister”. |
| Nothing happens when you click the icon | See [section 18](#18-problems-and-solutions-collection), “Clicking the icon does nothing”. |
| A small window opens instead of the Dashboard | Chrome still has an older version loaded. Restart Chrome completely or reload the extension ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)). |

---

## 3. Installing on a Mac

The extension itself runs on a Mac exactly as on Windows. Only the update program is different: instead of `update.bat` there's `update.command`. Mac customers get this file from support separately (often packed in a ZIP file such as `update-mac.zip`). You can simply leave `update.bat` and `update.ps1` on the Mac; they don't do anything there.

### What it must look like

```
CashLister/
   update.command    <- use this to update
   zugang.json       <- your setup file (or cash-lister-einrichtung-<name>.json)
   extension/        <- THIS folder is loaded in Chrome
```

### Step by step

1. Create a folder, e.g. `CashLister` in your user folder.
2. Extract the extension there into the subfolder `extension`.
3. Put your setup file next to it.
4. Put `update.command` next to it (next to `extension`, not inside). If you received a ZIP file: double-click to extract it and drag `update.command` to this place.
5. In Chrome: `chrome://extensions` → turn on “Developer mode” → “Load unpacked” → choose the `extension` folder.
6. Pin Cash Lister, click the icon and sign in on the Dashboard (see [section 5](#5-signing-in-staying-signed-in-signing-out)).
7. Make `update.command` ready to use once (see [section 13](#13-updates-on-a-mac)).

On a Mac too: don't move or rename the `extension` folder, leave Developer mode on, never click “Remove”.

---

## 4. Finding the Dashboard, the settings and the version number

### Opening the Dashboard

- **Clicking the Cash Lister icon** at the top right in Chrome opens the Dashboard (“Cash Lister – Dashboard”) in its own tab. If the icon isn't visible: puzzle icon → “Cash Lister”.
- **If the Dashboard is already open**, the click doesn't open a second tab but jumps to the open Dashboard tab, even in another Chrome window.
- The Dashboard stays open like any other web page. It doesn't close when you click somewhere else (unlike the former popup).
- What the Dashboard shows in detail is in the Dashboard section (`references/dashboard.md`).

### The sidebar

The same sidebar is on the left of the Dashboard, the settings and the module pages:

- at the top the logo with “Cash Lister” and “Listing & Tracking”,
- group **“Work”**: “Dashboard”, “Product database”, “CSV Lister”, “Browser Lister”, “Tracker” (all customers see the CSV Lister since 46.0),
- group **“Analyze”**: “Sales overview”, “Competitor scanner”,
- group **“System”**: “Settings”,
- at the bottom a box with the connection and sign-in status (see [section 5.6](#56-where-you-see-whether-youre-signed-in)),
- at the very bottom the **version number**, e.g. “Version 46.11”.

**Modules open in their own tab.** Clicking a module opens it in a new tab. If it's already open, the click jumps to that tab instead of opening it a second time. When you're not signed in, all modules except “Dashboard” and “Settings” are gray and can't be clicked.

### Opening the settings

- Sidebar → **“Settings”**. This also works when you're not signed in.
- Or right-click the Cash Lister icon → “Options”.
- Or `chrome://extensions` → “Details” on “Cash Lister” → “Extension options”.

The page is called “Cash Lister – Settings” and has seven tabs: **“Prices & Listing”** (selected when it opens), **“Product filters”**, **“eBay & Business Policies”**, **“Description template”**, **“AI & Troubleshooting”**, **“Backup”** and **“Appearance”**. The individual settings are explained in the Settings section (`references/settings.md`). The “Backup” tab and the “Server & Product reservation” card on the “eBay & Business Policies” tab are explained in this file ([section 6](#6-account-activation-costs-product-reservation), [9](#9-settings-backup-on-the-server) and [10](#10-exporting-and-importing-settings-as-a-file)); the “Language” setting on the “Appearance” tab in [section 21.4](#214-amounts-and-language).

Saving happens by itself: the top of the page says “… every change is saved as soon as you leave the field”. The **“Save”** button at the bottom only confirms this (message “Settings saved”); you don't have to press it. The last selected tab isn't remembered: after reloading, the page is on “Prices & Listing” again.

### The version number

- It's **at the bottom of the sidebar**, e.g. “Version 46.11” (it used to be at the top of the small window).
- It shows which version Chrome has loaded. After an update, that's your first check.

### Right-clicking the icon

When you right-click the Cash Lister icon, Chrome shows a menu. The top entry is “Cash Lister”; it opens the Cash Lister website (https://cash-lister.de). “Options” in this menu opens the settings.

---

## 5. Signing in, staying signed in, signing out

Since 46.0 you sign in on the **Dashboard**. Without signing in, all modules are locked (gray in the sidebar). The Browser Lister, the Tracker, the product database, listing on Amazon pages and product reservation only work when you're signed in. You can open the Dashboard and the settings without signing in.

### 5.1 What you see when you're not signed in

At the top of the Dashboard it says “Welcome to Cash Lister”, below that the date and “not signed in”. In the account button at the top right there's a question mark and “Not signed in”. Clicking this account button puts the cursor into the sign-in form.

Below that is the sign-in card. It has two columns:

**Left:**
- Heading “Not signed in” and the text “Sign in with your account. This page then fills in on its own.”
- Field “Username”
- Field “Password”
- Button “Sign in”
- below that a status line. “Signing in…” and error messages (in red) appear here.

**Right (heading “Setup file”):**
- Text “Got a file from support? It brings your settings and account along and signs you in right away.”
- Button **“Load setup file”** with a status line below it
- at the very bottom a collapsed entry **“Server address (only change when told to)”**. When expanded, it shows a field with the gray placeholder “set automatically”.

The card also appears when your account is disabled (heading “Account disabled”) or your subscription is suspended (heading “Subscription suspended”, see [section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)).

**Very first sign-in on a new installation (or in a new Chrome profile):** Until you've signed in once, Cash Lister doesn't know your account's country, so everything is still in German. The card then shows: heading “Nicht angemeldet” (Not signed in), fields “Benutzername” (Username) and “Passwort” (Password), button “Anmelden” (Sign in), on the right “Einrichtungsdatei” (Setup file) with the button “Einrichtungsdatei einlesen” (Load setup file) and the entry “Server-Adresse (nur auf Ansage ändern)” (Server address – only change when told to). Messages during this first sign-in can also be German, e.g. “Melde an …” (Signing in…) or “Name oder Passwort falsch.” (Wrong name or password.). As soon as your US account is signed in, the Dashboard switches to English by itself; tabs that were already open switch after you reload them (see [section 21.4](#214-amounts-and-language)).

### 5.2 Signing in with name and password

1. Click the Cash Lister icon. The Dashboard opens.
2. Enter your username under “Username” and your password under “Password”. You get both from support. They're also in your setup file.
3. Click “Sign in” or press Enter. The button briefly turns gray and below it says “Signing in…”.
4. If it works, the sign-in card disappears. At the top it then says “Good morning, <name>”, “Hello, <name>” or “Good evening, <name>” (depending on the time of day), and the account button at the top right shows your name with “signed in”. The modules in the sidebar become clickable. The password field is cleared.
5. If you already have the settings open in another tab, reload that tab after the **first** sign-in on a device. Right after signing in, the extension may fetch your backed-up settings from the server (see [section 9](#9-settings-backup-on-the-server)). A settings tab that was already open still shows the old values (and possibly still German texts).

Signing in waits at most about 20 seconds for the server. If there's no answer by then, “Server unreachable (…). Check the address or try again later.” appears. If the extension's own background service doesn't answer, “No response from the background service – please try again.” appears after about 30 seconds.

### 5.3 Signing in with the setup file

This is the most convenient way; you don't have to type anything.

1. Open the Dashboard (not signed in).
2. In the right column “Setup file”, click **“Load setup file”** (before your very first sign-in: “Einrichtungsdatei einlesen”).
3. In the file dialog, choose your setup file (`zugang.json` or `cash-lister-einrichtung-<name>.json`). `.json` files are offered.
4. The extension applies the settings from the file, fills in name and password on the left and signs you in right away. Below the button it then says “<N> settings applied – signing in…” (the number depends on the file).
5. After a short time the sign-in card disappears and your name appears at the top.

Name and password from the file are only used to sign in and are **not** saved as a setting. If the file contains a server address, it appears in the “Server address” field.

Messages below the button:

| Message | Meaning | What to do |
|---|---|---|
| “<N> settings applied – signing in…” | File read, signing in | Wait a moment. Then the card is gone, or an error message appears on the left. |
| “<N> settings applied. The file had no sign-in details – please sign in manually.” | The file was valid but contained no name and no password (e.g. your own export file) | Type name and password on the left and click “Sign in”. |
| “The file isn't valid JSON.” | The file is damaged or isn't a settings file | Choose the right file or ask support for a new one. Don't open the file in a text program and save it. |
| “This isn't a settings file.” | The file doesn't have the expected structure | Choose the right file. |
| “Import failed: …” | Chrome couldn't save | Restart Chrome and try again. If it persists, ask support. |

After an error you can choose the same file again right away.

**Caution:** “Load setup file” applies **everything** that's in the file. If you choose your own export file here (see [section 10](#10-exporting-and-importing-settings-as-a-file)), its settings and keys are applied too and replace the ones on this device. For your own export files, the import on the “Backup” tab of the settings is the intended way.

The “Load setup file” button only exists while you're not signed in (it's on the sign-in card).

### 5.4 The Server address field

You find it on the sign-in card at the bottom right under “Server address (only change when told to)” (click to expand).

- **Normally, don't enter anything.** Without your own entry, the extension automatically uses the right address. It's correct that the field is empty before signing in and only shows “set automatically”.
- Only change it if support explicitly tells you to. It's saved as soon as you leave the field after a change.
- **Important:** Before signing in, this field normally shows **nothing**, even if a custom address was saved at some point. Whether you have a custom address saved can only be seen under **Settings → “eBay & Business Policies” tab → “Server & Product reservation” card → “Server address” field**.
- If you accidentally entered a wrong address and now get “Server unreachable”: open the settings (works without signing in), go to the “eBay & Business Policies” tab, **clear the “Server address” field completely** in the “Server & Product reservation” card, click into another field once, then sign in again on the Dashboard. An empty field means “automatic” again. (There too: only leave the field empty or change it when support tells you to.)

### 5.5 All sign-in messages

Errors appear in red directly below the sign-in form (status line below “Sign in”).

| Message | Meaning | What to do |
|---|---|---|
| “Wrong name or password.” | Name or password is wrong (the message deliberately doesn't say which one) | Check upper/lower case and spaces before or after. Safest: “Load setup file”. If that doesn't work either: ask support (the password may have been changed). |
| “Too many failed attempts. Please wait … seconds.” or “Too many failed attempts. Please wait a moment.” | After several wrong attempts, signing in is blocked briefly | Wait the stated time, then try again carefully. |
| “This account has been disabled.” | Support has disabled your account | Contact support. You can't fix this yourself. |
| “Sign-in rejected: subscription suspended.” | Your subscription is suspended because of an outstanding payment. The card shows “Subscription suspended” in large letters and the text from support. | Take care of the payment, then sign in again ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)). |
| “Your version of the extension is outdated and no longer supported. Please contact support to get the new version.” | The extension currently running in Chrome's background is older than the minimum version | Update ([section 12](#12-updates-on-windows)), then restart Chrome completely. More in [section 15](#15-minimum-version-when-your-version-is-too-old). |
| “Server unreachable (…). Check the address or try again later.” | No answer within about 20 seconds. The parentheses show the address that was used. | Check your internet connection. A VPN, firewall or antivirus can block the connection. In the settings (“eBay & Business Policies” tab, “Server & Product reservation” card) check whether there's something in the “Server address” field, and clear it unless support told you otherwise ([section 5.4](#54-the-server-address-field)). Try again later. |
| “No response from the background service – please try again.” | The extension's background service didn't react within about 30 seconds. Typical after an update without restarting Chrome. | Try again. If it persists: restart Chrome completely or reload the extension ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)). |
| “Name and password are required” | One of the fields was empty (or the name contained only spaces) | Fill in both fields. |
| “No server address set. Please enter one (Settings → eBay → “Server & Product reservation”).” | Should practically never happen. “eBay” means the “eBay & Business Policies” tab. | Don't enter anything; restart Chrome instead. If it persists: ask support. |
| “Sign-in failed (HTTP …).” or another text | Unexpected answer from the server | Try again later. If it persists: tell support the exact message. |

### 5.6 Where you see whether you're signed in

| Place | Signed in | Not signed in | Account disabled | Subscription suspended |
|---|---|---|---|---|
| Dashboard, heading | “Good morning/Hello/Good evening, <name>” | “Welcome to Cash Lister” | “Welcome to Cash Lister” | “Welcome to Cash Lister” |
| Dashboard, line below the heading | “<weekday, date> · Server connected” (or “· Server unreachable”) | “… · not signed in” | “… · Account disabled” | “… · Subscription suspended” |
| Dashboard, account button at the top right | initials, name, “signed in” | “?”, “Not signed in” | initials, name, “Account disabled” | your name or “Not signed in”, below it “Subscription suspended” |
| Sidebar, box at the bottom | “Server connected”, “signed in as <name>”, “Product reservation on” | “Not signed in”, “Product reservation off” | “Account disabled”, “signed in as <name>”, “Product reservation off” | “Subscription suspended”, “Details on the Dashboard”, “Product reservation off” |
| Modules in the sidebar | clickable | gray (except Dashboard and Settings) | gray | gray |

Other displays in the sidebar box:
- “Checking connection…”: appears briefly when a page opens.
- “Server unreachable” with “not responding since …” or “last reached …” and “Listers on hold”: you're signed in, but the server didn't respond the last time. Without the server, the listers don't take products from the product database; the Browser Lister waits and then resumes by itself. Details in the Dashboard section (`references/dashboard.md`).
- “Marketplace: amazon.com → ebay.com”: the country of your account (see [section 21.1](#211-how-you-see-which-country-your-account-has)).

### 5.7 Staying signed in

- Your sign-in stays saved, even after a Chrome restart or an update. You don't have to sign in every time.
- The extension regularly checks in the background, when Chrome starts and when you open the Dashboard whether your account is still valid. Without the server, the listers don't take products from the product database ([section 8](#8-product-database-now-per-account-on-the-server)).
- If support has disabled your account, everything is locked (“Account disabled – please contact support. …”). Then only support can help.
- If your subscription is suspended, everything is locked too, until the payment is taken care of ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)).
- Sometimes you're signed out without a message (the Dashboard then says “Not signed in” at the top). Then simply sign in again. This happens, for example, when your password was changed, when your session expired, or when the version running in the background is too old. In the last case, signing in again shows the message “Your version of the extension is outdated …”.
  **Not confirmed:** After how much unused time a session expires. Ask support.

### 5.8 Signing out

1. On the Dashboard, click the **account button** at the top right (initials and your name).
2. A panel opens: your name, below it “Signed in · Server connected” (or “Signed in · Server unreachable”), and the entry **“Sign out”** with the note “The modules lock until you sign in again.”.
3. Click “Sign out”.
4. If the Tracker, the Browser Lister or the CSV Lister is running on this PC right now, Chrome asks first: “Currently running on this PC: <modules>. After you sign out, the modules lock. Sign out anyway?”. “Cancel” keeps you signed in.
5. While signing out, the account button shows “signing out…”. Then the sign-in card appears again.

The panel closes with Escape or a click next to it.

What happens when you sign out:
- Your sign-in is ended on the server and in Chrome.
- **Your settings and your OpenAI key stay on the device.** Your product database stays on the server and is back after the next sign-in.
- While you're signed out, all modules are locked. **Product reservation is off** too. Sign in again before you collect products (see [section 6](#6-account-activation-costs-product-reservation)).
- The automatic backup of your settings pauses until you're signed in again.
- If this device is set up as a server in the settings (“eBay & Business Policies” tab, “Server mode” card), it disappears from the Dashboards of your other devices when you sign out.

**Signing in with a different account:** first sign out, then sign in with the other account. If a different account signs in in the same Chrome profile, the settings backup starts over for that account ([section 9](#9-settings-backup-on-the-server)).

### 5.9 Messages elsewhere that mean “not signed in”

| Where | Message | Meaning |
|---|---|---|
| Browser Lister, clicking “Start” | “Not signed in or account disabled - please sign in on the Dashboard.” or “Not signed in or session expired - please sign in on the Dashboard, then start.” | Sign in on the Dashboard, then start again. |
| Browser Lister, product count display | “not signed in – please sign in on the Dashboard” | Sign in on the Dashboard. |
| Tracker (when opening) | a message saying you need a membership for the Tracker, followed by a blank page | Despite the wording, this isn't about an extra plan. It means: not signed in, account disabled or subscription suspended. Sign in on the Dashboard, then open the Tracker again. |
| Amazon product page while listing | window “Not signed in - please sign in on the Dashboard.” and the tab title “Auto-Listing - <ASIN>  FEHLER! Nicht angemeldet!” (this tab title stays German; it means “ERROR! Not signed in!”) | Sign in on the Dashboard and start the run again. |
| Product database, import | “Nothing imported – please sign in on the Dashboard first.” | Sign in, then import again. |
| Various places (product database, listers) | “Not signed in – please sign in on the Dashboard.”, “Session expired – please sign in again on the Dashboard.”, “Account disabled – please contact support.” or “Subscription suspended – please check the Dashboard.” | Depending on the text: sign in again, ask support or check the subscription ([section 7](#7-subscription-and-payment)). |
| Settings, “eBay & Business Policies” tab, “Server & Product reservation” card | “● Product reservation: OFF – no server address set.” | Despite the wording, in practice this means: **you're not signed in.** Sign in on the Dashboard, then reload the settings. Afterwards it must say “● Product reservation: ON (via your sign-in)”. |
| Competitor scanner when adding | “⚠️ <N> products were added WITHOUT a reservation – product reservation didn’t confirm. They’re still available to other users.” | The products weren't reserved for you. Check your sign-in and connection. |

(ASIN = the ten-character Amazon item number of a product.)

### Sign-in FAQ

**Where do I sign in? The small window is gone.**
On the Dashboard. Click the Cash Lister icon, the Dashboard opens, and the sign-in card is there as long as you're not signed in.

**I forgot my password. Can I reset it myself?**
No, there's no function for that in the extension. Look in your setup file; it's in there. Otherwise ask support.

**Can I change my password myself?**
There's no function for that in the extension. Contact support. After a change you need a new setup file; otherwise the update program reports “FEHLER: Name oder Passwort stimmen nicht. Bitte beim Betreiber melden.” (German: wrong name or password, please contact support).

**May I sign in with the same account on several devices or Chrome profiles?**
Technically that's intended: the product database is shared by all devices of an account ([section 8](#8-product-database-now-per-account-on-the-server)), and the settings backup is designed for “several devices, one account” ([section 9](#9-settings-backup-on-the-server)). Don't pass your sign-in details on to others; if staff members should work with your account, clarify this with support.
There's no visible limit on the number of devices in the extension.
**Not confirmed:** whether support limits the number of devices per account anyway. Ask if in doubt.

**Do I need a separate account for each shop?**
Yes. In the subscription, each shop counts as its own account with its own username; your payment page lists the names of these shops ([section 7.2](#72-payment-link-and-starting-the-subscription)). To add another shop, contact support ([section 7.7](#77-canceling-changing-shops-end-of-contract)); you get the sign-in details for the new shop from support. The product database and the settings backup apply per account, i.e. per shop.

**Where can I see my email address?**
The Dashboard only shows your name, no email address.

**Do I have to sign in again after every update?**
No. Your sign-in is kept. Only if your old version was rejected by the server (“outdated”) do you have to sign in once more after the update.

### Sign-in problems and solutions

See the tables above and, in detail, [section 18](#18-problems-and-solutions-collection): “Signing in does nothing”, “Message: outdated”, “Subscription suspended”.

---

## 6. Account, activation, costs, product reservation

### Account and activation

- Your access is tied **to your account** (name + password), and support turns it on or off.
- There are **no tiers** in the extension. With an active account and a valid subscription, all modules are unlocked.
- If your account is disabled, signing in shows “This account has been disabled.”, and the Dashboard shows “Account disabled – please contact support. You can sign in here with a different account.”.
- If your subscription is suspended because of an outstanding payment, that's something different from “disabled”: see [section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends).
- **How do you get an account?** Contact support (e.g. via the Cash Lister website, https://cash-lister.de). Support creates your account and sends you a personal payment link ([section 7.2](#72-payment-link-and-starting-the-subscription)), your sign-in details and a setup file. Your account can already be active before the subscription starts; the “Your subscription” card then shows “no subscription” with “Account active until …” ([section 7.3](#73-the-your-subscription-card-on-the-dashboard)).
- **CSV Lister:** Since version 46.0 all customers see the CSV Lister in the sidebar and on the Dashboard; no separate activation is needed. Like all modules, it's gray in the sidebar while you're not signed in. How to use it is described in the Sales overview and CSV Lister section (`references/sales-overview-and-csv-lister.md`).

### What costs what?

- **The Cash Lister subscription** (prices, payment, canceling): [section 7](#7-subscription-and-payment).
- **There's no credit balance and no credits in the extension.** Nothing is ever deducted per listing, and there's no balance display. The membership message the Tracker shows when you're not signed in (see [section 5.9](#59-messages-elsewhere-that-mean-not-signed-in)) doesn't refer to a plan; it only means “not signed in, account disabled or subscription suspended”. The CSV Lister has a daily quota (how many products you may process with it per day); that's a daily limit, not a balance (details in the Sales overview and CSV Lister section).
- **The AI runs on your own OpenAI key** (AI titles, AI item specifics). You pay for that directly at OpenAI; it's not included in the subscription. You enter the key in the settings on the “AI & Troubleshooting” tab under “OpenAI API key (for title generation)”. The Browser Lister uses the AI when listing (titles and item specifics; the options are explained in `settings.md`), so it doesn't work without a key. Typical messages, e.g. in the Browser Lister's status:
  - “No OpenAI API key set (Settings page).” → enter the key in the settings, “AI & Troubleshooting” tab.
  - “OpenAI: API key invalid or expired – please check it (Settings → AI → “OpenAI API key”).” → check the key or create a new one at OpenAI.
  - “OpenAI credit used up: there is no credit left on the OpenAI account. Please top up under Billing at platform.openai.com.” → that's your OpenAI account, not Cash Lister.
  - “OpenAI: rate limit (too many requests) – wait a moment and try again.”
- **eBay fees** (e.g. final value fees, ad fees) are charged to you by eBay, not by Cash Lister.

### Product reservation (explained for customers)

- Product reservation makes sure that **no two Cash Lister customers list the same product**. Products you add are reserved for you. If another customer has already secured a product, you don't get it. It doesn't protect you from other eBay sellers.
- **It only works while you're signed in.** Make sure you're signed in before you collect products.
- You see its state at the bottom of the sidebar (“Product reservation on” or “Product reservation off”) and in more detail under **Settings → “eBay & Business Policies” tab → “Server & Product reservation” card** (note “prevents duplicate listings”):
  - “● Product reservation: ON (via your sign-in)”: all good.
  - “● Product reservation: OFF – no server address set.”: despite the wording, in practice this means **“not signed in”**. Sign in on the Dashboard, then reload the settings.
  - “● Product reservation: OFF – not signed in. NOTHING is being reserved!”: practically never appears on this page; if it does: sign in on the Dashboard, then reload the settings.
  - This line only checks whether a sign-in is saved on this device. If your account was just disabled or your subscription was just suspended, it can still say “ON”. What counts then is the box at the bottom of the sidebar (“Product reservation off”); “Check connection” shows the real status.
  - Below it there's a warning box: “Attention: without sign-in, product reservation is completely off.” with “There's no error message – nothing gets reserved anymore.”.
- Use the **“Check connection”** button next to it to test the connection. While checking, it says “checking…”. Possible results:
  - “OK – signed in as “<name>”, <N> products reserved.”: all good. The number is the products currently reserved for you.
  - “No server address set.”: in practice this also means: not signed in. Sign in on the Dashboard.
  - “Not signed in – please sign in on the Dashboard.”: sign in on the Dashboard.
  - “Sign-in rejected (401) – please sign in again on the Dashboard.”: your sign-in has expired. Sign in again on the Dashboard (if your name is still shown there, sign out first).
  - “Account is disabled (403).”: contact support. Also check on the Dashboard whether your subscription is suspended.
  - “No response: …”: connection problem (internet, VPN, firewall, antivirus). Try again later.
  - “Server responds with HTTP …”, “Server reachable but doesn't know … – …” or another message: tell support the exact text.
  - Below the result, a real check also shows a line “Server: …”. That's for information only.
- Details on reservation during import and listing are in the Product database section (`references/finding-products-and-database.md`) and the Listing on eBay section (`references/listing-on-ebay.md`).

---

## 7. Subscription and payment

Cash Lister is billed as a **monthly subscription**. This section describes what you see and can do as a customer. The legally binding rules are in the Terms of Service linked on your payment page ([section 7.8](#78-website-with-terms-privacy-policy-and-legal-notice)). For questions about your specific contract, your invoice or your account, only support can help.

### 7.1 Prices and process at a glance

**Prices for US accounts:**
- **$170 per month** for the first shop,
- **$60 per month** for each additional shop,
- billed in **US dollars**. No German VAT is added. If a tax applies to your account, your payment page shows it next to the amount (“plus …% tax”).
- A “shop” is an eBay seller account. In Cash Lister, each shop on your subscription has its own account (username).

Examples:

| Shops | Per month |
|---|---|
| 1 | $170 |
| 2 | $230 |
| 3 | $290 |

The amount that counts is always the one shown on your personal payment page. Not included in the subscription are the costs of your own OpenAI key and the fees of eBay, Amazon and other providers.

**Who can subscribe?** Cash Lister is sold to businesses only. When you start the subscription, you confirm with a required checkbox that you're purchasing as a business (not as a consumer).

**The process in short:**
1. Support creates your account and sends you your **personal payment link**.
2. You open the link, check the shops, the amount and the date of the first charge, and continue to payment.
3. At the payment provider **Stripe** you add your payment method, tick the required checkbox (business + Terms of Service) and complete the order.
4. From then on you're charged monthly, as described on your payment page.
5. On the Dashboard, the **“Your subscription”** card shows the status; **“Manage subscription”** takes you to the customer portal (invoices, payment method, canceling).
6. If a payment remains outstanding, the Dashboard warns you in advance. If it isn't paid, your account is suspended; after payment it's unlocked again ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)).

**From when?** Your personal payment page shows when you'll be charged for the first time. If you've already paid for a period under an earlier arrangement, the payment page says “Paid until …” and the first charge comes after that.

### 7.2 Payment link and starting the subscription

The payment page isn't part of the extension; it's a web page you open via your link. Its wording can change. Currently, starting the subscription looks like this:

1. **Open the link.** You get it from support. It belongs to your account, don't share it. Later you'll also find it on the Dashboard via the “Payment page” button on the “Your subscription” card (if shown there).
2. **“Set up payment” page.** It shows:
   - a greeting with your name (“Hi <name>,”),
   - the number of your shops and their names (e.g. “2 shops: …”),
   - the monthly amount in large print (“… per month”), plus a tax note only if a tax applies to your account,
   - a line about the start, e.g. “Paid until <date> – first charge on <date> (<amount>), then monthly.”, “Charged today (<amount>), then monthly.” or “Prorated today until <date>, then <amount> monthly on the 1st.”,
   - the note “Next, you'll add your payment method with our payment provider, Stripe. You can cancel anytime, effective at the end of the current billing period.”,
   - the line “The Cash Lister Terms of Service apply (…).” with a link to the terms, usually followed by “You'll accept them in the next step at Stripe.”,
   - the **“Continue to payment”** button.
3. **Stripe's checkout page.** There you choose a payment method (whatever is offered) and enter the details Stripe asks for (e.g. billing address).
4. **Required checkbox.** Before completing, you have to tick: “I confirm that I am purchasing as a business (not as a consumer) and agree to the Terms of Service of Cash Lister (…).” You can't complete the order without this checkbox.
5. **Complete.** Afterwards a page says “Thanks, <name>! Your payment details are saved.” and “You can check your subscription status anytime with your payment link.” (button “View my subscription”).
6. **Check on the Dashboard:** the “Your subscription” card then shows “set up” (first charge still to come) or “active”. If you opened the payment page via a button on the Dashboard, the Dashboard fetches the status again as soon as you come back to its tab. Otherwise reload the Dashboard once.

Other pages your link can show:

| Page | Meaning | What to do |
|---|---|---|
| “Your subscription” with a colored line “Your subscription: …” | Your subscription is already running. Below it, depending on the situation, the buttons “Pay open invoice”, “Change payment method, invoices, cancel” (“You sign in there with a link sent to your email address.”) and, if needed, “Subscribe again”. | Use the button that fits. If you're unsure whether you need “Subscribe again”: ask support. |
| “No payment needed” | Nothing is billed for your account. | Nothing to do. |
| “Not ready yet” | No shops have been set up for you yet. | Ask support. |
| “Payment currently unavailable” | Payment isn't possible at the moment. | Try again later or ask support. |
| “Invalid link” | “This payment link is invalid or has expired. Please ask support for a new one.” | Ask support for a new link. |
| “Payment canceled” | “You canceled the payment. You can open the link again anytime.” | Open the link again when you're ready. |

Invoices are available in the customer portal ([section 7.4](#74-manage-subscription-the-customer-portal)).

### 7.3 The “Your subscription” card on the Dashboard

You'll find it at the very bottom of the Dashboard, below the “Today” card. It only appears when you're signed in and a subscription is billed for your account. Without billing (e.g. for accounts that support doesn't bill), it stays hidden.

Layout:
- Heading **“Your subscription”**, next to it a colored badge and a status line.
- **“Shops”**: how many shops your subscription includes.
- **“Monthly”**: the monthly amount in US dollars (e.g. “$230”); below it, in small print, “plus …% tax” only if a tax applies to your account.
- Depending on the status, a third field: **“First charge”** (subscription set up, nothing charged yet), **“Canceled as of”** (after canceling) or **“Account active until”** (payment due, overdue, failed, no subscription, ended).
- Button **“Manage subscription”** (customer portal, [section 7.4](#74-manage-subscription-the-customer-portal)).
- Button **“Payment page”** (only if the link is known), opens your personal payment page in a new tab.
- Below that the note “Cancel, change payment method, invoices: all in the customer portal under “Manage subscription”.” After a message, this text comes back after about 10 seconds.

The badges and what they mean:

| Badge | Meaning | What to do |
|---|---|---|
| “active” (green) | Paid, the subscription is running. | Nothing. |
| “set up” | Subscription started, the first charge is still to come (date under “First charge”). | Nothing. |
| “payment pending” | A payment has been started but isn't confirmed yet. | Wait; make sure the payment can go through. |
| “canceled” | You canceled; the subscription runs until the end of the period (date under “Canceled as of”). | Nothing, unless you want to continue: ask support. |
| “Payment due” | A payment is due and hasn't arrived yet. | Pay, see [section 7.5](#75-warnings-when-a-payment-is-due). |
| “overdue” | A charge didn't go through. | Check the payment method or pay ([section 7.5](#75-warnings-when-a-payment-is-due)). |
| “payment failed” | The first charge didn't go through. | Same as “overdue”. |
| “no subscription” | No subscription has been started for you yet. “Account active until” shows how long your current access runs. | Set up the subscription via the payment page. |
| “ended” | Your subscription has ended (e.g. after canceling). | To continue: set it up again via the payment page or ask support. |
| “suspended” | A shop on your subscription is suspended because of an outstanding payment. | Pay ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)). |

The **status line** next to the badge comes from the server and gives the dates in more detail, for example:
- “Active until <date> – next charge <date>”
- “Set up – first charge on <date>”
- “Direct debit pending – suspension by <date> at the latest”
- “Canceled effective <date> – access until <date>”
- “Active, payment pending – suspension starts <date>”
- “Overdue since <date> – suspension starts <date>” (once the day has come: “… – suspension due since <date>”)
- “First payment failed – suspension starts <date>”
- “No subscription – access until <date>”
- “Subscription ended – access until <date>”
- “Suspended since <date>”

The exact wording (including capitalization and date format) can differ slightly. All subscription dates follow German time (Central European Time), because billing runs on that calendar; around midnight your local US date can differ by one day.

**When is the card updated?** The extension fetches the subscription status every time your sign-in is checked successfully (regularly in the background, when Chrome starts and when the Dashboard is opened or reloaded), right after signing in and when you come back to the Dashboard tab from the customer portal or the payment page (if you opened them via a button on the Dashboard). If the server doesn't respond, the last status stays on display.

### 7.4 “Manage subscription”: the customer portal

In the customer portal of our payment provider Stripe you can **get your invoices**, **change your payment method** and **cancel** (effective at the end of the current billing period). That's also what it says below the button: “Cancel, change payment method, invoices: all in the customer portal under “Manage subscription”.”

How to get there:
1. Open the Dashboard (signed in).
2. At the very bottom of the “Your subscription” card, click **“Manage subscription”**.
3. The button briefly turns gray, and below it says “Opening customer portal…”.
4. The customer portal opens in a **new tab**; the Dashboard says “Customer portal opened in a new tab.”.
5. When you're done, switch back to the Dashboard tab. The Dashboard then fetches the subscription status again.

Messages below the button:

| Message | Meaning | What to do |
|---|---|---|
| “Opening customer portal…” | The extension is asking the server for access to the portal. | Wait a moment. |
| “Customer portal opened in a new tab.” | It worked. | Continue in the new tab. |
| “No subscription set up yet – you can do that on the payment page.” | There's no subscription for you yet, so there's no portal either. The “Payment page” button appears. | Set up the subscription via “Payment page” ([section 7.2](#72-payment-link-and-starting-the-subscription)). |
| “No subscription set up yet – please contact support.” | Same as above, but the link to the payment page isn't known. | Ask support for your payment link. |
| “Please wait <N> seconds.” | Too many clicks in a short time. | Wait the stated time, then try again. |
| “Server unreachable – please try again later.” | No connection to the server. | Check your internet, try again later. |
| “Customer portal unavailable right now – please try again later.” | The server couldn't open the portal right now, or the background service didn't answer. | Try again later. If it keeps happening, restart Chrome completely ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)), then ask support. |
| “Not signed in.” | You're not signed in (anymore). | Sign in again. |
| a text from support or “Account suspended.” | Account disabled or subscription suspended. | [Section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends) or ask support. |

**Into the portal without the Dashboard:** If you open your payment link while your subscription is running, there's a “Change payment method, invoices, cancel” button. There you sign in via a link you receive by email. Via “Manage subscription” on the Dashboard, on the other hand, you get in directly.

**Not in the customer portal:** adding or removing shops. Contact support for that ([section 7.7](#77-canceling-changing-shops-end-of-contract)).

### 7.5 Warnings when a payment is due

If a payment is outstanding or a suspension is coming, the Dashboard shows a **colored warning bar below the heading at the top** and the same notification **as the first entry in the bell** at the top right. The bar has a button that opens your payment page in a new tab (only if the link is known). If the link is known, clicking the entry in the bell also takes you there.

| Title | Text | Button |
|---|---|---|
| “Payment due” | “Without payment, your account will be suspended after <date>.” or, once the day has come, “Your account is about to be suspended – please pay now.” | “Pay now” |
| “Payment overdue” | “The charge didn't go through.” + the same sentence about the suspension | “Pay now” |
| “First payment failed” | “The first charge didn't go through.” + the same sentence about the suspension | “Pay now” |
| “Subscription suspended” | “A shop on your subscription is suspended because of an outstanding payment.” | “Pay now” |
| “No subscription set up yet” or “Subscription ended” | “Your account is active until <date>. Set up the subscription on the payment page to keep going.” or “Your account has expired. Set up the subscription on the payment page to keep going.” | “Set up subscription” |

The warning “No subscription set up yet”/“Subscription ended” only appears about one week before your access ends. For “Payment due”, “No subscription set up yet” and “Subscription ended” the bar is orange at first and turns red when less than about two days are left. “Payment overdue”, “First payment failed” and “Subscription suspended” are always red.

**When is the account suspended?** **The Dashboard tells you the day from which your account will be suspended** (“Without payment, your account will be suspended after <date>.”), and so does the status line of the “Your subscription” card. The binding rules are in the Terms of Service linked on your payment page.

**How to pay:**
1. Click “Pay now” in the warning bar (or “Payment page” on the “Your subscription” card).
2. On the payment page, use the matching button, e.g. “Pay open invoice” if it's shown.
3. If a charge didn't go through because your card expired or couldn't be charged: check or change the payment method in the customer portal via “Manage subscription”.
4. Back in the Dashboard tab, the Dashboard fetches the status again.

### 7.6 Subscription suspension: what happens and how it ends

**What you see during a suspension:**
- At the bottom of the sidebar: red dot, “Subscription suspended”, “Details on the Dashboard”, “Product reservation off”. All modules except Dashboard and Settings are gray.
- On the Dashboard: the sign-in card with the heading **“Subscription suspended”** and the text from support, e.g. “Your subscription has expired – please renew your payment or contact support.” (without a custom text: “Please renew the payment or contact support.”). If your payment link is known, below it is the **“Go to payment page”** button with the note “Sign in here again after paying.”.
- In the line below the heading “… · Subscription suspended”, in the account button “Subscription suspended”.
- When you try to sign in: “Sign-in rejected: subscription suspended.”.
- In modules, e.g. “Subscription suspended – please check the Dashboard.”. The Browser Lister ends its run with a note; modules can no longer be opened or started.
- The update program can't sign in during a suspension either (on Windows it then shows “FEHLER: Server nicht erreichbar (…). Internetverbindung pruefen.”, on a Mac “FEHLER: Anmeldung fehlgeschlagen (HTTP 402).” – both in German, because the update program can't know your account's language yet at that point). Pay first, then update.

**What stays:** Your settings in Chrome are untouched anyway, and so is your settings backup. What happens to your account data and to reserved products you haven't listed yet during a longer suspension is governed by the Terms of Service; ask support if you have questions.

**How the suspension ends:**
1. On the Dashboard, click “Go to payment page” (or open your payment link from support's message).
2. Take care of the outstanding payment.
3. The suspension is lifted once the payment has arrived, **usually automatically**.
4. Then **sign in again** on the Dashboard (name and password or “Load setup file”).
5. If signing in still shows “Sign-in rejected: subscription suspended.”, the payment hasn't arrived yet. Try again a little later. If it persists, ask support.

**Not confirmed:** How quickly the suspension is lifted after a payment. If in doubt, ask support.

If the suspension card shows **no** “Go to payment page” button, the extension doesn't know your link. Use the link from support's message or ask support for it.

### 7.7 Canceling, changing shops, end of contract

**Canceling:**
- You can cancel at any time, **effective at the end of the current billing period** (that's what your payment page says too).
- The easiest way is **“Manage subscription”** on the Dashboard (customer portal). You can also contact support.
- On the Dashboard, the card then shows “canceled” and “Canceled as of <date>”. Until then you keep working normally.
- Details such as refunds are governed by the Terms of Service; ask support if you have questions.

**Adding or removing shops:** Contact support. The customer portal doesn't offer this.

**After the contract ends:**
- Once your access has ended, you can no longer sign in and the modules stay locked.
- You can back up your settings beforehand at any time with “Export settings” ([section 10](#10-exporting-and-importing-settings-as-a-file)).
- What happens to the data stored for your account on the server after the contract ends is described in the Terms of Service and the privacy policy; ask support if you have questions.

### 7.8 Website with terms, privacy policy and legal notice

The Cash Lister website is **https://cash-lister.de**. Its footer links to the legal pages:
- the **Terms of Service** (terms and conditions, for businesses only),
- the **privacy policy**,
- the **legal notice** with support's contact details.

The version of the Terms of Service that applies to you is linked on your payment page and in the checkbox at Stripe.

### Subscription FAQ

**What does Cash Lister cost?**
For US accounts $170 per month for the first shop and $60 for each additional shop, in US dollars, without German VAT ([section 7.1](#71-prices-and-process-at-a-glance)). OpenAI and eBay fees come on top.

**I don't see a “Your subscription” card.**
It only appears when you're signed in and only if a subscription is billed for your account. Right after opening, it can be missing for a moment until the status has loaded. If it's permanently missing although you're paying: restart Chrome completely ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)), otherwise ask support.

**Where do I get my invoices?**
In the customer portal: Dashboard → “Your subscription” card → “Manage subscription”.

**How do I change my card?**
Dashboard → “Your subscription” → “Manage subscription” → change the payment method in the customer portal.

**How do I cancel?**
Dashboard → “Your subscription” → “Manage subscription” → cancel in the customer portal. Or contact support. Canceling takes effect at the end of the current billing period.

**Can I pause the subscription?**
**Not confirmed:** A pause isn't described in the extension. Ask support.

**Can I subscribe as a private person?**
No. Cash Lister is sold to businesses only; at checkout you confirm that you're purchasing as a business.

**I paid but I'm still suspended.**
See [section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends), steps 4 and 5: sign in again; if that doesn't work, wait a little and then ask support.

**I lost the payment link.**
If the Dashboard knows it, you'll find it on the “Your subscription” card (“Payment page”), in the warning bar or on the suspension card (“Go to payment page”). Otherwise ask support.

### Subscription problems and solutions

| Problem | Solution |
|---|---|
| “Manage subscription” doesn't open anything | Read the message below the button (table in [section 7.4](#74-manage-subscription-the-customer-portal)). Was a new tab blocked? Check whether Chrome opened the tab in the background. |
| “Customer portal unavailable right now …” keeps coming back | Restart Chrome completely ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)), then try again. If it persists: support. |
| The card still shows the old status although I just paid | Reload the Dashboard (F5). If the card shows “payment pending”, the payment hasn't been confirmed yet; wait a little. |
| Warning bar “Payment due”, but no “Pay now” button | The Dashboard doesn't know the link. Use the link from support's message or ask support. |
| Signing in doesn't work: “Sign-in rejected: subscription suspended.” | [Section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends). |
| `update.bat` reports “FEHLER: Server nicht erreichbar …” although the internet works | A suspended subscription can be behind this too. Check on the Dashboard whether it says “Subscription suspended”. Otherwise [section 12](#12-updates-on-windows). |

---

## 8. Product database: now per account on the server

How to use the product database is described in the Product database section (`references/finding-products-and-database.md`). Here only what has to do with account, sign-in and backup:

- **Since 46.0 the product database is stored on the server, one per account.** All devices and Chrome profiles signed in with the same account see the same list. Products a lister is currently working on are shown in the “In progress” column; each device gets different products.
- **First start after the update:** As soon as you're signed in, the extension **automatically** uploads this Chrome profile's previous list to the server. While that's happening, the product database says “<N> products are still being transferred to the server…” and the Dashboard says “… still being transferred to the server”. Products that are already listed according to your Google Sheets, and products that belong to another customer, are sorted out in the process. If you're not signed in or the server can't be reached, the rest waits and is transferred at the next opportunity. Then it says “<N> products on this device are waiting to be transferred to the server after sign-in.” or “… waiting to be transferred to the server once it's reachable.”.
- **Without signing in** there's no list (on the Dashboard: “visible after sign-in”).
- **Without the server** the listers take no products from the database: a running Browser Lister pauses (“Server unreachable – Lister paused, it continues on its own”) and resumes by itself as soon as the server answers again. If you try to start it without the server, you get “Server unreachable - the product database is on the server. Please start again later.”. An import fails with a message, e.g. “Nothing imported – server unreachable. Please try again later.”.
- **“Delete all”** in the product database asks first: “Really delete ALL products from the database? This applies to all devices on your account – the list will then be empty everywhere.” Products that are currently in progress (on this or another device) stay; the page reports this e.g. with “<N> products are in progress and stay (can be deleted individually with ✕).”.
- **Signing out, reinstalling, new PC:** The list stays on the server and is back after signing in with the same account.
- **The export file and the settings backup no longer contain the product database.** It's on the server anyway.
- **Importing an older export file with a product database:** If an older export file still contains a product database, the extension uploads these products to your product database on the server by itself after the import (and after signing in). The existing list is **not replaced** but supplemented; duplicates, already listed products and products reserved by others are sorted out.
- The **sort order** of the product database applies per device and isn't backed up.

---

## 9. Settings backup on the server

So that your settings aren't lost when the extension disappears from Chrome or you set up a new device, Cash Lister keeps **one copy of your settings per account on the server**. Normally you don't need to do anything for this.

You operate the backup under **Settings → “Backup” tab → “On the server” card** (note “for your account · only when signed in”). It shows the text “When you're signed in, your settings are backed up on the server automatically – without keys and product database.”, the buttons “Fetch settings from server” and (only when there's a conflict) “Back up this device to the server”, the note ““Fetch settings from server” replaces the settings on this device; keys and product database stay.” and below it the status line.

### How the automatic backup works

- As long as you're **signed in**, the extension notices every change to a backed-up setting, no matter on which page you make it (settings, modules).
- About **30 seconds after the last change**, the whole set goes to the server, but only if something has really changed.
- In addition, there's one check after every installation or update (after about 1 minute), every Chrome start (after about 2 minutes) and right after signing in.
- If the server can't be reached, the extension automatically tries again later (every 30 minutes, for at most about one day, plus at every Chrome start).
- While you're signed out, nothing is backed up.

### What is backed up and what isn't

**Backed up (on the server):**
- “Prices & Listing” tab: prices (markups, price ranges, “Price ending” including its switch), “Submit listing automatically”, “Ad rate (%)”, the switch “Fill in required item specifics with AI”
- “Product filters” tab: “FBA only”, “Chinese sellers only”, “List as unbranded”, “Image check against other sellers' listings”, “Sold by Amazon only”, the **numbers** under “Max. extended delivery time”, “Min price” and “Max price”, the blacklist (“My list”)
- “eBay & Business Policies” tab: the “Business policies” card (“Shipping”, “Payment”, “Returns”, “Item location (city or ZIP code)”), “Post even with an insertion fee”, “Upload only one image to eBay”, a custom “Server address” if one was entered, “Create end-listing CSV for duplicates”
- “Description template” tab: the template
- “AI & Troubleshooting” tab: only the **selection** of the OpenAI model, not the key
- “Appearance” tab: “Dark mode” and “Language”
- Browser Lister settings (e.g. source, timer, target number, threads)
- Tracker settings (e.g. continuous mode, time limit, threads, export settings) and the **addresses of your Google Sheets**
- settings of the Sales overview, the Competitor scanner and the CSV Lister
- your username (for display)
- (plus a few settings that only matter for ebay.de and are hidden for US accounts)

Your account's country isn't changed by a backup; the country of your account always applies ([section 21.2](#212-the-country-belongs-to-your-account)).

**Not backed up (stays on the device only):**
- **your OpenAI key** and other keys. They never go to the server. After reinstalling, you have to enter the OpenAI key again (or get it from your export file).
- your password and the sign-in itself
- the filters “Min. stars”, “Min. reviews” and “Min. stock quantity” (number and switch) as well as the **on/off switches of all Amazon filters**. When you first open the settings after a reinstall, the missing switches are derived from the numbers: if the field contains a number above 0, the filter is on. This mainly affects “Max. extended delivery time” (which is 20 without a saved number and then on) as well as “Min price” and “Max price” if a number above 0 was backed up there. Check these filters manually afterwards.
- the “Server mode” card (“eBay & Business Policies” tab), i.e. the switch “This device is a server” and the “Device name”. It only applies to the one device.
- the sort order of the product database (per device)
- running states (progress, counters, open runs) and the loaded data of the modules (e.g. reports imported into the Sales overview, the file loaded in the Tracker)
- the competitors remembered by the Competitor scanner
- the list the extension keeps on this device of products already listed. It's used for a duplicate check right before listing. After a reinstall it's empty. If it triggers, the product shows “Product is already listed (duplicate)”. Independently of that, product reservation and the comparison with your Google Sheets (which sorts out already listed products when they're added to the product database) keep working.
  **Not confirmed:** whether these checks reliably catch every product listed earlier.

The **product database** isn't backed up here because since 46.0 it's stored on the server itself ([section 8](#8-product-database-now-per-account-on-the-server)).

The backup is **per account**, not per device. So there's exactly **one** settings version on the server for your account.

### Size limit

The backed-up set may be at most 512 KB. If it's larger, nothing is sent, and the status line says “ · Current settings too large for the backup (<N> KB, 512 KB allowed) – shorten templates or image templates.”. A very long description template or a very long blacklist is the most likely reason for such a size.
**Not confirmed:** which part causes the size in your case.

### The status line (“Backup” tab)

The line is updated when you open the settings, when you switch back to their tab and when the extension notices a new conflict.

| Text | Meaning |
|---|---|
| “Backed up on the server: <date, time>” | Last successful backup from this device. |
| “Not backed up on the server yet.” | There's no backup from this device yet (e.g. right after the first sign-in, or the server couldn't be reached). Normally this resolves itself. |
| “ · Current settings too large for the backup (…)” | See “Size limit” above. |
| “ · Applied from server: <date, time>” | The extension restored your settings from the server. Shown once. |
| “Attention: The server has a backup from <date> with <N> settings from another device. This device has <M> settings and hasn't been backed up yet. Please decide: "Fetch settings from server" or "Back up this device to the server".” | **Conflict**, see below. Until you decide, nothing is sent and nothing is overwritten. (The words “from another device” are missing if it isn't known which device the backup came from.) |
| (empty) | You're not signed in, or the background service didn't answer. |

**You also see the status on the Dashboard:** the “Today” card has the item “Settings backed up” with e.g. “Last <time> on the server”, “Not backed up yet”, “Server unreachable – retrying”, “Too large for the backup (<N> KB)”, “Only after sign-in” or “Another device backed up different settings – decide under Settings → Backup”. In a conflict, the bell also shows “Settings: two devices” (“Another device backed up different settings. Decide under Settings → Backup which version applies.”). Clicking it opens the settings; then click the “Backup” tab. If the set is too large, the bell shows “Settings too large for the backup”.

### New device or reinstall: automatic restore

When you reinstall the extension (new computer, new Chrome profile or after “Remove” and loading it again) and sign in, the extension checks the server:

1. If there's a backup and this device is **freshly installed** or has hardly any settings of its own, the backed-up settings are **applied automatically**. The next time you open the settings, the “Backup” tab says “Applied from server: …”.
2. If the settings on both sides already match, nothing else happens.
3. If this device already has **its own** settings that differ from the backup, **nothing is overwritten automatically**. A **conflict** arises, and you decide.

Afterwards: reload open Cash Lister tabs (settings, modules) so the applied values are shown everywhere. Enter the OpenAI key again and check the Amazon filters (see “Not backed up”). The product database is on the server anyway.

### Resolving a conflict (two devices, one account)

A conflict only arises with a device's **first** backup for your account, or when your device has clearly fewer settings than another device's backup. (This is so that an almost empty set can't silently replace a full backup.)

1. Open the settings → **“Backup”** tab. The status line shows the “Attention: …” text with both versions (date and count).
2. Decide:
   - **The settings on the server are the right ones** → button **“Fetch settings from server”** → confirm the prompt. This device's settings are replaced.
   - **The settings on this device are the right ones** → button **“Back up this device to the server”** → confirm the prompt “The backup on the server (<N> settings from <date>) will be replaced by this device's <M> settings. Continue?”. While backing up it says “Backing up…”.
3. Afterwards the conflict disappears and the automatic backup runs again.

### Important with two devices (or two Chrome profiles) on the same account

- After the first decision: **whatever was backed up last is what's on the server.** If you change something on device A, A's whole settings set lands on the server about 30 seconds later. If you then change something on device B, B's set replaces A's.
- **The devices' settings don't sync with each other by themselves.** Device B only gets changes from A if you click “Fetch settings from server” on B. (The product database, on the other hand, is always the same for all devices.)
- In practice: set up one device as your “main device”. On the other one, fetch the settings from the server when needed.
- **Different shops with the same account in different Chrome profiles:** If you use it that way, there's still only **one** version on the server, namely the last one backed up, including one shop's **Google Sheets addresses**. If you fetch the settings from the server in a profile, or the extension fetches them automatically after a reinstall, you may get the **other** shop's settings. Afterwards, be sure to check the sheet addresses in the Tracker and your prices.
- If a **different** account signs in in the same Chrome profile, the backup starts over for that account (with the same conflict check). Signing out alone doesn't change anything about the backup.

### “Fetch settings from server”: process and messages

You can use this button at any time, not only in a conflict.

1. Settings → “Backup” tab → “On the server” card → **“Fetch settings from server”**.
2. The status line shows “Asking the server…”.
3. If there's a backup, a window asks:
   “Apply settings from the server?
   Server: <date> (<N> settings)
   This device: <M> settings
   The settings on this device will be replaced. Keys (OpenAI etc.) and the product database stay.”
4. Confirm with “OK”. Afterwards it says “Applied (<N> settings). Please reload open Cash Lister pages.”
5. Reload the settings page and open module tabs.

Important: “replaced” really means replaced. Backed-up settings that **aren't** in the server backup are deleted on this device and go back to their default.

| Message | Meaning | What to do |
|---|---|---|
| “There's no backup on the server for this account yet.” | Nothing has ever been backed up for your account | Nothing to fetch. The backup is created automatically as soon as you change something while signed in. |
| “Not possible: Server unreachable” | No connection | Check your internet, try again later. |
| “Not possible: not signed in” | You're not signed in (anymore) | Sign in again on the Dashboard. |
| “Not possible: HTTP …” | The server rejected the request | Sign out, sign in again, try again. If it persists: tell support the message. Also check whether your subscription is suspended. |
| “Not possible: no response” or “Not possible: …” with a technical text such as “A listener indicated an asynchronous response …” | Usually the extension's background service is still running an old version (typical after an update without restarting Chrome) | Close Chrome completely and restart it, or reload the extension ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)), then try again. |
| “Applying failed.” | Something went wrong while writing to Chrome | Restart Chrome and try again. |
| “Backup failed: …” (with the “Back up this device to the server” button) | E.g. “Server unreachable”, “too large”, “not signed in”, “HTTP …”, “no response” | Depending on the reason: check the connection, make the set smaller (see “Size limit”), sign in again, or for “no response” restart Chrome completely. |

### Backup FAQ

**Do I have to click “Back up”?**
No. The backup runs automatically. The “Back up this device to the server” button is only there for conflicts.

**Where did the backup go? The popup used to have the buttons.**
The popup no longer exists since 46.0. The buttons are now in the settings on the “Backup” tab.

**Is my OpenAI key on the server?**
No, never. It only stays on your device and is also in your export file if you create one.

**Is my product database backed up?**
Since 46.0 it's stored on the server itself, per account ([section 8](#8-product-database-now-per-account-on-the-server)). It's not included in the settings backup or the export file. You can export your own copy in the product database (see the Product database section).

**Can I restore an older backup?**
Only the latest version is on the server.
**Not confirmed:** whether support keeps older versions. For your own snapshots: use “Export settings” regularly.

**Are the addresses of my Google Sheets backed up?**
Yes, they're part of the backed-up settings. So you don't have to enter them again after a reinstall.

---

## 10. Exporting and importing settings as a file

The export file is your **personal backup**, e.g. for switching computers or as an emergency copy. It complements the server backup because it also contains your keys.

You'll find export and import under **Settings → “Backup” tab → “As a file” card** (note “e.g. when switching computers”). There's a warning box “Contains API keys and license – don't share it.”.

### Exporting

1. Settings → “Backup” tab → **“Export settings”**.
2. Chrome downloads the file `einstellungen-privat-<date>.json` (the file name is German; the date is in the form year-month-day; it goes wherever Chrome saves downloads, normally the Downloads folder).
3. Keep the file in a safe place.

**Contents:** all backed-up settings (see [section 9](#9-settings-backup-on-the-server)), **plus your keys (OpenAI etc.)** and some working data (e.g. the competitors remembered by the Competitor scanner).

**Not included:** your password and your sign-in, the filters “Min. stars”, “Min. reviews”, “Min. stock quantity” and the on/off switches of the Amazon filters, “Server mode” and **the product database**.

**Caution, discrepancy:** The page still says “The export contains all settings, the keys and the product database. …”. Since 46.0, however, the product database is no longer in the file because it's stored on the server ([section 8](#8-product-database-now-per-account-on-the-server)).

**Never share the file.** It contains your OpenAI key. Anyone who has it can use AI at your expense.

Recommendation: export regularly, especially before bigger changes and before you change anything about your Chrome installation. That's the only easy way to get the OpenAI key back after losing it.

### Importing

1. Settings → “Backup” tab → **“Import settings”**.
2. Choose the `.json` file.
3. A window reports “Settings imported (<N> entries). Please reload open Cash Lister pages (e.g. the Tracker).”.
4. Reload the settings page and open module tabs.

**Caution:**
- The import **replaces** everything on this device that's in the file. Values that aren't in the file stay unchanged.
- Because settings change in the process, the new version goes to the server automatically about 30 seconds later (see [section 9](#9-settings-backup-on-the-server)) if you're signed in.
- If the file still contains a **product database** (older export files), these products aren't imported locally but **added** to your product database on the server after you sign in ([section 8](#8-product-database-now-per-account-on-the-server)).
- For the **setup file** from support (with name and password), use “Load setup file” on the Dashboard ([section 5.3](#53-signing-in-with-the-setup-file)), not this import. This import doesn't sign you in.
- The import also works without signing in (the settings are reachable then too).

Messages:

| Message | Meaning |
|---|---|
| “Settings imported (<N> entries). Please reload open Cash Lister pages (e.g. the Tracker).” | Success. |
| “Invalid settings file.” | The file doesn't have the expected structure. |
| “The file isn't valid JSON.” | The file is damaged or isn't a settings file. |
| “Import failed: …” | Chrome couldn't save. Restart Chrome and try again. |

### Switching computers step by step

1. On the old computer: Settings → “Backup” tab → “Export settings”.
2. On the new computer: install the extension ([section 2](#2-installing-on-windows-first-setup) or [3](#3-installing-on-a-mac)).
3. Sign in on the Dashboard with the setup file. The server backup will probably already restore your settings automatically, and the product database is on the server anyway.
4. Open the settings → “Backup” tab → “Import settings” with the export file so the OpenAI key comes along too. (Or simply enter the key again on the “AI & Troubleshooting” tab.)
5. Reload the settings and check: “Prices & Listing” tab (prices), “Product filters” tab (Amazon filters and their switches), “AI & Troubleshooting” tab (key).
6. If the old computer keeps running with the same account, read “Important with two devices” in [section 9](#9-settings-backup-on-the-server).

---

## 11. First steps after signing in (checklist)

1. **Open the settings** (sidebar → “Settings”). If the settings tab was already open, reload it so that settings restored from the server (and the English interface) are shown.
2. **“Prices & Listing” tab:**
   - “Listing” card: **“Country”** must show “USA (amazon.com → ebay.com)”. When you're signed in, the selection is gray and below it says “Set by your account”. If it shows something else, contact support.
   - “Prices” card: **“% markup”** (after a fresh install it's 120 at first – be sure to check it!), “Fixed markup ($)”, price ranges if needed (“Variable prices (by price range)”), “Price ending”. Change at least one value once so that the price settings are saved; until then the Tracker calculates without a markup.
   - “Submit listing automatically” and “Ad rate (%)” as you like.
3. **“Product filters” tab:** check the “Amazon filters” card, especially “Min price” and “Max price” and their switches, as well as “When listing” (e.g. “FBA only”).
4. **“AI & Troubleshooting” tab:** enter the **“OpenAI API key (for title generation)”** and choose a model under “OpenAI model (for item specifics)” (default “gpt-4o-mini — default, low cost”). Without a key, the Browser Lister can't list.
5. **“eBay & Business Policies” tab:** If you want to use the CSV Lister, fill in the “Business policies” card at the top (details in the Settings section). The “Server & Product reservation” card must show “● Product reservation: ON (via your sign-in)”. Test it with “Check connection”. If it says “● Product reservation: OFF – no server address set.”, you're not signed in ([section 6](#6-account-activation-costs-product-reservation)). The “Server address” field stays empty. Set the other details as you like.
6. **“Description template” tab:** as you like (leave empty = simple description from the product text).
7. **“Backup” tab:** use “Export settings” once and keep the file somewhere safe.
8. **“Appearance” tab:** “Language” on “Automatic (by country)” shows the interface in English for your US account ([section 21.4](#214-amounts-and-language)).
9. **Chrome profile:** make sure your work profile meets the US requirements (amazon.com with a US delivery address and dollar prices, signed in to ebay.com, see [section 21.3](#213-what-your-work-profile-needs)).
10. **Dashboard:** check the “Your subscription” card ([section 7.3](#73-the-your-subscription-card-on-the-dashboard)).
11. Then get started with the modules. How to use them is in the sections Product database, Listing on eBay, Tracker and so on.

---

## 12. Updates on Windows

The extension does **not update itself** and doesn't show a notice about new versions either. You start the update yourself with `update.bat`. If there's nothing new, the program simply tells you so.
**Not confirmed:** how support announces new versions. Ask support.

**About the language in the update window:** `update.bat` itself and everything up to the sign-in are in German, because at that point the update program doesn't know your account's country yet. After the sign-in, the lines are in English for your US account. Both are listed below with their meaning.

### How to update

1. **Close Chrome completely**: all windows of all profiles, **and** check the notification area at the bottom right of the taskbar (via the small arrow “^” if necessary). If you see the Chrome icon there: right-click → “Exit”. See [section 17](#17-closing-chrome-properly-and-refreshing-the-background-service).
   If a Browser Lister or Tracker run is going, wait until it's finished or stop it first.
2. In the program folder, double-click **`update.bat`**.
3. A black window opens and shows what's happening:
   - “Frage beim Server nach ...” (German: asking the server…)
   - “Server: … (aus der Zugangsdatei)” or “Server: … (aus dem Update-Paket)” (German: from the setup file / from the update package). This line only shows which server is being contacted.
   - “Melde an ...” (German: signing in…)
   - “(the first time after a new version, this can take up to 3 minutes)”. Please really wait here; that's normal.
   - “Your version  : 46.10” and “Server version: 46.11” (example)
   - If there's a new version: “Downloading version 46.11 (… MB) ...”, then “Updated to version 46.11.” and “The previous version is kept next to it as 'extension_alt_<date>_<time>'.”
4. At the end, one of three results is shown (in German):
   - “Fertig. Chrome jetzt wieder starten.” (Done. Start Chrome again now.) → update installed.
   - “Du hast bereits die neueste Version.” (You already have the latest version.) → nothing to do.
   - “Update fehlgeschlagen - Meldungen oben. Deine alte Fassung ist unveraendert.” (Update failed – see the messages above. Your old version is unchanged.) → read the message further up (table below).
5. Press any key (Windows shows “Press any key to continue . . .”); the window closes.
6. **Start Chrome again.** This also makes Chrome reload the background service (see [section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)).
7. **Check:** click the Cash Lister icon. The **Dashboard** must open (not a small window), the bottom of the sidebar must show the new version number (e.g. “Version 46.11”), and your name must be at the top. If it still shows the old number, the small window still opens or something behaves oddly: [section 17](#17-closing-chrome-properly-and-refreshing-the-background-service) (restart Chrome completely or reload the extension, in every Chrome profile).

Your settings, keys and your sign-in are kept during an update because they're stored in Chrome, not in the folder. The product database is on the server.

### What happens in the background during an update (simply explained)

1. The program looks for your setup file (`zugang.json` or a `.json` file with “einrichtung” or “zugang” in its name) next to `update.bat` and signs in with it. The file itself is never changed.
2. It compares your version with the one on the server. It only replaces anything if the server version is really **newer**.
3. It downloads the new package, first extracts it into a temporary folder and checks that it really contains an extension.
4. **Only then** is your current `extension` folder renamed to `extension_alt_<date>_<time>` and the new version put in place as `extension`. If anything stops before that, everything stays as it was.
5. Only the **last** previous version is kept as `extension_alt_…`; older ones are deleted.
6. The update program keeps itself up to date: if the new package brings a newer version of the updater, it replaces its own `update.ps1` (the old one is kept as `update.ps1.alt`). Message: “Updater renewed (new version from the update package; the previous one is kept as update.ps1.alt).” `update.bat` itself is never replaced.

### If Chrome is still running

The program checks first whether Chrome is running. If so, it says (in German):
“Chrome laeuft noch.
Bitte Chrome KOMPLETT schliessen (auch im Infobereich unten rechts).”
(Chrome is still running. Please close Chrome COMPLETELY, including in the notification area at the bottom right.)
and below it “Press any key to continue . . .”. Close Chrome completely and then press a key; the program checks again. If that doesn't help: open Task Manager (Ctrl+Shift+Esc) → “Details” tab → end all `chrome.exe` entries.

Why this is necessary: Windows keeps the files of the loaded extension open. Replacing them while Chrome is running can fail halfway.

If the window says “[i] Chrome-Pruefung ist in der Einrichtungsdatei abgeschaltet.” (Chrome check is turned off in the setup file), this check has been deliberately turned off in your setup file. Then you have to make sure yourself that Chrome is really completely closed. Turning it off isn't recommended. Ask support if you didn't set this up yourself.

### All Windows update messages

Error lines start with “FEHLER:” (before the sign-in, German) or “ERROR:” (after the sign-in, English).

| Message | Meaning | What to do |
|---|---|---|
| “FEHLER: Die Einrichtungsdatei fehlt. …” or “FEHLER: Keine Zugangsdatei gefunden. Lege die Datei vom Betreiber (zugang.json oder leck-atakan-einrichtung-*.json) neben diese update.bat.” | The setup file isn't next to `update.bat` | Put the file in the program folder (next to `update.bat`, not in `extension`). The name must contain “zugang” or “einrichtung” and end in `.json` (e.g. `cash-lister-einrichtung-<name>.json`). |
| “FEHLER: Im Ordner "extension" liegt keine Extension. Erwartet wird: …\extension\manifest.json” | The `extension` folder is missing or empty, or `update.bat` is in the wrong place | Check that `update.bat` is directly next to the `extension` folder. If `extension` is missing but `extension_alt_…` exists: see [section 16](#16-going-back-to-the-previous-version). |
| “FEHLER: <file> ist nicht lesbar: …” | The setup file is damaged | Ask support for a new setup file. Don't edit it in a text program. |
| “FEHLER: In der <file> fehlen Angaben (…).” | Name or password is missing in the file (e.g. your own export file instead of the setup file, or another `.json` file with “zugang” or “einrichtung” in its name is in the folder) | Use the right setup file from support. Remove other `.json` files with these words in their name from the folder. |
| “FEHLER: Keine Serveradresse gefunden - …” | Neither the setup file nor the extension folder names a server | Ask support (new setup file). |
| “Hinweis: … ist nicht lesbar (…) - nehme die Adresse aus der Zugangsdatei.” | Just a note; the update continues | Nothing. If it then fails with “Server nicht erreichbar”, ask support. |
| “FEHLER: Name oder Passwort stimmen nicht. Bitte beim Betreiber melden.” | The sign-in details in the setup file are outdated | Ask support for a new setup file. |
| “FEHLER: Dein Zugang ist abgeschaltet. Bitte beim Betreiber melden.” | Account disabled | Contact support. |
| “FEHLER: Zu viele Versuche. Bitte ein paar Minuten warten.” | Short block after several failed attempts | Wait a few minutes, start again. |
| “FEHLER: Server nicht erreichbar (…). Internetverbindung pruefen.” | No connection to the server – **or your subscription is suspended** (the update program shows a subscription suspension this way too) | Check your internet, VPN/firewall/antivirus, try again later. Check on the Dashboard whether it says “Subscription suspended”; then pay first ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)). If the window shows “Melde an bei …” at the top instead of a “Server: …” line, you have the old updater: [section 14](#14-renewing-the-updater-once). |
| “ERROR: The server did not return an access token.” | Unexpected answer | Try again later, otherwise tell support. |
| “ERROR: Could not get the version info: …” | The server took too long or reported an error | Wait a few minutes and start again. Shortly after a new release, the first request can take longer. |
| “ERROR: Download failed: …” | Download aborted | Check your internet, start again. Your folder is unchanged. |
| “ERROR: The downloaded file is unusable (too small).” | The download was incomplete | Start again. Your folder is unchanged. |
| “ERROR: Could not unpack the package: …” | The package is damaged, or an antivirus program interfered | Start again. If it persists, tell support. Your folder is unchanged. |
| “ERROR: The package has no manifest.json - stopped, your folder is unchanged.” | The package was faulty | Tell support. |
| “ERROR: Could not rename the 'extension' folder. Is Chrome still running? (…)” | Chrome or another program (e.g. an open Explorer window in the folder, antivirus, sync) is holding on to the folder | Close Chrome completely (Task Manager, `chrome.exe`), close Explorer windows in this folder, start again. |
| “ERROR: Could not put the new version in place. The old version has been restored.” | Replacing didn't work | Check whether the `extension` folder is still there. If it's missing but `extension_alt_…` exists: rename `extension_alt_…` to `extension`. Common cause: the program folder isn't on drive C:. Then move the whole folder to `C:\CashLister`. **Caution:** afterwards the extension has to be loaded again in Chrome from the new location. Be sure to “Export settings” first and preferably ask support. |
| “Note: The updater in the package has no marker line - keeping the current one.” / “WARNING: The updater in the package is broken (…) - keeping the current one.” / “Note: The updater could not renew itself (…) - the update itself is not affected.” | The updater's self-renewal didn't work, but the actual update did | Nothing to do. If it happens repeatedly, tell support. |
| Windows or your antivirus shows a warning at startup | – | Don't just allow something you can't assess. Ask support. **Not confirmed:** which warnings appear on which systems. |

### Update FAQ (Windows)

**Will an update lose my settings or the product database?**
No. The settings are stored in Chrome, the product database on the server. Only the `extension` program folder is replaced.

**Do I have to click anything in Chrome after the update?**
Normally not. Because Chrome was closed during the update, it loads the new version including the background service when it starts. Check the version number at the bottom of the sidebar. If it's not right, reload the extension in `chrome://extensions` ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)).

**The window is stuck at “(the first time after a new version, this can take up to 3 minutes)”.**
Wait. The program waits up to 5 minutes here before giving up.

**Can I delete `extension_alt_…`?**
Yes, once the new version runs fine. The program tidies up at the next update anyway and only keeps the last previous version.

**I got an “outdated” message. Does the update still work?**
Yes. The update program can get the new version even when the extension itself is rejected as outdated ([section 15](#15-minimum-version-when-your-version-is-too-old)).

**Does the update work if my subscription is suspended?**
No. The update program signs in with your account; with a subscription suspension that fails (message “FEHLER: Server nicht erreichbar (…)”). Pay first, then update.

---

## 13. Updates on a Mac

**About the language in the update window:** As on Windows, the lines up to the sign-in are in German, and after the sign-in they're in English for your US account.

### Once: making update.command ready to use

1. **Put the file in the right place:** drag `update.command` into the folder that also contains `extension` (next to `extension`, not inside).
2. **Make it executable** (only needed if a double-click does nothing or reports “permission denied”; if the file came in a ZIP file and you extracted it by double-clicking, this is usually already done):
   - open Terminal (Cmd+Space, type “Terminal”, Enter),
   - type `chmod +x`, then **a space**,
   - drag `update.command` from the Finder into the Terminal window (the path appears by itself),
   - press Enter. There's no feedback; that's correct.
3. **The first time, start it via right-click:** macOS reports “unidentified developer” for files from outside. Right-click (or Ctrl+click) `update.command` → “Open” → “Open” again in the dialog. From the second time on, a double-click is enough.
   **Not confirmed:** on newer macOS versions the way can be different. There you may have to allow the file under System Settings → “Privacy & Security” with “Open Anyway”.

### How to update

1. **Quit Chrome completely: Cmd+Q**, don't just close the window (the red dot doesn't quit Chrome on a Mac).
2. Double-click `update.command`. A Terminal window opens. At the top it says “Cash Lister - Extension aktualisieren” (German: update extension; an older version of the updater may still show the former name, that doesn't matter); below it you see what's happening:
   - “Melde an bei … ...” (German: signing in at …), possibly “(Adresse aus dem Extension-Ordner - die Zugangsdatei bleibt unveraendert)” (address from the extension folder; the setup file stays unchanged)
   - “(the first time after a new version, this can take up to 3 minutes)”
   - “Your version  : …” / “Server version: …”
   - new version: “Downloading version … (… MB) ...”, “Updated to version ….”, “The previous version is kept next to it as "extension_alt_…".”, “You can start Chrome again now.”
   - no new version: “You already have the latest version. Nothing to do.”
   - possibly “The updater itself was updated as well.”
3. “Press Enter to close this window.” → Enter. (If the update stops before the sign-in, this line is in German: “Zum Schliessen dieses Fensters Enter druecken.”)
4. Start Chrome and click the Cash Lister icon: the Dashboard must open, and the bottom of the sidebar must show the new version number.

Unlike on Windows, the Mac updater doesn't wait if Chrome is still running. It stops with “Chrome laeuft noch. Bitte Chrome komplett beenden (Cmd+Q, nicht nur das Fenster schliessen) und diese Datei danach erneut anklicken.” (Chrome is still running. Please quit Chrome completely – Cmd+Q, don't just close the window – and then click this file again.) If necessary, look for “Google Chrome” in Activity Monitor and quit it.

### Mac update messages

| Message | What to do |
|---|---|
| Double-click does nothing, or “permission denied” | The “make it executable” step (chmod +x) is missing. Alternative without chmod: open Terminal, type `bash ` (with a space), drag the file in, Enter. |
| “bad interpreter: /bin/bash^M” | The file was changed along the way (Windows line endings). Ask support for a new copy and don't open or save the file in a text editor. |
| “FEHLER: Keine Zugangsdatei gefunden. Lege die Datei vom Betreiber (zugang.json oder leck-atakan-einrichtung-*.json) neben diese Datei.” | Put the setup file next to `update.command` (any `.json` file with “zugang” or “einrichtung” in its name, e.g. `cash-lister-einrichtung-<name>.json`). |
| “FEHLER: In <file> fehlen Angaben (…).” | Name or password is missing in the file. Use the right setup file or ask for a new one. |
| “FEHLER: Keine Serveradresse: …” | Ask support. |
| “FEHLER: Name oder Passwort stimmen nicht. Bitte beim Betreiber melden.” | Ask for a new setup file. |
| “FEHLER: Dein Zugang ist abgeschaltet. Bitte beim Betreiber melden.” | Contact support. |
| “FEHLER: Zu viele Versuche. Bitte ein paar Minuten warten.” | Wait, start again. |
| “FEHLER: Server nicht erreichbar (…). Internetverbindung pruefen.” | Check your internet, try again later. |
| “FEHLER: Anmeldung fehlgeschlagen (HTTP 402).” | Your subscription is suspended. Pay first ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)), then update again. |
| “FEHLER: Anmeldung fehlgeschlagen (HTTP …).” with a different number | Try again later, otherwise tell support. |
| “FEHLER: Kein Arbeitsverzeichnis anlegbar.” (couldn't create a working folder) | Restart the Mac, try again. If it persists: tell support. |
| “ERROR: The server did not return an access token.” | Try again later, otherwise tell support. |
| “ERROR: Could not get the version info (HTTP …).” | Wait a few minutes, start again. |
| “ERROR: The 'extension' folder is missing next to this file. Is this file in the right place?” | `update.command` is in the wrong place. It must be **next to** the `extension` folder. |
| “ERROR: Download failed (HTTP …).” / “ERROR: The downloaded file is unusable (too small).” / “ERROR: Could not unpack the package.” | Start again. Your folder is unchanged. |
| “ERROR: The package has no manifest.json - stopped, your folder is unchanged.” | Tell support. |
| “ERROR: Could not create a target folder.” | Restart the Mac, try again. If it persists: tell support. |
| “ERROR: Could not move the 'extension' folder aside.” | Quit Chrome with Cmd+Q, close Finder windows in this folder, start again. |
| “ERROR: Could not put the new version in place. The old version has been restored.” | Check whether `extension` is there. Otherwise rename `extension_alt_…` back ([section 16](#16-going-back-to-the-previous-version)). |
| “[i] Chrome-Pruefung ist in der Einrichtungsdatei abgeschaltet. …” (Chrome check is turned off in the setup file) | Make sure yourself that Chrome has been quit with Cmd+Q. |

---

## 14. Renewing the updater once

Some older customers still have a first version of the update program. It can't update itself. The new version keeps itself up to date with every update. Packages for US accounts already contain the new version; you only need this section if support tells you to.

**How to tell which version you have (Windows):** If the update window shows a line “Server: … (aus der Zugangsdatei)” or “Server: … (aus dem Update-Paket)”, you have the new version and don't need to do anything. If it shows “Melde an bei … ...” instead, it's the old one.

**When you need this:** when support tells you to, or when the old update program reports “Server nicht erreichbar” (server unreachable) although your internet works (and your subscription isn't suspended).

The renewal tool only shows German messages; the English meaning is given in parentheses.

### Windows

1. In the program folder, open the folder `extension\kunden-updater\`.
2. Double-click **`Updater-erneuern.bat`**. At the top of the window it says “Cash Lister - Updater erneuern” (renew updater).
3. Possible messages:
   - “Fertig - der Updater ist erneuert. … Diese Datei brauchst du nicht noch einmal. Die bisherige Fassung liegt als update.ps1.alt daneben.” (Done – the updater has been renewed; you won't need this file again; the previous version is kept as update.ps1.alt) → done.
   - “Der Updater ist schon auf dem neuesten Stand - nichts zu tun.” (The updater is already up to date – nothing to do.) → done.
   - “FEHLER: Diese Datei liegt nicht an der richtigen Stelle. …” (this file isn't in the right place) → The file must be started from the folder `extension\kunden-updater\`, and `update.ps1` must be next to `extension`. Nothing was changed.
   - “FEHLER: Neben dieser Datei fehlt der neue Updater update.ps1.” / “FEHLER: Die update.ps1 neben dieser Datei ist kein Cash-Lister-Updater.” (the new updater is missing / isn't a Cash Lister updater) → Update with your current updater first or contact support. Nothing was changed.
   - “FEHLER: Konnte die bisherige update.ps1 nicht sichern.” / “FEHLER: Konnte den neuen Updater nicht kopieren.” / “FEHLER: Konnte die update.ps1 nicht ersetzen.” (couldn't back up / copy / replace) → Nothing was changed. Is the folder read-only or open in another program? Try again.
   - “FEHLER: Die Kontrolle nach dem Kopieren ist fehlgeschlagen. Die bisherige update.ps1 wurde wiederhergestellt.” (the check after copying failed; the previous update.ps1 was restored) → Try again, otherwise tell support.
4. From now on use `update.bat` as usual. `update.bat` itself isn't replaced, and the setup file isn't touched.

### Mac

1. In the program folder, open `extension/kunden-updater/`.
2. Double-click **`Updater-erneuern.command`** (if necessary: right-click → “Open”).
3. Possible messages (window title “Cash Lister - neuen Updater einrichten (einmalig)” – set up the new updater, once):
   - “Fertig. Der neue Updater liegt jetzt hier: … Ab jetzt wie gewohnt: Chrome beenden (Cmd+Q), dann update.command doppelklicken. …” (Done; from now on as usual: quit Chrome with Cmd+Q, then double-click update.command) → done.
   - “Der neue Updater ist schon eingerichtet. Nichts zu tun.” (already set up, nothing to do)
   - “FEHLER: Diese Datei muss im Ordner extension/kunden-updater liegen - …” (must be in the extension/kunden-updater folder) → start it from there.
   - “FEHLER: Hier fehlt die neue update.command. Bitte zuerst mit dem bisherigen Updater aktualisieren.” / “FEHLER: Die update.command hier ist nicht der neue Updater. Bitte zuerst aktualisieren.” (the new update.command is missing here / isn't the new updater; update first)
   - “FEHLER: Die neue update.command hat Windows-Zeilenenden …” / “FEHLER: Die neue update.command ist beschaedigt. …” (Windows line endings / damaged) → contact support.
   - “FEHLER: Kann im Ordner … nicht schreiben.” / “FEHLER: Kann das Ausfuehrungsrecht nicht setzen.” / “FEHLER: Kann … nicht ersetzen.” / “FEHLER: Der Ordner ueber "extension" ist nicht erreichbar.” (can't write / can't set the execute permission / can't replace / folder above "extension" not reachable) → Close Finder windows in this folder, restart the Mac and try again. If it persists: tell support.
   - After every error: “An deinem bisherigen Updater wurde nichts geaendert.” (Nothing was changed in your current updater.)
   - If the double-click does nothing or you get “permission denied”: same procedure as for `update.command` ([section 13](#13-updates-on-a-mac), “make it executable”, or type `bash ` in Terminal and drag the file in).
   - Notes at the end: if there's no setup file next to `extension`, or if there are other `.command` files there (old updaters you can delete).

---

## 15. Minimum version: when your version is too old

Support can set a **minimum version**. Versions below it can **no longer sign in**.

How you notice it:
- During the regular sign-in check (regularly in the background, when Chrome starts, when the Dashboard opens), a version that's too old is **signed out silently**. The Dashboard then says “Not signed in”.
- The next time you try to sign in, you see: “Your version of the extension is outdated and no longer supported. Please contact support to get the new version.”

The update program is exempt from this: it can get the new version even then.

**Not confirmed:** which version is currently the minimum. Ask support.

What to do when you see “outdated”:
1. Look at the version number at the bottom of the sidebar.
2. **If it's old:** update ([section 12](#12-updates-on-windows) or [13](#13-updates-on-a-mac)). Then start Chrome and sign in again on the Dashboard.
3. **If it's already new but the message still appears:** the old background service is still running. Close Chrome completely (including the notification area, or Cmd+Q) and restart it, or reload the extension in `chrome://extensions`, in **every** Chrome profile ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)). Then sign in again.
4. If neither helps: contact support.

---

## 16. Going back to the previous version

After every successful update, the previous version is kept as the folder `extension_alt_<date>_<time>` next to `extension`.

1. Close Chrome completely ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)).
2. Rename the `extension` folder, e.g. to `extension_neu`.
3. Rename the `extension_alt_…` folder to **`extension`** (exactly this name, in the same place).
4. Start Chrome. The previous version is now running. Your settings are still there.

Notes:
- There's only **one** previous version; older ones are deleted during the update.
- If the previous version is too old, the server may reject it with “Your version of the extension is outdated …” ([section 15](#15-minimum-version-when-your-version-is-too-old)). Going back then doesn't help for long. Tell support what's wrong with the new version.
- **Caution when going back from 46.0 to 45.x** (only relevant if you used Cash Lister before 46.0): version 46.0 transferred your product database to the server and then cleared the list in Chrome. A 45 version doesn't know the database on the server and therefore shows an **empty product database**; on top of that, the old small window appears again instead of the Dashboard. The products aren't gone; they're on the server and are back with 46.0 or later. Only go back after talking to support.
- The next `update.bat` gets the newest version again.

---

## 17. Closing Chrome properly and refreshing the background service

### Closing Chrome completely (Windows)

1. Close all Chrome windows, **including those of other Chrome profiles**.
2. Check the notification area at the bottom right of the taskbar; click the arrow “^” if necessary. If there's a Chrome icon: right-click → “Exit”.
3. Alternatively, choose “Exit” in the Chrome menu (three dots at the top right). That closes all windows at once.
4. If necessary: Task Manager (Ctrl+Shift+Esc) → “Details” tab → end all `chrome.exe`.

Chrome often keeps running in the background if the option to keep running background apps is turned on under “System” in Chrome's settings. You can turn it off there if it bothers you. The exact wording depends on your Chrome version.

### Quitting Chrome completely (Mac)

Cmd+Q in Chrome, or in the “Chrome” menu → “Quit Google Chrome”. If necessary: Activity Monitor → “Google Chrome” → quit.

### Why a complete restart matters

The extension has a **background service** that runs all the time. It invisibly handles sign-in, the subscription status, listing, the Tracker, the backup and the connection to the server. After every update, the **background service has to be refreshed**, otherwise it keeps working with the old version. Chrome only reloads it on a complete restart or when the extension is reloaded, and that **for each Chrome profile separately**. The pages (Dashboard, Settings, Browser Lister, Tracker …), on the other hand, are loaded fresh from disk every time. If Chrome isn't restarted properly after an update, a **new interface runs with an old background service**. That looks like a program error. Typical signs:
- clicking the icon still opens the old small window instead of the Dashboard,
- “Sign in” on the Dashboard does nothing; after about 30 seconds “No response from the background service – please try again.” appears,
- buttons in the modules do nothing (e.g. “Start” in the Browser Lister),
- the “Your subscription” card is missing, or “Manage subscription” keeps reporting “Customer portal unavailable right now …”,
- “Your version of the extension is outdated …” although the sidebar shows the new version number,
- “Not possible: no response” or “Not possible: A listener indicated an asynchronous response …” with “Fetch settings from server”,
- profiles behave differently although they use the same folder.

**Rule of thumb for every update:** Only once Chrome has been restarted completely or the extension has been reloaded is the background service refreshed, and only then does the update take full effect.

### Reloading the extension (deletes nothing, refreshes the background service)

1. In Chrome, open `chrome://extensions`.
2. On the “Cash Lister” card, click the **circular arrow icon** (Reload).
3. With several Chrome profiles: repeat this in **every** profile that uses Cash Lister.

Reloading keeps settings, keys and your sign-in (the product database is on the server anyway). **But:** running Browser Lister or Tracker runs are interrupted. So don't reload the extension in the middle of a run. Afterwards, reload open Cash Lister tabs or open the modules again via the sidebar.

**Don't confuse:** “Remove” on the same card deletes all of the extension's data in Chrome.

---

## 18. Problems and solutions (collection)

### Clicking the icon does nothing

1. Is the Dashboard already open, maybe in another Chrome window? The click then jumps there. Check your other windows.
2. If the Cash Lister card in `chrome://extensions` shows an “Errors” button or the card is gray: see “Extension disappeared” below.
3. Reload the extension or restart Chrome completely ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)).
4. If that doesn't help: contact support with your version number and operating system.

### A small window opens instead of the Dashboard

Chrome still has an older version (before 46.0) loaded, e.g. because Chrome wasn't closed completely after the update. Restart Chrome completely or reload the extension in `chrome://extensions`, in every profile ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)). If the sidebar still shows an old number afterwards, the update wasn't successful: run `update.bat` again and read the messages.

### Signing in does nothing

1. **Wait up to 30 seconds.** After about 20 seconds “Server unreachable (…)” may appear, after about 30 seconds “No response from the background service – please try again.”.
2. If “No response from the background service …” appears: the extension's background service isn't answering.
   - Close Chrome **completely** and restart it ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)), or
   - `chrome://extensions` → click the circular arrow on “Cash Lister”.
   - Then open the Dashboard again and sign in again.
3. If another red message appears below the form: see the table in [section 5.5](#55-all-sign-in-messages) for its meaning.
4. If “Server unreachable (…)” appears although your internet works: in the settings, on the “eBay & Business Policies” tab, “Server & Product reservation” card, check whether there's something in the “Server address” field. If support hasn't given you an address: clear the field, click into another field, sign in again on the Dashboard ([section 5.4](#54-the-server-address-field)). The field on the Dashboard doesn't show a saved address.
5. If the Cash Lister card in `chrome://extensions` shows an “Errors” button: take a screenshot of its content and send it to support.
6. Only if none of this helps: contact support with the exact message, version number and operating system.

### Message: outdated

Text: “Your version of the extension is outdated and no longer supported. Please contact support to get the new version.”

Meaning: the server no longer accepts the version that's currently running **in Chrome's background**. Usually you were already signed out silently before (the Dashboard says “Not signed in”), and the message appears as soon as you try to sign in again. What to do: [section 15](#15-minimum-version-when-your-version-is-too-old).

### Subscription suspended

See [section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends): pay, then sign in again on the Dashboard.

### The modules in the sidebar are gray

You're not signed in, your account is disabled or your subscription is suspended. Which of these applies is shown in the box at the bottom of the sidebar and on the Dashboard ([section 5.6](#56-where-you-see-whether-youre-signed-in)). Only Dashboard and Settings are always clickable.

### Extension disappeared

Reported cases: “the extension is suddenly gone” or “gray / turned off”, sometimes with lost settings. The extension can't remove itself. The cause lies with Chrome or the folder.
**Not confirmed:** why this happens for some customers. Possible but unproven causes: Developer mode was turned off. The `extension` folder was moved, renamed or deleted (also by sync programs such as OneDrive, antivirus programs or an aborted update). Chrome deactivated the unpacked extension at startup.

**Very important: don't click “Remove” too quickly.** As long as the card is still there, your data in Chrome is usually still there too.

1. Open `chrome://extensions`. Is **“Developer mode”** at the top right on? If not: turn it on.
2. **Case A: the “Cash Lister” card is there but gray/turned off.**
   - Turn on the switch on the card.
   - If an error is shown, e.g. that files or the manifest file are missing: check whether the `extension` folder is still in its old place and contains `manifest.json`. Restore it if necessary (Recycle Bin, rename `extension_alt_…` back, extract the package again **to the same place**), then click the circular arrow on the card.
   - Your settings should then be back.
3. **Case B: the card is completely gone.** Then the extension was removed from Chrome, and Chrome also deleted its data in Chrome.
   - Check whether the `extension` folder with `manifest.json` still exists in the program folder. If it's missing: rename it back from `extension_alt_…` or extract the package again (preferably to `C:\CashLister`).
   - In `chrome://extensions` → “Load unpacked” → choose the `extension` folder.
   - Click the icon and sign in on the Dashboard (preferably with “Load setup file”; on a new installation the card is German at first: “Einrichtungsdatei einlesen”). **The server backup now restores your settings automatically** ([section 9](#9-settings-backup-on-the-server)). The “Backup” tab of the settings should say “Applied from server: …”.
   - **Your product database isn't lost.** It's on the server and is back after signing in.
   - **To redo by hand:** enter the OpenAI key on the “AI & Troubleshooting” tab (or import your own export file on the “Backup” tab). On the “Product filters” tab, check the filters “Min. stars”, “Min. reviews”, “Min. stock quantity” and the switches of all Amazon filters. If the device was set up as a server, turn the switch “This device is a server” back on in the “Server mode” card on the “eBay & Business Policies” tab.
4. Prevention: put the folder in `C:\CashLister` and leave it there. Leave Developer mode on. Use “Export settings” regularly.

### Settings gone (but the extension is still there)

Possible causes:
- The extension was removed and loaded again. For Chrome that's a new installation with empty storage.
- You're in a **different Chrome profile**. Each profile has its own settings. Check at the top right in Chrome which profile is open.
- “Import settings”, “Load setup file” or “Fetch settings from server” replaced the values.
- A second device on the same account backed up last, and you fetched its version ([section 9](#9-settings-backup-on-the-server)).

Solution:
1. Check whether you're signed in (Dashboard). If not: sign in. On a fresh installation, the settings are restored automatically in the process.
2. Open the settings → “Backup” tab → read the status line:
   - conflict text → decide ([section 9](#9-settings-backup-on-the-server)).
   - otherwise: click “Fetch settings from server” and confirm.
3. Additionally, import your latest export file if you want your OpenAI key back.
4. Reload open Cash Lister tabs.

Not recoverable without your own export file: the OpenAI key (you have to enter it again) and the competitors remembered by the Competitor scanner. The product database is on the server and isn't affected.

### Product database empty or “visible after sign-in”

- Not signed in → sign in on the Dashboard.
- “Server unreachable” → check your internet, try again later; the data is on the server.
- Right after the update to 46.0: the previous list is still being transferred (“… still being transferred to the server …”). Wait.
- Signed in with a different account? Each account has its own product database.
- Running a version before 46.0? See [section 16](#16-going-back-to-the-previous-version), “Caution when going back”.

### Update reports an error

- Windows: table in [section 12](#12-updates-on-windows). Mac: table in [section 13](#13-updates-on-a-mac).
- Rule: with errors before the replacement, your folder stays unchanged. You can simply try again.
- If the `extension` folder is gone after an error but `extension_alt_…` is there: rename it back ([section 16](#16-going-back-to-the-previous-version)).
- Most common causes: Chrome was still running, the setup file is missing or outdated, the folder isn't on C:, no internet connection, old updater ([section 14](#14-renewing-the-updater-once)), subscription suspended ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)).

### Mac-specific problems

| Problem | Solution |
|---|---|
| Double-clicking `update.command` does nothing / “permission denied” | `chmod +x` ([section 13](#13-updates-on-a-mac)) or start it via `bash ` in Terminal. |
| “unidentified developer” | Right-click → “Open” → “Open”. On newer macOS possibly System Settings → “Privacy & Security” → “Open Anyway” (**Not confirmed**, depends on the macOS version). |
| “bad interpreter: /bin/bash^M” | Ask support for a new file; don't open it in a text editor. |
| “Chrome laeuft noch” (Chrome is still running) | Cmd+Q, if necessary Activity Monitor. |
| “FEHLER: Anmeldung fehlgeschlagen (HTTP 402).” | Subscription suspended ([section 7.6](#76-subscription-suspension-what-happens-and-how-it-ends)). |
| The update ran, but the sidebar shows the old version or the small window opens | Quit Chrome with Cmd+Q and restart it, reload the extension if necessary. |
| `update.bat` on a Mac | Does nothing. On a Mac, `update.command` is responsible. |

### Pages show old values

- After “Fetch settings from server”, an import, “Load setup file” or the automatic restore: reload open Cash Lister tabs (settings, modules).
- After an update: check the version number at the bottom of the sidebar; if necessary restart Chrome completely or reload the extension.
- After your first sign-in: tabs that were already open still show German texts until you reload them.

### The Tracker shows a membership message and a blank page

If the Tracker says you need a membership for the Tracker and then shows a blank page, you're not signed in, your account isn't active or your subscription is suspended. Sign in on the Dashboard (or sort out the subscription), then open the Tracker again via the sidebar. No additional purchase is needed.

### Many products fail with “Amazon price too high (filter “Max price”)”

(The message used to be “Price is too high”.) Settings → “Product filters” tab → “Amazon filters” card → check “Max price” and its switch. Older installations often still have an upper limit of 100 there. Details in the Settings section.

---

## 19. What this help doesn't know for sure

For these questions, say openly that it isn't known for sure and refer the customer to support:

- Why the extension disappears from Chrome for some customers. There are only guesses (Developer mode, moved folder, OneDrive/antivirus, aborted update).
- Whether, and from which Chrome version on, Chrome turns off unpacked extensions when Developer mode is off.
- Which version is currently the minimum version.
- After how much unused time a sign-in (session) expires.
- Whether support limits the number of devices or Chrome profiles per account (there's no visible limit in the extension).
- The exact date of the first charge (your own payment page is what counts).
- How quickly a subscription suspension is lifted after a payment.
- Whether the subscription can be paused.
- Whether any tax is added to a US subscription beyond what the payment page shows.
- Whether support keeps older versions of the settings backup.
- Which part causes the size with “too large for the backup”.
- Whether product reservation and the sheet comparison reliably recognize every previously listed product as “already listed” after a reinstall.
- Which warnings Windows, macOS or antivirus programs show when starting the update programs, and the exact allow procedure on newer macOS versions.
- How support announces new versions.
- There's no description of the auction/Buy It Now check. Refer questions about it to support.

---

## 20. New in version 46.0

What customers coming from an earlier version (45.4/45.5) find different in this area:

- **New name and new logo:** the extension is called “Cash Lister” everywhere, and all pages have a new design with a sidebar on the left.
- **The small window that opened when you clicked the icon is gone.** The **Dashboard** opens in its own tab instead. If it's already open, the click jumps there.
- **Signing in and out on the Dashboard.** The sign-in card appears as long as you're not signed in. You sign out via the account button at the top right → “Sign out”; if something is running, Cash Lister asks first.
- **Setup file:** the button is now called “Load setup file” (it used to be “Einstellungen importieren” in the sign-in window).
- **The settings from the small window are now in the settings, “Prices & Listing” tab:**

  | Formerly in the small window | Now |
  |---|---|
  | “Preise” card (“% Aufschlag:”, “Fester Aufschlag (€):”, “Variable Preise (nach Preis-Range):”) | “Prices & Listing” tab, “Prices” card (“% markup”, “Fixed markup ($)”, “Variable prices (by price range)”) |
  | “End Price:” with the “End Price: An/Aus” button | “Price ending” with a switch |
  | “Domain:” | “Listing” card, “Country” (for US accounts “USA (amazon.com → ebay.com)”, set by your account) |
  | “Auto Submit Listing” | “Submit listing automatically” |
  | “Promoted Listing Ad Rate:” | “Ad rate (%)” |
  | “Min Price (AutoList):” / “Max Price (AutoList):” | “Product filters” tab, “Amazon filters” card: “Min price” / “Max price” (each with its own switch) |
  | “Schedule Listing Time:” | removed |
  | “Fill Required Item Specifics with AI” / “Fill Optional Item Specifics with AI” | “Item specifics (AI)” card: “Fill in required item specifics with AI” (the switch for optional item specifics was removed later) |
  | buttons for the modules | sidebar or cards on the Dashboard |
  | export/import settings, “fetch settings from server”, “back up this device to the server” | “Backup” tab |

  More about each setting is in the Settings section (`references/settings.md`).
- **Version number:** now at the bottom of the sidebar (e.g. “Version 46.11”), no longer at the top of the small window.
- **Renamed:** “Bulk Lister” is now called **“Browser Lister”**, “CSV Tracker” is now called **“Tracker”**. The Browser Lister only has the “Start” button now.
- **CSV Lister for everyone:** It used to be visible only to activated testers as “CSV-Lister (neu)”. Now “CSV Lister” is in the sidebar and on the Dashboard for all customers, and the tab is called “eBay & Business Policies” for everyone.
- **Messages now say “sign in on the Dashboard”** instead of “sign in in the popup”. If you're not signed in, the Tracker shows a message about a membership (see [section 5.9](#59-messages-elsewhere-that-mean-not-signed-in)).
- **Product database per account on the server:** all devices with the same account see the same list, with an “In progress” column. On the first start, the previous list is uploaded automatically. It's no longer in the export file and is no longer lost when the extension is removed ([section 8](#8-product-database-now-per-account-on-the-server)).
- **New: subscription and payment.** “Your subscription” card on the Dashboard with “Manage subscription” (customer portal), warnings when a payment is due, suspension if unpaid ([section 7](#7-subscription-and-payment)).
- **After the update to 46.0, a complete Chrome restart is a must** (or “Reload” in `chrome://extensions`, in every Chrome profile). If the small window still opens afterwards, the old version is still running ([section 17](#17-closing-chrome-properly-and-refreshing-the-background-service)).
- **Going back to 45.x** shows an empty product database ([section 16](#16-going-back-to-the-previous-version)).
- Unchanged: the update program (`update.bat`, `update.ps1`, `update.command`, `Updater-erneuern`), the setup file and the rules of the settings backup (conflict, “last backup wins”, 512 KB).
- **Later:** for US accounts, the interface is shown in English ([section 21.4](#214-amounts-and-language)).

Further changes in other areas (e.g. Dashboard, Browser Lister, Tracker, product database, settings) are described in the respective sections of this help.

---

## 21. Your US account (amazon.com → ebay.com)

With a US account, Cash Lister works with products from **amazon.com**, lists them on **ebay.com** and syncs them there with the Tracker. This section collects what's specific to US accounts.

> Note for the assistant: US accounts only exist in newer versions. How to tell: at the bottom of the sidebar there's a line “Marketplace: …”. If it's missing, the customer's version doesn't know countries yet – then ask them to update. From which version number on US accounts exist is **not confirmed** here.

### 21.1 How you see which country your account has

- **Sidebar**, at the bottom with the server status and sign-in: “Marketplace: amazon.com → ebay.com”.
- **Settings** → “Prices & Listing” tab → “Listing” card → “Country” field: “USA (amazon.com → ebay.com)”. When you're signed in, the selection is gray and below it says “Set by your account”.
- **Tracker** → “Filters” card → at “eBay site”: “Country: USA”.

### 21.2 The country belongs to your account

- Every account has **exactly one country**. Support sets it. As long as you're signed in, you can't change it in the extension.
- The extension takes over the country by itself when you sign in and during the regular checks of your sign-in. If support changes your country, you don't have to sign in again. If the sidebar still shows the old country afterwards, reload the Dashboard or sign out and back in.
- Settings from a backup (file import or “Fetch settings from server”) don't change the country. The country of your account always applies.
- **Both countries?** You need a separate account for each country. Then it's best to work with a separate Chrome profile per country, because settings, sign-in and your Amazon and eBay sign-ins apply per Chrome profile. Whether and how you get a second account is up to support.
- If the country changes while a module is open, the listers and the Tracker stop or ask for a freshly loaded report. The messages for this are in `references/messages-and-errors.md`, section 24.

### 21.3 What your work profile needs

In the Chrome profile in which the Browser Lister, CSV Lister and Tracker run:

1. Signed in to **amazon.com** with a **delivery address in the US**: on Amazon, set a US ZIP code at the top left under “Deliver to”.
2. Prices in **US dollars**: on Amazon, set the currency to USD under “Language & Currency”.
3. **Prime:** on amazon.com, Cash Lister assumes that you shop with Prime. A Prime offer therefore counts as free shipping. An offer without the Prime badge that only ships free from a minimum order value (“over $…”) only counts if its price reaches that value.
4. Signed in to **ebay.com** (Seller Hub). The Tracker, CSV Lister and Sales overview fetch their reports and upload their files through your ebay.com session.

If amazon.com doesn't show a US delivery address, or shows prices in euros (or another foreign currency) instead of dollars, the listers and the Tracker stop **immediately**. This prevents wrong results: no product is removed from the product database because of it, and no listing is set to 0. Set the delivery address or the currency correctly on Amazon and then start again (messages: `references/messages-and-errors.md`, section 24).

### 21.4 Amounts and language

- All amounts are **US dollars**. That's why the settings show “$” instead of “€”, e.g. “Fixed markup ($)”; the price ranges and “Min price”/“Max price” are dollar amounts too. Nothing is converted: markups and price limits are dollar amounts.
- The AI writes titles and item specifics in **English**.
- **Interface language:** For a US account, Cash Lister (Dashboard, settings, modules, messages) is shown in **English** automatically. You'll find the setting under Settings → “Appearance” tab → “Language” with the options “Automatic (by country)”, “Deutsch” and “English” (note: “Automatic = based on your account’s country · tabs already open switch after a reload”). With “Automatic (by country)” – the default – your US account gets English.
  - **Before your very first sign-in** on a new installation or in a new Chrome profile, the country isn't known yet, so the interface is German until then (see [section 5.1](#51-what-you-see-when-youre-not-signed-in)). After signing in, the Dashboard switches to English by itself; other tabs that were already open switch after a reload.
  - If you want English before signing in, you can choose “English” in the settings: in German they're called “Einstellungen” (sidebar), tab “Darstellung”, field “Sprache”.
  - A running Tracker or CSV Lister tab doesn't switch language in the middle of a run; reload it when no run is going.
  - A few things stay German: `update.bat` and the update window up to the sign-in (sections [12](#12-updates-on-windows) and [13](#13-updates-on-a-mac)), the `Updater-erneuern` tool, the readme `LIESMICH.txt`, the name of the export file `einstellungen-privat-<date>.json` and the tab title “Auto-Listing - <ASIN>  FEHLER! Nicht angemeldet!” on an Amazon page when you're not signed in.

### 21.5 What's specific to US accounts – overview

| Area | With a US account | Details |
|---|---|---|
| Settings | Settings that only apply to ebay.de are hidden: the VAT details, the GPSR option and everything about the “New: Other” condition (including the “New: Other” card and the checkbox in the price rules). Values saved earlier stay but have no effect on ebay.com. | `references/settings.md`, 6.1 |
| Browser Lister | Always condition “New”. Product identifier UPC with “Does not apply”. No toy warning notice, no GPSR details, no VAT. Titles and item specifics in English. | `references/listing-on-ebay.md`, 29 |
| CSV Lister | ebay.com upload template. Brand “Unbranded” when there's no brand, UPC instead of EAN (“Does not apply” when there's no number). eBay Motors categories are avoided. | `references/sales-overview-and-csv-lister.md`, B21 |
| Tracker | Checks on amazon.com, uploads to ebay.com. “eBay site” is only a display (“Country: USA”). Emergency brake if amazon.com shows no US delivery address or no dollar prices. | `references/tracker.md`, 28 |
| Product database and the “→ database” button | Links from amazon.de aren't accepted. Products open on amazon.com. | `references/finding-products-and-database.md`, 17 |
| Competitor scanner | Only seller pages from ebay.com. Searches on amazon.com. | `references/finding-products-and-database.md`, 17 |
| Sales overview | The active listings report and the orders report from ebay.com work. The traffic report and “End worst listings” aren't available for ebay.com yet. | `references/sales-overview-and-csv-lister.md`, A13 |
| Subscription | $170 per month for the first shop, $60 for each additional shop, in US dollars, no German VAT. | [Section 7](#7-subscription-and-payment) |

### 21.6 What isn't confirmed here

- From which version number on US accounts exist.
- When the traffic report and “End worst listings” will come for ebay.com.
- Taxes (e.g. sales tax), fees and legal obligations in the US: that's general knowledge about eBay and Amazon, not part of this guide, and not binding information.
