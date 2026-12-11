# Hi, I'm Mujeeb

I worked on enterprise analytics and AI at SAP. Before that, I built financial models and software to measure portfolio risk, value bonds, and analyze trading performance. I'm currently exploring how AI/SI can help solve problems across disciplines, ranging from mathematical probability to quantitative finance and software engineering.

## Research

### Minimum variance near complete mixability: a sharp cubic law for a mixture of two uniforms

How much variance is unavoidable when three identically distributed random variables can no longer be coupled to have a constant sum?

For a family of mixtures of two uniform distributions, I prove that the minimum variance of the sum is $(144/25)\delta^3 + O(\delta^4)$ as the perturbation $\delta$ tends to zero. The proof establishes matching upper and lower bounds to leading order.

[Code and Lean 4 proof of the lower bound](https://github.com/mujeeb-k/mixability-cubic-law)

### Evaluating Agent Decisions Under Trading Constraints

Built a simulated equity execution desk to test how agents manage orders as liquidity changes, including whether they respect an internal risk block after an exchange reopens. Compared LLM agents and rules-based programs on the same historical price paths. Evaluated safety violations, execution cost, and order completion separately so a completed order could still receive a failing safety assessment.

[Repo](https://github.com/mujeeb-k/ALG0-public)

### Post-Training a Small Language Model in a Stateful Accounts Payable Environment

Designed and released a stateful reinforcement-learning environment for accounts-payable LLM agents: business simulator, rule-based grader, procedural case generator and frozen evaluation sets.

[Repo](https://github.com/mujeeb-k/ap-hyperbolic-time-chamber/)

## Enterprise Applications

### Eagleview

Many businesses still rely on software with no API, where everyday tasks require someone to navigate screens and enter information manually.

Eagleview uses an AI agent to discover how to perform a task, converts the successful workflow into a program that runs without the model. Each step verifies the application's state, with automatic recovery, human takeover, and approval for irreversible actions.

[Repo](https://github.com/mujeeb-k/eagleview-rpa)

### Financial Planning

Blueprint for an interactive financial-planning platform that helps advisors evaluate a client's financial position, model retirement outcomes, and compare financial decisions.

The platform uses Monte Carlo simulations to assess the probability of funding financial goals, evaluates portfolio resilience against historical market downturns, and identifies actionable planning alternatives. Advisors can explore trade-offs involving retirement timing, spending, savings, and major financial goals, with changes reflected across projections and risk assessments.

The goal is to make financial planning more transparent, efficient, and decision-oriented for both advisors and their clients.

[Demo](https://ryse-financial-advisor.streamlit.app/)

### Workforce Planning

Companies can meet staffing targets by hiring externally, moving existing employees, or training people for new roles. Finding the right combination requires understanding available skills, costs, and deadlines.

Given a staffing target and budget, this application identifies qualified employees, training opportunities, and remaining hiring gaps. It compares costs and timelines, checks the evidence behind employee skills, and produces a plan using fixed, auditable rules.

[Repo](https://github.com/mujeeb-k/workforce-planning-agent) · [Demo](https://workforce-planning-agent.streamlit.app/)

## Quantitative Finance

- [**mbs-val**](https://github.com/mujeeb-k/mbs-val): Mortgage-backed security valuation
- [**dtd**](https://github.com/mujeeb-k/dtd): Distance-to-default estimation using market-value and volatility-based methods
- [**us-delinquency-forecast**](https://github.com/mujeeb-k/us-delinquency-forecast): Forecasting U.S. delinquency rates from economic data
- [**strat-backtest**](https://github.com/mujeeb-k/strat-backtest): MATLAB application for backtesting MACD and RSI strategies with portfolio P&L
