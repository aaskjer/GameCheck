# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.5.0] - 2026-12-31

### Added

- **A range for the discount.** *Max. discount* stands next to *Min. discount* on the page **Sales**, tab **Filter**:
  with 50 and 80, only deals from -50% to -80% are posted. The default, 99, sets no upper limit, so nothing changes
  until you lower it. With Set Arguments: `maxDiscount`.
- **Bundles on Steam.** *Also bundles on Steam* on the page **Sales** adds the bundles of two games or more that one of
  Steam's current top sellers on sale is in, marked *Bundle*, with price, discount and end. They stand right behind that
  game, count towards *Deals per store*, and your filters apply to them as to any other deal. Off until you switch it
  on. With Set Arguments: `includeBundles`.

### Changed

- *Max. price* stands next to *Deals per store* now, with the two discounts below them.
- *Sale events* and *Top deals* stand side by side on the page **Sales**, each below the switch of its message (with
  UIFramework 3.3.0 or newer; an older one shows them one below the other).
- The settings action is UIFramework's 1.1.0. It says whether an update of UIFramework is a stable release or a
  pre-release, and offers stable releases only if you want it to.
- **A preview for the launcher links.** With *Open Steam and Epic games in their launcher* (or *deals*) on, a game's
  link shows the game's name, description and picture where somebody passes it on, in Discord or another chat. For
  that the link starts with `go.twitchsentry.workers.dev` now; it opens the game in its launcher as before, and links
  that are already posted keep working.

## [2.4.0] - 2026-12-29

Eight new options and eight custom triggers. All of them are off until you use them: without a change in the window, both
actions post what they posted before.

### Added

- **Ping a role when something new comes in.** GameCheck edits its messages, and Discord notifies nobody of an edit.
  On the new page **Alerts**, each message can have a role: when a new free game, DLC, demo, sale, deal or wished game
  comes in, an extra message names it and pings that role - once. *Delete these messages after … hours* takes the
  extra messages out of the channel again. Nothing is pinged on the first run, nor when the messages are posted anew.
  With Set Arguments: `pingRoleGames`, `pingRoleDlc`, `pingRoleLoot`, `pingRoleDemos`, `pingRoleEvents`,
  `pingRoleDeals`, `pingRoleWishlist` (both actions), `pingDeleteHours`.
- **Start an action of your own.** Pick one of your Streamer.bot actions on the page **Alerts**; it is started for
  every new entry, with title, store, link, prices and end as arguments (`%gameCheckTitle%`, …) - for a message in the
  chat, a sound or a scene. Each tab lists the arguments its action gets. With Set Arguments: `runAction`,
  `runActionFor`.
- **Custom triggers for any number of actions.** In Streamer.bot, under Custom → GameCheck, eight triggers fire when
  something new comes in, with the same arguments: *New Free Game*, *New Free DLC*, *New Free Loot*, *New Demo* and
  *Wished Game Free* from Free Game Check, *Sale Started*, *New Deal* and *Wished Game At Its Price* from Game Sale
  Check. They appear once each action has run. The window's new **Help** page lists them, each with a button that fires
  it with sample values.
- **Two wishlists, for games, publishers and studios.** Each action has its own on the page **Alerts**. A row is a
  game, or a publisher or studio like *Riot Games* or *FromSoftware*: then all of its games count.
  - *Sales:* what is at its price is posted in a message of its own, each game in the store that sells it cheapest.
    With an IsThereAnyDeal key all of its shops are compared, without one Steam's prices are used, and what GOG,
    Nintendo and Epic Games have on sale. The Status page says which names were taken for a publisher or studio, and
    which no store knows. With Set Arguments: `wishlist` (`Hades = 10; Elden Ring = 30; Riot Games`),
    `embedColorWishlist`.
  - *Free games:* what is free of the list is marked ⭐ in its message. A game named there is posted even if a filter
    would leave it out. With Set Arguments: `wishlist` (`Hades; Riot Games`).
- **Leave out entries by their title.** *Words in the title* hides what you never want to see, for free games and for
  deals: whole words, `*` for any letters. With Set Arguments: `hideTitles`.
- **Only deals at their lowest price ever** (📉), with an IsThereAnyDeal key. With Set Arguments: `onlyLows`.
- **Only free games worth at least …** A game whose normal price nobody names is still posted. With Set Arguments:
  `minWorth`.
- **A time of day for posting anew**, next to *Post anew every … days* on the page **Schedule**. With Set Arguments:
  `resendTime` (`18:00`).
- **Headings of your own** for every message, in your language. With Set Arguments: `titleGames`, `titleDlc`,
  `titleLoot`, `titleDemos`, `titleEvents`, `titleDeals`, `titleWishlist`.

### Changed

- **Tabs in the settings window.** *Free games* and *Sales* are split into **What to post**, **Filter** and **Look**,
  *Alerts* into **Free games** and **Sales**. What leaves entries out now stands under *Filter unwanted games*,
  *Filter unwanted platforms*, *Filter unwanted deals* and *Filter unwanted stores*. No setting is lost or changed.
- The window needs UIFramework 2.12.0 or newer. With an older one installed, the settings action offers the update.
- *Delete older copies* never touches a message that one of the two actions still edits, also when several messages
  have the same heading.
- The settings window opens a little wider (626 x 720), so *Popular new demos* stays beside *Free loot, betas and
  in-game items* on the page **Free games**. A size you gave the window yourself is kept.

To update, import the new version over the old one, then restart Streamer.bot once or press *Check now* for both
actions on the Status page.

## [2.3.0] - 2026-12-25

### Added

- **The full game's release date, next to the demo's.** *Show the full game's release date too*, on the **Free
  games** page and off by default, adds 🎮 with the date the full game came or comes out. Where a store only knows
  the month or the year, that is what is shown. With Set Arguments, the setting is `showReleaseDate`
  (`True`/`False`).

### Changed

- **The date in the demos message is the demo's own**, marked 🧪. Until now it was the full game's (🗓️), and
  only for Nintendo. Steam's demos show their date at once. Nintendo gives none, so Free Game Check notes when a
  demo first shows up in the eShop: Nintendo demos that are already there stay without a date.
- *Demos up to … days old* goes by that date for Nintendo as well, so a new demo of an older game is listed too.
  For a Nintendo demo without a date the game still counts: just out, or still to come.
- A Nintendo demo that appears while Streamer.bot was off for more than 7 days gets no date.
- **The Status page says why a topic has no message**: *switched off*, or *no message yet - waiting for something
  to post*. Before, it said *no message* for both. A topic that is on in the window but was never saved says *off
  until you save the settings*.
- **The log names numbers that cannot be used.** A Set Argument that is no number is left out, one outside its limits
  is cut to the nearest one, both with a warning. Before, that happened without a word.
- The room in a message is shared by need: no store's list is shortened any more while there is still space.

### Fixed

- **Free loot was never posted.** GamerPower files in-game items (skins, emblems, gift packs, bonus codes) as DLC, so
  they all went into the message for free DLC and add-ons, and the one for free loot had nothing to show. They are
  loot now; only what names itself a DLC, an expansion, an add-on or a content pack stays with the DLC. With *Free
  loot, betas and in-game items* switched off, those items are no longer shown.
- **Free Game Check stopped checking after the settings window had been open.** Its next planned run answered the
  window's last request again instead of reading the stores, at times opened the window by itself, or planned the
  runs after it for another action. It now always runs, and plans, for itself.
- **GOG's seasonal sales were missing.** The Winter Sale is linked on GOG's home page by an address of its own, not
  as a promo, and was not recognised.
- **After changing from a webhook to a bot in the same channel, nothing was updated any more.** Discord does not let a
  bot edit a webhook's messages. The bot now posts its own, and the log says that the old ones have to be removed by
  hand.
- **Entries that disappeared too early.** Prime Gaming offers stay until their last day is over. When all deals of a
  store end at the same moment, the store is asked again at once, not an hour later. An empty answer about demos no
  longer clears the list.
- Epic's sales start and end at the right hour in winter, *December 27 - 31* is read as a range within the month, and
  a sale that is only *Coming Soon* is not shown as running.
- A GOG sale that has ended does not come back without an end when GOG takes its page away first.
- An empty answer of Nintendo's eShop counts as a failure: its last deals stay, and the log says so.
- When Steam's calendar holds the same sale for two years, the coming one is shown.
- Prices in Uruguay are shown in pesos, not in dollars. GOG is asked for euros in Bulgaria and for francs in
  Switzerland.
- A very long link no longer pushes the entries after it out of the message; its own entry is shown without the link.
- With topics switched on by Set Arguments only, the window no longer shows free games and free DLC as on when their
  Set Arguments are missing.
- A daily resend that was missed by almost a day no longer leads to a second one an hour later.

To update, import the new version over the old one, then restart Streamer.bot once or press *Check now* for both
actions on the Status page, so they plan their own runs again.

## [2.2.0] - 2026-12-15

### Added

- **Links without tracking.** *Take the tracking out of the links*, on the **Free games** and the **Sales** page
  and on by default, posts every link without what only counts the click: parameters such as `utm_…`, `gclid`,
  `fbclid` or Steam's `snr` are dropped, and a click tracker that carries its target in the link
  (`google.com/url?q=…`, `l.facebook.com/l.php?u=…`, Steam's link filter) is replaced by its target.
  Affiliate links and their parameters stay as the sources give them (`itad.link/…`, `dpbolvw.net/click-…`,
  GOG's `pp`, Humble's `partner`, `ref`): they are how IsThereAnyDeal and GamerPower pay for their free APIs.
  Nothing is looked up online. Set up with Set Arguments, the setting is `cleanLinks` (`True`/`False`).

To update, import the new version over the old one. The messages get the cleaned links on the next check.

## [2.1.2] - 2026-12-14

### Changed

- The settings action is 1.0.0, the host block UIFramework 3.0.1's. The window offers UIFramework 3.0.1 on its next
  open. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the
  window, lies in the folder `UIFramework` next to `GameCheck-Settings.json` now. The window moves it there by
  itself.

To update, import the new version over the old one.

## [2.1.1] - 2026-11-25

### Fixed

- **The settings window opened by itself every hour, and the checks stopped.** After *Check now* on the Status
  page, Free Game Check and Game Sale Check took the settings action's ID for their own (Streamer.bot hands it on
  to the run it starts) and planned their next runs for that one. *Check now* now hands the action its own ID and
  never starts the settings action. Free Game Check removes such a planned run the next time the window opens; the
  log says so with a warning.

To update, import the new version over the old one, then press *Check now* for both actions on the Status page
once (or restart Streamer.bot), so they plan their own runs again.

## [2.1.0] - 2026-11-25

### Added

- **A Log page in the settings window.** It shows what the two checks and the window wrote into Streamer.bot's
  log, newest first: which store answered, what was posted, what failed and why. With a search, a filter by level
  (`ERR`, `WRN`, `INF`) and by source (`FreeGames`, `GameSales`, the settings window), and the day to pick. It
  follows the log while the checks run. Before, those lines had to be looked up in Streamer.bot's own log window.

### Changed

- **The window needs UIFramework 2.3.0.** With an older one installed, the settings action offers the update when
  the window is opened.

## [2.0.0] - 2026-11-22

The settings window is now built with [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
the window the Chat Games use. It looks and works like the window before and brings what that framework has. What
the two checks post has not changed.

To update, import the new version over the old one: the three actions are replaced, the settings file and the
secrets stay. The first time the window opens, a dialog asks whether to download `UIFramework.dll`; click `Yes`.

### Added

- **The header says `off`** for an action whose every topic is switched off, next to `bot`, `webhook` and
  `not set up` as before.
- **The country is picked from a list** of all countries instead of typed as a two-letter code.
- **The Status page follows the actions by itself.** It asks again every ten seconds while it is open; the
  *Refresh* button is gone.
- **Your own layout.** The pen in the footer lets you rename, move and hide fields and pages. It is kept in
  `uiframework.layout.json` beside the settings and survives every import.
- **Updates of the window.** UIFramework checks for a newer version of itself when the window opens and asks
  before it downloads one.

### Changed

- **`[CG] - Settings` is UIFramework's settings action.** It needs four references instead of eight and carries
  no window of its own: the window is `UIFramework.dll` in the folder `UIFramework` next to Streamer.bot,
  downloaded once on the first open. The action finds Free Game Check by its ID; by its name only in an install
  made by hand.
- **The settings file has one key per setting** (`freeCountry`, `salesDealLimit`) instead of a section per action.
  The window moves the old values with its first save, and both actions read either form: nothing is lost and
  nothing has to be done.
- **"Both actions use the same bot and channel" is a setting now.** While it is on, Game Sale Check posts with the
  bot, channel or webhook of Free Game Check; before, the window kept two copies alike. It starts on while both
  connections are the same, as it did.
- **A setting held by a Set Argument is shown locked, without its value.** The window before filled its fields
  with the Set Argument values on its first open; this one does not. To manage such a setting in the window,
  remove its Set Argument, run the action once and set the value in the window.
- **Min. discount is 1 to 99 %**, the range the action has always kept to; the window allowed 0 to 100.
- A pasted channel link is turned into the channel ID when the action reads it, not while it is typed.

### Removed

- **The check of a webhook URL's shape before saving.** The window hands a secret to the action only as set or
  not set, never as its value.

## [1.0.1] - 2026-11-02

### Changed

- **One footer for every embed: "GameCheck by aaskjer · updated".** The time after it is the embed's last update -
  both actions edit their messages in place on every run - and the footer now says so instead of reading like the
  time the message was sent. The actions' own names ("FreeGamesCheck", "GameSaleCheck") are gone from it.

## [1.0.0] - 2026-10-31

The first release of GameCheck: Free Game Check and Game Sale Check as one project, with a settings window and an
import that sets everything up at once.

### Added

- **An import.** `GameCheck.sb` and the [import string](Import-String.md) set up all three actions at once, triggers
  included, with no secrets and no settings in them. Every reference holds wherever Streamer.bot is installed.
- **A logo**, also in the settings window's About page.
- **A settings window.** The action "[CG] - Settings" opens a window in the style of the Chat Games for both
  actions: Discord, what is posted, timing, platforms and colours. It writes `GameCheck-Settings.json` in the folder
  `GameCheck` next to Streamer.bot, and the bot token, webhook URL and IsThereAnyDeal key into the persisted global
  variables, so an export carries no secrets. A Set Argument value in an action still wins; the window shows such a
  setting locked. Installs without the window keep working on their Set Argument values.
- **`launcherLinks`** (default off): Steam and Epic games and deals open in Steam or the Epic Games Launcher instead
  of the browser. Discord opens only web links, so the link goes through a small page on aaskjer.github.io that
  hands it on, with the store's web page as a fallback.

### Changed

- **Free Game Check and Game Sale Check are one project.** The code both actions share (Discord, HTTP, arguments,
  state, stores, platforms) is kept once and built into both scripts. Nothing changes for an install: the same
  arguments, the same global variables, the same messages.
- **🆕 and 🔥 lead the line in both actions.** Game Sale Check showed 🔥 in place of ⏳ before the end and 🆕 after
  a sale's name; now they come first, as in Free Game Check, and the end always keeps its ⏳.
