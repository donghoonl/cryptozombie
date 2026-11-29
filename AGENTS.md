# Agent Instructions

## Project overview

- This repository contains a Solidity learning contract in `contract.sol` and a standalone Korean web page in `web` for displaying Bithumb KRW prices for USDT, USDC, BTC, and DOGE.
- The contract currently targets Solidity `^0.4.19` and defines `ZombieFactory`.

## Working guidelines

- Keep the web page's user-facing text in Korean and preserve the existing coin element IDs when changing its price updates.
- Treat `web` as a self-contained HTML, CSS, and JavaScript page. It calls Bithumb's public ticker endpoint and refreshes prices every five seconds.
- Keep the Solidity compiler pragma compatible with the existing source unless a task explicitly calls for a version migration.
- Do not add dependencies, build steps, or test commands without first confirming they are needed; this repository currently has no package manifest or documented test setup.
- Never put credentials, API keys, or other secrets in client-side files.
