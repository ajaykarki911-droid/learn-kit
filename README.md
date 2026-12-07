# LearnKit — prototype website

A static one-page site for LearnKit, a startup making practical experiment
books for secondary students in Nepal. Shows the brand and three sample
workbook pages (Balloon Rocket Car, Homemade Seismograph, Coin-Carrying
Glider).

No build step — plain HTML/CSS/JS, so it deploys as-is.

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub + Vercel

1. Create a new GitHub repo and push the contents of this folder to it
   (don't nest it in a subfolder — `index.html` should be at the repo root):

   ```bash
   git init
   git add .
   git commit -m "Initial LearnKit prototype site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. Go to [vercel.com/new](https://vercel.com/new), import that GitHub repo.
3. Framework preset: choose **Other** (it's a static site — no build command
   or output directory needed).
4. Click **Deploy**. Vercel will give you a live URL in under a minute.

## Project structure

```
index.html      — page markup (hero, experiments, how it works, schools, join, footer)
styles.css      — design system (colors, type, layout)
script.js       — mobile nav, image lightbox, join form
assets/
  logo.png      — LearnKit logo
  favicon.png   — cropped icon mark, used as the browser tab icon
  balloon-car.jpg   — sample workbook page: Newton's Third Law
  seismograph.jpg   — sample workbook page: vibration & waves
  paper-plane.jpg   — sample workbook page: lift, thrust & drag
vercel.json     — minor hosting config (clean URLs)
```

## Customizing

- Swap in real book page images by replacing the files in `assets/` with the
  same names (keep the portrait aspect ratio for the best fit).
- The "Get early access" form in the `#join` section currently just confirms
  locally — wire `script.js`'s `joinForm` submit handler up to an email
  service (e.g. Formspree, Resend, Google Sheets via a serverless function)
  when you're ready to collect real signups.
- Brand colors and fonts are defined as CSS custom properties at the top of
  `styles.css` under `:root`.
