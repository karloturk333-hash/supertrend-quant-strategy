# How to push this repo to GitHub

Everything is ready. You just need to create the repo on GitHub and push.

## Option A — GitHub CLI (easiest, one command)

If you have the [GitHub CLI](https://cli.github.com/) installed:

```bash
cd path/to/supertrend-quant-strategy
git init
git add -A
git commit -m "Supertrend quant strategy: code, README, and validation reports"
gh repo create supertrend-quant-strategy --public --source=. --push
```

That creates the public repo and pushes in one step.

## Option B — Manual (no CLI)

1. Go to https://github.com/new
2. Name it `supertrend-quant-strategy`, set **Public**, do NOT add a README/license (we already have them).
3. Click **Create repository**.
4. Back in this folder, run:

```bash
cd path/to/supertrend-quant-strategy
git init
git add -A
git commit -m "Supertrend quant strategy: code, README, and validation reports"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/supertrend-quant-strategy.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Notes

- `.gitignore` excludes CSV files. If you WANT to include your backtest data, either delete the `*.csv` line from `.gitignore` or add a `data/` folder and force-add it (`git add -f data/`).
- The HTML reports in `reports/` won't render on GitHub's file view directly, but anyone can download and open them. To make them viewable online, enable **GitHub Pages** (Settings → Pages → deploy from main branch) and they'll be live at `https://YOUR_USERNAME.github.io/supertrend-quant-strategy/reports/...`.
