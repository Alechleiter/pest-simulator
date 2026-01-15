# Pest Population Simulator

Biological pest population growth simulator for the Orkin RSM Suite. Visualize exponential pest reproduction over time with treatment comparison features.

## Features

- 🪳 German Cockroach simulation with gel bait treatment
- 🛏️ Bed Bug simulation with heat treatment
- 🐀 Roof Rat simulation with trapping program
- 🐁 House Mouse simulation with trapping program
- 📊 Real-time population charts
- 🔬 Science-based reproduction parameters

## Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Deploy to Vercel (Recommended)

### Option A: Deploy via GitHub

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/pest-simulator.git
   git push -u origin main
   ```

2. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Add Custom Domain:**
   - In Vercel dashboard → Settings → Domains
   - Add your `.ai` domain
   - Update DNS at your registrar:
     - Type: `A` Record → `76.76.21.21`
     - Type: `CNAME` for `www` → `cname.vercel-dns.com`

### Option B: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

## Project Structure

```
pest-simulator/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx
│   ├── PestSimulator.jsx    # Main component
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- Recharts

## License

Proprietary - Orkin RSM Suite
