# Annam Sai Sumanjali — Portfolio

## Deploy to Netlify (3 steps)

### Option A: Drag & Drop (Fastest)
1. Go to https://app.netlify.com
2. Sign up / log in
3. Drag the entire `portfolio/` folder onto the Netlify dashboard
4. Your site goes live instantly with a free URL like `your-name.netlify.app`

### Option B: Via GitHub
1. Push this folder to a GitHub repo
2. Go to https://app.netlify.com → "Add new site" → "Import from Git"
3. Connect your GitHub repo
4. Build settings: Leave blank (static site, no build command needed)
5. Publish directory: `.` (or leave default)
6. Click Deploy

### Custom Domain
- In Netlify → Site settings → Domain management → Add custom domain
- e.g. `annam-sumanjali.netlify.app` (free) or your own domain

## Files
- `index.html` — Your portfolio website
- `netlify.toml` — Netlify configuration (headers, publish dir)

## Customization Tips
- Update contact links in the `#contact` section
- Add a LinkedIn/GitHub URL by replacing the phone button
- Add your photo: place `photo.jpg` in this folder, then add `<img src="photo.jpg">` inside `.hero-card`
