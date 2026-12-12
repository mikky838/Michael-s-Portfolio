# Data Analyst Portfolio

A responsive, static portfolio site for GitHub Pages. No build step: plain HTML, CSS and a little JavaScript.

## Publish on GitHub Pages

1. Create a repository (for a root URL, name it `your-username.github.io`).
2. Upload everything in this folder to the repository root, keeping the folder structure.
3. In the repository, open **Settings > Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. Your site goes live at `https://your-username.github.io/` within a minute or two.

## Make it yours (search and replace)

| Find | Replace with |
| --- | --- |
| `Your Name` | Your name (appears in `index.html` in the title, header, footer) |
| `you@example.com` | Your email (2 places) |
| `https://www.linkedin.com/in/your-handle` | Your LinkedIn URL |
| `https://github.com/your-username` | Your GitHub URL |

Then rewrite the **About** section in `index.html` in your own words.

## Add a project

Copy one `<article class="project">...</article>` block in `index.html`, then change the title, numbers, findings and image. Put the screenshot in `assets/img/` and the Power BI file in `assets/files/`.

## Add tools (SQL, Python, Tableau...)

Copy one `<div><dt>...</dt><dd>...</dd></div>` block inside the `toolkit-list` in `index.html`. Only list what you can talk about in an interview.

## Notes

- The hero chart's numbers are in `assets/js/main.js` (`HOURLY`). They come from the pizza sales dataset (sum of quantity by order hour).
- Colors and fonts are CSS variables at the top of `assets/css/styles.css`. The dark theme is the `[data-theme="dark"]` block.
- The .pbix files in `assets/files/` are downloadable. Remove a file (and its link in `index.html`) if the data shouldn't be public.
