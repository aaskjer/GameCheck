# Setup

GameCheck is three Streamer.bot actions:

| Action | What it does | Script |
|---|---|---|
| `Free Game Check` | the free games, DLC, loot and demos messages | `freegamecheck.cs` |
| `Game Sale Check` | the sale events, top deals and wishlist messages | `gamesalecheck.cs` |
| `[CG] - Settings` | the settings window for both | `gamecheck-settings.cs` |

The settings window is built with [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
the window the Chat Games use. Its file, `UIFramework.dll`, is not part of the import: the first time the window
opens, a dialog asks whether to download it. Click `Yes`; it is saved in the folder `UIFramework` next to
Streamer.bot and shared by every project that uses it.

## Import

Click `Import` in [Streamer.bot](https://streamer.bot/) and drag the `GameCheck.sb` file from the
[releases](https://github.com/aaskjer/GameCheck/releases) into the window, or paste the
[import string](Import-String.md) instead. Click `Import`, then `Yes` on the popups that follow.

The three actions land in the group `GameCheck`, with their triggers already set: the two checks start with
Streamer.bot (`Streamer.bot Started`), the settings window opens from its `Test` trigger. Nothing is posted until
Discord is set up in the window, so go on with [1. Discord](#1-discord) and [4. First start](#4-first-start).
Steps 2 and 3 are only for setting the actions up by hand.

**Updating from 1.0.x?** Import the new version over the old one. The three actions are replaced; the settings
file, the bot token, the webhook URL and the IsThereAnyDeal key stay where they are, and so do the messages in
Discord. `Set Argument` sub-actions you added to the imported actions go with the old actions: set those values in
the window afterwards.

**Set the two checks up by hand, before there was an import?** Do not import over them: the import would add a
second copy of both, and two copies post twice. Paste the new scripts into your existing actions as in step 2 and
replace only the settings action as in step 3 (see also [Coming from Set Arguments](#coming-from-set-arguments)).

## 1. Discord

Each action posts either with a **bot** or through a **webhook**. A bot can pin its messages and clean up older
copies; a webhook needs no bot at all. One bot and one channel for both actions is the usual setup.

**Bot**

1. Open the [Discord Developer Portal](https://discord.com/developers/applications), click `New Application`, then
   `Bot` → `Reset Token` and copy the token.
2. Under `OAuth2` → `URL Generator` tick `bot`, then the permissions `View Channels`, `Send Messages`, `Embed Links`
   and `Read Message History`, plus `Pin Messages` if the messages should be pinned and `Mention @everyone, @here
   and All Roles` if it should [ping a role](#ping-a-role). Open the generated URL and invite the bot to your server.
3. In Discord, switch on `User Settings` → `Advanced` → `Developer Mode`, right-click the channel and choose
   `Copy Channel ID`.

**Webhook**

In the channel's settings: `Integrations` → `Webhooks` → `New Webhook` → `Copy Webhook URL`.

**Changing from one to the other later:** a bot cannot edit what a webhook posted, and the other way round. The next
check posts new messages; delete the old ones by hand. The **Log** page names them.

## 2. The two actions (by hand)

The scripts are inside the import; the release has them as files too. Do this once for `Free Game Check` with `freegamecheck.cs` and once for `Game Sale Check` with
`gamesalecheck.cs`:

1. In Streamer.bot, open `Actions`, right-click the action list, choose `Add` and enter the name.
2. Right-click `Sub-Actions` → `Core` → `C#` → `Execute C# Code`. Replace the code in the editor with the whole
   script.
3. Click `Find Refs`, then `Save and Compile`. It has to compile without errors. The references it needs are
   `mscorlib.dll`, `System.dll`, `System.Net.Http.dll`, `System.Runtime.Serialization.dll`, `System.Text.Json.dll`,
   `System.Reflection.Metadata.dll` and `Newtonsoft.Json.dll`.
4. Right-click `Triggers` → `Core` → `System` → `Streamer.bot Started`. That is the only trigger it needs: from
   then on every run plans the next one itself. Add `Core` → `Test` as well if you want to start a check by hand.

No `Set Argument` sub-actions are needed. The settings come from the window.

## 3. The settings window (by hand)

1. Add an action `[CG] - Settings` and give it an `Execute C# Code` sub-action with `gamecheck-settings.cs`.
2. It needs these four references: `mscorlib.dll`, `System.dll`, `System.Core.dll` and `Newtonsoft.Json.dll`.
   `Find Refs` adds them; add a missing one in the editor's `References` tab (right-click → `Add reference from
   file...`). Then `Save and Compile`.
3. Add the trigger `Core` → `Test`. Right-click it and choose `Test Trigger`: the settings window opens, after the
   question about `UIFramework.dll` the first time.

The settings action asks the action `Free Game Check` what the window holds. In an install made by hand it finds
that action by its name, so the name has to be exactly `Free Game Check`.

<p align="center"><img alt="The Discord page of the settings window" src="Assets/screenshots/discord-dark.png" width="460"></p>

## 4. First start

1. **Discord:** bot token and channel ID, or a webhook URL. With *Both actions use the same bot and channel*
   switched on, one set of fields serves both.
2. **Free games** and **Sales:** each has three tabs. **What to post** holds the messages and their sources, **Filter**
   the games, deals, platforms and stores you do not want to see, **Look** the marks, links, headings and colours.
   Pick your country, too: on *Free games* under **Filter**, on *Sales* under **What to post**. An
   [IsThereAnyDeal API key](https://isthereanydeal.com/apps/my/) is optional and adds more shops.
3. **Schedule:** how often the stores are read (every 60 minutes unless you change it) and whether the messages
   are posted anew every few days, and at what time of day.
4. `Save`, then open **Status** and click `Check now` for each action, or restart Streamer.bot. The messages appear in
   the channel within a minute.

The header says how each action posts with what the window holds: `Free: bot`, `Sales: webhook`, `not set up`, or
`off` while every topic of an action is switched off.

The page **Alerts** is optional. It has a tab for the free games and one for the sales, each with a
[wishlist](#wishlist), the [roles to ping](#ping-a-role) and an [action to start](#start-your-own-action). For more
than one action there are [custom triggers](#custom-triggers).

<p align="center"><img alt="The tab Sales on the Alerts page of the settings window" src="Assets/screenshots/alerts-sales-dark.png" width="460"></p>

`Ctrl+1` … `Ctrl+9` switch pages, `Ctrl+S` saves, and `Ctrl+F` searches all settings, by their label or their key
(`minDiscount` finds *Min. discount*). The pen in the footer lets you rename, move and hide fields and pages.

<p align="center"><img alt="The Status page of the settings window" src="Assets/screenshots/status-dark.png" width="460"></p>

The **Log** page shows what both checks wrote into Streamer.bot's log, so a store that failed or a message that
could not be posted is found without leaving the window.

<p align="center"><img alt="The Log page of the settings window" src="Assets/screenshots/log-dark.png" width="460"></p>

## Coming from Set Arguments

Older installs set the actions up with `Set Argument` sub-actions. They keep working, and a `Set Argument` value always
wins over the window: the window shows such a setting locked, with the name of the action that holds it, and does
not save it.

Paste the new scripts into both actions first and let each run once (`Check now`, or a restart): that is how the
window learns which settings are held. To manage a setting in the window, delete or disable its `Set Argument`
sub-action, run the action once more, open the window again and set the value there. The window does not take the
old values over by itself, so note them before you remove the sub-actions. A timer trigger left over from older
versions can go too; the actions plan their own runs once `Streamer.bot Started` is their trigger.

## Ping a role

GameCheck edits its messages, and Discord notifies nobody of an edit. With a role on the page **Alerts**, an extra
message names what is new and pings that role - once for every new entry. The first run pings nobody, and neither does
posting the messages anew.

1. In Discord, switch on the `Developer Mode` (see [Discord](#1-discord)), open `Server Settings` → `Roles`,
   right-click the role and choose `Copy Role ID`.
2. Paste the ID into the field of the message it is for. `everyone` and `here` work too, and several can be separated
   by commas.
3. With a bot: give it the permission `Mention @everyone, @here and All Roles`, or switch on `Allow anyone to @mention
   this role` in the role's settings. Without either, the message appears but notifies nobody.

*Delete these messages after … hours* takes the extra messages out of the channel again. For **Sale events** the role
is pinged when a sale starts, for the **wishlist** when a game of it reaches its price or is given away. The top deals
change often: with a role there, expect several pings a day. The wishlist of the free games is the one exception to
the first run: what is free of it when you add it is news, and is pinged.

## Start your own action

*Start an action* on the page **Alerts** starts one of your Streamer.bot actions for every new entry of the messages
ticked below it, one after the other and at most 10 per check. Each tab has an action of its own, and it gets these
arguments:

| Argument | Tab *Free games* | Tab *Sales* |
|---|---|---|
| `%gameCheckTitle%` | the title | the game, or the name of the sale |
| `%gameCheckStore%` | the store or platform | the store |
| `%gameCheckUrl%` | the link, as in the message without the launcher page | the same, empty for a sale without a page |
| `%gameCheckPrice%` | always empty | what it costs now, empty for a sale event |
| `%gameCheckRegularPrice%` | what it costs otherwise, empty when that is not known | what it costs without the discount, empty for a sale event |
| `%gameCheckDiscount%` | always empty | the discount in percent, a number, empty for a sale event |
| `%gameCheckEnds%` | when it ends, like `2027-01-07 17:00`, empty when that is not known | the same |
| `%gameCheckTopic%` | `games`, `dlc`, `loot`, `demos` or `wishlist` | `events`, `deals` or `wishlist` |
| `%gameCheckNumber%`, `%gameCheckCount%` | which start this is, and how many there are | the same |

With *Wishlist* ticked, the games of the wishlist come first, and each starts the action once, as `wishlist` - not once
more for the message it is in.

The names are the same on purpose: one action can serve both tabs. `%gameCheckTopic%` says what it was started for; for
`wishlist`, which both have, `%gameCheckPrice%` is empty when the start comes from the tab *Free games*.

For a line in your Twitch chat, give the action a `Send Message to Channel` sub-action with a text like
`New for free: %gameCheckTitle% (%gameCheckStore%) %gameCheckUrl%`. The action needs no trigger of its own.

## Custom triggers

*Start an action* starts one action per tab. For more than one, or a different one for each message, give your actions a
trigger of GameCheck's: open the action, right-click `Triggers` → `Custom` → `GameCheck` → `Free Game Check` or
`Game Sale Check`. Nothing has to be set in the window.

| Trigger | It fires when |
|---|---|
| `GameCheck: New Free Game` | a new free game is listed |
| `GameCheck: New Free DLC` | a new free DLC or add-on is listed |
| `GameCheck: New Free Loot` | new free loot is listed: an in-game item, a beta, a gift pack |
| `GameCheck: New Demo` | a new demo is listed |
| `GameCheck: Wished Game Free` | something of the wishlist in the tab *Free games* is free |
| `GameCheck: Sale Started` | a sale event starts |
| `GameCheck: New Deal` | a new deal is listed among the top deals |
| `GameCheck: Wished Game At Its Price` | a game of the wishlist in the tab *Sales* is at its price |

- They carry the arguments of the table above.
- They fire once for every new entry, each trigger at most 10 times per check, and only for messages that are switched
  on. The first run fires none, except for what is free of the wishlist.
- A game of a wishlist fires the wishlist's trigger and the one of the message it is in. An action with both triggers
  runs twice for it.
- The triggers appear in Streamer.bot once each action has run: after a restart, or after *Check now* on the Status page.
- The page **Help** of the settings window lists them all, each with a button that fires it with sample values.

<p align="center"><img alt="The Help page of the settings window with the custom triggers" src="Assets/screenshots/help-dark.png" width="460"></p>

## Wishlist

Each action has its own, on the page **Alerts**. A row is a game - the title as the store writes it, upper or lower
case - or a publisher or studio, like `Riot Games` or `FromSoftware`: then every game of theirs counts. Endings like
*Inc.* or *Entertainment* make no difference.

**Sales.** Next to the name stands what it may cost, in the currency of your country. With 0 any discount counts. What
is at its price is posted in a message of its own, each game in the store that sells it cheapest; the message appears
with the first one. For a publisher or studio the price goes for each of its games, but a game that has a row of its
own follows that one. The games you named come first in the message, then those of the publishers and studios in turn.

- With an [IsThereAnyDeal API key](https://isthereanydeal.com/apps/my/) the prices of all its shops are compared, for a
  publisher or studio for its best-selling games on Steam. Without one, GameCheck looks the games up on Steam.
- In both cases it also asks Steam, GOG and Nintendo's eShop what they have on sale of a publisher or studio. Epic
  Games has no search: there only what stands on the store's front page is found.
- Riot Games' own games, like *League of Legends*, are free and never on sale. What is found are the games of its label
  Riot Forge.
- At most 10 publishers and studios are followed. What Steam has on sale of them is read every 3 hours. With many new
  names at once, some follow with the next check.
- The **Status** page names what was taken for a publisher or studio (*Companies*) and what no store knows
  (*Not found*). Stores and words you filter out are left out here as well.

**Free games.** Here the list has no message of its own: what is free of it is marked ⭐ in the message it is in, and
pings its role or starts your action if you set one. A game named here is posted even if *Words in the title* or *Free
games worth at least* would leave it out; one of a named publisher or studio only gets past the latter. Who makes a
game is looked up on Steam, so a studio that has nothing there is found only where the source names it, or for the best
known games, like Riot's. Only the messages that are switched on count: in-game items are *Free loot*.

As a Set Argument in each action: `wishlist` = `Hades = 10; Elden Ring = 30; Riot Games`, for the free games without
the prices.

## Open in the launcher

*Open Steam and Epic games in their launcher* (on **Free games**) and *Open Steam and Epic deals in their launcher*
(on **Sales**) make the game links open in Steam or the Epic Games Launcher instead of the browser. Discord only
opens web links, so the link goes through a small page on [aaskjer.github.io](https://aaskjer.github.io/go/) that
hands it on. The link itself starts with `go.twitchsentry.workers.dev`: passed on in a chat, it shows the game's name,
description and picture. The first time, your browser asks whether it may open Steam or Epic; tick *Always allow* to skip the
question from then on. If no launcher is installed, the page offers the store's web page instead.

## Links without tracking

*Take the tracking out of the links* (on **Free games** and on **Sales**, on by default) posts the links without
what only counts the click. Parameters such as `utm_source`, `gclid`, `fbclid` or Steam's `snr` are dropped, and a
click tracker that carries its target in the link (`google.com/url?q=…`, `l.facebook.com/l.php?u=…`, Steam's link
filter) is replaced by its target. Affiliate links and their parameters stay as the sources give them
(`itad.link/…`, `dpbolvw.net/click-…`, GOG's `pp`, Humble's `partner`, `ref`): they are how IsThereAnyDeal and
GamerPower pay for their free APIs. Nothing is looked up online. With Set Arguments, the setting is `cleanLinks`.

## Where things are kept

- The settings: `GameCheck\GameCheck-Settings.json` in the Streamer.bot folder, written only by the window, with
  one key per setting (`freeCountry`, `salesDealLimit`). The previous version is kept beside it as `.bak`. A file
  from 1.0.x, with a section per action, is read as it is and rewritten with the window's first save.
- Bot token, webhook URL and IsThereAnyDeal key: only in persisted global variables (`FreeGameCheck_botToken`,
  `GameSaleCheck_botToken`, …), never in the file. An export of the actions carries no secrets.
- What the actions remember (message ids, what was new when): the global variables `checkFreeGames` and
  `checkGameSales`.
- What you changed about the window itself (theme, renamed or moved fields): `GameCheck\UIFramework\uiframework.layout.json`.
  It survives every import.
- The window: `UIFramework\lib\<version>\UIFramework.dll` in the Streamer.bot folder. It checks for a newer
  version when the window opens and asks before it downloads one.

## When something does not work

- **Nothing is posted:** open the **Log** page of the settings window. It shows the lines both checks wrote into
  Streamer.bot's log, `FreeGames` and `GameSales`: which store failed, or that the bot token or channel is
  missing. In Streamer.bot's own log the same lines start with `[FreeGames]` or `[GameSales]`.
- **The extra message is there, but nobody was notified:** the bot may not mention that role, see
  [Ping a role](#ping-a-role).
- **The script does not compile:** compare its references with the lists above.
- **The window does not open:** only one window can be open at a time; look in the log for `[GameCheck/Settings]`.
  GameCheck needs UIFramework 2.12.0 or newer: with an older one installed, the settings action offers the update
  instead of opening the window.
- **"There is no action named 'Free Game Check'":** the settings action did not find the check it asks. Import
  again, or give the action made by hand exactly that name.
- **A red `i` in the window's header:** click it. It lists what the window could not read or apply.
