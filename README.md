# Nithish Khanna S — Portfolio

A cyber-professional dark-mode portfolio built with **Next.js 14 + Tailwind CSS**.

## Stack
- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS
- **Fonts**: Space Grotesk + JetBrains Mono (Google Fonts)
- **Animations**: CSS + canvas particles (no extra deps)

## Project Structure
```
portfolio/
├── app/
│   ├── layout.js       — Root layout + fonts + metadata
│   ├── page.js         — Main page assembling all sections
│   └── globals.css     — Global styles + cyber theme
├── components/
│   ├── Nav.js          — Sticky navigation
│   ├── Hero.js         — Hero + animated particle canvas
│   ├── Experience.js   — Interactive timeline (work + education)
│   ├── Competitive.js  — CP dashboard (LeetCode, CodeChef, CF)
│   ├── Certifications.js — Cert gallery with verify buttons
│   ├── TechStack.js    — Bento-box tech stack
│   └── Contact.js      — Contact cards + footer
├── vercel.json
├── tailwind.config.js
├── next.config.js
└── package.json
```

## Deploy to Vercel (Recommended — Free)

### Option 1: Vercel CLI (fastest)
```bash
npm install -g vercel
cd portfolio
npm install
vercel
```
Follow the prompts. Your site will be live at `https://your-project.vercel.app` in ~60 seconds.

### Option 2: GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to https://vercel.com/new
3. Import your repo → click **Deploy**
4. Done! Auto-deploys on every push.

### Option 3: Netlify
```bash
npm install -g netlify-cli
npm install
npm run build
netlify deploy --prod --dir=.next
```

## Run Locally
```bash
npm install
npm run dev
# → http://localhost:3000
```

## Customise
- **Add your actual LeetCode rating** → `components/Competitive.js` (replace `–` with your contest rating)
- **Add Codeforces handle** → `components/Competitive.js` (the third card)
- **Cert verify URLs** → `components/Certifications.js` (replace placeholder hrefs)
- **Colours** → `app/globals.css` (`:root` CSS variables)
- **Add projects** → duplicate a timeline item in `components/Experience.js`
