# Leader in Me — State Growth Dashboards

Static site. One folder per state, each holding a dashboard and its methods page.

```
index.html          landing page: US map of all 51, plus an A-Z list
.nojekyll           tells GitHub to serve the files as-is
mississippi/
  index.html        the dashboard
  methods.html      how the numbers were made
```

`index.html` is the default page of whatever folder it sits in. The one at the
top is the site's front door; the one inside `mississippi/` is that state's front
door. That is the whole trick, and it is why every state folder uses the same two
filenames.

## Putting it online the first time

1. On github.com click **+** (top right) → **New repository**. Name it
   `lim-state-dashboards`. Set it **Public** (a Pages site is readable by anyone
   with the link regardless, so a private repo only hides the source files).
   Don't add a README, this folder has one. Click **Create repository**.
2. On the empty repo page click **uploading an existing file**, then drag the
   *contents* of this folder in (the `index.html`, the `mississippi` folder, the
   `README.md`). Drag the files, not the enclosing folder. Scroll down and click
   **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, Source = **Deploy
   from a branch**, Branch = **main**, folder = **/ (root)**. Click **Save**.
4. Wait about a minute, then reload that Settings → Pages screen. The live URL
   appears at the top.

Your addresses will be:

```
https://<your-username>.github.io/lim-state-dashboards/
https://<your-username>.github.io/lim-state-dashboards/mississippi/
https://<your-username>.github.io/lim-state-dashboards/mississippi/methods.html
```

## Adding a state

1. Make a lowercase folder named for the state: `south-carolina/`.
2. Put the dashboard in it as `index.html` and the methods page as `methods.html`.
3. At the top of each of those two files, copy the `<style id="sitenav-css">`
   block and the `<nav class="sitenav">` block from the matching Mississippi
   file, changing the state name in the nav.
4. Open the site's top-level `index.html` and find the `BUILT` block near the
   bottom, marked `EDIT ME`. Add one entry:

   ```js
   const BUILT = {
     MS: { folder:"mississippi", meta:"888 schools · …", blurb:"…" },
     SC: { folder:"south-carolina", meta:"412 schools · …", blurb:"…" }
   };
   ```

   That is the only edit. The map tile turns blue and becomes clickable, the A-Z
   list links up, the card appears, and the "x of 51" counter goes up. All 50
   states plus DC are already in the map; they just sit grey until they have an
   entry here.

Nothing in an existing state folder has to change when you add a new state. The
nav in each dashboard points back to the landing page, not sideways at the other
states, so the states stay independent.

## Updating a state

Rebuild the dashboard, then in the repo open `<state>/index.html`, click the
pencil icon, and replace the contents. Or drag the new file into the state
folder with the same filename and commit. The site updates in about a minute.

## Notes

- Each dashboard is one self-contained HTML file with its data baked in. No
  build step, no server, no dependencies.
- GitHub Pages allows 1 GB per site and 100 GB of traffic a month. The
  Mississippi dashboard is about 1.3 MB, so there is a lot of room.
- Anything starting with an underscore would be ignored by GitHub's default
  Jekyll processing. The empty `.nojekyll` file turns that off. Leave it there.
  Finder hides it, so if it doesn't make it through the drag-and-drop upload,
  recreate it on GitHub: **Add file → Create new file**, name it `.nojekyll`,
  leave it empty, commit.
