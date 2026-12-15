# GameConflux

**Your games. Together.**

GameConflux is an independent Windows desktop project built around a simple idea: your PC game library should feel like one collection, even when your games come from different storefronts and services.

Instead of constantly switching between launchers just to find something to play, GameConflux aims to offer a central place to **discover, organize, install where supported, and launch your games**. It also includes game-session planning tools originally designed for livestreaming.

> **Development status: Private alpha.** GameConflux is under active development and is **not available for public download**. Features, integrations, and compatibility can change. No release date has been announced.

## What we're building

### One place for your games
- Browse, search, and organize game entries imported from multiple sources.
- Keep different editions and copies distinct.
- Explore filters and game-discovery tools to make picking your next game easier.

### Less launcher hopping
- Launch installed games from your library when the relevant client and game configuration support it.
- Work toward installation management inside GameConflux where legitimate provider tools and APIs allow it.
- Use clearly identified client handoffs when a storefront requires its own software.

**Important:** A game appearing in your library or a subscription catalogue does not by itself prove ownership, an active entitlement, or installation eligibility. GameConflux does not bypass DRM, storefront authentication, or platform restrictions.

### More time playing, less time deciding
- Plan play sessions around the time you have available.
- Explore streamer-oriented scheduling workflows, including raid and pop-up stream planning.
- Keep track of game metadata and progress so planning a session is more useful than scrolling a giant library.

## Current development priorities

The current focus is **cross-provider game installation**: researching supported methods, improving actual install flows, and distinguishing true managed installation from simply opening another client or website.

GameConflux is still being tested against real-world storefront behavior. Specific provider support, subscription entitlements, progress tracking, and installation reliability should not be assumed unless separately verified.

Future work includes stabilization, independent application updates, broader compatibility testing, and preparation for a small external beta before a potential public release.

## How it works

GameConflux currently builds on the **[Playnite](https://playnite.link/)** game library engine, with GameConflux-specific interface, data, and workflows layered around it.

Playnite is an independent upstream project. GameConflux is not affiliated with or endorsed by Playnite or any game storefront. All third-party names and trademarks belong to their respective owners. Required upstream licences and attribution will be retained.

## Availability

| Item | Status |
| --- | --- |
| Platform | Windows desktop |
| Development stage | Private alpha |
| Public downloads | Not available |
| Public release date | Not announced |
| Storefront integrations | In development and undergoing validation |
| Public beta | Planned; not yet open |

Please do not treat screenshots, concepts, or development notes as a guarantee that a feature is available in a public build.

## Official website

**[Visit the GameConflux homepage](https://gameconflux.github.io/GameConflux/)**

The homepage is hosted through GitHub Pages, using the static website files in this repository.

## About this repository

This is the **public website repository**, not the private GameConflux application source code. It contains the landing page and associated website documentation. It is not an installer or source release of the desktop application.

### Website structure

- `index.html` — responsive, single-page website with embedded CSS.
- `README.md` — project overview and website maintenance notes.

The site is static and has no build dependencies, backend, or visitor-account system.

### Publishing with GitHub Pages

For repository maintainers:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select `main` and `/(root)`, then save.
4. Check the Pages deployment status before sharing the URL.

With the current repository name, the expected site URL is `https://gameconflux.github.io/GameConflux/`. If the repository is renamed to `gameconflux.github.io`, update all links and confirm the new Pages URL after publishing.

### Security and contributions

Please do not commit OAuth client secrets, access tokens, API keys, account data, private development files, or game-library information to this public repository.

Issues and suggested website copy improvements are welcome if GitHub Issues are enabled. This repository is **not currently an official support channel** for the unreleased desktop application. Code contributions may be proposed through pull requests, but acceptance is not guaranteed.

---

© 2026 GameConflux. Made for people who play.
