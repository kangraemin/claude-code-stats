# Claude Code Stats

A script that reads the logs Claude Code keeps on your computer and turns them into SVG cards and a small web dashboard. This copy shows one developer's own usage.

**[Open the interactive dashboard](https://kangraemin.github.io/claude-code-stats/)**

> **한국어 요약:** Claude Code가 컴퓨터에 남기는 기록을 읽어 사용량 카드(SVG)와 웹 대시보드를 만드는 스크립트예요. 파이썬 기본 기능만 써서 따로 설치할 것이 없어요. 비용은 실제 청구액이 아니라 추정치예요.

<!-- CLAUDE_STATS_START -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-card-v3-dark.svg">
  <img src="assets/stats-card-v3-light.svg" alt="Card with total estimated cost, tokens and a daily sparkline" width="540">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/heatmap-v3-dark.svg">
  <img src="assets/heatmap-v3-light.svg" alt="Calendar heatmap of Claude Code activity by day" width="843">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/daily-cost-v3-dark.svg">
  <img src="assets/daily-cost-v3-light.svg" alt="Line chart of estimated cost per day" width="720">
</picture>

| Logged usage | |
|---|---:|
| Period | 2026-09-30 to 2026-12-24 |
| Active days | 80 |
| Tokens, including cache reads | 75.7 billion |
| Log lines with model usage | 491,666 |
| Estimated cost | $40,048 |
| Busiest day by estimated cost | 2026-12-22 |

> **Read the dollar figure with care.** 100% of the tokens belong to models that are not in the price table, so they are counted at a default rate ($3 input / $15 output per million tokens), not at their list price.

**Last update**: 2026-12-25 06:02 (local time of the machine that ran it)

<!-- CLAUDE_STATS_END -->

## What you get

- **Three cards, each in a dark and a light version:** a summary, a year-long activity heatmap and a daily cost line.
- **A dashboard** ([index.html](index.html)) with daily cost, activity, model share and monthly totals. Hover for exact values.
- **The raw numbers** in [data/stats.json](data/stats.json), by day and by model, for your own charts.

## How it works

```mermaid
flowchart LR
  L["Claude Code logs<br/>~/.claude/projects"] --> P[scripts/update_stats.py]
  P --> V[6 SVG cards]
  P --> J[data/stats.json]
  P --> R[Stats block in this README]
  J --> W[index.html dashboard]
```

- **No dependencies.** [update_stats.py](scripts/update_stats.py) uses only the Python standard library and draws the SVGs by hand.
- **Cache-aware cost.** Cache writes are counted at 1.25 times the input price and cache reads at 0.1 times. This matters because the token total includes cache reads.
- **Safe README updates.** The script replaces only the text between two marker comments, so everything you write outside them survives.
- **Only totals are published.** The output holds dates, model names, token counts and costs. Prompts and file names are not written.

## Use it for your own stats

1. Fork this repository and clone your fork.
2. Run the script. It reads `~/.claude/projects/` on the current computer.

   ```bash
   python3 scripts/update_stats.py
   ```

3. Commit and push the result. The script does not do that for you. A daily cron entry could look like this:

   ```bash
   0 6 * * * cd /path/to/claude-code-stats && python3 scripts/update_stats.py && git add -A && git commit -m "chore: daily stats update" && git push
   ```

4. To show a card on your profile, use one of the files in `assets/`:

   ```markdown
   ![Claude Code usage](https://raw.githubusercontent.com/USERNAME/claude-code-stats/main/assets/stats-card-v3-dark.svg)
   ```

5. For the dashboard, turn on GitHub Pages for the repository root.

## Limits

- **Cost is an estimate, not a bill.** Models missing from the `PRICING` table in the script fall back to $3 input and $15 output per million tokens. Add your models, with prices from the [official list](https://platform.claude.com/docs/en/about-claude/pricing), for a closer figure. The table's Opus 4.5 to 4.7 entries ($15 and $75) are also above the current list price ($5 and $25). The card's label "정가 기준 추정" (estimated at list price) is therefore not accurate for this data.
- **Cache reads may be overpriced.** The 0.1 rate is fixed for every model, but some newer models charge less, such as 0.05 for Opus 5.5.
- **Counts can run high.** Log lines are not merged by message, so one reply stored on several lines is counted several times. The card and dashboard also count placeholder lines that used no tokens; the table above leaves those out.
- **The rank on the card is decorative.** "Top 1%" means the estimate passed a fixed monthly amount in the code. It is not a comparison with other users.
- **The won amount uses a fixed rate** of 1,400 per dollar.
- **One computer only.** Logs from other machines are not included, and logs deleted locally drop out of the next run.
- Card and dashboard labels are partly in Korean.
