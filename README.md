# KHAjaNA

A meal planner, recipe book, shopping list and eat-out wishlist in a single HTML file. It runs as an **artifact inside your own Claude account**, so your data stays in your account and the AI features (recipe import from text or photos) use your own Claude usage.

![This week](docs/shots/10-week-shop.png) ![Recipe card](docs/shots/13-recipe-card.png) ![Shopping list](docs/shots/15-shopping.png)

## What it does

- Plan 14 meals a week (lunch and dinner), with a next-week overflow and skip / carry-forward.
- Shopping and Cooking modes, shopping list grouped by your preferred store, bulk and partial-use ingredients.
- Recipe cards with step ticks and timers, video links, scalable servings, PDF sharing.
- Import and format: paste text, take a photo of a written recipe, or draft a dish by name. Reuses your existing ingredient and tag names.
- Eat-out wishlist, slow mode, Google Calendar reminders, Excel and PDF export, family sharing.

Full details: [Features guide (PDF)](docs/KHAjaNA-Features.pdf)

## Get started

1. Download [`index.html`](index.html).
2. Follow the [Set-up guide (PDF)](docs/KHAjaNA-Setup-Guide.pdf). In short: new Claude chat, attach `index.html`, ask Claude to create an artifact from it unchanged with the capabilities `db`, `downloads`, `user` (profile) and `sample` (with images).
3. Open the artifact and tap **Load sample data**.

Website: https://milindgunjal.github.io/khajana/

Video walkthrough: [docs/KHAjaNA-Overview.mp4](docs/KHAjaNA-Overview.mp4) (captioned, with voice-over).

## Sample data

Ten original, simple **vegetarian Indian** recipes (dal tadka, chana masala, palak paneer, aloo gobi, vegetable pulao, rajma, sambar, poha, baingan bharta, paneer butter masala), their ingredients, and four made-up example restaurants.

## Good to know

- It does not work as a normal website. Opened straight from disk it falls back to a local mode where nothing is saved.
- It cannot browse the web, use the microphone, send push notifications or download `.ics` files inside Claude artifacts. See the guide for the workarounds used.
- Family members each need a Claude account.

## Files

| Path | What |
|---|---|
| `index.html` | The whole app |
| `docs/KHAjaNA-Features.pdf` | Features guide |
| `docs/KHAjaNA-Setup-Guide.pdf` | Set-up guide |
| `docs/KHAjaNA-Overview.mp4` | Overview video |
| `docs/shots/` | Screenshots |

## License

MIT, see [LICENSE](LICENSE).
