<p align="center">
  <img src="Assets/logo.png" alt="GameCheck" width="200" height="200">
</p>

<h1 align="center">GameCheck</h1>

<p align="center">
  <b>Free games and game sales, posted to Discord by Streamer.bot.</b><br>
  One Discord message per topic, edited in place whenever something changes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tool-streamer.bot-0b73ff" alt="Streamer.bot">
  <img src="https://img.shields.io/badge/posts%20to-Discord-5865F2" alt="Discord">
  <img src="https://img.shields.io/github/license/aaskjer/GameCheck" alt="License">
  <img src="https://img.shields.io/github/v/release/aaskjer/GameCheck?label=stable" alt="Release">
  <img src="https://img.shields.io/github/downloads/aaskjer/GameCheck/total" alt="Downloads">
  <img src="https://img.shields.io/github/stars/aaskjer/GameCheck" alt="Stars">
</p>

<p align="center">
  <a href="https://github.com/aaskjer/GameCheck/releases"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="Setup-Guide.md"><b>Setup Guide</b></a> &nbsp;·&nbsp;
  <a href="Import-String.md"><b>Import String</b></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md"><b>Changelog</b></a>
</p>

---

## 📖 Overview

GameCheck brings two Streamer.bot actions together:

- **Free Game Check** keeps one embed each for 🎁 free games, 🧩 free DLC & add-ons, 🎒 free loot, betas and in-game
  items, and 🧪 popular new demos.
- **Game Sale Check** keeps one embed for 🎉 the store-wide sales running now and coming up (Steam's seasonal sales and
  Fests, Epic's and GOG's sales) and one for 💸 the top deals per store, with price, regular price, discount and end.
  With a list of the games, publishers and studios you wait for, a third one, ⭐ the wishlist, shows what of it is at
  your price.

Both run on their own: they check the stores every hour and update the same messages in place, on the minute when a
giveaway or a sale starts or ends. Nothing new is posted, so nobody is notified - unless you want it: a role can be
pinged for what is new.

## ✨ Highlights

- 🏬 **Straight from the stores.** Steam and Epic Games are read directly, with exact end times and prices for your
  country. GOG, Nintendo's European eShop, Prime Gaming and IsThereAnyDeal fill in the rest.
- ✏️ **Edited, not spammed.** Every topic is one message that is edited in place. A new entry is marked 🆕, one that ends
  soon 🔥, a deal at its lowest price ever 📉 (with an IsThereAnyDeal key), and a giveaway the store does not offer in
  your country 🚫 (struck through). Optionally the messages are posted anew every few days, all together and in order.
- 🔔 **Alerts, if you want them.** For each message a role can be pinged when something new comes in, and an action of
  your own can be started with the game's title, store and link - for your chat, a sound or a scene. Eight custom
  triggers in Streamer.bot do the same for any number of actions.
- ⭐ **Wishlists for games, publishers and studios.** One for sales, with your prices: GameCheck reports what is there,
  in the cheapest store. One for free games: what is free of it is marked, and can ping a role of its own.
- 🎚️ **Only what you want to see.** Filter out platforms, words in the title, free games below a normal price, and deals
  outside your range of discounts or not at their lowest price ever.
- 🛟 **Outages don't wipe the list.** A store that fails is replaced by its last good answer for up to 24 hours.
- 🤖 **Bot or webhook.** With a bot the messages can be pinned and older copies cleaned up; a webhook needs no bot at all.
- 🔒 **Exports without secrets.** Bot token, webhook URL and IsThereAnyDeal key can live in persisted global variables.
- 🎮 **Straight into the launcher.** Optionally, Steam and Epic games open in Steam or the Epic Games Launcher instead
  of the browser.
- 🧹 **Links without tracking.** Tracking parameters and click trackers are taken out of the links. Affiliate links
  stay: they pay for the free APIs of IsThereAnyDeal and GamerPower. On by default, switchable.
- 🪟 **A settings window.** Everything is set in one window, built with
  [UIFramework](https://github.com/aaskjer/UIFramework-Streamer.bot) like the windows of the Chat Games: a search
  over every setting, a header that says how each action posts, a layout you can rearrange. The older Set Argument
  setup keeps working.

---

<p align="center"><img alt="The Free games page of the settings window" src="Assets/screenshots/free-games-dark.png" width="460"></p>

## Credits

- **Author:** [aaskjer on Twitch](https://twitch.tv/aaskjer) · [aaskjer.github.io](https://aaskjer.github.io/)
- **Built for:** [Streamer.bot](https://streamer.bot) by [nate1280](https://www.patreon.com/c/nate1280/home)
- **Settings window:** [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot)
- **Data & services:**
  - [GamerPower](https://www.gamerpower.com): giveaways the stores don't list themselves
  - [IsThereAnyDeal](https://isthereanydeal.com): giveaways, deals of other shops and lowest prices (with your own key)
  - [LootScraper](https://github.com/eikowagenknecht/lootscraper) by Eiko Wagenknecht: Prime Gaming offers
- **Thanks:** YOU ♡

Steam, Epic Games, GOG, Nintendo, Prime Gaming and all store and game names are trademarks of their owners. None of them
is affiliated with or endorses GameCheck.
