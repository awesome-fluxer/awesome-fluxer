# awesome-fluxer
A community-maintained list of Fluxer projects, libraries, utilities, and more.

![last commit badge](https://img.shields.io/github/last-commit/awesome-fluxer/awesome-fluxer)

See [CONTRIBUTING.md](https://github.com/awesome-fluxer/awesome-fluxer/blob/main/CONTRIBUTING.md).

---

## Table of contents

- [awesome-fluxer](#awesome-fluxer)
  - [Table of contents](#table-of-contents)
  - [Libraries](#libraries)
    - [Python](#python)
    - [C#](#c)
    - [JavaScript](#javascript)
    - [Go](#go)
    - [Rust](#rust)
    - [Dart](#dart)
    - [Java](#java)
    - [Zig](#zig)
    - [Ruby](#ruby)
    - [C++](#c-1)
  - [Bots](#bots)
  - [Tools](#tools)
  - [Clients](#clients)
  - [Client Modifications](#client-modifications)
  - [Plugins](#plugins)
  - [Bridges](#bridges)
  - [Hosting](#hosting)
  - [Listing Sites](#listing-sites)
  - [Self Hosting](#self-hosting)
    - [Self Hosting Guides](#self-hosting-guides)
    - [Self Hosting Tools](#self-hosting-tools)
  - [Development Resources](#development-resources)

---

## Libraries

### Python

- [Fluxer.py](https://github.com/akarealemil/fluxer.py) - Python API Wrapper for Fluxer App
- [fluxerpy3](https://github.com/beennnii/fluxerpy3) - A Python wrapper for the Fluxer web API, inspired by discord.py's design.

### C#

- [Fluxify](https://github.com/Eschryn/Fluxify) - .NET library for Fluxer
- [Fluxer.NET](https://fluxer.net/) - .NET library for building bots and applications on the Fluxer platform
- [JJConsulting.Fluxer.Client](https://github.com/JJConsulting/Fluxer#1-net-client) - .NET client for the Fluxer identity and Admin REST APIs

### JavaScript

- [Fluxer.JS](https://fluxer.js.org/) - SDK for building bots on Fluxer
- [Fluxer.ts](https://github.com/zeroxs/fluxer.ts) - TypeScript-first library for building Fluxer bots, with types generated from the OpenAPI spec
- [Talos](https://github.com/tinsever/talos) - TypeScript-first SDK for Fluxer bots, REST, gateway, and voice, with no runtime dependencies
- [Fluxerly.js](https://fluxerly.neontechspace.com/) - Fluxer-native bot SDK for JavaScript, TypeScript, and Effect with typed Result errors, command routing, in-memory testing, sharding, and a CLI

### Go

- [FluxerGo](https://github.com/fluxergo/fluxergo) - Go Library for building Fluxer applications (fork of [DisGo](https://github.com/disgoorg/disgo))
- [Lightning](https://williamhorning.dev/lightning/framework/) - Cross-platform bot library supporting Fluxer, in addition to Discord, Spacebar, Stoat, Telegram, Matrix, and more
- [Flo](https://github.com/fluxer-flo/flo) - Cute Go library for making Fluxer bots/self-bots aiming to be simple in implementation and usage
- [Gofluxer](https://github.com/go-fluxer/gofluxer) - API wrapper for making fluxer.app bots with.
- [fluxer-go](https://github.com/invaliduser231/fluxer-go) - REST client, gateway, typed events, state cache and voice over LiveKit, with a fake server for tests

### Rust

- [Fluxer.RUST](https://github.com/DeviMorris/Fluxer.RUST) - Full Rust API library for Fluxer
- [fluxer-neptunium](https://github.com/PilkeySEK/fluxer-neptunium) - Crates for interacting with API and gateway, as well as a bot framework
- [fluxer-rs](https://tangled.org/awoo.ren/fluxer-rs) - A rust framework for interacting with fluxer instances

### Dart

- [Fluxer Dart SDK](https://github.com/fluxerapp/dart_sdk) - Official Dart Fluxer Package, for both users and bots.
- [fluxer_api](https://codeberg.org/fluxer_api/fluxer_api) - A package for creating Fluxer bots using the Dart programming language. Not officially endorsed by fluxer.app

### Java

- [Java Fluxer API](https://github.com/Fluxer-JFA/JFA) - Java wrapper for the chat and VOIP platform: Fluxer (fork of [JDA](https://github.com/discord-jda/JDA))
- [J4Fluxer](https://github.com/why-shiro/J4Fluxer) - Java Framework for Fluxer Bot Development

### Zig

- [fluxer-zig](https://github.com/uaaw/fluxer-zig) - Zig api library for fluxer
- [fluxer.zig](https://codeberg.org/pparaxan/fluxer.zig) - Zig library for building Fluxer applications!

### Ruby

- [fluxerrb](https://codeberg.org/roxannewolf/fluxerrb) - Ruby gem for making Fluxer bots

### C++

- [Fluxer++](https://github.com/Jw4Lk3r16/FluxerPP) - Native C++ SDK for building high‑performance Fluxer bots.

## Bots

- [Fluxy](https://docs.fluxy.gay/) - Everything you need to run a safe, well-organized Fluxer server
- [Bloo](https://bloo-bot.xyz/) - Powerful, bubbly Fluxer bot packed with moderation, XP ranking, webhooks, tickets, and so much more
- [Cakey Bot](https://fluxer.cakey.bot/) - Feature-rich multiple purpose bot. Localized across 12+ languages and includes major features like tickets, auto mod, leveling/xp, economy and more.
- [Nevi](https://nevi.nev.so/) - Powerful, feature-rich Fluxer bot built for communities that demand more
- [Fishing Bucket](https://github.com/HellishBro/FishingBucket) - Fluxer bot that proxies messages as different users
- [Fluxer.Red](https://github.com/Red-Fluxer-Patches/Red-DiscordBot) - Multi-function Discord bot patched to work with Fluxer (COMPLETELY UNSUPPORTED)
- [Nero](https://usenero.app?utm_medium=awesome-fluxer) - A Fluxer Music Bot with crossfading, multiple platforms, and limitless queues
- [Counting Bot](https://web.fluxer.app/oauth2/authorize?client_id=1484113258352640042&scope=bot&permissions=76864) - The first counting bot on Fluxer
- [flux.fm](https://web.fluxer.app/oauth2/authorize?client_id=1475269057539605364&scope=bot&permissions=68608) - Last.fm with friends!
- [Tags](https://web.fluxer.app/oauth2/authorize?client_id=1474103158839230644&scope=bot&permissions=4503599627389952) - Quick and handy FaQ bot for Fluxer and Developers
- [Remix](https://github.com/remix-bot/fluxer) - Advanced music bot for Fluxer. It is compatible with all the music streaming services for free. All the power just a click away!
- [Vinto](https://vinto.music/) - Music bot for Fluxer, with support for major streaming services and live streams.
- [Functious](https://github.com/forgetfulskybro/Fluxer-Functious) - Simple bot that gives you temporary channels, reaction roles, timezone conversion, poll system, giveaways and autoroles
- [Make it a Quote](https://github.com/ternera/make_it_a_quote) - Make any message into a quote by replying and mentioning the bot.
- [Fluxmon](https://web.fluxer.app/oauth2/authorize?client_id=1501616165086985154&scope=bot&permissions=137439308864) - Collectible Pokémon game with trading, team battles, and ranked duels
- [Astrokat](https://github.com/mizarc/astrokat) - All-in-one chatbot for moderation, fun, utilities, and more. Built to run as both a scalable public bot and with self-hosting in mind.
- [rollbot](https://codeberg.org/nesges/rollbot-fluxer) - A rpg dice roller bot for selfhosted Fluxer **and** fluxer.app. Open Source, CC-BY-NC-SA, Python, selfhostable.
- [Pluuty](https://pluuty.com) - All-in-one Fluxer bot for moderation, leveling, welcome, music, giveaways, modmail, and more. Dashboard-first, works on fluxer.app and self-hosted Fluxer, with optional whitelabel.
- [Phony](https://codeberg.org/everyname/phony) - Phony is a Fluxer bot that creates "phony channels", voice channels which disappear when everyone leaves. [Add the Phony bot to your Fluxer.app community](https://web.fluxer.app/oauth2/authorize?client_id=1505390819898610586&scope=bot&permissions=4503599627373584).
- [Make it a Quote for Fluxer](https://web.fluxer.app/oauth2/authorize?client_id=1528621093315678209&scope=bot&permissions=105472) - Make it a Quote for fluxer, from the same developers behind [Make it a Quote for Discord/Bluesky](https://miq.moe/).
- [Netrcol](https://netrcol.com) - All-in-one Fluxer bot for moderation, tickets, levels and logging, configured from a web dashboard
- [GameHound](https://gamehound.xyz) - Posts every free game from Epic, Steam, GOG, itch.io and more to your server the moment it goes free, with store, type and price filters
- [Voicey](https://web.fluxer.app/oauth2/authorize?client_id=1553833004374175744&scope=bot&permissions=18014398810778736) - Create and manage temporary voice channels with Voicey. Simple Join-to-Create, powerful voice controls, and an easy setup.
- [RPG THING](https://web.fluxer.app/oauth2/authorize?client_id=1560750128443174912&scope=bot&permissions=330816) - Chat RPG with hunting, fishing, farming, secret crafting recipes, bosses and duels.
- [misery](https://misery.app) - All-in-one Fluxer bot with Antinuke, Moderation, Levels, Music, Last.FM, Giveaways and a web dashboard.
- [Maxwell](https://maxwellbot.app) - Moderation, AutoMod, security checks, logs, backups, tickets, levels and welcome cards, set up from a web dashboard. Open source and self-hostable
- [compiler](https://fluxerlist.com/bots/compiler) - Compile and run code snippets in your chat in over 20+ languages.
- [Text To Scream](https://git.gay/lucas/ttscream) - TTS bot for fluxer, speak without speaking!!
- [cofibre](https://fluxdash-khaki.vercel.app) - All-in-one bot with moderation, automod, logs, levels with rank cards, economy, tickets, giveaways and music, configured from a web dashboard
- [Diwan](https://fluxer.diwanbot.com/) - All-in-one bot for moderation, anti-raid, tickets, welcome cards, levels, giveaways and a shared economy, set up from a web dashboard in 15 languages including Arabic
- [Pay Respects](https://canary.fluxer.com/oauth2/authorize?client_id=1554327395245236224&scope=bot&permissions=68608) - A bot that allows you to have many ways to press F to Pay Respects!
- [NeonFlux](https://neonflux.neontechspace.com/) - Open-source bot you host yourself, with moderation, tickets, roles, welcome messages, levels, events, full dashboard support, and more

## Tools

- [fluxer-rpc](https://github.com/letruxux/fluxer-rpc) - mirror your discord rpc to fluxer! 〰️
- [Fluxbase](https://fluxbase.dev) - Your hub in the Fluxerverse to discover new bots or list your own for the community.
- [Reaper Tool](https://github.com/rambros3d/disco-reaper) - Migrate your Discord Server to Fluxer, including complete message history.
- [FluxerTools](https://fluxertools.com/) - A range of useful tools for Fluxer alongside a list to showcase your server & bot!
- [fluxer-snippets](https://github.com/carlfully/fluxer-snippets) - CSS snippets for fluxer theming
- [imflux.ing](https://imflux.ing) - Fluxer community vanity url creator. Give your community somewhere to land, with no requirements.
- [Fluxer Webhook Studio](https://fluxer-webhook-studio.surge.sh) - A client-side visual manager and rich embed builder for Fluxer webhooks.
- [fluxer-rpc-reader-linux](https://github.com/GiveMeTheButter/fluxer-rpc-reader-linux) - Shows (most) Discord RPC apps in your Fluxer status using only your token.
- [fluxer.name](https://fluxer.name) - Claim a public profile page for your Fluxer identity: avatar, status, bio, badges, links, and socials in one link for your bio.
- [Fluxer-Spotify](https://github.com/KetaLP-hub/Fluxer-Spotify) - Shows your Spotify now-playing, playlist, top artist and listening time as a rotating Fluxer status; Windows exe that runs hidden in the background.
- [Scratch For Fluxer](https://scratch.fluxer.my) - Drag blocks like you would in Scratch, read the real Python they write, then run your bot. Made for people learning the Fluxer bot API with fluxer.py.
- [Fluxer Forge](https://github.com/KorryKatti/fluxer-forge) - Self-hosted bot builder for Fluxer: configure modules in the browser and download a ready-to-run Go binary.
- [Botcarver](https://botcarver.com) - Write your Fluxer bot in small scripts. Free, no ads, runs your bot on fluxer.host
- [Nameplate](https://github.com/korrykatti/nameplate) - Simple REST API for exposing live Fluxer guild presence as JSON.
- [JJConsulting.Fluxer.Mcp](https://github.com/JJConsulting/Fluxer#2-mcp-server) - Self-hosted MCP server that gives AI assistants read-only access to your Fluxer DMs and guild channels

## Clients

- [Donacord](https://github.io/doacord/donacord) - Highly feature rich Fluxer/Discord TUI client (Fluxer support through official [Donaflux](https://github.com/donacord/donaflux) extension) 
- [fluxer-tui](https://github.com/AIVirtuoso/fluxer-tui) - TUI client for Fluxer
- [Fluxtop](https://github.com/Patrosi73/Fluxtop) - A modified Discord alternate client (Vesktop) that connects to Fluxer APIs
- [Avia Client](https://github.com/AvaLilac/fluxer) - A modified Fluxer alternate client that adds Plugin support to the client

## Client Modifications

- [BetterFluxer](https://github.com/RoxyBoxxy/BetterFluxer) - Plugin Injector for the Fluxer.app desktop client
- [Reflux](https://github.com/Its3rr0rsWRLD/Reflux) - Simple plugin injector for Fluxer
- [Midnight Tools](https://github.com/BubbaXM/Midnight-Tools/) - Custom add-on experience for Fluxer desktop, similar in spirit to Vencord-style customization for Discord clients
- [Refract](https://github.com/wen7090dev/refract) - Client mod with plugins for the Fluxer desktop and web apps

## Plugins

- [fluxer-vscode](https://github.com/3urobeat/fluxer-vscode) - Update your Fluxer status with your VSCode/ium activity!
- [fluxer-bitwig](https://github.com/3urobeat/fluxer-bitwig) - Update your Fluxer status with your Bitwig Studio activity!

## Bridges

- [Fluxcord](https://fluxcord.jbcrn.dev/) - Discord <-> Fluxer bridge
- [Bifröst](https://github.com/KartoffelChipss/bifrost) - Discord-Fluxer-Bridge
- [Bolt](https://williamhorn.ing/bolt) - Bridge supporting Discord, Spacebar, Stoat, Telegram, Matrix, and more
- [Orax](https://oraxbot.com) - Cross-server and cross-platform chat bridge that syncs messages between Discord and Fluxer
- [ZiBO](https://zibobot.com) - Multilingual Discord / Fluxer bridge and community ecosystem featuring private & global Inter-Chat networks, transient in-memory relay, and a synced virtual economy

## Hosting

- [fluxer.host](https://fluxer.host) - Free US/EU Hosting for Fluxer bots, bridges, and community tools.

## Listing Sites
- [The Fluxer Directory](https://fluxer.directory) - A hub for users to discover community-hosted fluxer instances and list their own
- [The Fluxerverse](https://fluxerverse.com) - No discovery? No problem! List your community here, regardless of size or discovery status. From fluxer.com to self-hosted communities, find new communities wherever they may be.

## Self Hosting

### Self Hosting Guides

- [Fluxer Pangolin](https://github.com/bizojs/fluxer-selfhost-pangolin) - Set up your Fluxer selfhost using Pangolin and Newt

### Self Hosting Tools

- [Fluxer for Unraid](https://github.com/mvandenbulcke/fluxer-unraid) - Unofficial beta Unraid 7 plugin that installs and manages a self-hosted Fluxer instance, with guided upgrades, backups and restore

## Development Resources

- [Bot Development Guild](https://fluxer.gg/cAy3CNcu) - A Fluxer guild dedicated to continuing the Fluxer bot ecosystem.
- [Fluxer dev cheatsheet](https://github.com/bizojs/fluxer-dev-cheatsheet) - A helpful guide for common fluxer development issues
