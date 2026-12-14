# Algorithmic Trading System (EA)

Algorithmic trading system built with London Breakout strategy and risk management protocols.

## Project Overview
This repository contains the logic, backtesting results, and risk management protocols for a custom algorithmic trading system (Expert Advisor). This project was built to automate a specific market edge (London Breakout strategy) while prioritizing capital preservation through strict risk controls. The system was developed and tested using 5 years of historical tick data.

## Key Features
* **London Breakout Strategy:** Captures volatility during the London market open.
* **Equity Guardian:** A built-in risk management protocol that automatically halves position sizing at an 18% drawdown and halts trading at 22% to protect capital.
* **Fail-Closed News Filter:** The system automatically halts trading if data feeds are missing or during high-impact news events to prevent slippage.
* **Time-Based Filters:** Includes specific session cutoffs to avoid weekend gap risks.

## Technical Skills Applied
* Algorithmic Logic & Automation
* Data Analysis & Backtesting
* Risk Management Protocols
* System Architecture
