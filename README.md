# Shan Traders - APC & UPS Power Solutions Website

Professional one-page website for Shan Traders, Lahore, Pakistan.
CEO: Shan Dawood

## Features
- Modern animated design (Tailwind + Lucide Icons)
- Responsive, SEO ready
- Sections: Home, About, Services (8), Products, Why Us, Mission/Vision, CEO, Industries, Contact, Footer
- WhatsApp floating button
- Contact form (frontend only)

## Quick Start (Local)
```bash
npm install
npm run dev
```

## Build for Production
```bash
npm run build
```
Output in `dist/` folder - upload this to any hosting.

## Deploy to GitHub Pages - 2 Methods

### Method 1: Easiest - Single HTML file
1. Use the file `shan-traders-single-file.html` (provided in release)
2. Create new repo on GitHub: `shan-traders-website`
3. Upload that file as `index.html`
4. Go to Settings > Pages > Deploy from branch > main / root
5. Your site will be live at `https://yourusername.github.io/shan-traders-website/`

### Method 2: Full Vite Project (Recommended)
1. Create new repo on GitHub
2. Push this entire folder:
```bash
git init
git add .
git commit -m "Initial: Shan Traders website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/shan-traders-website.git
git push -u origin main
```
3. Build & deploy to gh-pages:
```bash
npm install
npm run build
npm install --save-dev gh-pages
npx gh-pages -d dist
```
Or enable GitHub Actions: Settings > Pages > Source > GitHub Actions > Vite

4. In repo Settings > Pages, set source to `gh-pages` branch.

## Customize
- Edit phone number: Search `923001234567` in `src/App.tsx` and replace with your real number (e.g., 923XXXXXXXXX)
- Email: `info@shantraders.com`
- Address: Lahore - edit in Contact section
- Logo: Replace the SD avatar or add image in header

## Contact
Shan Traders - Lahore, Pakistan
CEO: Shan Dawood
