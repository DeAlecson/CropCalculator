# 🌾 Stardew Valley — Year 1 Profit Bible

An interactive, single-page farming guide optimized for **two-player co-op min/max** gameplay. Verified against Stardew Valley **v1.6**.

![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue)
![Stardew Valley](https://img.shields.io/badge/Stardew%20Valley-v1.6-green)
![Co-op](https://img.shields.io/badge/mode-2P%20Co--op-orange)

## 🎮 Live Demo

**→ [View the Guide](https://YOUR_USERNAME.github.io/stardew-year1-profit-bible/)**

> Replace `YOUR_USERNAME` with your GitHub username after deploying.

## ✨ Features

- **Season-by-season crop rankings** — S/A/B tiered cards with growth days, sell prices, seed costs, and artisan goods values
- **28-day planting calendars** — color-coded events for planting, harvesting, festivals, and tasks
- **Interactive profit calculator** — select any crop, tile count, planting day, and toggle Speed-Gro / Agriculturist / Tiller / Artisan perks to see exact net profit
- **Co-op role splits** — dedicated Player 1 (Farmer) and Player 2 (Miner/Artisan) task breakdowns per season
- **Artisan goods reference table** — raw vs wine/juice vs jelly/pickle with Artisan profession multipliers
- **Speed-Gro growth reduction table** — exact days for every fertilizer + Agriculturist combo
- **Zero dependencies** — single HTML file, no build step, no frameworks

## 🚀 Deploy to GitHub Pages

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to **GitHub Actions** (or `main` branch / `root`)
4. The included workflow at `.github/workflows/deploy.yml` handles deployment automatically on push
5. Your guide will be live at `https://<username>.github.io/stardew-year1-profit-bible/`

## 📁 Project Structure

```
├── index.html          # The entire guide (single-file, self-contained)
├── README.md           # This file
├── LICENSE             # MIT License
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Pages deployment workflow
```

## 🎯 Guide Assumptions

| Setting | Value |
|---------|-------|
| Farm Type | Standard Farm (~3,427 tiles) |
| Players | 2 (Co-op) |
| Professions | Tiller → Artisan, Agriculturist |
| Fertilizer | Speed-Gro / Deluxe Speed-Gro |
| Greenhouse | Yes (once unlocked) |
| Ginger Island | No (Year 1 focus) |

## 🧮 Calculator Supports

- All major crops across Spring, Summer, Fall, and Greenhouse
- Speed-Gro (10%), Deluxe Speed-Gro (25%), Agriculturist (+10%)
- Tiller (+10% raw crop sell) and Artisan (+40% processed goods)
- Automatic best-method recommendation (Keg vs Jar)
- Fertilizer cost deduction from net profit

## 📝 Data Sources

All crop data verified against the [official Stardew Valley Wiki](https://stardewvalleywiki.com/) for version 1.6. Growth reduction formula: `floor(baseDays × (1 - speedBonus))`.

## 🤝 Contributing

Found an error or want to add Year 2+ strategies? PRs welcome!

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

*Stardew Valley © ConcernedApe. This is a fan-made guide and is not affiliated with or endorsed by ConcernedApe.*
