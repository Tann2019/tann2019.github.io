---
title: "Eight Minecraft Plugins, Free to Use"
short: "Minecraft plugins"
description: "I put the plugins from my Minecraft servers on GitHub: road-based fast travel, mail and bounties, weekly goals, landmarks, chest sorting and more."
pubDate: 2026-12-10
tags: ["minecraft", "java", "paper", "open-source"]
---

I've been writing small plugins for my Minecraft servers. They're now all public: eight plugins for [Paper](https://papermc.io), free, MIT licensed, each with its own page you can play with before you install anything.

![A player charts a road between two signs, then travels back along it](https://tannersteorts.com/via-indignata/film.gif)

## The Plugins

- **[Via Indignata](https://tannersteorts.com/via-indignata/)** is fast travel, but only along roads you actually built. Put a sign at each end, walk the road once with a map in hand, and you can hop between them.
- **[ShrubPost](https://tannersteorts.com/shrub-post/)** adds letters, parcels and a bounty board. All of it works while the other person is offline.
- **[ShrubGoals](https://tannersteorts.com/shrub-goals/)** sets one shared goal a week, like mining 7,500 stone. Everyone who helps gets the reward in the mail.
- **[ShrubLandmarks](https://tannersteorts.com/shrub-landmarks/)** lets you name a place, pin it on the web map and follow an arrow back to it.
- **[ShrubSort](https://tannersteorts.com/shrub-sort/)** sorts a chest when you sneak and right-click it.
- **[ShrubAFK](https://tannersteorts.com/shrub-afk/)** greys out idle players and gives everyone `/stats`.
- **[ShrubDeaths](https://tannersteorts.com/shrub-deaths/)** posts every death to Discord, in the game's own words.
- **[CrystalTrainer](https://tannersteorts.com/crystal-trainer/)** turns a spare server into a PvP practice ground with kits, duels and training dummies. Only use it on a spare server: it replaces everyone's inventory.

## Bugs I Found on the Way Out

Getting code ready for strangers meant reading all of it again. Some of what turned up:

**The sort wasn't sorting.** ShrubSort is meant to follow the order of the creative inventory. It asked the server which category each item was in, and on Minecraft 26.3 the answer is "building blocks" for everything. So every chest came out in the game's internal item order, which is roughly alphabetical and looks just tidy enough that nobody notices. It now reads the real creative tabs from the server.

**It also sorted chests it shouldn't have.** If a protection plugin said you couldn't open a chest, you could still rearrange it.

**Offline stats are slow.** Ask Paper for a statistic of someone who's online and it comes from memory. Ask about someone offline and it reads their file from disk again, for every single number. On my test server that was 0.6 ms a lookup instead of 0.001 ms. A top 10 asks about everyone who has ever joined, so `/stats` now does that part off the main thread.

**Rewards could vanish.** If a weekly goal was finished but the rewards couldn't be delivered before the week rolled over, they were gone. Now the week waits.

## Testing With Bots

Minecraft plugins are awkward to test because so much happens through clicks in menus. So the tests start a throwaway server and log in two bots, alice and bob. They send each other parcels, post bounties, donate wool, duel each other and log out halfway through packing a box, and the script checks that every item ends up where it should.

It's good for the numbers, too. CrystalTrainer's page has a calculator that shows how much a crystal hurts through different armor. Before publishing it I had the server set off real explosions next to a bot at different distances, and the results matched the formula.

## Get Them

Each page has a download link and setup steps, and the code is on [my GitHub](https://github.com/Tann2019?tab=repositories). They need Paper 26.3 and Java 25, and players don't install anything. If something breaks, open an issue on that plugin's repo.
