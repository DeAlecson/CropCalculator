# 🌾 Stardew Valley — Year 1 Profit Bible

An interactive, single-page farming guide optimized for **two-player co-op min/max** gameplay. Verified against Stardew Valley **v1.6**.

## 🎮 Live Demo

**→ [View the Guide](https://dealecson.github.io/CropCalculator/)**

## ✨ Features

- **Season-by-season crop rankings** — S/A/B tiered cards with growth days, sell prices, seed costs, and artisan goods values
- **28-day planting calendars** — color-coded events for planting, harvesting, festivals, and tasks
- **Interactive profit calculator** — select any crop, tile count, planting day, and toggle Speed-Gro / Agriculturist / Tiller / Artisan perks
- **Co-op role splits** — Player 1 (Farmer) and Player 2 (Miner/Artisan) task breakdowns per season
- **Artisan goods reference table** — raw vs wine/juice vs jelly/pickle with Artisan profession multipliers
- **Speed-Gro growth reduction table** — exact days for every fertilizer + Agriculturist combo
- **Zero dependencies** — single HTML file, no build step, no frameworks

## 🚀 Deploy to GitHub Pages

1. Go to **Settings → Pages**
2. Set source to **GitHub Actions**
3. The included workflow handles deployment automatically on push
4. Site will be live at `https://dealecson.github.io/CropCalculator/`

## 🎯 Guide Assumptions

| Setting | Value |
|---------|-------|
| Farm Type | Standard Farm (~3,427 tiles) |
| Players | 2 (Co-op) |
| Professions | Tiller → Artisan, Agriculturist |
| Fertilizer | Speed-Gro / Deluxe Speed-Gro |
| Greenhouse | Yes (once unlocked) |

## 📁 Project Structure

```
├── index.html                        ← The entire guide
├── README.md
├── LICENSE                           ← MIT
├── .nojekyll
└── .github/workflows/deploy.yml      ← Auto-deploy workflow
```

## 📝 Data Sources

All crop data verified against the [official Stardew Valley Wiki](https://stardewvalleywiki.com/) for v1.6.

## 📄 License

MIT

---

*Stardew Valley © ConcernedApe. This is a fan-made guide.*
