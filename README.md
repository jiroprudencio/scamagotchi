# Scamagotchi

Scamagotchi is a browser game about spotting scams in Singapore. Follow one character from secondary school to retirement and use a simulated phone to investigate **16 encounters across four life stages**. Some offers are genuine, so turning everyone down can cost you an opportunity.

Built for the [GovTech Digital4Good Online Safety Hackathon](https://www.heyspot.app/hack) on 6 November 2026.

**[Run Scamagotchi locally](#run-locally)** or [see how to check a ticket offer](#how-to-play).

![Scamagotchi at age 22, showing four life stages, S$2,000 in savings, and a simulated phone with Messages, Mail, Calls, Contacts, and Bank.](docs/images/gameplay.png)

_The tertiary stage at age 22. You begin in secondary school at 15._

## Run Locally

Use Git, Node.js 22.12 or later, and npm. You can play without an account or API key.

```sh
git clone https://github.com/jiroprudencio/scamagotchi.git
cd scamagotchi
npm ci
npm run dev
```

Open the local URL printed by Vite and create a character. You start school with S$50. Tap the banknote to earn S$2 at a time until a request arrives.

## How to Play

Check the sender, look up earlier messages, or call a trusted contact before you respond. For example, a seller asks for an S$80 deposit on concert tickets. The seller has a receipt. Can the box office confirm that the tickets are transferable?

To advance, finish the encounters and meet the earnings target for your life stage. School scenarios also cover grooming and cyberbullying. Calls, payments, and reports are simulated. Your progress stays in your browser.

## How Verification Works

The [game rules](src/game/game.ts) track which sources you checked before acting. Declining a suspicious request protects your savings. Earning verification credit also requires independent evidence. The seller’s receipt alone earns no verification credit. A call to the box office before declining the deposit does.

## Tech Stack

| Purpose                | Technology             |
| ---------------------- | ---------------------- |
| Phone interface        | React and CSS Modules  |
| Game rules             | TypeScript             |
| Saved progress         | Browser `localStorage` |
| Prerecorded calls      | ElevenLabs             |
| Development and builds | Vite                   |

All three calls include transcripts and play from local files. See the [audio and artwork credits](docs/CREDITS.md).

## Commands

| Command            | Purpose                                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `npm test`         | Check the game rules with Vitest.                                                                                |
| `npm run build`    | Verify recordings, check types, and build the game.                                                              |
| `npm run test:e2e` | Run [Playwright browser checks](docs/DEVELOPMENT.md#validation) after running `npx playwright install chromium`. |

See the [development guide](docs/DEVELOPMENT.md) for the project structure and recording workflow.
