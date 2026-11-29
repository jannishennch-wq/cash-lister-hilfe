# The Dashboard and the sidebar

This section explains the start page of Cash Lister, the **Dashboard**, and the **sidebar** that sits on the left of every Cash Lister page. It covers how to open the Dashboard, what every number, card and button means, how to sign in and out, what the subscription displays tell you and what you see when the server can't be reached.

> Note for the assistant: Everything here reflects the current version of the extension as US customers see it (English interface, account country USA). Labels are quoted exactly as they appear on screen. Passages marked **Not confirmed:** are open points. Tell the customer honestly that you don't know for sure and refer them to support. Don't make anything up. Numbers in examples (e.g. “370 of 1,000”, “Server-1”) are just examples.

## Contents

1. [What the Dashboard is](#1-what-the-dashboard-is)
2. [Opening the Dashboard](#2-opening-the-dashboard)
3. [Layout at a glance](#3-layout-at-a-glance)
4. [The sidebar](#4-the-sidebar)
   - [4.1 Logo and modules](#41-logo-and-modules)
   - [4.2 Locked entries when you're not signed in](#42-locked-entries-when-youre-not-signed-in)
   - [4.3 Server status at the bottom of the sidebar](#43-server-status-at-the-bottom-of-the-sidebar)
   - [4.4 Version number](#44-version-number)
5. [Opening modules: own tab, never a second tab](#5-opening-modules-own-tab-never-a-second-tab)
6. [The header: greeting and status line](#6-the-header-greeting-and-status-line)
7. [The bell (notifications)](#7-the-bell-notifications)
8. [The account button and signing out](#8-the-account-button-and-signing-out)
9. [The sign-in card](#9-the-sign-in-card)
   - [9.1 When it appears](#91-when-it-appears)
   - [9.2 Signing in with username and password](#92-signing-in-with-username-and-password)
   - [9.3 Signing in with the setup file](#93-signing-in-with-the-setup-file)
   - [9.4 Server address (only change when told to)](#94-server-address-only-change-when-told-to)
   - [9.5 All sign-in messages](#95-all-sign-in-messages)
   - [9.6 Account disabled](#96-account-disabled)
   - [9.7 Subscription suspended](#97-subscription-suspended)
   - [9.8 Outdated version](#98-outdated-version)
10. [The four key figures](#10-the-four-key-figures)
    - [10.1 Active listings](#101-active-listings)
    - [10.2 Products in the database](#102-products-in-the-database)
    - [10.3 Listed today](#103-listed-today)
    - [10.4 Tracker, last run](#104-tracker-last-run)
11. [Activity (the module cards)](#11-activity-the-module-cards)
    - [11.1 How a card is built](#111-how-a-card-is-built)
    - [11.2 Collect products card](#112-collect-products-card)
    - [11.3 CSV Lister card](#113-csv-lister-card)
    - [11.4 Browser Lister card](#114-browser-lister-card)
    - [11.5 Tracker card](#115-tracker-card)
12. [The Today checklist](#12-the-today-checklist)
13. [Server devices (server mode) on the Dashboard](#13-server-devices-server-mode-on-the-dashboard)
14. [Subscription: warning bar and Your subscription card](#14-subscription-warning-bar-and-your-subscription-card)
    - [14.1 When the subscription displays appear](#141-when-the-subscription-displays-appear)
    - [14.2 The warning bar at the top](#142-the-warning-bar-at-the-top)
    - [14.3 The Your subscription card](#143-the-your-subscription-card)
    - [14.4 Manage subscription (customer portal)](#144-manage-subscription-customer-portal)
    - [14.5 The payment page](#145-the-payment-page)
    - [14.6 Suspension and unlocking after payment](#146-suspension-and-unlocking-after-payment)
15. [When the server is unreachable](#15-when-the-server-is-unreachable)
16. [How up to date the Dashboard is](#16-how-up-to-date-the-dashboard-is)
17. [Colors and symbols](#17-colors-and-symbols)
18. [Frequently asked questions](#18-frequently-asked-questions)
19. [Problems and solutions](#19-problems-and-solutions)
20. [What this help doesn't know for sure](#20-what-this-help-doesnt-know-for-sure)
21. [New in version 46.0](#21-new-in-version-460)

---

## 1. What the Dashboard is

The **Dashboard** is the start page of Cash Lister. Since version 46.0 it replaces the small window (popup) that used to open when you clicked the Cash Lister icon.

At a glance, the Dashboard shows you:

- whether you're signed in and whether the server can be reached,
- how many listings you have, how many products are in your product database and how many were listed today,
- what the Tracker, the Browser Lister and (if you use it) the CSV Lister are doing right now,
- a small daily checklist (“Today”),
- notifications when something needs your attention (bell at the top right),
- your subscription (“Your subscription” card) once billing is running for you.

You also **sign in and out on the Dashboard**. Clicking a card or a sidebar entry opens the matching module in its own tab.

Good to understand:

- **The Dashboard mostly just displays.** It doesn't start or stop any runs. You can close it at any time; the Tracker, Browser Lister and CSV Lister keep running in their own tabs. How to start and stop them is explained in `tracker.md`, `listing-on-ebay.md` and `sales-overview-and-csv-lister.md`.
- **What the Dashboard does by itself when it opens:** It checks once whether your sign-in is still valid (the extension asks the server in the background). In a freshly set-up Chrome profile it also turns on two basic settings if they've never been set: “Submit listing automatically” and “Fill in required item specifics with AI” (both under Settings → “Prices & Listing” tab). If you've already set these switches yourself, the Dashboard leaves them alone.
- **The tab is called** “Cash Lister – Dashboard”.

---

## 2. Opening the Dashboard

**Way 1: click the Cash Lister icon** (top right in Chrome, next to the address bar).

1. Click the Cash Lister icon once.
2. If the Dashboard isn't open yet, it opens in a **new tab**.
3. If the Dashboard is already open somewhere (even in another Chrome window), the click **jumps** to that tab and brings its window to the front. No second Dashboard tab is created.

The icon is the Cash Lister logo: a dark blue rounded square with three stacks that get taller to the right (blue, turquoise, yellow) and a small sparkle.

**Way 2: via the sidebar.** Every Cash Lister page (Settings, Tracker, Browser Lister and so on) has the sidebar on the left. Its top entry, “Dashboard”, takes you back to the Dashboard (see [section 4](#4-the-sidebar)).

**Can't see the icon?** General Chrome knowledge, not specific to Cash Lister: Chrome often hides extensions behind the puzzle icon to the right of the address bar. Click the puzzle icon, then the pin next to “Cash Lister”. The icon then stays in the toolbar.

**Opening the settings directly:** Right-click the Cash Lister icon and choose “Options” to open the “Cash Lister – Settings” page (that's standard Chrome behavior for extensions with a settings page). It's easier to use the “Settings” entry in the sidebar.

---

## 3. Layout at a glance

From top to bottom (on a wide screen):

```
+---------------+--------------------------------------------------------------+
| Sidebar       | Header: "Hello, <name>"            [Bell]  [Account button]  |
|               |         Weekday, date · server status                        |
| Cash Lister   +--------------------------------------------------------------+
| Listing &     | (only when needed) orange/red subscription warning bar       |
| Tracking      +--------------------------------------------------------------+
|               | (only when not signed in) sign-in card                       |
| WORK          +--------------------------------------------------------------+
|  Dashboard    | Key figures: Active listings | Products in the database |   |
|  Product DB   |              Listed today    | Tracker, last run             |
|  CSV Lister   +--------------------------------------------------------------+
|  Browser L.   | Activity: Collect products | CSV Lister | Browser Lister |    |
|  Tracker      |           Tracker                                            |
| ANALYZE       +--------------------------------------------------------------+
|  Sales overv. | Today: checklist with 4 items                                |
|  Competitor s.+--------------------------------------------------------------+
| SYSTEM        | (only with billing) "Your subscription" card                 |
|  Settings     |                                                              |
|               |                                                              |
| Server status |                                                              |
| Version 46.x  |                                                              |
+---------------+--------------------------------------------------------------+
```

In a narrower window, the key figures and the Activity cards move into two columns; in a very narrow window they stack on top of each other.

**If the Chrome window is narrow** (about half the screen or less), the layout changes more:

- The sidebar then sits **at the top** as a horizontal row of buttons (you can scroll it sideways if needed) instead of on the left.
- The group headings, the **server status** and the **version number** of the sidebar are **hidden** then. To see them, make the window wider or maximize it.
- The account button only shows the round circle with your initials.
- The sign-in card is in a single column (form on top, setup file below).

---

## 4. The sidebar

The sidebar sits on the left of **every** Cash Lister page: Dashboard, Product database, CSV Lister, Browser Lister (including its status report), Tracker, Sales overview, Competitor scanner and Settings. It looks the same everywhere.

### 4.1 Logo and modules

At the very top is the logo with “**Cash Lister**” and below it “Listing & Tracking”.

Below that are the modules, in three groups:

| Group | Entry | Opens |
|---|---|---|
| **Work** | “Dashboard” | this start page |
| | “Product database” | the “Cash Lister – Product database” page (see `finding-products-and-database.md`) |
| | “CSV Lister” | the “Cash Lister – CSV Lister” page (see `sales-overview-and-csv-lister.md`) |
| | “Browser Lister” | the “Cash Lister – Browser Lister” page (formerly “Bulk Lister”, see `listing-on-ebay.md`) |
| | “Tracker” | the “Cash Lister – Tracker” page (formerly “CSV Tracker”, see `tracker.md`) |
| **Analyze** | “Sales overview” | the “Cash Lister – Sales overview” page (see `sales-overview-and-csv-lister.md`) |
| | “Competitor scanner” | the “Cash Lister – Competitor scanner” page (see `finding-products-and-database.md`) |
| **System** | “Settings” | the “Cash Lister – Settings” page (see `settings.md`) |

- The entry for the page you're on is **highlighted**. Clicking it just scrolls the page back to the top.
- Every other entry opens the module in **its own tab** or jumps to the tab that's already open (see [section 5](#5-opening-modules-own-tab-never-a-second-tab)).
- On the Browser Lister's status report, no entry is highlighted.
- **CSV Lister:** Since version 46.0 the entry is in the sidebar for all customers. If it's missing for you, ask support.

### 4.2 Locked entries when you're not signed in

If you're **not signed in**, your **account is disabled** or your **subscription is suspended**, all entries are **grayed out and can't be clicked**, except:

- “Dashboard” (that's where you sign in),
- “Settings” (always available).

After you sign in, the entries become clickable again by themselves (within about 15 seconds at the latest, immediately on the Dashboard).

### 4.3 Server status at the bottom of the sidebar

At the bottom of the sidebar there's a small colored dot with a text and one or two small lines below it. When a page first loads, it briefly says “Checking connection…”. After that, these states are possible:

| Dot | Text | Second line | Third line | Meaning |
|---|---|---|---|---|
| green | “Server connected” | “signed in as <name>” | “Product reservation on” | All good. The extension recently checked your sign-in with the server successfully. |
| orange | “Server unreachable” | “not responding since today 2:05 PM” or “last reached today 1:30 PM” (or empty) | “Listers on hold” | The server didn't answer the last time. See [section 15](#15-when-the-server-is-unreachable). |
| red | “Account disabled” | “signed in as <name>” | “Product reservation off” | Support has disabled your account. See [9.6](#96-account-disabled). |
| red | “Subscription suspended” | “Details on the Dashboard” | “Product reservation off” | Your account is suspended because of your subscription. See [9.7](#97-subscription-suspended). |
| gray | “Not signed in” | (empty) | “Product reservation off” | You're not signed in. Sign in on the Dashboard ([section 9](#9-the-sign-in-card)). |

What the lines mean:

- **“Product reservation”** is the feature that prevents two Cash Lister customers from listing the same Amazon product. It needs you to be signed in and the server to be reachable. More in `listing-on-ebay.md` and `finding-products-and-database.md`.
- **“Listers on hold”** means: as long as the server doesn't respond, the Browser Lister and the CSV Lister take no new products from the product database. The Browser Lister waits and resumes by itself once the server answers again.
- **“Marketplace: …”** (another small line): the country of your account. For a US account it says “Marketplace: amazon.com → ebay.com”. Support sets the country on your account. What's specific to US accounts is in `account-and-installation.md`, section 21.

How the sidebar knows this: the extension regularly checks in the background, when Chrome starts and every time you open or reload the Dashboard, whether your sign-in is still valid. “Server unreachable” appears

- as soon as a request to the product database on the server fails (immediately), or
- when the last successful check was more than about an hour ago.

The sidebar itself doesn't contact the server. It only reads what the extension last learned in the background and refreshes about every 15 seconds while the page is visible.

### 4.4 Version number

At the very bottom of the sidebar is the version, e.g. “**Version 46.11**”. That's the version currently loaded in Chrome. You'll need this number when you contact support. (In the old popup it used to be at the top, e.g. “v45.4”.)

If you don't see a version number, the window is too narrow (the sidebar is then at the top, see [section 3](#3-layout-at-a-glance)). Make the window wider or maximize it.

---

## 5. Opening modules: own tab, never a second tab

Whether you click in the sidebar, on a card under “Activity” or on a notification in the bell:

1. If the module **isn't open yet**, it opens in a **new tab**.
2. If the module is **already open** (even in another Chrome window), Cash Lister **jumps** to that tab and brings the window to the front. **No second tab** of the same module opens.

Why it works this way: a Tracker or Browser Lister run only lives as long as its tab is open. Two tabs of the same module would overwrite each other's saved state. That's why every click always leads to the one open tab.

Tip: Don't close the tab of a running Tracker or Browser Lister. The Dashboard then shows “interrupted” or “Tab closed” (see [section 11](#11-activity-the-module-cards)).

---

## 6. The header: greeting and status line

At the very top of the Dashboard there's a large heading and a small line below it.

**Heading (greeting):**

- Signed in: “Good morning, <name>” (before 11 a.m.), “Hello, <name>” (11 a.m. to 6 p.m.) or “Good evening, <name>” (from 6 p.m.). The name is the display name of your account (otherwise your username).
- Not signed in, disabled or subscription suspended: “Welcome to Cash Lister”.

**Small line below:** today's date with the weekday and the server status, e.g. “Monday, October 26 · Server connected”. Possible server statuses:

| Status | Meaning |
|---|---|
| “Server connected” | Signed in, server responds. |
| “Server unreachable” | Signed in, but the server didn't respond the last time ([section 15](#15-when-the-server-is-unreachable)). |
| “Account disabled” | Support has disabled the account ([9.6](#96-account-disabled)). |
| “Subscription suspended” | Account suspended because of the subscription ([9.7](#97-subscription-suspended)). |
| “not signed in” | You're not signed in. |

On the right of the header are the **bell** ([section 7](#7-the-bell-notifications)) and the **account button** ([section 8](#8-the-account-button-and-signing-out)).

---

## 7. The bell (notifications)

The round button with the **bell** at the top right collects notifications that need your attention.

- **Small dot on the bell:** there's at least one notification. If the dot is **red**, at least one of them is serious (e.g. Tracker stopped, payment overdue). Otherwise it's turquoise.
- **Click the bell** to open the list. Click it again, click somewhere else or press Esc to close it.
- **No notifications:** then it says “No notifications – all good.”
- **When you're not signed in** (and also when your account is disabled or your subscription is suspended), the bell shows no notifications and no dot; when opened it also says “No notifications – all good.”. That does **not** mean everything is fine: check the sign-in card ([section 9](#9-the-sign-in-card)).

Some notifications can be clicked. The click then opens the matching module (or jumps to its tab) or the payment page. All possible notifications, in the order in which they appear:

| Heading | Text below | Color | Click leads to |
|---|---|---|---|
| “Payment due”, “Payment overdue”, “First payment failed”, “Subscription suspended”, “Subscription ended” or “No subscription set up yet” | same as in the subscription warning bar ([14.2](#142-the-warning-bar-at-the-top)) | orange or red | payment page in a new tab (if known), otherwise nothing |
| “Server unreachable” | “Not responding since today 2:05 PM.” or “Last reached today 1:30 PM.”, followed by “Without the server, the listers don't take products from the database – the Browser Lister waits and then resumes on its own.” | orange | nothing |
| “<device name> hasn't reported for 12 min” | “Last report today 2:05 PM. Is Chrome with Cash Lister running there, with internet?” | orange | nothing (see [section 13](#13-server-devices-server-mode-on-the-dashboard)) |
| “Tracker stopped” | “Too many items without a result – check the Tracker.” | red | Tracker |
| “Tracker run interrupted” | “At 370 of 1,000 – resume in the Tracker.” | orange | Tracker |
| “Tracker waiting” | “Amazon blocked briefly; the Tracker resumes on its own afterwards.” | orange | Tracker |
| “Browser Lister tab closed” | “The run ends after the current product.” or, during a pause of the timer, “The run ends after the pause.” | orange | Browser Lister |
| “CSV Lister run interrupted” | “The tab was closed. The CSV Lister cleans up the next time it opens.” | orange | CSV Lister |
| “CSV Lister: upload failed” | the CSV Lister's error text (shortened) | red | CSV Lister |
| “CSV Lister stopped” | the reason (shortened) | orange | CSV Lister |
| “<number> products waiting for the eBay result” | “Fetch the results from eBay in the CSV Lister.” (button “Fetch results from eBay”) | neutral | CSV Lister |
| “Settings: two devices” | “Another device backed up different settings. Decide under Settings → Backup which version applies.” | orange | Settings |
| “Settings too large for the backup” | “<number> KB – they won't be backed up on the server.” | orange | nothing |

Important:

- The Tracker, Browser Lister and CSV Lister notifications concern **this PC only**. What's running on server devices is shown on the cards under “Activity” ([section 13](#13-server-devices-server-mode-on-the-dashboard)).
- What “Tracker stopped” (emergency brake), “Tracker waiting” (block by Amazon) and “interrupted” mean exactly and how to continue is explained in `tracker.md`.
- What to do about “Settings: two devices” is explained in `settings.md` and `account-and-installation.md` (“Backup” tab).

---

## 8. The account button and signing out

The **account button** is the wide button at the very top right. On its left is a round circle with your **initials** (the first letters of your name, at most two, e.g. “JD” for “john.doe”), on its right your name with a small line below it.

**What the account button shows:**

| State | Circle | Name | Small line |
|---|---|---|---|
| signed in | initials | your name | “signed in” |
| signing out | initials | your name | “signing out…” |
| subscription suspended | “?” or initials | “Not signed in” or your name | “Subscription suspended” |
| account disabled | initials | your name | “Account disabled” |
| not signed in | “?” | “Not signed in” | (empty) |

**Clicking the account button:**

- **Signed in:** a small menu opens. At the top it shows your name and “Signed in · Server connected” (or “Signed in · Server unreachable”). Below that is the entry **“Sign out”** with the note “The modules lock until you sign in again.” Clicking somewhere else or pressing Esc closes the menu.
- **Not signed in, disabled or subscription suspended:** nothing opens. The click puts the cursor into the “Username” field of the sign-in card (tooltip “Go to sign-in form”).

**Signing out, step by step:**

1. Click the account button at the top right.
2. Click “Sign out” in the menu.
3. If the Tracker, the Browser Lister or the CSV Lister is running on **this PC** right now, Chrome asks: “Currently running on this PC: Tracker, Browser Lister. After you sign out, the modules lock. Sign out anyway?” (the list names what's running). “Cancel” keeps you signed in, “OK” continues.
4. The account button briefly shows “signing out…”.
5. Then the sign-in card appears and the modules in the sidebar are grayed out.

Good to know:

- After signing out, the modules lock. A run on this PC can't continue normally then. So don't sign out in the middle of a run.
- If the server can't be reached when you sign out, the extension still signs you out on this PC. You won't get stuck.
- If this device is set up as a server device ([section 13](#13-server-devices-server-mode-on-the-dashboard)), it disappears from the Dashboards of your other devices when you sign out.

---

## 9. The sign-in card

### 9.1 When it appears

The sign-in card is at the top of the Dashboard (below the header) when

- you're **not signed in** (heading “Not signed in”),
- your **account is disabled** (heading “Account disabled”, orange) or
- your **subscription is suspended** (heading “Subscription suspended”, red).

Once you're signed in, the card disappears.

The card has two halves:

- **Left:** heading, explanation and the form with “Username”, “Password” and the “Sign in” button. The explanation normally reads “Sign in with your account. This page then fills in on its own.”
- **Right:** “Setup file” with the text “Got a file from support? It brings your settings and account along and signs you in right away.”, the “Load setup file” button and, at the very bottom, an expandable section “Server address (only change when told to)”.

**Very first sign-in on a new installation:** Until you've signed in once, Cash Lister doesn't know your account's country yet, so the Dashboard is still in German. The sign-in card then shows “Nicht angemeldet” (Not signed in), the fields “Benutzername” (Username) and “Passwort” (Password), the button “Anmelden” (Sign in) and, on the right, “Einrichtungsdatei einlesen” (Load setup file). Sign in as usual. As soon as your US account is signed in, the Dashboard switches to English by itself. Other Cash Lister tabs that were already open switch after you reload them. More in `account-and-installation.md`, section 21.4.

### 9.2 Signing in with username and password

1. Open the Dashboard (click the Cash Lister icon).
2. In the left half of the sign-in card, enter your username under “Username”.
3. Enter your password under “Password”.
4. Click “**Sign in**” (or press Enter in the password field).
5. Below the button it says “Signing in…”. The button is locked meanwhile.
6. **Success:** the sign-in card disappears, the password field is cleared, the heading shows e.g. “Hello, <name>”, the sidebar says “Server connected” and the modules become clickable. The numbers and cards fill in within a few seconds.
7. **No success:** a red message appears below the button. What it means is listed in [9.5](#95-all-sign-in-messages).

You get your username and password from support. They're also in your setup file. Don't share them.

What happens in the background after you sign in (you don't need to do anything):

- The extension fetches the status of your subscription (for the “Your subscription” card).
- It takes care of backing up your settings on the server. In a freshly installed Chrome profile it restores an existing backup. Details are in `account-and-installation.md`.
- If there's still a product database from an older version on this PC, it uploads it to your product database on the server ([10.2](#102-products-in-the-database)).

### 9.3 Signing in with the setup file

You get the **setup file** from support. It's called `zugang.json` or `cash-lister-einrichtung-<your username>.json` (older files may be called `leck-atakan-einrichtung-<your username>.json`). It contains settings and your account (username and password). **Don't share it.**

1. Open the Dashboard. You must be signed out, otherwise the sign-in card isn't there.
2. In the right half of the sign-in card, click “**Load setup file**”.
3. Choose your setup file in the file dialog (`.json` files are offered).
4. A green message appears: “<number> settings applied – signing in…”. Your username and password are now in the form on the left, and signing in starts by itself.
5. Continue as in [9.2](#92-signing-in-with-username-and-password), from step 5.

Important:

- The file **overwrites** the settings in this Chrome profile with everything that's in the file.
- If the file contains no sign-in details, it says “<number> settings applied. The file had no sign-in details – please sign in manually.” Then sign in as in [9.2](#92-signing-in-with-username-and-password).
- If the file comes from an older version and still contains a product list, the extension uploads it to your product database on the server after you sign in.
- If you're already signed in, there's no sign-in card. To load settings from a file in that case, use Settings → “Backup” tab → “Import settings” (see `settings.md` and `account-and-installation.md`).

Messages while loading:

| Message | Meaning | What to do |
|---|---|---|
| “<number> settings applied – signing in…” | File read, signing in. | Wait. |
| “<number> settings applied. The file had no sign-in details – please sign in manually.” | File read, but without username/password. | Sign in manually. |
| “The file isn't valid JSON.” | The file is damaged or isn't a setup file. | Choose the right file; if in doubt, ask support for a new one. |
| “This isn't a settings file.” | The file has the wrong content. | Choose the right file. |
| “Import failed: …” | Chrome couldn't save the settings. | Restart Chrome and try again; otherwise contact support. |

### 9.4 Server address (only change when told to)

At the very bottom of the right half of the sign-in card is the expandable section “**Server address (only change when told to)**”. When you expand it, you see an input field with the address currently in use (if none is known, it shows the gray text “set automatically”).

- **Only change the address if support explicitly tells you to.** Normally it's set automatically.
- A change takes effect as soon as you leave the field.
- If you changed the address by mistake: clear the field completely and click somewhere else. The default then applies again.
- A setup file can also bring the address along.
- You'll find the same address under Settings → “eBay & Business Policies” tab → “Server & Product reservation” card → “Server address”, together with the “Check connection” button (see `settings.md`). The settings also open when you're not signed in.

This help doesn't give out the address itself. If a customer asks for it, refer them to support.

### 9.5 All sign-in messages

The messages appear below the “Sign in” button; error messages are red.

| Message (exact) | Meaning | What to do |
|---|---|---|
| “Signing in…” | Signing in is in progress (gray, not an error). | Wait, up to about 20 seconds. |
| “Wrong name or password.” | Username or password is wrong. For security reasons the server doesn't say which of the two. | Check upper and lower case, no spaces at the start or end. The safest way is to sign in with the setup file ([9.3](#93-signing-in-with-the-setup-file)). If that doesn't work, ask support. |
| “Name and password are required” | One of the two fields was empty. | Fill in both fields. |
| “Too many failed attempts. Please wait <number> seconds.” (or “Too many failed attempts. Please wait a moment.”) | After several wrong attempts, the server blocks briefly. | Wait the stated time, then try again with the correct details. |
| “This account has been disabled.” | Support has disabled your account. | Contact support ([9.6](#96-account-disabled)). |
| “Sign-in rejected: subscription suspended.” (at the same time the card's heading changes to “Subscription suspended”, and below it the server's text appears, e.g. “Your subscription has expired – please renew your payment or contact support.”) | Username and password are correct, but your account is suspended because of the subscription. | See [9.7](#97-subscription-suspended). |
| “Your version of the extension is outdated and no longer supported. Please contact support to get the new version.” | Your installed version is too old to sign in. | See [9.8](#98-outdated-version). |
| “Server unreachable (…). Check the address or try again later.” | The server didn't respond. The parentheses show the server address currently in use. | Check your internet, wait a few minutes, try again. Only change the server address when told to ([9.4](#94-server-address-only-change-when-told-to)). If it persists, ask support. |
| “No response from the background service – please try again.” | After 30 seconds there was no answer from the extension in the background. Often the old background service is still running after an update. | Try again. If that doesn't help: refresh the background service (restart Chrome completely, otherwise `chrome://extensions` → “Reload” on the Cash Lister card), see `account-and-installation.md`. |
| “No server address set. Please enter one (Settings → eBay → “Server & Product reservation”).” | No server address is known. This normally shouldn't happen. “eBay” here means the “eBay & Business Policies” tab. | Contact support and ask for the right address or a setup file. |
| “Sign-in failed (HTTP <number>).” or another text from the server | Some other error on the server. | Try again later; otherwise contact support with the exact wording. |

### 9.6 Account disabled

If support has disabled your account, you see:

- in the sign-in card, the orange heading “Account disabled” and the text “Account disabled – please contact support. You can sign in here with a different account.”,
- in the account button, your name with “Account disabled”,
- in the sidebar, a red dot with “Account disabled” and “Product reservation off”,
- all modules except Dashboard and Settings grayed out.

What to do: contact support. Only support can re-enable your account. This help can't promise anything about it.

### 9.7 Subscription suspended

If your account is suspended because of the subscription (e.g. because a payment is missing), you see:

- in the sign-in card, the red heading “**Subscription suspended**” and below it the server's text, e.g. “Your subscription has expired – please renew your payment or contact support.” (if there's no text, it says “Please renew the payment or contact support.”),
- if the extension knows your payment page: the “**Go to payment page**” button and next to it “Sign in here again after paying.”,
- “Subscription suspended” in the header line and in the account button,
- in the sidebar, a red dot with “Subscription suspended”, “Details on the Dashboard” and “Product reservation off”,
- all modules except Dashboard and Settings grayed out.

How to get back in:

1. Click “Go to payment page” (opens in a new tab). If the button is missing, ask support for your personal payment link.
2. Pay or set up the subscription there.
3. Go back to the Dashboard and **sign in again** ([9.2](#92-signing-in-with-username-and-password)).
4. If signing in still doesn't work and “Subscription suspended” comes up again, the payment probably hasn't reached support yet. Wait a few minutes and try again. If it persists, contact support. How long unlocking takes exactly is not confirmed (see [14.6](#146-suspension-and-unlocking-after-payment)).

The suspension stays on display (sign-in card, account button, sidebar) until you sign in again successfully. While you're suspended, the account button has no menu with “Sign out”.

### 9.8 Outdated version

If your installed version is too old, the server refuses the sign-in. You then see: “Your version of the extension is outdated and no longer supported. Please contact support to get the new version.” If you were already signed in, you're signed out at the next check, and the Dashboard shows “Not signed in”. In that case you only see the reason (the text above) when you try to sign in again.

Updating with `update.bat` also works when the extension can no longer sign in because of its old version.

What to do:

1. Update the extension with `update.bat` (on a Mac with `update.command`), see `account-and-installation.md`.
2. **Restart Chrome completely** so that the background service loads the new version too. If that doesn't help: open `chrome://extensions` and click “Reload” (circular arrow) on the Cash Lister card.
3. Check at the bottom of the sidebar that the new “Version …” is shown now.
4. Sign in again.
5. If the message still appears, contact support.

**Not confirmed:** Support decides which version is the minimum required. This help doesn't know it for sure. Ask support.

---

## 10. The four key figures

Below the header are four tiles with large numbers. A “…” with “loading” means the number is on its way. A “–” means the number isn't known right now (the reason is shown below it).

### 10.1 Active listings

**What the number is:** how many active listings your eBay shop has.

**Where it comes from:** from one of two reports on **this PC**, whichever is newer:

| Small line below | Source |
|---|---|
| “per Tracker · report today 4:05 PM” | The active listings report the Tracker last imported on this PC. All rows of the report count, no matter which filter is set in the Tracker. The time is when the report was imported. |
| “per Sales overview · as of <date>” | The report you last imported manually into the Sales overview. The date is the report's date. |
| “arrives with the Tracker's next run” (number “–”) | Neither report exists on this PC yet. |

Good to know:

- The number is only as current as the report. New or ended listings since the report aren't included.
- If your Tracker only runs on a server device, your normal PC may show “–” here. That's normal: this tile only reads reports from this PC.

### 10.2 Products in the database

**What the number is:** how many products are in your **product database**. Since version 46.0 the product database is stored **per account on the server**. All devices where you're signed in with the same account see the same list and the same number.

**Small line below:**

| Text | Meaning |
|---|---|
| “ready to list” | All products are available, none is in progress right now. |
| “250 ready · 30 in progress” | 250 products are available. A lister (Browser Lister or CSV Lister, on any of your devices) has taken 30 and is working on them. |
| “empty – collect products” | The database is empty. Collect products (see `finding-products-and-database.md`). |
| “1,200 still being transferred to the server” (number “0”) | This PC's old product list is being transferred to the server for the first time. The list isn't empty, it's just still on its way. |
| “… · 200 still to transfer” (added at the end) | Part of this PC's old list isn't on the server yet. That happens by itself. |
| “Server unreachable” (number “–”) | The server doesn't respond. The number is unknown; the database is **not** empty. See [section 15](#15-when-the-server-is-unreachable). |
| “visible after sign-in” (number “–”) | You're not signed in. |
| “Session expired – please sign in again on the Dashboard.” (number “–”) | Your sign-in is no longer valid. The sign-in card appears shortly afterwards. Sign in again. |
| “Account disabled – please contact support.” | Account disabled ([9.6](#96-account-disabled)). |
| “Subscription suspended – please check the Dashboard.” | Subscription suspended ([9.7](#97-subscription-suspended)). |
| “Not signed in – please sign in on the Dashboard.” | Not signed in. |
| “Status unavailable” | The extension in the background hasn't answered (yet). Wait a moment; if it stays that way, refresh the background service ([section 19](#19-problems-and-solutions)). |

The four texts “Session expired …”, “Account disabled …”, “Subscription suspended …” and “Not signed in …” usually only show for a few seconds: as soon as the extension in the background has rechecked your sign-in, the Dashboard switches to the matching state (sign-in card), and below the number it then says “visible after sign-in”.

**What “in progress” means:** a lister has taken the product from the database to list it. While it's in progress, none of your other devices takes the same product. If a device fails, the product becomes available again by itself. How long that takes is shown in the product database in the “In progress” column, by the time after “until”. Cash Lister asks for about 30 minutes for the Browser Lister (extended continuously while it's working) and about 1 hour for the CSV Lister, or up to 7 days for products that are already in an uploaded file (`references/finding-products-and-database.md`, section 10.9). **Not confirmed:** whether the server applies these times exactly like that in every case – ask support if you have questions.

**First transfer:** The first time version 46.0 or later starts, the extension uploads this PC's old product list to the server by itself (you need to be signed in). You don't need to do anything. While that's happening, you see the texts “still being transferred to the server” or “still to transfer”.

The number is fetched again about every 30 seconds.

### 10.3 Listed today

**What the number is:** how many listings were created successfully **today** (since midnight, this PC's time), on **this PC and your server devices** together ([section 13](#13-server-devices-server-mode-on-the-dashboard)).

**Small line below**, e.g. “Browser Lister 30 · CSV Lister 12 · 2 failed · 20 of them on Server-1”:

- “Browser Lister <number>”: listed today with the Browser Lister.
- “CSV Lister <number>”: listed today with the CSV Lister.
- “<number> failed”: failures of the Browser Lister plus CSV Lister rows rejected by eBay (only if there were any).
- “<number> of them on <device name>” or “<number> of them on 2 other devices”: how many of them came from server devices.

**The small curve** in the tile shows the listings created over the last 14 days (today is on the right).

Good to know:

- Each device only counts what it listed itself. Nothing is counted twice.
- A second normal PC that is **not** set up as a server device is **not** counted here. It doesn't report its status.

### 10.4 Tracker, last run

**What the tile shows:** the Tracker's status, with a progress bar. It shows the same run as the “Tracker” card under “Activity” ([11.5](#115-tracker-card)), i.e. the most important status from this PC and your server devices. If the status comes from a server device, “· on <device name>” is added at the end.

| Large number | Small line | Bar | Meaning |
|---|---|---|---|
| “–” | “no run since the update” | empty | The Tracker hasn't done a run since the update to the new Dashboard. |
| “37%” | “370 of 1,000 checked” | moving | The Tracker is running. |
| “37%” | “370 of 1,000 checked · waiting” | moving | The Tracker is waiting after a short block by Amazon and then continues by itself. |
| “25” | “changed and uploaded · today 6:12 AM” | green, full | Run finished; 25 changed listings were uploaded to eBay. |
| “1,000” | “checked, not uploaded · today 6:12 AM” | green, full | Run finished; nothing was uploaded. |
| “37%” | “paused at 370 of 1,000” | orange | You paused the run. |
| “37%” | “stopped at 370 of 1,000” | orange | The Tracker's emergency brake stopped the run (too many items without a result, or 200 in a row not buyable). |
| “37%” | “interrupted at 370 of 1,000” | orange | The run was still going, but the Tracker tab is closed. Without its tab, no run lives. |
| “37%” | “no report for 12 min · 370 of 1,000 · on Server-1” | orange | The server device hasn't reported for more than 5 minutes. It's unclear whether the run is still alive there. |

How to resume a paused, stopped or interrupted run is explained in `tracker.md`.

---

## 11. Activity (the module cards)

Below the key figures is the “**Activity**” section with large cards for the modules that do something: “Collect products”, “CSV Lister”, “Browser Lister” and “Tracker”.

To the right of the heading, a small note says what the cards refer to:

- “on this PC · click to open the module” (without server devices),
- “on this PC and Server-1 · click to open the module on this PC” or “on this PC and 3 other devices · click to open the module on this PC” (with server devices, see [section 13](#13-server-devices-server-mode-on-the-dashboard)).

**Clicking a card opens the module** on this PC (or jumps to its open tab). When you're not signed in, the cards are grayed out and can't be clicked.

### 11.1 How a card is built

Every card has four parts:

1. **Top left** a colored icon, **top right** a colored badge with the state, e.g. “ready” or “running · 12 of 100”. The colors are listed in [section 17](#17-colors-and-symbols).
2. **Name and purpose**, e.g. “Tracker” and “Syncs prices and quantity of active listings with Amazon and uploads them to eBay.”
3. **Status line** with a clock icon: what happened last.
4. **Bottom line** (tab line) with a window icon:
   - “Click opens: <module name>”: the module isn't open on this PC; a click opens it.
   - “<module name> is open – click to go there”: the module is already open; a click jumps to its tab.
   - With server devices, this line instead says **where** the displayed status comes from ([section 13](#13-server-devices-server-mode-on-the-dashboard)).

### 11.2 Collect products card

Purpose on the card: “From Amazon search, storefronts or links into the product database.” A click opens the **Product database** (see `finding-products-and-database.md`).

| Badge | Color | Meaning |
|---|---|---|
| “ready” | green | Products are available. |
| “all in progress” | orange | There are products, but a lister has taken all of them right now. Nothing is available for new runs. |
| “empty” | orange | The database is empty. |
| “transferring” | blue | This PC's old list is being transferred to the server. |
| “unreachable” | orange | The server doesn't respond. |
| “–” | gray | Number unknown right now (e.g. not signed in). |

Status line:

- “Last collected from Amazon today 2:00 PM”: when a product from Amazon search or a storefront was last added (for your account, on any device).
- “Nothing collected from Amazon yet”
- “This PC's previous database is being transferred to the server”
- “Product database: <reason>”, e.g. “Product database: Server unreachable” or “Product database: visible after sign-in”.

### 11.3 CSV Lister card

Purpose on the card: “Build listings from the database and upload them to eBay as a file.” A click opens the **CSV Lister** (see `sales-overview-and-csv-lister.md`). Since version 46.0 the card is there for all customers. If it's missing for you, ask support.

| Badge | Color | Meaning |
|---|---|---|
| “running · 5 of 50” | blue | A run is working; 5 of 50 planned products are done. |
| “uploading to eBay” | blue | The finished file is being uploaded to eBay. |
| “interrupted” | orange | The run was still going, but the CSV Lister tab was closed. |
| “done” | green | The last run is finished. |
| “canceled” | gray | The last run was canceled. |
| “ready” | gray | No run active. |

Status line:

- “Running since today 2:00 PM”
- “Run from today 2:00 PM interrupted – the tab was closed”
- “Last today 3:10 PM · 40 rows, 2 skipped · 38 listed, 2 rejected” (parts without content are left out)
- “No run yet”

### 11.4 Browser Lister card

Purpose on the card: “Lists in the browser via Amazon and eBay tabs, with an optional timer.” A click opens the **Browser Lister** (see `listing-on-ebay.md`).

| Badge | Color | Meaning |
|---|---|---|
| “running · 12 of 100” | blue | A run is listing. 12 have been listed successfully; the target is 100 (the number under “How many listings” in the Browser Lister). |
| “paused” | orange | You stopped the run with “Pause”. |
| “waiting for the server” | orange | The server doesn't respond. The Browser Lister takes no new products and resumes by itself once the server is back. |
| “Paused until 1:25 AM” | blue | The timer is resting until the time shown, then the next round starts. |
| “Paused until 1:25 AM – tab closed” | orange | The timer is resting, but the run's tab is closed. |
| “Tab closed” | orange | The tab the run was started from is closed. |
| “ending” | orange | You clicked “Stop & reset”. Products that are in progress are finished, then the run ends. |
| “not reporting” | orange | The status comes from a server device that hasn't reported for more than 5 minutes. |
| “ready” | gray | No run active. |
| “–” | gray | No answer from the extension in the background. |

Status line:

- During a run: “Running since today 2:00 PM · 12 listed, 1 failed”
- Server gone: “Server unreachable since today 2:05 PM – resumes on its own · 12 listed”
- Tab closed: “Tab closed – the run ends after the current product” or, during a timer pause, “Tab closed – the run ends after the pause”
- Server device not reporting: “Last status today 2:05 PM · 12 listed, 1 failed”
- No run: “30 listed today, 2 failed”; with the timer switched on, followed by e.g. “· Timer: 100 at a time, then 24 hr pause”
- “No response from the background service”: the extension in the background doesn't answer (see [section 19](#19-problems-and-solutions)).

Important: **Opening a new Browser Lister tab doesn't rescue a run** whose original tab was closed. Keep the run's tab open.

### 11.5 Tracker card

Purpose on the card: “Syncs prices and quantity of active listings with Amazon and uploads them to eBay.” A click opens the **Tracker** (see `tracker.md`).

| Badge | Color | Meaning |
|---|---|---|
| “running · 37%” | blue | A run is checking. |
| “waiting (Amazon block)” | orange | Amazon blocked briefly. The Tracker waits and continues by itself. |
| “next run 6:30 PM” | blue | The last run is finished, “Repeat continuously” is on and the Tracker tab is open. The next run starts at the time shown. |
| “done” | green | The last run is finished. |
| “paused” | orange | You paused the run. |
| “stopped” | red | The emergency brake stopped the run (too many items without a result, or 200 in a row not buyable). Check the Tracker. |
| “interrupted” | orange | The run was still going, but the Tracker tab is closed. |
| “not reporting” | orange | The status comes from a server device that hasn't reported for more than 5 minutes. |
| “ready” | gray | No run since the update. |

Status line:

- “Done today 6:12 AM · 25 changed and uploaded” or “Done today 6:12 AM · not uploaded”
- “Since today 5:00 AM · 370 of 1,000” (running, waiting, paused, stopped)
- “Interrupted at 370 of 1,000 – resume in the Tracker”; if the status comes from a server device: “Interrupted at 370 of 1,000 – resume in the Tracker on Server-1” (then you resume the run **there**, not on this PC)
- “Last status today 2:05 PM · 370 of 1,000” (server device not reporting)
- “No run since the update”

---

## 12. The Today checklist

Below the Activity cards is the “**Today**” card with four items. At the top right it says how many are done, e.g. “2 of 4 done”. The items can't be clicked; they only show the status.

Each item has a circle on its left:

- **green circle with a check mark:** done,
- **blue circle with arrows:** in progress,
- **orange circle with an exclamation mark:** attention, something's wrong,
- **empty circle:** open.

**1. “Enough products in the database”** – Are as many products available as one Browser Lister run is supposed to list (the number under “How many listings” in the Browser Lister, default 100)?

| Text | Circle |
|---|---|
| “250 ready · a Browser Lister run aims for 100” | done |
| “Only 40 ready – a Browser Lister run aims for 100” | open |
| “All 120 products are in progress – collect products” | attention |
| “The database is empty – collect products” | attention |
| “<number> products are still being transferred to the server” | in progress |
| “Product database: Server unreachable” | attention |
| “Product database: <other reason>” or “loading…” | open |

**2. “Prices & quantity synced”** – Has the Tracker finished a run today (on this PC or a server device)?

| Text | Circle |
|---|---|
| “Done today 6:12 AM · 25 changed and uploaded” (possibly “· on Server-1”) | done |
| “Running since today 5:00 AM · 37% checked” | in progress |
| “Paused at …”, “Stopped at …”, “Interrupted at …”, “No report at …” | attention |
| “Last run yesterday 6:12 AM” or “Not synced yet today” | open |

**3. “Products listed”** – Has anything been listed today (all devices)?

| Text | Circle |
|---|---|
| “42 today · Browser Lister 30, CSV Lister 12” (possibly “· 20 of them on Server-1”) | done |
| “A lister is running” | in progress |
| “The Browser Lister is running on Server-1” | in progress |
| “Nothing listed yet today” | open |

**4. “Settings backed up”** – Are your settings backed up on the server? (The backup itself is under Settings → “Backup” tab, see `settings.md` and `account-and-installation.md`.)

| Text | Circle |
|---|---|
| “Last today 2:00 PM on the server” | done |
| “Not backed up yet” | open |
| “Only after sign-in” | open |
| “Status unavailable” or “loading…” | open |
| “Another device backed up different settings – decide under Settings → Backup” | attention |
| “Too large for the backup (<number> KB)” | attention |
| “Server unreachable – retrying” | attention |

Items 2 and 3 start over every day at midnight (this PC's time).

---

## 13. Server devices (server mode) on the Dashboard

**What a server device is:** another computer with Chrome and Cash Lister on which the Tracker and Browser Lister run, e.g. a rented server. To see its status on your other devices, you turn on server mode **on the server device**. It then reports its status about every minute.

**Turning it on (on the server device):**

1. Sidebar → “Settings”.
2. “eBay & Business Policies” tab.
3. “Server mode” card (with the small note “e.g. a rented server”): turn on the switch “**This device is a server**” (note below it: “reports its status about every minute · only when signed in”).
4. Under “**Device name**”, enter a name, e.g. “Server-1” (at most 40 characters). The default is “Server”. If you clear the field, the page puts “Server” back in.

The switch and the name take effect as soon as you change them; you don't need to click “Save”. The switch only applies to this one device (note on the card: “… Applies to this device only.”); it isn't included in the settings backup or the export. The server device must be signed in with **the same account** as your other devices. More about this setting in `settings.md`.

**What you see on the Dashboard of your other devices:**

- **Activity:** The “Browser Lister” and “Tracker” cards show the **most important status** from “this PC + server devices”. A running run comes first; otherwise the one that was active most recently; in a tie, this PC.
- **The bottom line** then says where the status comes from:
  - with a grid icon: “This PC · Tab open – click to go there” or “This PC · Click opens: Tracker”,
  - with a cloud icon: “Server-1 · last report 40 s ago” (or “just now”),
  - if several are running: “· + 1 more” at the end. If you hover over the card, a tooltip names the others (“Also running on: …”).
  - If the line is **orange**, the server device hasn't reported for more than 5 minutes.
- **A click still opens the module on this PC**, not on the server device (tooltip: “Status from Server-1 – click to open Tracker on this PC”). You have to control the run on the server device itself, e.g. via remote access.
- **“Listed today”** and the checklist include the server devices ([10.3](#103-listed-today), [section 12](#12-the-today-checklist)).
- **“Tracker, last run”** shows the same status as the Tracker card, with “· on <device name>”.
- **Bell:** if a server device hasn't reported for more than 5 minutes, “<device name> hasn't reported for <time>” appears with “Last report …. Is Chrome with Cash Lister running there, with internet?”

**Not** connected to server devices are:

- the “Active listings” tile (only reports from this PC),
- the Tracker, Browser Lister and CSV Lister notifications in the bell (this PC only),
- the “Collect products” card (the product database belongs to the whole account anyway).

More rules:

- The Dashboard **on the server device itself** shows its own status as “This PC”.
- Reports older than 7 days are no longer shown on the Dashboard.
- If you turn off server mode or sign out on the server device, it disappears from the Dashboards of the other devices.
- If the server doesn't respond, the last known statuses of the server devices stay visible for about 2 more minutes. After that, the cards only show this PC.

---

## 14. Subscription: warning bar and Your subscription card

Cash Lister is billed as a **monthly subscription**. For US accounts it costs **$170 per month for the first shop and $60 for each additional shop**, billed in US dollars. No German VAT is added. A shop is an eBay seller account. Example: 2 shops = $170 + $60 = $230 per month. If a tax applies to your account, the payment page and the “Your subscription” card show it next to the amount (“plus …% tax”). The amount that counts is always the one on your payment page.

The Dashboard has two subscription displays: a **warning bar** at the top (only when needed) and the **“Your subscription” card** at the bottom. What the subscription covers in general (contract, payment page, canceling) is described in `account-and-installation.md`, section 7; the binding rules are in the Terms of Service linked on your payment page.

### 14.1 When the subscription displays appear

The “Your subscription” card and the warning bar only appear if

- you're signed in **and**
- billing is running for your account **and**
- the extension has fetched the subscription status from the server at least once.

The extension fetches the status every time your sign-in is checked successfully (when you sign in, when you open the Dashboard, when Chrome starts and regularly in the background) and when you come back to the Dashboard from the customer portal or the payment page. If the server can't be reached at some point, the last known status stays on display.

If you don't see a “Your subscription” card, it can mean: there's no billing running for your account (yet), or the status hasn't loaded yet. If you expect the card, ask support.

### 14.2 The warning bar at the top

If there's something to do about your subscription, an **orange or red bar** with a warning sign, heading, text and (if the extension knows your payment page) a button appears directly below the header. The same notification also appears at the very top of the bell.

| Heading | Text | Button |
|---|---|---|
| “Payment due” | “Without payment, your account will be suspended after <date>.” or, once that day has come, “Your account is about to be suspended – please pay now.” | “Pay now” |
| “Payment overdue” | “The charge didn't go through.” + the sentence about the suspension as above | “Pay now” |
| “First payment failed” | “The first charge didn't go through.” + the sentence about the suspension as above | “Pay now” |
| “Subscription suspended” | “A shop on your subscription is suspended because of an outstanding payment.” | “Pay now” |
| “No subscription set up yet” (only from 7 days before your access ends) | “Your account is active until <date>. Set up the subscription on the payment page to keep going.” or “Your account has expired. Set up the subscription on the payment page to keep going.” | “Set up subscription” |
| “Subscription ended” (only from 7 days before your access ends) | same as for “No subscription set up yet” | “Set up subscription” |

- The bar turns **red** instead of orange when fewer than 2 days are left until the suspension, or when the situation is serious (overdue, failed, suspended).
- The button opens your **payment page** in a new tab ([14.5](#145-the-payment-page)). If the extension doesn't know it, the button is missing. Then ask support for your payment link.
- The date (“after …”, “until …”) is the **last day** on which your access still runs.

### 14.3 The Your subscription card

The card is at the very bottom of the Dashboard. It shows:

**Header line:** “Your subscription”, a colored badge with the state and a sentence about the status next to it.

| Badge | Color | Meaning |
|---|---|---|
| “active” | green | Subscription running and paid. |
| “set up” | blue | Subscription set up; the first charge is still to come. |
| “payment pending” | blue | A payment has been started but isn't confirmed yet. |
| “canceled” | orange | You canceled; the subscription runs until the end of the paid period. |
| “Payment due” | orange | A payment is outstanding. |
| “no subscription” | orange | No subscription has been set up yet. |
| “ended” | orange | The subscription has ended. |
| “overdue” | red | A charge didn't go through. |
| “payment failed” | red | The first charge didn't go through. |
| “suspended” | red | A shop on your subscription is suspended. |

The sentence next to it comes from the server, for example:

- “Active until <date> – next charge <date>”
- “Set up – first charge on <date>”
- “Direct debit pending – suspension by <date> at the latest”
- “Canceled effective <date> – access until <date>”
- “Active, payment pending – suspension starts <date>”
- “Overdue since <date> – suspension starts <date>”
- “No subscription – access until <date>”
- “Subscription ended – access until <date>”
- “First payment failed – suspension starts <date>”
- “Suspended since <date>”
- If the suspension date has already passed, instead of “suspension starts …” it says e.g. “… – suspension due since <date>”.

**Not confirmed:** These sentences come from the server. The exact wording (including capitalization and the date format) can differ. Explain the meaning to the customer, not every word.

**Three fields below:**

| Field | Content |
|---|---|
| “Shops” | how many shops your subscription includes |
| “Monthly” | the monthly amount in US dollars, e.g. “$230”; below it, in small print, “plus …% tax” only if a tax applies to your account |
| third field, depending on the status | “First charge” (for “set up”), “Canceled as of” (for “canceled”: the last day of the paid period) or “Account active until” (for due, overdue, failed, no subscription, ended). For “active” it's missing; the next charge is already in the sentence at the top. There's also no third field for “payment pending” and “suspended”. |

**Buttons at the bottom:**

- “**Manage subscription**” opens the customer portal ([14.4](#144-manage-subscription-customer-portal)).
- “**Payment page**” (only if known) opens your personal payment page in a new tab ([14.5](#145-the-payment-page)).

To the right of the buttons (below them in a narrow window) it says: “Cancel, change payment method, invoices: all in the customer portal under “Manage subscription”.” The messages for “Manage subscription” also appear in this line.

All dates on the subscription displays follow German time (Central European Time), because billing runs on that calendar. Around midnight your local US date can therefore differ by one day.

### 14.4 Manage subscription (customer portal)

“Manage subscription” takes you to the **customer portal** of the payment provider Stripe. According to the note on the card, you can do the following there:

- view and download **invoices**,
- change your **payment method**,
- **cancel**.

How it works:

1. Open the Dashboard (signed in).
2. At the very bottom of the “Your subscription” card, click “**Manage subscription**”.
3. Next to the buttons it briefly says “Opening customer portal…” (the button is locked meanwhile).
4. The customer portal opens in a **new tab**. The card says “Customer portal opened in a new tab.”
5. Do what you need to do there.
6. Switch back to the Dashboard tab. The Dashboard then fetches the subscription status again by itself.

**Canceling:** You can cancel at any time, effective at the end of the current billing period (your payment page says the same). The easiest way is the customer portal. After canceling, the card shows “canceled” and the “Canceled as of” field. You can keep using Cash Lister until then.

**Invoices:** You'll find them in the customer portal.

Messages next to the buttons, in the line of the explanation (after 10 seconds the explanation comes back):

| Message | Meaning | What to do |
|---|---|---|
| “Customer portal opened in a new tab.” | It worked. | Continue in the new tab. |
| “No subscription set up yet – you can do that on the payment page.” | There's no subscription yet, so there's no customer portal either. The “Payment page” button appears. | Set up the subscription via “Payment page”. |
| “No subscription set up yet – please contact support.” | No subscription, and the payment page isn't known. | Ask support for your payment link. |
| “Please wait <number> seconds.” | You clicked too quickly in a row. | Wait a moment, then try again. |
| “Server unreachable – please try again later.” | The server doesn't respond. | Try again later. |
| “Customer portal unavailable right now – please try again later.” | The customer portal couldn't be opened right now. | Try again later; if it persists, contact support. |
| “Not signed in.” or “Account suspended.” (or a suspension text) | You're not signed in (anymore) or you're suspended. | Sign in again, or see [9.7](#97-subscription-suspended). |

**Not confirmed:** What the customer portal looks like in detail and which buttons it has exactly isn't described in the extension. This help doesn't know it for sure.

### 14.5 The payment page

The **payment page** is your personal subscription page. You get the link from support; the extension shows it as “Payment page”, “Pay now”, “Set up subscription” or “Go to payment page” once it knows it. The payment page shows the number of shops, the monthly price and when you'll be charged first. When you start the subscription, you confirm with a required checkbox at Stripe that you're purchasing as a business (not as a consumer) and agree to the Cash Lister Terms of Service. Without this checkbox you can't continue. Cash Lister is sold to businesses only.

More about starting the subscription and the payment page is in `account-and-installation.md`, section 7. The Cash Lister website is https://cash-lister.de.

### 14.6 Suspension and unlocking after payment

- **When the account is suspended:** The warning bar and the card show you the exact date (“Account active until …”, “suspension starts …”). The binding rules are in the Terms of Service linked on your payment page.
- **What happens during a suspension:** The modules lock, and the Dashboard shows the sign-in card with “Subscription suspended” ([9.7](#97-subscription-suspended)). Your settings in Chrome stay untouched. What happens to your account data and reserved products during a longer suspension is governed by the Terms of Service; ask support if you have questions.
- **After paying:** The suspension is lifted once the payment has arrived, usually automatically. Then sign in again on the Dashboard.

**Not confirmed:** How long it takes exactly after paying until signing in works again isn't known for sure by this help. If in doubt, ask support.

This help can't extend payment deadlines, lift suspensions or promise prices. Only support can do that.

---

## 15. When the server is unreachable

If the server doesn't respond (internet down, maintenance, outage), you see on the Dashboard:

| Where | What |
|---|---|
| Bottom of the sidebar | orange dot, “Server unreachable”, “not responding since …” or “last reached …”, “Listers on hold” |
| Header line | “… · Server unreachable” |
| Account menu | “Signed in · Server unreachable” |
| Bell | “Server unreachable” notification ([section 7](#7-the-bell-notifications)) |
| “Products in the database” tile | “–” with “Server unreachable” |
| “Collect products” card | badge “unreachable”, “Product database: Server unreachable” |
| “Browser Lister” card (if a run is going) | badge “waiting for the server”, “Server unreachable since … – resumes on its own · … listed” |
| Checklist | “Product database: Server unreachable”, possibly “Server unreachable – retrying” for the backup |
| Server devices | after about 2 minutes without an answer their statuses disappear; the cards only show this PC |
| “Your subscription” card | stays with the last known status |

What that means for you:

- **Usually, waiting is enough.** As soon as the server responds again, the bottom of the sidebar says “Server connected” again (reloading the Dashboard speeds this up). Restart a CSV Lister run afterwards.
- **The listers take no new products.** The Browser Lister waits and **resumes by itself** once the server responds again. You don't need to restart it, but its tab must stay open. The CSV Lister also takes no products (details in `sales-overview-and-csv-lister.md`).
- **The product database isn't gone.** The number is just unknown right now.
- **The backup of your settings** is retried later by itself.
- **You can't sign in** while the server is gone (“Server unreachable (…). Check the address or try again later.”).
- **“Manage subscription” doesn't work** (“Server unreachable – please try again later.”).

What you can do:

1. Check your internet connection (does another website open, for example?).
2. Wait a few minutes. The display turns green again by itself once the extension reaches the server.
3. Reload the Dashboard with F5. When reloading, the extension checks the connection again right away.
4. Do **not** change the server address unless support tells you to ([9.4](#94-server-address-only-change-when-told-to)).
5. If the outage lasts longer, contact support (with the time it started).

Note: Right after Chrome starts or the PC wakes up, “Server unreachable” may show briefly until the first check is done. It disappears by itself.

---

## 16. How up to date the Dashboard is

- The Dashboard **updates itself** while its tab is visible. You don't need to keep pressing F5.
- Approximate intervals: displays from this PC every 5 seconds, status of the listers and the backup every 15 seconds, product database and server devices every 30 seconds, Sales overview every 2 minutes. The sidebar refreshes about every 15 seconds.
- If the tab is in the background (another tab in front, window minimized), the Dashboard rests. As soon as you look at it again, it fetches everything anew.
- Right after opening, some values briefly show “…” or “loading”. The extension in the background sometimes has to “wake up” first. That usually only takes a few seconds.
- **F5 (reload)** additionally checks your sign-in with the server right away.
- After signing in or out, the Dashboard rebuilds itself immediately.

---

## 17. Colors and symbols

**Badges (labels on the cards):**

| Color | Meaning |
|---|---|
| green | OK, done, ready, active |
| blue | running or scheduled (e.g. “next run …”, “Paused until …”) |
| orange | attention: paused, interrupted, waiting, payment due |
| red | serious: stopped, overdue, suspended, failed |
| gray | neutral: ready without a run, unknown (“–”) |

**Dot in the sidebar:** green = connected, orange = server unreachable, red = account disabled or subscription suspended, gray = not signed in.

**Dot on the bell:** turquoise = there are notifications, red = at least one serious notification.

**Circles in the checklist:** green with a check mark = done, blue with arrows = in progress, orange with an exclamation mark = attention, empty = open.

**Icons in the bottom line of the Activity cards:** window = tab on this PC; grid = “This PC” (when there are server devices); cloud = status comes from a server device.

**Symbols instead of numbers:** “…” = loading; “–” = not known right now (the reason is shown below).

---

## 18. Frequently asked questions

**When I click the icon, a whole page opens instead of the small window. Is that right?**
Yes. Since version 46.0 there's no small window (popup) anymore. Clicking the icon opens the Dashboard in a tab, or jumps there if it's already open.

**Where do I sign in?**
On the Dashboard. If you're not signed in, the sign-in card with “Username”, “Password” and “Sign in” is at the top ([9.2](#92-signing-in-with-username-and-password)). Alternatively use “Load setup file” on the right ([9.3](#93-signing-in-with-the-setup-file)).

**Why is the Dashboard in German?**
Before your very first sign-in on a new installation, Cash Lister doesn't know your account's country yet, so it starts in German. Sign in (the sign-in card is explained in [9.1](#91-when-it-appears)); with your US account the Dashboard switches to English by itself. If it stays German after signing in, check Settings → “Appearance” tab → “Language”: it should be “Automatic (by country)” or “English” (see `account-and-installation.md`, section 21.4).

**Where do I sign out?**
Click the account button at the top right (your name), then “Sign out” ([section 8](#8-the-account-button-and-signing-out)).

**Where do I set the prices now (markup, price ending …)?**
In the settings: sidebar → “Settings” → “Prices & Listing” tab. The fields there are called “% markup”, “Fixed markup ($)” and “Price ending” (formerly “End Price”), for example. The “Country” field in the “Listing” card (formerly “Domain”) shows “USA (amazon.com → ebay.com)” and is set by your account. What each field means is explained in `settings.md`.

**Where do I see which version I have?**
At the bottom of the sidebar, e.g. “Version 46.11” ([4.4](#44-version-number)). If the window is narrow, the number is hidden; make the window wider or maximize it.

**Does the Dashboard have to stay open for the Tracker or Browser Lister to run?**
No. The Dashboard only displays. What has to stay open is the **tab of the module** in which the run is going (Tracker or Browser Lister).

**I clicked “Tracker”, but no new tab opened.**
The Tracker was already open. Cash Lister then jumps to the open tab, even if it's in another Chrome window ([section 5](#5-opening-modules-own-tab-never-a-second-tab)).

**Why are the modules in the sidebar gray?**
You're not signed in, your account is disabled or your subscription is suspended. Check the sign-in card at the top of the Dashboard ([section 9](#9-the-sign-in-card)).

**What does “in progress” mean in the product database?**
A lister (on any of your devices) has taken these products to list them. They're never handed out twice ([10.2](#102-products-in-the-database)).

**I have two PCs. Do I see the same products on both?**
Yes, if both are signed in with the same account. Since 46.0 the product database is stored per account on the server.

**Why doesn't “Listed today” count my second PC?**
Only this PC and devices with server mode turned on are counted ([section 13](#13-server-devices-server-mode-on-the-dashboard)).

**The Tracker card shows “Server-1”, but a click opens the Tracker on my PC. Why?**
The card shows the most important status of all devices, but a click always opens the module on the PC you're sitting at. You control the run on “Server-1” on that device itself.

**“Active listings” shows “–”.**
No active listings report has been imported on this PC yet, neither in the Tracker nor in the Sales overview. That's normal if your Tracker only runs on another device ([10.1](#101-active-listings)).

**The bell is empty even though I'm not signed in.**
Without signing in, the bell shows no notifications. Sign in first.

**Where can I find my subscription invoices?**
On the Dashboard at the very bottom in the “Your subscription” card → “Manage subscription” → in the customer portal ([14.4](#144-manage-subscription-customer-portal)).

**How do I cancel the subscription?**
“Your subscription” card → “Manage subscription” → cancel in the customer portal. You can cancel at any time, effective at the end of the current billing period ([14.4](#144-manage-subscription-customer-portal)).

**How do I change my payment method (e.g. my card)?**
“Your subscription” card → “Manage subscription” → in the customer portal.

**What does Cash Lister cost?**
For US accounts $170 per month for the first shop and $60 for each additional shop, in US dollars, without German VAT. Your amount is shown on the “Your subscription” card under “Monthly” ([section 14](#14-subscription-warning-bar-and-your-subscription-card)). This help doesn't know about individual agreements; ask support about those.

**I don't see a “Your subscription” card.**
See [14.1](#141-when-the-subscription-displays-appear). If you expect it, ask support.

**What does “payment pending” mean?**
A payment has been started but isn't confirmed yet. You don't need to do anything; just make sure the payment can go through. The sentence next to the badge says by when at the latest (“suspension by … at the latest”).

**Do I need to be activated for the CSV Lister?**
No. Since version 46.0 the CSV Lister is in the sidebar and under “Activity” for all customers. If it's missing for you, check the version at the bottom of the sidebar. If it's older than 46.0, update as in [9.8](#98-outdated-version) (steps 1 to 3). If it's still missing with 46.0 or later, ask support.

**Can I change the server address?**
Only if support tells you to ([9.4](#94-server-address-only-change-when-told-to)).

**What does “Product reservation on” at the bottom of the sidebar mean?**
The feature that prevents customers from listing the same product twice is working. It needs you to be signed in and the server to be reachable ([4.3](#43-server-status-at-the-bottom-of-the-sidebar)).

---

## 19. Problems and solutions

**Clicking the icon still opens the old small window (or nothing at all).**
Probably the old version is still running in the background after the update.
1. Close Chrome **completely** (all windows; check the notification area at the bottom right of the taskbar to see if Chrome is still running) and restart it.
2. If that doesn't help: open `chrome://extensions` and click “Reload” (circular arrow) on the Cash Lister card.
3. Then click the icon again. The bottom of the sidebar must show the new “Version …”.
4. If none of this helps, contact support.

**Not confirmed:** That the old window appears in exactly this case is an obvious explanation, but it hasn't been explicitly tested.

**The Dashboard stays on “…”, “loading”, “Status unavailable” for a long time, or the Browser Lister card shows “No response from the background service”.**
The extension in the background isn't answering.
1. Wait 10 to 20 seconds.
2. Reload the Dashboard with F5.
3. If it stays that way: refresh the background service (restart Chrome completely, otherwise `chrome://extensions` → “Reload”). See `account-and-installation.md`.

**“Server unreachable” stays on permanently.**
See [section 15](#15-when-the-server-is-unreachable). Check your internet, wait, press F5. If it persists, ask support. Don't change the server address on your own.

**Signing in doesn't work.**
Look up the exact message in [9.5](#95-all-sign-in-messages). The most common cases: typo (“Wrong name or password.”) → use the setup file; old version (“… outdated …”) → [9.8](#98-outdated-version); “No response from the background service …” → refresh the background service.

**After clicking Sign in nothing happens; the sign-in card stays, no message.**
1. Wait 30 seconds. Then either a message appears or the card disappears.
2. If “No response from the background service – please try again.” appears: refresh the background service and sign in again.

**“Subscription suspended” in the sign-in card.**
See [9.7](#97-subscription-suspended): open the payment page, pay, sign in again. If that doesn't help, contact support.

**“Account disabled”.**
Contact support ([9.6](#96-account-disabled)).

**The product count shows “–” with “Session expired – please sign in again on the Dashboard.”**
Your sign-in has expired. The sign-in card appears shortly afterwards. Sign in again.

**The product count shows “0” with “… still being transferred to the server”.**
Not an error. This PC's old list is being uploaded right now ([10.2](#102-products-in-the-database)). Stay signed in and wait. If the number stays the same for a long time, contact support.

**“all in progress” on “Collect products”, although nothing is running.**
A lister has taken all products right now, maybe on another device or from a canceled run. Check your other devices. Collect new products if you want to keep listing right away. Such products become available again by themselves. How long that takes is shown in the product database in the “In progress” column, by the time after “until”. Cash Lister asks for about 30 minutes for the Browser Lister (extended continuously while it's working) and about 1 hour for the CSV Lister, or up to 7 days for products that are already in an uploaded file (`references/finding-products-and-database.md`, section 10.9). **Not confirmed:** whether the server applies these times exactly like that in every case – ask support if you have questions.

**The Tracker card shows “interrupted”.**
The Tracker tab was closed while a run was going. Open the Tracker via the card and resume the run there (see `tracker.md`). If it says “resume in the Tracker on <device name>”, you have to do that on the server device.

**The Browser Lister card shows “Tab closed”.**
The run's tab is closed. The run ends after the current product (or after the timer pause). A newly opened Browser Lister tab doesn't rescue it. Start a new run if needed (see `listing-on-ebay.md`).

**A server device is “not reporting”.**
Check on the server device: Is Chrome running? Is Cash Lister loaded? Is there internet? Are you signed in there? Is the switch “This device is a server” under Settings → “eBay & Business Policies” → “Server mode” still on? If you don't need the device anymore, turn off server mode there. It then disappears from the Dashboards.

**The checklist says “Another device backed up different settings …”.**
Two devices have backed up different settings. Decide under Settings → “Backup” tab which version applies (see `settings.md` and `account-and-installation.md`).

**“Manage subscription” doesn't open anything.**
Read the message next to the buttons ([14.4](#144-manage-subscription-customer-portal)). If it says “Customer portal opened in a new tab.”, look for the new tab in the tab bar. If it shows an error message, try again later; if it persists, contact support.

**The “Go to payment page” or “Pay now” button is missing.**
The extension doesn't know your payment page yet. Ask support for your personal payment link.

**The “Your subscription” card shows an old status.**
Reload the Dashboard with F5 or wait a few minutes. If you've just come from the customer portal, simply switch back to the Dashboard tab; it then asks again. If the server can't be reached, the last status stays on display.

---

## 20. What this help doesn't know for sure

- **Minimum version:** Support decides which version is at least required to sign in. Ask support.
- **How long “in progress” lasts:** It's documented which hold time Cash Lister asks for (Browser Lister about 30 minutes, CSV Lister about 1 hour or up to 7 days) and that the time after “until” in the product database shows the currently valid state. Whether the server applies these times exactly like that in every case isn't documented. If in doubt, ask support.
- **Unlocking after payment:** How long it takes exactly after a payment until signing in works again isn't documented. The suspension is usually lifted automatically once the payment has arrived.
- **Customer portal:** What the customer portal looks like in detail isn't described in the extension.
- **Status sentences on the subscription card:** They come from the server; the exact wording and date format can differ from the examples.
- **Tax on US subscriptions:** Whether a tax is added for your account is shown on your payment page and on the card (“plus …% tax”). For anything beyond that, ask support.
- **Old popup after the update:** That the old window appears when the background service hasn't been reloaded yet is an obvious explanation, but it hasn't been explicitly tested.
- **Server deadlines:** This help doesn't state reservation times, inactivity deadlines or other server settings. Whatever the Terms of Service say about this is in the Terms; support knows the rest.

---

## 21. New in version 46.0

What customers coming from an older version (45.x) find different now:

- **The small window that opened when you clicked the icon is gone.** The Dashboard opens in a tab instead. If it's already open, the click jumps there.
- **Signing in on the Dashboard.** Signing in (username, password, setup file, server address) is now done in the Dashboard's sign-in card. What used to be “Einstellungen importieren” in the old sign-in window is now “Load setup file”.
- **Signing out via the account button** at the top right → “Sign out”. If something is running, Cash Lister asks first.
- **New sidebar** on the left of every page: all modules, at the bottom the server status and the **version number** (formerly at the top of the popup).
- **Modules open in their own tab.** If a module is already open, the click jumps there; no second tab is created.
- **New names:** “Bulk Lister” is now called “**Browser Lister**”, “CSV Tracker” is now called “**Tracker**”. The program is called “Cash Lister” everywhere, with a new logo and new design. In version 46.0 all texts were German; newer versions show the interface in English for US accounts (see `account-and-installation.md`, section 21.4).
- **The fields that used to be in the popup** (prices, markup, End Price – now “Price ending” –, Domain – now “Country” –, listing options, item specifics) are now under Settings → “Prices & Listing” tab. Backing up the settings (export, import, server backup) is under Settings → “Backup” tab.
- **New displays on the Dashboard:** four key figures, Activity with the status of the Tracker, Browser Lister and CSV Lister, the “Today” checklist and notifications in the bell.
- **Product database on the server:** It's now stored per account on the server. All your devices see the same list; products a lister is working on are “in progress”. This PC's old list is uploaded by itself the first time the new version starts.
- **Server devices:** With the new server mode you can see on the Dashboard what's running on another computer (e.g. a rented server).
- **Subscription:** New “Your subscription” card with “Manage subscription” (invoices, payment method, canceling) and a warning bar when a payment is due.
- **CSV Lister for everyone:** Since version 46.0 the CSV Lister is in the sidebar and under “Activity” for all customers.
