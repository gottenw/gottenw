<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=rect&height=130&section=header&text=JO%C3%83O%20CLAUDINO&fontSize=38&fontColor=4ADE80&color=0B1F14&stroke=22C55E&strokeWidth=2">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=130&section=header&text=JO%C3%83O%20CLAUDINO&fontSize=38&fontColor=0F5132&color=FFFFFF&stroke=198754&strokeWidth=2" width="100%" alt="João Claudino" />
</picture>

<br/>

<a href="#featured-case">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3200&pause=1400&color=4ADE80&background=00000000&center=true&vCenter=true&multiline=true&repeat=true&width=920&height=74&lines=Eve+Forecasting+%7C+1%2C952+Bets+%7C+ROI+%2B10.63%25+%7C+P%2FL+%2B205.6u+%7C+Hit+Rate+57.93%25;t-stat+5.00+%7C+p-value+%3C0.001%25">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3200&pause=1400&color=15803D&background=00000000&center=true&vCenter=true&multiline=true&repeat=true&width=920&height=74&lines=Eve+Forecasting+%7C+1%2C952+Bets+%7C+ROI+%2B10.63%25+%7C+P%2FL+%2B205.6u+%7C+Hit+Rate+57.93%25;t-stat+5.00+%7C+p-value+%3C0.001%25" alt="Typing animation of the predictive models' key metrics" />
  </picture>
</a>

<br/>

`Data Scientist & Sports Quant Researcher` · `Maceió, Brazil` · `Eve Forecasting` · `Volix`

<br/>

[![Telegram](https://img.shields.io/badge/-@joaonaithen-0F5132?style=for-the-badge&logo=telegram&logoColor=FFFFFF)](https://t.me/joaonaithen)
[![Email](https://img.shields.io/badge/-joaoclaudino%40proton.me-0F5132?style=for-the-badge&logo=protonmail&logoColor=FFFFFF)](mailto:joaoclaudino@proton.me)

<sub><a href="#about">About</a> · <a href="#eve-forecasting">Eve</a> · <a href="#the-market">Market</a> · <a href="#featured-case">Featured Case</a> · <a href="#stack">Stack</a></sub>

</div>

## About

I build statistical models, run quantitative research on sports markets, and design the data infrastructure behind them. Most of my time goes to Eve Forecasting, where I develop and validate pricing models. I also work as a Data Scientist at Volix, a Brazilian pricetech company.

> If an edge doesn't pass a significance test, it doesn't go to production.

**Languages:** Portuguese (native) · Spanish (fluent) · English (basic)

## Eve Forecasting

Eve exists to generate **high-precision predictive models for bettors and bookmakers**.

| For bookmakers | For bettors |
| :--- | :--- |
| Sharper probability estimates behind the prices they set | A reliable read on where a price and the true probability disagree |
| Pricing that holds up out-of-sample, not just in a backtest | Decisions backed by evidence instead of narrative |

Both sides of the market ask the same question: *what is the real probability of this outcome?* Eve's job is to answer it more accurately, and to prove the answer is better.

## The Market

A betting price is a probability with a margin on top. Bookmakers estimate outcomes and set prices; bettors look for prices that estimate them wrongly. That makes sports betting one of the most direct applications of data science: every model is scored against reality, and the scoreboard is public.

Three things define the field:

- **Edges are small and noisy.** A real advantage is a few percentage points of ROI, easily imitated by luck over a short sample.
- **Markets learn.** A mispricing that is found, and exploited, tends to disappear, so models need constant validation.
- **Evidence is the product.** A model is only as valuable as the proof behind it: out-of-sample results, sample size, and statistical significance.

### Where I fit

I work on the part of that chain that separates signal from luck: building pricing models, validating them out-of-sample, and running the data infrastructure that keeps the research reproducible. Nothing ships on a good-looking backtest; it ships when the result survives a significance test.

```mermaid
flowchart LR
    A[Data] --> B[Features]
    B --> C[Model]
    C --> D[Out-of-sample validation]
    D --> E{Significant?}
    E -- yes --> F[Production]
    E -- no --> B
```

## Featured Case

Out-of-sample results from predictive models for sports betting.

| Total Bets | ROI | Profit/Loss | Total Staked | Hit Rate |
| :---: | :---: | :---: | :---: | :---: |
| **1,952** | **+10.63%** | **+205.6u** | **1,934.05u** | **57.93%** |

| T-Statistic | P-value |
| :---: | :---: |
| **≈ 5.00** | **< 0.001%** |

<sub>`u` = stake units · ROI = Profit/Loss ÷ Total Staked · P-value is two-sided.</sub>

## Stack

| Modeling | Data & Infrastructure |
| :--- | :--- |
| `Python` · `R` | `DuckDB` · `Supabase` |
| NumPy, SciPy, Polars, tidymodels | Local pipelines, analytical SQL, reproducible automation |
| Bayesian inference, backtesting | `Fedora` · `VS Code` |

<br/>

<div align="center">
  <sub>Maceió, Brazil · Off the clock: gym, boxing, online games, and football</sub>
</div>
