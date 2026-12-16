# Adding a pack to the store

The store in AutoClipper reads `store/index.json` in this repo. People send packs with **Store → Submit to the store…** in the app. Each one arrives as a GitHub issue called **Store submission: <name>**, or as an email once you set an address in the app.

## Check it (2 minutes)

1. Open the issue. Read the name and the description. Is it useful? Is it free of anything rude, spammy or private?
2. Look at the `json` box at the bottom:
   - `"kind"` must be `"video_template"` or `"look"`.
   - Nothing inside should look like a file path (`C:\…`) or a web address. The app strips these out anyway, and it ignores any setting that isn't a safe look setting.
3. Optional: try it first. Copy the `"pack": { … }` part into a file called `test.acpack`, then in AutoClipper go to **Store → Import a pack…**.

Packs can't run programs. At most a pack adds a video template or changes caption, layout and cut settings.

## List it

1. On github.com, open this repo, then `store/index.json`, then click the **pencil** (Edit).
2. Find `"items": [`. On the line after the `[`, paste the whole block from the issue (from the first `{` to the last `}`) and add a comma after it.
3. Set `"updated"` near the top to today's date.
4. Click **Commit changes**.
5. Comment "Listed, thanks!" on the issue and close it.

GitHub Pages updates in about a minute. Open AutoClipper's Store, and the pack should be in the list.

## Remove one

Delete its `{ … }` block from `index.json` (watch the commas) and commit. Anyone who already added it keeps their copy.

## If the JSON breaks

If the store shows "Couldn't reach the store" after an edit, a comma is probably missing or extra. Paste the file into https://jsonlint.com to find the line, fix it, and commit again.
