# Turbo Kickoff: Vercel site (v1.0.1)

A static website. There is no build step.

```
index.html            front page (/)
play/index.html       the game (/play)
patch-notes/index.html patch notes (/patch-notes)
404.html              custom "page not found" page
favicon.svg, robots.txt
vercel.json           clean URLs, redirects (/game, /changelog), headers
```

## Deploy (GitHub + Vercel, updates automatically)
1. Create a GitHub repository and upload the files **inside** this folder (not the folder itself).
   `index.html` must sit at the top level of the repository.
2. On vercel.com choose Add New, then Project, and import the repository.
3. Leave Framework Preset as "Other" and every build setting empty, then click Deploy.
4. Every commit you push to the main branch deploys a new production version.

## Deploy with the command line (no GitHub)
```
cd vercel-site
npx vercel        # first run: follow the prompts to log in and link a project
npx vercel --prod # publish to your production address
```

## Updating the game
Replace `play/index.html` with the new file and commit it (or run `npx vercel --prod` again).

## Keeping player progress
Progress is saved in each player's browser under the site's address. Updates at the same address keep it.
A new address (new project name, a different host, a Vercel preview link) starts from zero.
Choose your final domain before you share the link. Players can move saves with Settings, Export save and Import save.
