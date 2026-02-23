# Reinforcement Learning for Statistical Arbitrage

This project explores reinforcement learning methods for trading a mean-reverting spread.

It builds a cointegrated spread from two assets, optionally models regimes, and trains actor–critic agents (DDPG, TD3, and hid-DDPG) to learn an inventory-based trading policy with transaction costs and risk penalties. Results are evaluated out-of-sample and compared to a simple z-score mean-reversion baseline.
