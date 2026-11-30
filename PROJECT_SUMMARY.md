# Best Tap: project summary

**Status: paused and retired for now (2026-11-30). It may be picked up again later.**

## The initial idea

A mobile app that tells you which of your credit cards to use at the place you're standing in, and what cash back that card gets on the amount you're about to spend.

- You pick the cards you carry from a list. No card number, expiry or security code is asked for or stored.
- The phone's location finds nearby stores, and each store maps to a spending category or merchant.
- A ranking engine picks the best card, allowing for category and merchant bonuses, rotating and choice categories, activation, spending caps, expiring offers and point values.

## What was built

Pilot Expo (React Native) app, built from 2026-11-11:

- 37-card catalog with sources, and a ranking engine with tests
- Nearby: Yelp-style list with category chips, search, distance and best-cash-back sorting; Google Places with an OpenStreetMap fallback; tap an address to open it in maps
- Wallet: card picker, card art support, perk chips and "Deals right now"
- Settings: light, dark and system themes, radius, units and default amount
- A daily scheduled check of rates and deals that opened pull requests for review. It was turned off on 2026-11-30.

## Where it stopped

- **Not built:** notifications (the alert toggles are only stored), account and sync, Best Tap Plus, feedback, privacy policy and terms.
- **Before sharing with others:** move Google Places calls behind a server so the key is not shipped inside the app.
- **Catalog:** includes the 2026-11-26 update (pull request #7): Chase Freedom Flex Q1 2027 categories, Lyft and DoorDash offers, and Disney credits for the two Blue Cash cards. The Disney figures came from an automated summary of an American Express article and were not checked on the card pages.
- **Left out:** pull request #5 proposed a Global Entry / TSA PreCheck / NEXUS credit (up to $120 every 4 years) for Sapphire Preferred and renaming "Apple TV+" to "Apple TV". Neither is applied.
- **Automated checks:** many issuer pages could not be read on several runs, so treat the data as partly verified.

## What goes stale

- Discover it Cash Back has no 2027 categories, so from 2027-01-01 it earns only its base rate in the app.
- Chase Freedom Flex has categories through 2027-03-31 only.
- Some Southwest Priority bonuses and the Sapphire Preferred Apple TV+ offer end 2026-12-31.
- Fees, rates and deals can change at any time.

## Picking it up again

1. Run `npx tsx tests/engine.test.mjs`.
2. Re-check `src/catalog.json` against issuer pages, starting with rotating categories, annual fees and deals, and update `updated`.
3. Follow the install steps in [README.md](README.md); Expo and package versions will likely need updating.
4. To use Google Places, create a new restricted API key (see README).
5. Turn the daily check back on only once the catalog is current.
