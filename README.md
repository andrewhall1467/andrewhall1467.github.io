# andrewkhall.com

Andrew Hall's personal website: plain HTML and CSS, no build step, hosted on GitHub Pages.

## Pages

| File | Page |
|------|------|
| `index.html` | About Me |
| `resume.html` | Resume |
| `projects.html` | Projects |
| `contact.html` | Contact |
| `styles.css` | All styling (colors are at the top) |
| `assets/` | Photos and the resume PDF |

## How to update it

1. Open the page on GitHub, press the pencil icon, change the text, and press **Commit changes**. The live site updates within a minute or two.
2. To add a photo or a new resume PDF, open the `assets` folder, choose **Add file > Upload files**, and keep the file names below (or change the matching `src`/`href` in the HTML).
3. Or just ask Claude to make the change.

The header and footer are repeated on each page, so a change to the menu or footer has to go on all four pages.

## Still to fill in

- Hidden boxes marked **PLACEHOLDER** (search the HTML for `PLACEHOLDER`; set `.placeholder` to `display: block` in styles.css to see them): the product area you own at Twilio with a few results, and a PM project card. Delete each box once it's filled.
- Files to add to `assets/` (missing images simply don't show, and the resume download link on `resume.html` is commented out until the PDF is added):
  - `headshot.jpg`: profile photo for the About Me page
  - `resume.pdf`: current resume
  - `fetch.png`: Fetch app screenshot (Projects)
  - `vas.png`: VAS image, credit 3M (Projects)
  - `peer-production.jpg`: Peer Production photo (Projects)
- A UX research portfolio page could be added later and linked from Projects.

## Custom domain

When the site is ready to go live on andrewkhall.com: add the domain under **Settings > Pages > Custom domain** (this creates a `CNAME` file), then point the domain's DNS at GitHub Pages and turn on **Enforce HTTPS**.
