<p align="center">
  <img src="icon-192.png" width="96" height="96" alt="Tub Chemist app icon">
</p>

<h1 align="center">Tub Chemist</h1>

<p align="center">
  Hot tub water chemistry for people who would rather be in the hot tub.<br>
  <a href="https://ju4nd1s1m0.github.io/hot-tub-chemistry/"><strong>Open the app</strong></a>
</p>

Enter your test readings. The app tells you what to add, how much, and in what order, sized for your tub and the bottles you own.

## What it does

- **Two kinds of test.** Basic is pH and free chlorine. Full adds alkalinity, total chlorine, calcium hardness and cyanuric acid (CYA).
- **Steps in the right order.** Alkalinity, then pH, then everything else. Each step says whether to run the air. Where you have to wait before the next step, a timer counts it down.
- **Doses in kitchen measures.** Teaspoons, tablespoons and fluid ounces.
- **Shows its work.** Every dose has a "Why this dose?" button.
- **Granules or liquid chlorine.** Both doses are listed. Liquid goes first when a test shows CYA at 30 ppm or more, because dichlor granules add CYA with every dose.
- **Reminders.** Test weekly, check CYA monthly, change the water every 90 days.
- **Test guide.** Step-by-step instructions for the Taylor K-1005 kit, with a drop counter.
- **History.** Your last 30 tests, with trend lines.
- **Fresh-fill guide.** What to add after a drain and refill, and in what order.

## Put it on your phone

1. Open the [app](https://ju4nd1s1m0.github.io/hot-tub-chemistry/) in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Open it from the home screen. It runs full screen, like any other app.

On Android, Chrome's menu has the same option. The app needs an internet connection to load.

## Make it yours

- **Tub size.** Tap the gallons button at the top. It starts at 390.
- **Chemicals.** Open **Chems**, tap **Edit** on a product, then pick yours from the list or type in the numbers from your bottle. You can reset one product or all of them.

The defaults are the products the app was built around: SpaGuard pH Increaser, pH Decreaser and Total Alkalinity Increaser, Spa 56 chlorine granules, 10% liquid chlorine, a calcium increaser, a chlorine neutralizer and a non-chlorine (MPS) shock.

## Targets

| Reading | Target |
| --- | --- |
| pH | 7.4–7.6 |
| Total alkalinity | 80–120 ppm |
| Free chlorine | 3–5 ppm |
| Combined chlorine | under 0.5 ppm |
| Calcium hardness | 150–250 ppm |
| Cyanuric acid | 30–50 ppm |

## How the doses are worked out

- **Most doses** come from the product label, scaled to your tub size.
- **pH on a Full test.** The dose is sized from your pH, alkalinity and CYA to land on 7.5. More alkalinity means more buffering, so the same pH change takes more product.
- **pH on a Basic test.** There is no alkalinity reading, so the dose is the chart printed on the bottle.
- **High alkalinity.** Acid goes in one round at a time. Each round stops at pH 7.2, then you aerate and re-test.
- **Shock.** Called for when combined chlorine is over 0.5 ppm. The target is 10 times the combined chlorine, at least 10 ppm and at most 20. If CYA is over 50 ppm, non-chlorine shock goes first.
- **High CYA or calcium.** No chemical lowers them. The app tells you how much water to drain.

The math was checked against the product labels and against published pool-chemistry dosing tables.

## Your data

- Readings, history and settings are saved on your phone, in the browser. There is no account and no server.
- Each phone keeps its own copy. Nothing syncs.
- Clearing the browser's website data can erase it.

## Updating the app

The whole app is one file, `index.html`. There is no build step.

1. Upload the new `index.html` over the old one and commit.
2. GitHub Pages republishes in a minute or two.
3. If the old version still shows, close the app fully and reopen it. Pages can stay cached for about 10 minutes.

Want your own copy? Fork the repo, then turn on GitHub Pages under **Settings → Pages** and deploy from the `main` branch.

## Under the hood

React 18, Tailwind and Lucide icons load from CDNs, and Babel compiles the JSX in the browser. The PNG files are the home screen icons. That is the whole stack.

## Recent changes

December 2026

- pH Up and pH Down use the SpaGuard label charts, and Full tests size the pH dose from alkalinity.
- Lowering alkalinity stops each round at pH 7.2, the floor on the pH Decreaser label.
- Liquid chlorine added as a second chlorine option.
- Full audit of the dose math. Chlorine granule doses were too high and are fixed.

## Fine print

This is a calculator, not a chemist. The name is aspirational. Read your product labels, and if a reading or a dose looks off, re-test before adding anything. Use it at your own risk.

Not affiliated with Taylor, SpaGuard or any other brand named here.
