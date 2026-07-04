# Entropy-Based Portfolio Optimization with Varma–Tsallis Generalized Growth

## Overview

This project implements an entropy-based portfolio optimization framework inspired by generalized entropy theory. A rolling optimization strategy is used to dynamically allocate capital across Vietnamese equities while maximizing generalized portfolio growth.

## Features

- Varma–Tsallis generalized entropy
- 252-day rolling optimization
- Monthly portfolio rebalancing
- Long-only constrained optimization (SLSQP)
- Transaction cost modeling
- Parameter sensitivity analysis
- Benchmark comparison with Markowitz and VN30 ETF

## Results

| Metric | Value |
|---------|-------|
| CAGR | **76.79%** |
| Annual Return | **63.92%** |
| Annual Volatility | **37.19%** |
| Sharpe Ratio | **1.61** |
| Maximum Drawdown | **-32.07%** |

## Technologies

Python • NumPy • Pandas • SciPy • Matplotlib

## Repository Structure

```
entropy_portfolio.ipynb
Results/
README.md
```

## Reference

Inspired by the generalized entropy portfolio optimization framework proposed in the Varma–Tsallis literature.
