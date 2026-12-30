# Left-To-Spend

A phone app mock-up that shows one big number: what you have left to spend.

- **Today, Week, Month:** what's left of your limit, above a pile of the things you bought.
- **Trip:** appears once you set up a trip in Settings. Shows what you've saved toward it.
- **Leftovers:** each new day, the app asks if you want to put yesterday's leftover money toward your trip.
- **Settings:** a daily, weekly, monthly or yearly limit, currency, first day of the week, trip name and goal.
- **Plus button:** type a price on the keypad and name the item. Its picture falls onto the pile, and the number rolls when it lands.
- **The pile:** drag or toss the items around. Tap one to edit or delete it.

## Run it

Open `index.html` in a browser. There is nothing to build, but you need to be online: the font and the physics library ([Matter.js](https://brm.io/matter-js/)) load from the web.

Your entries are saved only in that browser. The purchases you see at first are samples.

Drawing new items with Claude works only when the page runs as a Claude artifact. Elsewhere, unfamiliar items get a shopping bag, or you can use your own photo.

The icons are original drawings. The editable versions are in `icons/`; `art.js` holds the rendered copies the app uses, so editing an SVG doesn't change the app by itself.
