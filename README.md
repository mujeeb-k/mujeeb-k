# Hi, I'm Mujeeb

My research interests include dependence uncertainty, decision-making under uncertainty and the evaluation of AI agents.

I previously worked on portfolio risk modeling, fixed income valuation and trade execution. At SAP, I worked on enterprise applications of AI and analytics.

## Research

### Minimum variance near complete mixability: a sharp cubic law for a mixture of two uniforms

How much variance is unavoidable when three identically distributed random variables can no longer be coupled to have a constant sum?

For a family of mixtures of two uniform distributions, I prove that the minimum variance of the sum is $(144/25)\delta^3 + O(\delta^4)$ as the perturbation $\delta$ tends to zero. The proof establishes matching upper and lower bounds to leading order.

[Paper (SSRN)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7808678) · [Code and Lean 4 proof of the lower bound](https://github.com/mujeeb-k/mixability-cubic-law)

### Evaluating Agent Decisions Under Trading Constraints

I built a simulated equity execution desk to evaluate how AI agents manage orders under changing liquidity, trading restrictions and risk controls. The environment compares agents and rules-based strategies on identical historical price paths, measuring execution costs, order completion and risk violations separately.

[Repo](https://github.com/mujeeb-k/ALG0-public) · [Video](https://github.com/mujeeb-k/ALG0-public/releases/tag/v1.0)

### Post-Training a Small Language Model in a Stateful Accounts Payable Environment

I developed a reinforcement learning environment to study how language models investigate blocked invoices. The environment includes a business simulator, a procedural case generator, a rules-based grader and fixed evaluation sets. The experiments examine whether models that select the correct action also gather sufficient evidence to justify it.

[Repo](https://github.com/mujeeb-k/ap-hyperbolic-time-chamber/) · [Walkthrough](https://mujeeb-k.github.io/right-actions-walkthrough/)

## Financial and Enterprise Applications

### Ryse Financial Planner

An interactive financial planning application that uses Monte Carlo simulation and historical stress tests to evaluate retirement outcomes, portfolio resilience and the effects of changes in savings, spending and retirement age.

[Demo](https://ryse-financial-advisor.streamlit.app/)

### Workforce Planning

A workforce planning application that compares hiring, retraining and internal transfers against staffing requirements, budgets and deadlines. It identifies skill gaps and evaluates alternative staffing plans using auditable decision rules.

[Repo](https://github.com/mujeeb-k/workforce-planning-agent) · [Demo](https://workforce-planning-agent.streamlit.app/)

## Quantitative Finance

- **[Mortgage-Backed Security Valuation](https://github.com/mujeeb-k/mbs-val)** — Valuation of a Freddie Mac mortgage pool using simulated Vasicek interest rate paths, Bloomberg prepayment data and discounted cash flow analysis.

- **[Distance to Default](https://github.com/mujeeb-k/dtd)** — Comparison of market value proxy and volatility restriction methods for estimating the credit risk of IBM, General Motors and Silicon Valley Bank.

- **[U.S. Loan Delinquency Forecasting](https://github.com/mujeeb-k/us-delinquency-forecast)** — Evaluation of linear, Lasso and Ridge regression models across consumer and commercial loan categories using economic data from FRED and WRDS.

- **[Trading Strategy Simulation](https://github.com/mujeeb-k/strat-backtest)** — A MATLAB application for exploring MACD and RSI trading signals on historical equity data.

## Software

- **[League of Agents](https://github.com/mujeeb-k/league-of-agents)** — A visual interface for directing coding agents, reviewing changes across a codebase and identifying edits outside the assigned scope. [Website](https://leagueofagents.dev/)

- **[Averroes](https://github.com/mujeeb-k/averroes-public)** — A chat application with a second model that reviews each exchange, points out what the prompt left unclear and rewrites it when it is too vague to answer well. A separate mode turns a rough idea into a full prompt before the chat starts. [Demo](https://averroes-llm.vercel.app/)

- **[Eagleview](https://github.com/mujeeb-k/eagleview-rpa)** — Converts workflows discovered by AI agents into reusable programs that execute without further model calls, with application state checks and human intervention when required.
