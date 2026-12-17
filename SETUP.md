# Setup — 5 minutes

## 1. Create the profile repo
GitHub → New repository → name it exactly `Burka-Developer` (same as your username) → Public → tick "Add a README file". GitHub shows a special banner: "You found a secret!" — that's the profile repo.

## 2. Add these files
Copy into that repo:
- `README.md` (replace the default)
- `assets/banner.svg`

Commit. Your profile instantly shows the control-room banner, typing animation, badges, stats, streak and activity graph.

## 3. Enable the contribution snake (the Nitro feature)
In the profile repo create `.github/workflows/snake.yml`:

```yaml
name: Generate contribution snake
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
jobs:
  generate:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: Burka-Developer
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Then Actions tab → run it once manually. The snake animates across your contribution grid and regenerates daily.

## 4. Profile polish (left sidebar)
- Name: `Sania Kiran`
- Bio: `AI Automation Engineer · MERN · Agentic Systems · BSCS`
- Location: Lahore, Pakistan
- Website: https://www.burkadeveloper.tech/
- Pin your 6 best repos — pin real builds, not forks. Unpin the forked course repo; it makes you look like a student, not a builder.

## 5. Honest warning
The README makes you look pro. What makes you *hireable* is pinned repos with real READMEs, screenshots and live demos. Next step after this: pick 3 automation systems you built, clean them up, publish with proper READMEs. Design gets the click; proof gets the message.
