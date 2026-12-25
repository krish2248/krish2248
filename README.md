<a href="https://sonikrish.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Krish Soni, data scientist, M.Sc. Data Science at TU Dortmund. The animation shows a Bayesian posterior narrowing around the true value as 64 data points arrive.">
  </picture>
</a>

I build models, test them against something they could lose to, and publish the score either way. By day that has meant sales and demand data for a pharma company. At night it is football, used cars and board games.

**[sonikrish.com](https://sonikrish.com)** · [LinkedIn](https://www.linkedin.com/in/krish-soni-460932228/) · [Medium](https://medium.com/@sonikrish2248) · [Email](mailto:sonikrish2248@gmail.com)

## Measured, not claimed

Every number below comes from a results file or test in the repo. Click a card to open it.

<p align="center">
  <a href="https://github.com/krish2248/futology"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/futology-dark.svg"><img src="assets/futology-light.svg" width="49%" alt="FUTOLOGY: log-loss 1.004 on 1,372 unseen matches, against 1.081 for the baseline and 0.981 for bookmakers"></picture></a>
  <a href="https://github.com/krish2248/lhcb-tau-3mu"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tau3mu-dark.svg"><img src="assets/tau3mu-light.svg" width="49%" alt="Rare-decay classifier: weighted AUC 0.977, both physics checks passed"></picture></a>
  <a href="https://github.com/krish2248/Auto-Valuator"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/autovaluator-dark.svg"><img src="assets/autovaluator-light.svg" width="49%" alt="Auto-Valuator: mean error of 1,717 euros on 8,731 test cars"></picture></a>
  <a href="https://github.com/krish2248/medxai"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/medxai-dark.svg"><img src="assets/medxai-light.svg" width="49%" alt="MedXAI: 49 malignant samples caught, 4 missed, 1 false alarm, 89 cleared"></picture></a>
  <a href="https://github.com/krish2248/connect4-online"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/connect4-dark.svg"><img src="assets/connect4-light.svg" width="49%" alt="Connect 4 with an exact solver in the browser"></picture></a>
  <a href="https://github.com/krish2248/2048-dark-apk"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/game2048-dark.svg"><img src="assets/game2048-light.svg" width="49%" alt="2048 for Android in Kotlin and Jetpack Compose"></picture></a>
</p>

<details>
<summary><b>How the hero animation works</b></summary>
<br>

It is a real calculation, not a drawing. The data are 64 draws from a normal distribution with mean 0.62 and standard deviation 1. The prior is N(0, 1), so after <i>n</i> draws the posterior is

$$\mu \mid x_{1:n} \sim \mathcal{N}\left(\frac{\sum x_i}{n+1},\ \frac{1}{n+1}\right)$$

The curve stops at n = 0, 1, 2, 4, 8, 16, 32 and 64. It starts out wrong, overshoots at n = 2, and ends within one standard deviation of the truth. Everything is plain SVG, with no scripts and no third-party widgets.

</details>

## Play something

All of these run in the browser, free, with no sign-up.

| | What is interesting about it |
|---|---|
| [**Arcade**](https://krish2248.github.io/arcade/) | One hub for all the games, with shared progress and daily puzzles |
| [**Rock Paper Scissors Lizard Spock**](https://krish2248.github.io/Rock-Paper-Scissors-Lizard-Spock/) | A bot that learns your habits, then shows you how predictable you are |
| [**Ultimate Tic-Tac-Toe**](https://krish2248.github.io/Tic-Tac-Toe/) | Monte Carlo tree search, up to 20,000 simulations per move on Hard |
| [**Dice**](https://krish2248.github.io/Dice/) | 3D physics, exact odds, and a chi-square test on your own rolls |
| [**Choicebound**](https://krish2248.github.io/Text-Adventure-Game/) | Six long interactive stories with 47 endings |
| [**Coffee Journal**](https://krish2248.github.io/Coffee-Journal/) | 48 coffees, 23 roasters, a brew timer, and stats that admit small samples |

## Experience

| When | Where | What |
|---|---|---|
| Since Oct 2026 | **TU Dortmund** | M.Sc. Data Science: statistical theory, Bayesian data analysis, advanced R |
| Jun 2025 – Dec 2026 | **PRM Pharmaceuticals** | Data Scientist. Reworked promotion schemes: +8% sales in weak regions, +17% in targeted segments. Built [prmherbovilla.com](https://prmherbovilla.com) on Shopify with custom JavaScript and CSS |
| Jan – Apr 2025 | **IT Hub** | Full-stack intern. Sole developer of a real-estate management system in PHP and MySQL |
| Jun – Jul 2024 | **InfoLabz** | Flutter intern. Cross-platform news app |

## Tools

**Data** Python, pandas, scikit-learn, XGBoost, LightGBM, SHAP, SQL, R &nbsp;·&nbsp; **Web** TypeScript, React, Next.js, Astro, Node &nbsp;·&nbsp; **Android** Kotlin, Jetpack Compose
