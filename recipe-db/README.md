# Recipe database

A page for entering, editing and exporting baking recipes. It is separate from the notebook in `/index.html`.

| File | What it does |
|---|---|
| `index.html` | Layout and styles |
| `parse.js` | Turns pasted text into recipe fields |
| `app.js` | Form, list, saving, photos, import and export |

**Where recipes live:** in the database of the published Claude page, not in this repository. Opened outside Claude, the page shows the form but cannot save.

**Using the recipes in a website:** press "Xuất dữ liệu" and choose "Món sẵn sàng". This downloads `recipes.json`.

| Field | Meaning |
|---|---|
| `slug` | Name for the web address, such as `banh-mi` |
| `name`, `category`, `difficulty`, `total_time`, `oven_temp` (°C) | Basic details |
| `yield_amount`, `yield_unit` | What it makes, such as 2 and "ổ" |
| `ingredients` | List of `n` name, `a` amount, `u` unit, `note`, `flour` (counts as 100% in baker's percentages) |
| `steps`, `tips` | One per line. `## ` starts a heading, `! ` a warning |
| `photos` | Images embedded in the file; the first is the cover |
| `status` | `ready` or `draft` |
