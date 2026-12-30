# No cavities

A very simple food checker for children with cavities or weak enamel. Type a food, a brand or a restaurant and get one big answer:

- 👍 **Good choice**: fine for meals and snacks
- 🍽️ **Only with meals**: not as a snack, water after
- 🛑 **Skip it**: hard on teeth, with something to have instead

Medicines get a fourth label, 💊 **Keep giving it**, so nobody stops a medicine because of teeth.

The page also has snack and lunch ideas, a daily checklist (saved on that device only, cleared each day), a full list to browse, and a printable fridge sheet.

## Files

- `index.html`: the page, its styles and the search. `SWAPS` sets what each "Skip it" food suggests instead, and `IDEAS` holds the snack and lunch ideas
- `icon.png`: the icon shown when the page is added to a phone's Home Screen
- `foods.js`: the food list, grouped into foods, brand names and fast food. `PLACES` at the bottom lists the restaurant names people can type
- `fridge-sheet.pdf` and `fridge-sheet.png`: the one-page printable. The page shows the picture, so remake both after a change. Edit `fridge-sheet.html`, then print it to PDF (Letter, no margins, background graphics on) to update it

There is no build step. Open `index.html` in a browser to run it.

## Put it online

In the repo on GitHub: **Settings > Pages > Deploy from a branch > main > / (root) > Save**.

## Add or change a food

Edit `foods.js`. Each food is one line, and the format is explained at the top of the file:

```js
["Pear", "m", "au", "Same rule as apples: at a meal, with cheese if you can. Then water.", "asian bartlett", "cut"],
```

Put brand names and nicknames in the fifth slot so people can find the food by them.

## How the ratings were set

Each food was judged on acidity, sugar, and how long it clings to teeth, then rated cautiously for a child who is already at risk. The ratings are a judgment, not an official score. Sources are linked at the bottom of the page.

General information only. It does not replace the advice of a child's dentist or doctor, and it does not cover allergies.
