# 7 days to die server hosting ps5: crossplay rules, real costs, and the right plan for your group

The short answer is that you do not need a special “PS5 edition” of a dedicated server. You rent a PC dedicated server, configure it for crossplay, and keep it vanilla with no more than eight players. PlayStation 5 players can then find and join it alongside PC and Xbox Series X|S players.

For most groups, **Plan M from 7D2D.net at $9.99/month** is the sensible starting point. It supports 16 PC slots and worlds up to 10K, while giving a PS5 group room to use an 8K map. You are still capped at eight concurrent players whenever console crossplay is active.

[👉 Configure a PS5-ready crossplay server at 7D2D.net](https://7d2d.net?fpr=li-878011)

*Disclosure: links to 7D2D.net in this article are affiliate links. If you order through them, I may earn a commission at no extra cost to you. I have no control over its checkout prices or renewal terms, so verify both before paying.*

## 7D2D.net plans: what they cost and what they mean for PS5

The provider sells by world capacity and PC slot count rather than by a separate “console hosting” package. Monthly billing is available, with prepay discounts of 10% for three months, 15% for six months, and 22% for twelve months.

Only Plan M’s monthly price is explicitly stated on the public plan pages I could verify. For the other tiers, check the live figure shown at checkout rather than relying on an estimate.

| Plan and billing | Capacity and storage | Fit for PS5 crossplay | Order |
| --- | --- | --- | --- |
| **Plan S** — monthly figure not stated on the verified public plan copy | 8 slots; random worlds up to 6K; NVMe storage and daily backups | Enough for a small vanilla group. A 6K crossplay world works, but Plan S cannot generate an 8K random world. Named prebuilt maps are a separate case and depend on availability for your game build. | [ Check Plan S and its live price](https://7d2d.net?fpr=li-878011) |
| **Plan M — $9.99/month** | 16 PC slots; worlds up to 10K; NVMe storage, daily backups, save uploads, FTP and mod support | Best default for PS5 plus PC. Use no more than 8K for crossplay and eight player slots. The remaining PC capacity is useful only when crossplay is off. | [ Get Plan M for an 8K crossplay world](https://7d2d.net?fpr=li-878011) |
| **32-slot tier** — monthly figure not stated on the verified public plan copy | 32 slots; worlds up to 12K; NVMe storage, daily backups, FTP, save uploads and mod support | Poor value if you only want console crossplay. Its 32-slot capacity cannot be used by 32 PS5, Xbox and PC players together. | [ View the 32-slot tier before ordering](https://7d2d.net?fpr=li-878011) |

The 32-slot tier is listed with a higher CPU priority and a lower support tier number than the 16-slot tier in the provider’s plan descriptions. Since the public copy does not explain exactly how those internal priority levels affect performance, I would not pay extra for that label alone.

If you prepay Plan M at the published discount rates, its approximate effective monthly costs are **$8.99 for three months, $8.49 for six months, or $7.79 for twelve months**, before any checkout rounding. Do not lock in a long term just to obtain the 22% discount. Test crossplay, map visibility and your group’s real play schedule on monthly billing first.

## The rules PS5 players will actually enforce for you

Crossplay on dedicated servers arrived with V2.0. The official release notes specify four server settings, and missing one can stop console players from joining or prevent the server from appearing in their browser.

| Setting | Required value | Why it matters |
| --- | --- | --- |
| `ServerMaxPlayerCount` | Maximum **8** | Raising the plan’s PC slot allowance does not raise the console crossplay cap. |
| `ServerAllowCrossplay` | `True` | Explicitly permits crossplay. Turn it on, save and restart if the panel does not do this automatically. |
| `EACEnabled` | `True` | Easy Anti-Cheat must remain enabled. |
| `IgnoreEOSSanctions` | `False` | This is part of the official console compatibility configuration. |

There are three further restrictions to keep straight:

- **No mods on the dedicated server.** PS5 and Xbox Series clients cannot join a modded dedicated server. A one-click Darkness Falls or Undead Legacy installation can be excellent for PC and completely useless for your PS5 friends.
- **Console-visible settings are narrower than PC settings.** The official patch notes say that a server using settings incompatible with a console will not appear in that console’s server browser, even when crossplay itself is enabled.
- **Use the current game version.** Console crossplay is pinned to the current “Latest” line rather than an arbitrary old version kept for an overhaul mod. Everyone’s client and server versions need to match.

World size deserves a separate mention because providers sometimes blur recommendations with hard requirements. The hard crossplay rules above do **not** state an 8K maximum. However, 7D2D.net recommends an **8K (8192) world or smaller** for smooth console compatibility, and some other hosts enforce a similar limit. Following that recommendation is the low-drama choice.

For PS5, treat “vanilla” as meaning more than an empty Mods folder. Start from ordinary vanilla settings, enable crossplay and avoid pasting someone’s extreme loot, XP or blood-moon configuration into the server.

## Do not follow an old `serverconfig.xml` tutorial blindly

Many hosting guides still tell you to edit separate properties for game difficulty, experience gain, day length, loot abundance or blood-moon frequency. Those instructions predate V3.0.

Since V3.0, those gameplay choices live in the game’s **sandbox options**, represented by a **SandboxCode** that you generate and put into the server configuration. Ports, player limits, passwords, world selection and crossplay settings remain server properties.

This matters more for PS5 than for a PC-only group. The game can restrict sandbox values on crossplay servers, and the developer has not published a complete public list of which individual sandbox options a console server must avoid. Old lists of supposedly valid numeric ranges are therefore unreliable.

A safe approach is to create a plain vanilla crossplay configuration in the game, keep its generated sandbox settings conservative, and change only a setting at a time. After each change, restart the server and check whether PS5 players can still see and join it. If the server log says crossplay was disabled for the session because of a configuration value, fix the value named in that log rather than repeatedly toggling the crossplay switch.

## Setting up 7D2D.net for PS5, step by step

1. **Choose the location closest to your players.** 7D2D.net advertises low-latency regions in North America, Europe and Australia. Ping matters on blood-moon nights, when many zombies, blocks and physics changes are being simulated.

2. **Order monthly and choose Plan M unless you have a specific reason not to.** It covers 8K random generation and leaves room for 16 PC players later. Plan S is sufficient if 6K is genuinely large enough for your group.

3. **Use the same game version as everyone else.** Give the server a searchable name and set a password. A private server does not need to be public just to appear for invited players, but a clear name makes browser troubleshooting much easier.

4. **Pick the world before inviting everyone.** Choose Navezgane or random generation. For a new random world intended for crossplay, set the size to **6144 or 8192**, save the seed, and start the server. Generate the world and confirm it loads before your friends spend an evening trying to connect.

5. **Apply the four official crossplay settings.** Keep EAC enabled, remove mods from the active server, set crossplay to true and cap the player count at eight. If you are using 7D2D.net’s configuration templates or crossplay controls, still check the resulting configuration rather than assuming every panel option is enabled.

6. **Keep console gameplay settings conservative.** Generate a vanilla SandboxCode if your setup uses one. Avoid experimental branches and avoid old tutorials’ individual difficulty or blood-moon XML properties.

7. **Test from a console before changing anything else.** Have a PS5 player look in the server browser using compatible filters and the appropriate region. Once it appears and a player successfully joins, add complexity gradually.

8. **Make a backup after you have a working baseline.** The plan includes daily backups, and it is worth keeping your own known-good copy before changing settings, wiping a world or moving saves. On a crossplay server, “it worked yesterday” is often a configuration clue rather than a hardware problem.

If console players cannot find the server, check in this order: game version, crossplay enabled and server restarted, the four XML settings, active mods, sandbox settings, selected region, and browser filters. A full server with its player cap reached is another mundane explanation worth ruling out.

## Why Plan M is the right default, and when it is not

At 8192 × 8192, an 8K map has about **78% more area** than a 6144 × 6144 map. That extra space makes a noticeable difference when six or eight people are spreading out to loot, then regrouping before a horde night.

Plan M also gives you flexibility if the group changes. You can run an 8K vanilla crossplay world now and later use its 16 PC slots or larger world limit for a PC-only session. Switching configurations is still a change to the server, so back up the existing world first.

Plan S makes sense when all of these are true: your group is small, 6K is enough space, you do not need its unstated monthly price to come in below Plan M, and you are comfortable checking its exact resources at checkout. Six players can fit in eight slots; the limit that matters for crossplay is eight, not the plan’s advertised PC slot count.

The 32-slot tier only makes sense for a primarily PC community. A group containing PS5 players cannot use 32 concurrent crossplay slots, no matter how much RAM, disk space or CPU you buy. If PC players need a large community server and console friends need a separate vanilla world, treat those as two different hosting requirements.

One omission in 7D2D.net’s public plan copy is per-tier RAM. Its pages emphasize slots and maximum world size. That is not enough information to calculate memory headroom precisely, so ask support for the RAM allocation of your chosen tier if you intend to generate a 10K or 12K PC world, run high zombie counts, or keep a heavily explored world running for months. For a straightforward 6K or 8K vanilla crossplay world, that is less pressing, but it is still reasonable to ask before a long prepayment.

## Save transfers, backups and world wipes

7D2D.net includes NVMe storage, daily backups, FTP, save uploads and save-migration assistance. Those features matter because an 8K world is not just a seed. A seed can recreate terrain, but it does not restore your bases, stored items, player inventories, vehicles or exploration progress.

Before moving an existing world:

- Stop the server and make a backup.
- Confirm that the save comes from a compatible game version and world configuration.
- Upload the complete required world data, not merely its seed or name.
- Start and inspect the world yourself before inviting the group.

The provider’s published migration guidance is specifically framed around a **compatible PC save**. Do not assume that a local PS5 console save can be extracted, converted and uploaded through FTP. If your existing world is on PS5, ask support to confirm that exact transfer scenario before buying a plan on the assumption that you can continue it.

Also distinguish a world wipe from ordinary settings changes. A wipe creates a fresh start and should be deliberate; restoring from a backup is the recovery option afterward. 7D2D.net advertises wipe helpers and automated restarts in its control panel, which are convenient, but convenience is not a substitute for a backup.

## How the prices compare with other hosts

The market does not price these servers consistently. Some entry prices buy only one player slot, some are introductory configurations, and some are quoted in euros. These are the published figures to compare against Plan M’s $9.99 monthly price:

| Provider | Published price or starting price | Relevant details for a PS5 group |
| --- | --- | --- |
| **GPORTAL** | From **$3.85** on its PS5 landing page | The low starting figure is not a like-for-like Plan M comparison. Its page lists **6–8 console slots** and crossplay between PC, PS5 and Xbox, with PC crossplay limited to eight. It also advertises 50 GB of backup space and fast activation. |
| **berrybyte** | **$5.95/month** for 1 player and 6 GB RAM; **$14.95** for 16 players and 6 GB; **$19.95** for 24 players and 8 GB | Publishes clear memory and slot tables, automatic backups and crossplay rules. It explicitly advises asking its team to check a crossplay setup before ordering. Its 16-player plan costs more than Plan M and offers fewer PC slots, though its public memory figure is clearer. |
| **RespawnHost** | **€7.99/month** for a 4 GB prepaid plan, or effectively **€6.39/month** on a 360-day term; pay-per-use from **€0.0383/hour** | Particularly interesting for groups that only meet occasionally. Pay-per-use servers are billed by the second while running and cost nothing while stopped. A 4 GB server running continuously is much less attractive: the provider’s own example puts 24/7 use at about **€27.57/month**. |
| **HytHost** | **€7.14/month** for 6 GB and 40 GB NVMe; **€9.52/month** for 8 GB and 50 GB NVMe | Includes automatic backups, world migration and easy version selection. It enforces the same eight-player, EAC-on and no-mod crossplay conditions and keeps crossplay worlds at 8K or smaller. Good for PC groups that need old versions for overhauls, though those modded worlds are not for PS5 players. |
| **PingPerfect** | From **$15.26/month** for 10 slots, 9 GB RAM and roughly 100 GB NVMe | Includes nightly backups, DDoS mitigation and extensive version and modpack tools. Its higher price buys a well-specified entry package and a strong mod-management focus, not higher console player limits. It also states that The Fun Pimps host their QA servers with it. |
| **Nitrado** | Configuration-dependent | Its web interface automates much of the crossplay change: enabling it sets the maximum player count to eight, turns mods off, enables EAC and disables “Ignore EOS Sanctions.” That automation is useful for buyers who prioritize a guided panel over comparing raw slot prices. |

There are real cases to choose a competitor instead of 7D2D.net.

Choose **RespawnHost’s pay-per-use model** if your group genuinely plays a few hours a week and you will remember to stop the server. Its own calculator suggests pay-per-use beats its prepaid option below roughly seven hours of use per day, although actual cost still depends on the selected package.

Choose **GPORTAL** if you specifically want a provider with a prominent PS5 product page and a small console-server package, and you have verified the exact configuration behind the advertised starting price.

Choose **PingPerfect or a similar version-focused host** for a PC overhaul community that may need Darkness Falls on one version and Undead Legacy on another. That use case conflicts with PS5 crossplay anyway.

For a PS5-and-PC group that wants an 8K world, daily backups and the option to grow to 16 PC slots, **Plan M’s $9.99 monthly price is competitive and easy to reason about**.

## Renewal terms: read this before prepaying

7D2D.net’s plan copy says that the selected billing period **renews until you cancel**. Its pages also describe the ability to cancel at any time, which should be understood as canceling future renewal unless the checkout terms explicitly promise something more.

The public pages I could verify do **not** state a money-back guarantee. Do not assume you will receive a refund simply because you cancel, dislike crossplay’s limitations, or decide that you need a different game. Check the current refund and cancellation terms displayed during checkout and keep a copy.

That makes monthly billing the rational first order, even though prepayment offers the larger discount. A 12-month prepayment can reduce Plan M’s effective monthly cost to roughly $7.79, but only saves money if your group actually keeps and uses the server.

## Quick answers to the questions that affect checkout

**Can a PS5 run the dedicated server itself?**
You do not need to leave a PS5 running as the host. The rented server stays online independently, so your world and blood-moon clock continue according to your settings while you are offline.

**Can I rent a server entirely from a console?**
Ordering is done through the hosting provider’s website, and administration is handled through its web-based tools and configuration options. The server itself is still hosted on the provider’s hardware. If you plan to do all administration from a console browser or phone, confirm that workflow with support rather than assuming every desktop panel control will be convenient.

**Can I use a 16-slot Plan M with 16 PS5 and PC players?**
No. It supports 16 PC slots for PC-only play, but crossplay is capped at eight concurrent players.

**Can I install mods and ask PS5 players to install them too?**
PS5 players cannot load your server’s mods into a modded dedicated server. Modded and overhaul worlds are PC-only in this context.

**Why does the server show crossplay as on, yet never appear on PS5?**
Crossplay being enabled is only one condition. The server can be hidden because its gameplay settings are incompatible with consoles, because its version or selected region does not match what the player is browsing, or because browser filters exclude it. The four official XML settings, mods and sandbox settings all need checking.

**Is an 8K world mandatory for PS5?**
Not by the core crossplay settings. A smaller 6K world is fine, which is why Plan S remains viable. The 8K-or-smaller guidance is a conservative compatibility recommendation, not a reason to buy more capacity if your group is happy on 6K.

## My recommendation

For a typical group of four to eight people that wants Navezgane or an 8K random world, **start with Plan M month-to-month at $9.99**, choose a nearby region, and configure it strictly around the eight-player vanilla crossplay rules. Back it up as soon as it works. Only consider a long prepayment after PS5 and PC players have both joined and played through at least one ordinary session and one horde night.

If your group never plans to exceed 6K and the checkout price for Plan S is materially lower, use Plan S instead. Do not pay for the 32-slot tier for console crossplay, and do not let a host’s one-click modpack list distract you from the fact that mods and console crossplay do not mix.

[👉 Open 7D2D.net and check Plan M’s current checkout and renewal terms](https://7d2d.net?fpr=li-878011)
