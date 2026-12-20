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
 
Eve builds high-precision predictive models for bettors and bookmakers. For a bookmaker, a better probability estimate means better prices. For a bettor, it shows where the market's price differs from the real chance of the outcome. In both cases the model is judged on out-of-sample results.
 
## The Market
 
A betting price is a probability plus a margin. Bookmakers estimate outcomes and set prices from those estimates, and bettors look for prices built on a bad estimate. Both are forecasting, and reality scores every forecast.
 
Edges are small compared with the variance, so a short sample can't separate skill from luck. Markets also correct themselves: a mispricing that people find and use tends to close, so a model that worked last season has to be checked again this one. That is why I look at a model's out-of-sample results, its sample size, and its significance before I trust it.
 
### Where I fit
 
At Eve I develop and validate the pricing models and design the data infrastructure under them. A model goes to production only if its out-of-sample edge passes a significance test.
 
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
 
