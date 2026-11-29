# zombie-game - Quarantine Run

A small, browser-based zombie survival trading game. The city is quarantined for 30 days: buy goods when prices are low, sell when prices are high, manage your supplies, and try to save enough money to escape. Inspired by Dope Wars.

## Play

The game is a single static HTML file and needs no build step or server. To run it locally, download or clone this repository and open `index.html` in a web browser.

## How to play

- You start in Old Town with $100, two units of food, and two units of water.
- Each day, travel to a different neighborhood. Travel ends the day.
- Buy and sell goods in each neighborhood. You can make one trade per neighborhood each day.
- Prices fluctuate randomly between 50% and 150% of each good’s base price.
- Food and water each consume one unit per day.
- You have a 64-unit backpack. Water uses 8 units, food 4, crafting supplies 2, medicine 1, and weapons 16.
- If infected, medicine is automatically consumed at the end of the day when you’re carrying any. Going three consecutive infected days without medicine causes you to turn.
- Zombies, gangs, and neighborhood finds are random events. Gang losses affect carried cash and supplies, not cash hidden at the safe house.
- Hide or retrieve cash at the Old Town safe house.
- Reach $1,000 in carried and hidden cash by the end of Day 30 to escape.

## Customize

Open `index.html` and edit the JavaScript constants near the top of the script:

- `GOAL` sets the cash needed to escape.
- `MAX_DAYS` sets the quarantine length.
- The `goods` object defines each item’s base price and backpack space.
- The `neighborhoods` array defines the locations.

## Publishing

To publish it with GitHub Pages:

1. Add `index.html` to the root of your GitHub repository.
2. Open the repository’s **Settings** and select **Pages**.
3. Under the build and deployment settings, choose **Deploy from a branch**.
4. Select your branch (usually `main`) and the `/ (root)` folder, then save.
5. Open the Pages URL shown in the repository settings.

## Tech

HTML, CSS, and vanilla JavaScript. No dependencies, build tools, or backend are required.
